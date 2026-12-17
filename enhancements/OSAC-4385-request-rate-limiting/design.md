---
title: request-rate-limiting
authors:
  - obochan@redhat.com
creation-date: 2026-12-17
last-updated: 2026-12-17
tracking-link: https://redhat.atlassian.net/browse/OSAC-4385
prd: N/A
see-also: https://redhat.atlassian.net/browse/OSAC-4382
replaces: N/A
superseded-by: N/A
---

# Request rate limiting for the Fulfillment gRPC and REST APIs

## Summary

OSAC-4385 inserts a token-bucket rate limiter into the fulfillment
gRPC interceptor chain before `txInterceptor` (so a limited request
does no database work) and an equivalent middleware into the REST
gateway chain. Buckets are keyed on the client address read through a
trusted `X-Forwarded-For` hop list, with limits configurable per
boundary (public/internal hostname) through the service chart. The
limiter lives in the application, not at the Gateway: the production
OpenShift gateway is the CIO-managed Gateway API (istio-based) whose
v1.4.1 surface has no rate-limit filter, so in-app enforcement is the
only mechanism that behaves identically on the Route/envoy path, the
gatewayapi path, and Kind. This amplifies the OSAC-4384 auth-chain
reorder: unauthenticated floods are limited before any authentication
or database work runs.

## High-Level Design

### Current state (verified against main)

gRPC chain (`start_grpc_server_cmd.go`): panic → metrics → logging →
validation → tx → authn → authz → jit-provisioning → billing-availability
→ reference-validator. There is no rate limiter at any position. The
REST gateway (`start_rest_gateway_cmd.go`) wraps its mux only in the
CORS middleware. No ingress path applies any rate limiting today: the
envoy driver has no RL filter, the CIO Gateway API surface (bundle
v1.4.1 on OCP 4.22) has no rate-limit filter, and Envoy Gateway
v1.6.5 — deployed on Kind for devstack traffic only — does have a
`BackendTrafficPolicy` rate limit but does not serve the fulfillment
API on any CI path.

### Proposal

- **gRPC**: a `ratelimit` package provides unary and stream interceptors,
  inserted after `validation` and before `tx`. A limited unary call
  fails with `RESOURCE_EXHAUSTED` before the transaction opens; a
  limited stream is refused at connect time. The stream chain has no
  transaction interceptor, so there the limiter sits after
  `validation` and before `authn` — the same position relative to the
  interceptors that follow, and the asymmetry with the unary chain is
  deliberate, not something a later refactor should "fix".
- **REST**: a middleware applied after CORS (CORS preflight requests
  are exempt and never consume budget) and before the mux. A limited
  request returns `429` with a `Retry-After` header.
- **Keying**: per-client-address token bucket. The client address is
  taken from `X-Forwarded-For` only when the connection's peer is in a
  configured trusted-proxy range (the Gateway/router address space);
  otherwise the peer address itself is the key. This is what makes the
  key survive TLS termination at the Gateway, which source-NATs.
- **Boundaries**: limits are configurable per hostname class — public
  (`fulfillment-api`) and internal (`fulfillment-internal-api`) — so
  the private API consumed by platform components can carry different
  (higher) budgets than the public API. With OSAC-8612 this maps
  cleanly onto the public/private Gateway split.
- **Scope**: the gRPC server and REST gateway only. The console proxy
  (long-lived websockets), MCP server and metrics endpoints are
  excluded and listed under Tech debt management.
- **Double charging is defined, not accidental**: the REST gateway
  fronts the gRPC server (`--grpc-server-address=
  fulfillment-internal-api:8001`), so one REST request is charged
  twice — once at the REST middleware (caller's key, public boundary)
  and once at the gRPC interceptor for the rest-gateway's hop (keyed
  on the rest-gateway pod address, internal boundary). The internal
  budget must therefore be sized to carry the full public REST load
  plus native internal traffic; this is the same coalescing tradeoff
  the XFF mechanism makes, applied to the rest-gateway.

