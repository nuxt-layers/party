# Party public contract — Subscription consumption

Target contract, version 1 (bounded facet only). The complete conceptual design remains authoritative for other consumers and operations. No implementation or release is asserted.

## Subscription consumption facet v1

Scope: party-reference, representation-evidence. Normative source: [Party conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/party/capability-record.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionPartyFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface PartyFact { party:Ref; kind:'person'|'organisation'; usable:boolean; reasons:readonly string[] }
export interface Representation { principal:Ref; representative:Ref; action:string; resource:Ref; mandate:Ref|null; permitted:boolean; reasons:readonly string[] }
export interface Service {
 getParty(ctx:Context,input:{party:Ref;asOf:Instant;knownAt?:Instant}):Promise<Result<PartyFact>>
 checkRepresentation(ctx:Context,input:{principal:Ref;representative:Ref;action:string;resource:Ref;asOf:Instant}):Promise<Result<Representation>>
}
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Read permitted party facts only; no identity authentication or authorisation substitution. Representation must bind the exact representative, principal, scope, action and resource, effective interval and current mandate revision. A verified negative is distinct from unknown; direct action still needs independently qualified authority. Use records:view and representations:view; never return restricted-details without its separate permission.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.
