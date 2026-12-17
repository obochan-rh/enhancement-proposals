---
title: restrict-fulfillment-internal-api-to-provider-network
authors:
  - obochan@redhat.com
creation-date: 2026-12-17
last-updated: 2026-12-17
tracking-link: https://redhat.atlassian.net/browse/OSAC-8612
prd: N/A
see-also: https://redhat.atlassian.net/browse/OSAC-8547
replaces: N/A
superseded-by: N/A
---

# Restrict the Fulfillment internal API to the provider network

## Summary

[OSAC-8612](https://redhat.atlassian.net/browse/OSAC-8612) splits the
single CIO-managed Gateway that currently serves both the public and the
internal Fulfillment API into two Gateways. The public Gateway keeps the
external listeners; a new private Gateway serves the internal hostname
from an address taken out of a dedicated MetalLB pool reachable only
from the cloud provider's network. The internal HTTPRoute parents only
the private Gateway, and listener hostname binding makes it structurally
impossible for the public Gateway to serve the internal hostname. The
design targets `ingress.driver=gatewayapi` only; the Route-based path
never gains the boundary and is the documented migration source.

## High-Level Design

### Current state (verified against main)

One Gateway (fulfillment-service/charts/service/templates/gateway-api/
gateway.yaml, rendered for `ingress.driver=gatewayapi` only) in
`ingress.gatewayapi.gatewayNamespace` (default `openshift-ingress`),
GatewayClass `ingress.gatewayapi.gatewayClassName` (installer default
`openshift-default`), with six HTTPS listeners on port 443, all
`tls.mode: Terminate` with the same chart certificate:

| Listener | Hostname |
|---|---|
| external | public hostname |
| internal | `internalHostname` |
| ext-svc | `fulfillment-api` |
| int-svc | `fulfillment-internal-api` |
| ext-svc-fqdn | `fulfillment-api.<ns>.svc.cluster.local` |
| int-svc-fqdn | `fulfillment-internal-api.<ns>.svc.cluster.local` |

`httproute-internal.yaml` parents the `internal`, `int-svc` and
`int-svc-fqdn` listeners. All six listeners share one Gateway address —
the public LB — so `internalHostname` DNS is the only thing keeping
private clients on the private path: the public ingress serves the
internal hostname to anyone who can reach it and guesses or obtains the
name. That is the exposure this design removes.

### Proposal

1. **Public Gateway** (the existing Gateway minus the internal
   listeners): `external`, `ext-svc`, `ext-svc-fqdn`. Keeps its
   CIO-assigned address. `httproute-external` is unchanged.
2. **Private Gateway** (new): the `internal`, `int-svc` and `int-svc-fqdn`
   listeners, same certificateRef, same GatewayClass and namespace, new
   name (helper `fulfillment-internal-api.gatewayName`, default
   `<gatewayName>-internal`). `httproute-internal` parents only this
   Gateway.

### Definitions

- **Public Gateway**: the Gateway serving the public Fulfillment API
  hostname from the cluster's public ingress address.
- **Private Gateway**: the Gateway serving the internal API hostnames
  from an address on the provider network segment.
- **Private pool**: a MetalLB `IPAddressPool` whose addresses sit on the
  provider network segment and whose advertisement is restricted to
  provider-network interfaces.

### Guard Rails

1. A listener only serves its bound hostname: the public Gateway has no
   listener bound to `internalHostname`, so it cannot serve it under any
   DNS condition. Hostname binding is SNI-based: a client that dials
   the public address without SNI falls to the listener implementation's
   default behavior, which is not part of this guarantee — see the
   Validation Strategy for the no-SNI test that pins what the istio/CIO
   build actually does there.
2. `httproute-internal` parents only the private Gateway; no route in
   the chart may attach an internal hostname to the public Gateway.
3. The private Gateway's address comes only from the private pool; it
   is never assigned from the public ingress address space. There is
   no public fallback: if the private pool cannot assign (exhausted or
   misconfigured), the Gateway simply has no address — it reports
   unprogrammed rather than picking up a public one — and the internal
   API is down for private clients, which is the correct failure mode
   for a boundary.
4. `allowedRoutes` on every listener stays namespace-Selector on the
   release namespace, as today.
5. With the feature flag off, the rendered output is byte-identical to
   today's single-Gateway configuration.

## API and Access Changes

| Interface | Change | Permissions |
|---|---|---|
| Gateway `<gatewayName>-internal` | added | rendered by the chart into `gatewayNamespace` |
| HTTPRoute `fulfillment-internal` | parentRefs change to the private Gateway only | same namespaces as today |
| Gateway listeners (public) | internal/int-svc/int-svc-fqdn listeners removed when the flag is on | same |
| chart values `ingress.gatewayapi.privateGateway.*` | added | chart admin |

No proto, CRD or API method changes; private-API authentication and
authorization are unchanged.

## Observability

N/A: both Gateways report through the existing CIO/Gateway API metrics;
listener counts and route attachment states are visible today.

## Security

This design *is* a security boundary change: today the internal API
hostname is served from the public address and reachable externally by
anyone who resolves it; after the change it is served only from the
provider-network address. MetalLB advertisement scoping (L2 node
selector or restricted BGP peers) reduces accidental exposure but is
not a security boundary by itself — firewall or security-group rules on
the provider segment remain a documented deployment prerequisite, per
the ticket. TLS is unchanged: both Gateways terminate with the same
chart certificate. Authentication and authorization on the private API
are unchanged and remain in place behind the network boundary.

## Scale

N/A: one additional Gateway (one CIO-managed deployment and service)
and one additional address pool; load is unchanged.

## Upgrade and Compatibility

1. Land the split disabled (`privateGateway.enabled: false`):
   behavior identical to today.
2. Enable in the CI/full-install profiles; the 8548 gatewayapi E2E
   suite verifies private clients reach the internal API through the
   private address.
3. Default `enabled: true` together with (or after) the OSAC-9187
   default-driver flip.
4. Route-based installs migrate at cutover: create the private pool and
   Gateway, reparent the internal route, update private DNS. Note: the
   OpenShift chart renders the legacy Routes (`route.yaml`) on
   `variant: openshift` regardless of `ingress.driver`, so the OSAC-9187
   driver flip alone does not remove the internal Route from public
   ingress. Removing the `fulfillment-internal-api` Route (or gating
   route.yaml on the driver) is an explicit, separately-tracked step of
   the OSAC-8547 cutover; until it lands, the public Route still
   serves the internal hostname and the boundary is not enforced on
   Route-rendering installs. Until cutover, Route-based deployments
   are documented as not enforcing the boundary.
5. Rollback is a deliberate security-posture regression: disabling the
   flag or rolling back the chart restores the single public Gateway
   serving the internal hostname — the pre-change exposure. A rollback
   therefore requires the same approval as enabling the original
   exposure would, is announced as a boundary loss (not a silent
   infrastructure revert), and during any rollback window the
   firewall/security-group rules on the provider segment are the only
   remaining control — which is why they are prerequisites, not
   optional hardening.

## Deployment

New chart values:

```yaml
ingress:
  gatewayapi:
    privateGateway:
      enabled: false                    # rollout gate
      addressPool: osac-private-ingress # MetalLB pool name
```

The osac-infra chart gains the private IPAddressPool and its
advertisement config (L2 selector or BGP peers), composed with the
existing metallb-config. `internalHostname` semantics are unchanged;
private DNS must point it at the private address. Installer values and
README document the pool prerequisite, the DNS expectation, and the
firewall/security-group prerequisite.

## Implementation

- **New:** private Gateway template; MetalLB private pool and
  advertisement config in osac-infra; the
  `fulfillment-internal-api.gatewayName` helper;
  `privateGateway.*` values.
- **Changed:** `gateway-api/gateway.yaml` (listener split behind the
  flag); `gateway-api/httproute-internal.yaml` (parentRefs); installer
  Makefile variables and docs if the private pool needs an explicit
  name knob; fulfillment-service chart README (route.yaml note on
  hostnames).

### Failure Handling and Recovery

| Failure | What happens | Recovery | What the user sees |
|---|---|---|---|
| Private pool exhausted | Private Gateway has no address; internal listeners down | add pool capacity | private API clients fail to connect; public API unaffected |
| Private DNS points at the public address | public Gateway refuses the internal hostname (no listener match) | fix DNS | private clients fail loudly instead of silently using the public path |
| CIO rejects the second Gateway | chart install fails with the flag on | disable the flag (behavior returns to today's) | installer error; no partial state (the Gateway is one template) |

### Gotchas

- In-cluster callers that dial the `int-svc`/`int-svc-fqdn` hostnames
  through the Gateway must traverse the private address too; they sit
  inside the provider network, so they can. Coordinate with OSAC-9197
  (in-cluster callers moving to the Gateway's Service), which touches
  exactly these callers: the design carries an explicit in-cluster
  caller map — every caller of the internal API, the hostname it dials
  today, and where it moves under OSAC-9197 — produced jointly with
  that ticket before the flag defaults on.
- Both Gateways use the same certificate; its SANs must keep covering
  all six hostnames — the caller map above doubles as the checklist
  that no hostname or cert name is missed.
- The private pool must not overlap the public address space or the
  existing public metallb-config.

## Validation Strategy

- helm-unittest: listener/hostname/parentRefs rendering per flag state;
  the flag-off output is byte-identical to today's.
- 8548 gatewayapi E2E suite extension: from the runner (inside the
  provider network) the internal API works via the private address; the
  public Gateway refuses the internal hostname (SNI with no listener
  match) even when pointed at by DNS; a no-SNI/blank-SNI connection to
  the public address must not reach the internal backend (this pins the
  istio/CIO default-listener behavior rather than assuming it); public
  and private Gateway addresses differ and the private one belongs to
  the private pool.
- Outside-provider acceptance run (from a host outside the provider
  network): the private Gateway address is unreachable; the public
  ingress does not serve the internal API hostname under any DNS or
  SNI condition; and the public API itself keeps working. The
  no-SNI/blank-SNI checks above also run from outside, so the runner
  being inside the provider network never masks an exposure.

## Alternatives

- **Keep one Gateway and rely on hostname binding plus DNS.** Rejected:
  one address means the boundary is DNS, which is exactly the failure
  mode the ticket names.
- **A separate OpenShift IngressController with Route selectors.**
  Addresses the Route path only; the ticket scopes it as transitional.
- **NetworkPolicy on the backend Services instead of at ingress.**
  Complementary hardening, but it does not stop public ingress from
  serving the internal hostname; not the boundary.

## Tech debt management

| Deferred item | Jira | Reason |
|---|---|---|
| NetworkPolicy hardening on the internal backend Services | none yet | complementary, smaller blast radius; file a follow-up if reviewers want it in scope |

## Open questions

1. Does CIO on 4.22 (controller `openshift.io/gateway-controller/v1`,
   Gateway API bundle v1.4.1) create one Service per Gateway, and what
   is the exact mechanism to pin the private Gateway's Service to the
   private pool (annotation, `autoAssign: false` claim, or
   `loadBalancerIP`)?
2. What are the v1.4.1 `spec.addresses` semantics for the shipped
   istio/CIO build, if any?
3. How should the private pool's advertisement be scoped in the
   osac-infra chart so it composes with the existing public
   metallb-config without double-announcement?
4. Which in-cluster caller paths move to the Gateway Service under
   OSAC-9197, and do any of them need the public address instead of the
   private one?