### Definitions

- **Token bucket**: capacity C refilled at rate R; a request costs one
  token; an empty bucket rejects.
- **Trusted proxy**: a source range (Gateway/router pods or service
  CIDR) whose `X-Forwarded-For` additions the app accepts.
- **Boundary**: the public or internal hostname class a request
  targets, resolved from the request Host.

### Guard Rails

1. A limited request executes no interceptor after the limiter — in
   particular no transaction, no authentication, no authorization.
2. Unauthenticated and authenticated requests are limited with the same
   mechanics; the limiter never becomes an auth bypass or a router of
   trust decisions.
3. CORS preflight requests are never limited.
4. `X-Forwarded-For` is honored only from trusted-proxy peers; a
   client-supplied header from an untrusted peer is ignored (the peer
   address is the key), so spoofing cannot move a caller into another
   bucket.
5. Invalid or missing rate-limit configuration fails startup (fail
   closed), never silently unlimited.
6. Loopback peers are never limited. The gRPC server's readiness and
   liveness probes are exec probes that dial `localhost:8000` over TLS
   (`grpc-server/deployment.yaml`), so they traverse the interceptor
   chain and would otherwise consume a bucket; exempting the loopback
   peer protects exactly that path. Remote health calls (a
   `Health.Check` from another pod or through the Gateway) are *not*
   exempt — they limit like any other call.

## API and Access Changes

| Interface | Change | Permissions |
|---|---|---|
| gRPC (all services) | new `RESOURCE_EXHAUSTED` responses possible pre-authn | all callers |
| REST gateway | new `429` + `Retry-After` responses possible | all callers |
| chart values `rateLimit.*` | added | chart admin |

No proto, CRD or permission changes; the limiter is not an
authorization decision.

## Observability

A `rate_limited_requests_total` counter by method and boundary, and a
debug log per limited request. Existing request metrics otherwise cover
the accepted traffic.

## Security

Rate limiting is itself the security change: today nothing throttles
unauthenticated request floods on gRPC or REST, so a cheap-request DoS
runs the full interceptor chain including transactions per request.
The XFF trust model above prevents bucket-spoofing. The limiter
deliberately sits before authentication (flood protection must work
for unauthenticated traffic), which is what the OSAC-4384 auth-chain
reorder made safe to reason about.

## Scale

Buckets are per-pod in-memory state: the effective cluster limit is
the configured limit multiplied by the running replica count. The
fulfillment-server deployment is small and the per-pod approximation
is acceptable for flood protection; a cluster-wide limiter with shared
state is deferred (Tech debt). The first bottleneck is the limiter's
own mutex under very high request rates; sharded bucket maps are the
known next step if ever needed.

## Upgrade and Compatibility

No rollout flag: the limiter ships enabled with conservative default
limits (generous enough that legitimate CI and operator traffic never
hits them), overridable via chart values per profile. Existing
installations see no behavioral change unless they exceed the defaults.
The internal/public boundary limits compose with the OSAC-8612
Gateway split but do not depend on it (the boundary is read from the
request Host, which exists on every driver).

## Deployment

New service-chart values:

```yaml
rateLimit:
  enabled: true
  trustedProxies: []        # CIDRs of Gateway/router sources
  public:    { rate: 100, burst: 200 }   # tokens/sec, capacity
  internal:  { rate: 500, burst: 1000 }
```

The installer profiles (CI, dev) can override both boundaries. The
trusted-proxies default is empty, meaning XFF is ignored and the peer
address keys the bucket — correct and safe on the Route path where the
router is the peer, and correct behind the Gateway once its source
range is configured.

## Implementation

- **New:** `fulfillment-service/internal/ratelimit` (bucket, key
  resolution, gRPC interceptors, REST middleware); chart values.
- **Changed:** `start_grpc_server_cmd.go` (interceptor chain),
  `start_rest_gateway_cmd.go` (middleware chain), service chart
  values.yaml and README.

### Failure Handling and Recovery

| Failure | What happens | Recovery | What the user sees |
|---|---|---|---|
| Bucket empty | request rejected pre-tx | none needed (self-healing refill) | gRPC `RESOURCE_EXHAUSTED` / REST `429` + `Retry-After` |
| XFF absent behind proxy | peer address used as key | configure trustedProxies | some coalescing of clients sharing a proxy address |
| invalid config | startup fails | fix values | deployment error, never silently unlimited |

### Gotchas

- gRPC streams: the budget is per-RPC (connect), not per-message;
  long-lived console-style streams are out of scope for this server.
- Per-pod buckets mean limits scale with replicas; document this in
  the values comment so operators don't expect a cluster-wide number.
- The limiter must not be moved after `authn` in a later refactor: its
  position is the flood-protection property (Guard Rail 1).
- The gRPC reflection and health services run on the same server and
  pass through the limiter. The kubelet probe path is protected by the
  loopback exemption (Guard Rail 6); remote health consumers limit
  like any other caller, and exempting them is a deliberate non-goal.

## Validation Strategy

- Unit: bucket math (refill, burst, reject), XFF trust resolution
  (trusted/untrusted/spoofed), interceptor order (limited request
  never reaches tx — asserted with a spy interceptor).
- IT (fulfillment suite): hammer a cheap unauthenticated method above
  the configured limit and assert `RESOURCE_EXHAUSTED` before authn
  error classes; REST equivalent with `429` + `Retry-After`; preflight
  exempt.
- IT: with the request budget exhausted by external traffic, the pod's
  readiness and liveness probes keep succeeding (the loopback
  exemption holds) and the deployment stays Ready.
- E2E: no dedicated suite — the CI profiles' default limits must be
  high enough that no existing suite test is ever limited; a regression
  here shows up as suite-wide `RESOURCE_EXHAUSTED` noise.

## Alternatives

- **Envoy Gateway `BackendTrafficPolicy` rate limit.** Only reachable
  on the Kind devstack path; the fulfillment API on OpenShift runs
  behind the CIO Gateway, so it cannot be the enforcement point.
- **CIO/istio local rate limiting (EnvoyFilter).** The v1.4.1
  Gateway API surface exposes nothing and CIO's tolerance for user
  EnvoyFilters is unverified; even if possible it would fork behavior
  between ingress paths.
- **Limiting only at the Gateway after OSAC-8612.** Rejected as the
  primary mechanism: the Route/envoy path has no gateway-level option
  at all, and in-app keeps one behavior everywhere.

## Tech debt management

| Deferred item | Jira | Reason |
|---|---|---|
| Cluster-wide bucket state (shared counters) | none yet | decided: per-pod flood protection ships first; shared counting (proposed on the ticket) is the follow-up once per-pod proves insufficient at scale |
| Tenant-keyed second tier (post-authn) | none yet | needs authn-aware keying; separate decision after the IP tier proves itself |
| Console-proxy / MCP-server limits | none yet | websocket and MCP traffic profiles differ; separate budgets to design |
| Gateway-native defense in depth | none yet | revisit once CIO exposes a rate-limit surface |

## Open questions

1. Does the CIO-managed Gateway on 4.22 append the client IP to
   `X-Forwarded-For` on the fulfillment HTTPRoutes (it terminates TLS,
   so it can), and what source range do its gateway pods come from?
   The same question for every other supported ingress path (the
   OpenShift Route, the envoy driver) — each path's identity
   preservation must be verified before default-on, since per-address
   keying degenerates to per-proxy keying wherever XFF is absent.
2. Does CIO accept user EnvoyFilters against its istiod, making
   gateway-native RL viable as defense in depth later?
3. Which default rate/burst values keep every existing CI suite
   un-limited with margin (to be measured from CI metrics before
   picking defaults)?
