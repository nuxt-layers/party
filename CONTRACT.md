# Party public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/party` |
| Capability | `Party`, domain service; owns party records, representation mandates and account links |
| Contract | `1.0.0-target` (compatibility 1) |
| Package version | `0.1.0-target` |
| Status | Target contract. Not implemented, released or verified; the package cannot yet be installed |

Party is the group-scoped register of real-world people and organisations, including those without accounts. It records who they are, how reliably that is known and who may act for whom. This document is enough to consume, compose, implement or substitute Party. It states how to call Party; the conceptual design states what Party is for and why (see [RESOURCES.md](RESOURCES.md)).

Party is not an account, group or tenant; an access decision or grant; identity proofing; a registry of record; or the owner of customer, supplier, employer or payer roles, appointments, payment details, screening, documents or legal interpretation. No Party fact, representation result or account link grants access.

"Must" is mandatory. "Optional" features are refused or unavailable, as stated, when their port or setting is absent.

## 1. Install

```json
"@nuxt-layers/party": "github:nuxt-layers/party#master"
```

| Import | Gives |
|---|---|
| `@nuxt-layers/party` | `composeParty`, all types, `PARTY_PERMISSIONS`, `PARTY_ERRORS`, `PARTY_PURPOSES`, `PARTY_IDENTIFIER_SCHEMES`, `SubscriptionPartyFacetV1`. Server only; no Nuxt or Vue import |
| `@nuxt-layers/party/nuxt` | Nuxt layer with the HTTP routes (§4.10), screens and components (§6) |
| `@nuxt-layers/party/testing` | `createPartyFake` (§10). Never used in operation |
| `@nuxt-layers/party/help/*` | Help resources |

```ts
// nuxt.config.ts — omit the layer for a headless host
export default defineNuxtConfig({ extends: ['@nuxt-layers/ui', '@nuxt-layers/theme-manager', '@nuxt-layers/party/nuxt'] })
```

```ts
// server/plugins/party.ts — the one composition call
import { composeParty } from '@nuxt-layers/party'

export default defineNitroPlugin(async () => {
  await composeParty({ installationId, ports })   // ports: §3
})
```

A process holds one composition. The Nuxt routes serve it and answer `503` until composition succeeds. Composition and host wiring fit within 50 lines.

## 2. Settings

Declared through Configuration. Precedence is register, tenant, installation, default. A register is its owning group's scope; the installation is Configuration's platform scope. For a setting marked †, a narrower scope may only make the inherited value stricter. Changes apply prospectively and never rewrite history. A missing value takes the default. A value that cannot be read or is invalid refuses dependent actions with `DEPENDENCY_UNAVAILABLE`; a last confirmed restrictive value is used only while Configuration declares it valid.

| Key | Type, default | Scopes | Effect |
|---|---|---|---|
| `party.personal-registers-enabled` † | boolean, `false` | installation, tenant | When false, existing personal registers are read and export only |
| `party.person-records-enabled` † | boolean, `true` | installation, tenant, register | When false, new person parties are refused |
| `party.restricted-identifiers-enabled` † | boolean, `false` | installation, tenant, register | Allows personal tax and social-security numbers with a recorded purpose |
| `party.contact-data-enabled` † | boolean, `true` | installation, tenant, register | When false, contact points are refused |
| `party.review-independent` † | boolean, `false` | tenant, register | Extends the no-self-qualification rule to every assertion |
| `party.review-freshness-days` † | integer 30–1825, `365` | installation, tenant, register | Evidence older than this is stale; lower is stricter |
| `party.duplicates-possible-enabled` | boolean, `true` | tenant, register | Possible-match detection; strong detection cannot be disabled |
| `party.merge-independent-approval` † | boolean, `true` | tenant, register | A different person must approve a merge or split |
| `party.lookup-enabled-sources` † | list of source codes, `[]` | installation, tenant | Registry sources that may be used |
| `party.lookup-refresh-days` | integer 1–365, `90` | tenant, register | Refresh interval for bindings |
| `party.retention-inactivity-review-months` | integer 6–120, `24` | tenant, register | Inactive parties are listed for review, never removed automatically |
| `party.register-purpose-statement` | text ≤500, absent | register | Shown to linked people |
| `party.register-privacy-contact` | text ≤254, absent | register | Published contact for linked people; not a secret |

Party holds no secrets in settings and reads no environment variable of its own. Register scope, field and authority rules are not configurable.

## 3. Host passes

```ts
export function composeParty(options: ComposePartyOptions): Promise<PartyComposition>

export interface ComposePartyOptions {
  installationId: Uuid
  ports: PartyPorts
  extensions?: {
    identifierSchemes?: readonly IdentifierScheme[]    // add only; a shipped scheme cannot be weakened
    purposes?: readonly PurposeDeclaration[]           // narrower than a shipped purpose
    registrySources?: readonly RegistrySource[]
  }
  maintenance?: boolean                                // safe reads only
}

export interface PartyComposition {
  party: PartyOperations                               // §4
  context(event: unknown): Promise<PartyResult<PartyContext>>   // from the authenticated request
  serviceContext(): Promise<PartyResult<PartyContext>>   // unattended work; needs serviceAuthentication
  projections: PartyProjections                        // §4.13
  contributions: PartyContributions                    // §4.14
  readiness(): Promise<PartyReadiness>
  shutdown(): Promise<void>                            // stops admission; durable work stays resumable
}
```

`composeParty` rejects when a required port is absent, a provider's contract major version is unsupported, the database schema is incompatible or keys cannot be confirmed. It registers Party's permissions, settings, errors, audit definitions, messages, help and task handlers with their owners.

### 3.1 Ports

The host passes each provider's public operations as they are. Party does any projection internally, so the host writes no adapter and no Party rule. Each provider type below is the named contract's published type.

```ts
export interface PartyPorts {
  database: { pool: PgPool; migrationPool: PgPool; runtimeRole: string }      // node-postgres compatible pools
  identity: { standing: typeof getIdentityStandingQuery; directory: typeof getIdentityDirectoryQuery }
  identityGovernance?: typeof getIdentityGovernanceFacts
  authentication: typeof getAuthenticatedPrincipal                           // session cookie or service bearer token
  serviceAuthentication?: { principal(): Promise<AuthenticatedPrincipal | null> }   // identity unattended work runs as
  authorisation: Pick<AuthorisationService, 'registerPermissions' | 'authorise' | 'authoriseBatch' | 'listAuthorisationVisibleGroups'>
  clock: ClockPort
  keys: KeyProvider                                                          // Cryptographic
  audit: Pick<Audit<unknown>, 'submit' | 'reconcileReceipt'>
  logging?: Pick<LoggingService, 'submit'>
  privacy?: PrivacyDecisions                      // Privacy 1 resolveDisclosure and resolveRetention, as published
  legal?: LegalDecisions                          // Legal Compliance 1 getQualifiedConstraints and listHolds, as published
  verification?: Pick<VerificationCredentialsV1.Service, 'GetEvaluation' | 'CheckAttestationStatus'>
  integrations?: Pick<IntegrationsService, 'getOperationCapabilities' | 'submitProviderOperation' | 'reconcileAttempt'>
  invitations?: InvitationDeliveryPort
  notices?: Pick<Notifications<unknown>, 'submitNotice'>
  workflow?: Pick<WorkflowService, 'getOutcome'>
  messageQueue?: Pick<MqService<unknown>, 'handoff'>
  scheduler?: SchedulerRuntime
}
export interface InvitationDeliveryPort {       // Party's own delivery contract; a transactional mail or message provider
  deliver(input: { kind: 'email' | 'telephone'; address: string; secret: string; expiresAt: Instant
    idempotencyKey: string; correlationId: Uuid }): Promise<{ status: 'accepted' | 'refused' | 'unknown' }>   // refused: unsupported kind
}
export interface RegistrySource {
  code: string; labelKey: string; connection: ExternalRef          // an approved Integrations connection
  authoritativeFields: readonly AuthoritativeField[]              // [] unless approved
}
export type AuthoritativeField = 'legal-name' | 'legal-form' | 'registered-status' | 'registered-address' | 'identifiers'
```

UUID Generator, Configuration 2 and Error Normalisation are package dependencies that Party imports directly, so they are not ports. A schema, port or provider major version Party does not support fails composition.

| Port | Required | Absent or unavailable |
|---|---|---|
| `database` (PostgreSQL 18, schema `party`) | yes | All operations refuse; never another store |
| `identity` | yes | Refuse the affected action |
| `authentication` | yes | `AUTHENTICATION_REQUIRED` |
| `authorisation` | yes | Fail closed |
| `clock`, with host time assurance | yes | Refuse mutations and current qualification or representation results; labelled historical reads continue |
| `keys` | yes | Refuse; never store a restricted value unprotected |
| `audit` | yes | §8 |
| `identityGovernance` | no | Group and tenant links unavailable |
| `serviceAuthentication` | no | No unattended work |
| `logging` | no | Host diagnostic sink; outcomes unchanged |
| `privacy`, `legal` | where a constraint applies | A required unknown constraint holds disclosure or disposal |
| `verification` | no | No finding-based `verified` qualification; review remains |
| `integrations` | no | Registry lookup, binding and refresh unavailable |
| `invitations` | no | `inviteLink` refuses `DEPENDENCY_UNAVAILABLE`; evidence linking remains |
| `notices` | no | No notices; review queues remain |
| `workflow` | where a governed procedure applies | A required or unknown procedure holds the action |
| `messageQueue` | no | Events stay in the outbox; consumers use `listChanges` |
| `scheduler` | no | Expiry stays correct on read; an operator calls `runDueWork` |

For the libraries: without UUID Generator new allocation is refused; an unreadable setting follows §2; Error Normalisation failures use its unclassified fallback.

### 3.2 Verification findings

A `verification` evidence record names a Verification evaluation as `source`: `{ owner: 'verification', type: 'evaluation', id, revision }`. Party reads the `QualifiedFinding` with `GetEvaluation` and confirms it with `CheckAttestationStatus` for the finding's own claim, profile and assurance. It supports an assertion only when `subjectBinding` is `{ owner: 'party', type: 'assertion', id: assertionId }` at its current revision, `value` is `true` or equals the normalised assertion value, freshness is `current` and status is `valid`. `invalid`, `revoked` or `superseded` disputes the assertion; any other answer changes nothing. A personal register without a tenant has no finding-based verification.

### 3.3 Registry connector operation

A registry connector declares this operation in Integrations; Party dispatches it with `submitProviderOperation`.

| Item | Value |
|---|---|
| Operation | `party.registry.lookup`, version 1, a stateless read |
| Target | The register, or the party being refreshed |
| `payload` | `{ query: { name?: string; identifier?: string; jurisdiction?: string } }` or `{ externalKey: string }` |
| `data` | `{ candidates: { externalKey: string; values: AssertionValue[]; registeredStatus: 'active' \| 'dissolved' \| 'insolvency' \| 'unknown'; observedAt: Instant }[] }`, at most 50; empty means not found |
| Failure | Any attempt state without valid `data` is `SOURCE_UNAVAILABLE` |

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for generation and validation of Party-owned record UUIDs. Domain identifier scheme validation remains Party's responsibility. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding.
Use the published `validate-uuid` operation, `validateUuid(input, expectedVersion)` (omit the expected version when no constraint applies), and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## 4. Client and server functions

Operations are asynchronous, server-side and take a `PartyContext` produced by the composition. A context is opaque and cannot be built from payload fields. A supplied tenant, group or party ID is never authority. Operations do not throw for expected failures; they return `PartyResult`.

### 4.1 Common types

```ts
export type Uuid = string                 // canonical lowercase
export type Instant = string              // RFC 3339 UTC
export type CivilDate = string            // YYYY-MM-DD
export type Revision = number             // positive, increasing

export interface PartyRef { installationId: Uuid; partyId: Uuid }          // opaque; survives merge and transfer
export interface RegisterRef { tenantId: Uuid | null; groupId: Uuid }      // null only for a personal register without a tenant
export interface ExternalRef { owner: string; type: string; id: string; revision?: string }
export interface Money { amount: string; currency: string }                // exact decimal; ISO 4217

export interface PartyContext { readonly correlationId: Uuid; readonly partyContext: unique symbol }
export type PartyResult<T> = { ok: true; value: T } | { ok: false; error: PartyFailure }
export interface PartyFailure { code: PartyErrorCode; correlationId: Uuid; field?: string
  currentRevision?: Revision; retryAfterSeconds?: number; operationId?: Uuid }

export interface CallOptions { signal?: AbortSignal }
export interface Command { idempotencyKey: string }                        // 1–128 characters
export interface Change extends Command { expectedRevision: Revision }     // of the party, case or item changed
export interface PageQuery { cursor?: string; limit?: number }             // default 50, maximum 200
export interface Page<T> { items: T[]; nextCursor?: string; asOf: Instant }
export interface OperationReceipt { operationId: Uuid; command: string
  status: 'accepted' | 'completed' | 'rejected' | 'failed' | 'unknown'
  resource?: ExternalRef; revision?: Revision; errorCode?: PartyErrorCode; retentionUntil: Instant }
export type Committed<T> = T & { receipt: OperationReceipt }
export interface Committing { revision: Revision }

export type Operation<I, O> = (context: PartyContext, input: I, options?: CallOptions) => Promise<PartyResult<O>>
```

### 4.2 Records and assertions

```ts
export type PartyKind = 'person' | 'organisation'
export type PartyStatus = 'active' | 'inactive' | 'restricted' | 'closed' | 'merged' | 'erased'
export type Qualification = 'declared' | 'reviewed' | 'verified'
export type AssertionStanding = 'current' | 'disputed' | 'withdrawn' | 'superseded'
export type TemporalState = 'stale' | 'not-yet-effective' | 'ended'        // derived at query time
export interface Period { from?: Instant | CivilDate; to?: Instant | CivilDate; zone?: string }   // [from, to); zone (IANA) required with a date

export type AssertionValue =
  | { type: 'name'; kind: 'legal' | 'trading' | 'former' | 'known-as' | 'transliteration'; value: string   // 1–300
      givenName?: string; familyName?: string; language?: string; script?: string; primary: boolean }
  | { type: 'identifier'; schemeCode: string; jurisdiction?: string; value: string /* 1–100 */; purposeCode?: string }
  | { type: 'legal'; field: 'legal-form'; code?: string /* ISO 20275 */; text?: string /* ≤120 */ }
  | { type: 'legal'; field: 'registered-status'; status: 'active' | 'dissolved' | 'insolvency' | 'unknown' }
  | { type: 'address'; purpose: AddressPurpose; country: string /* ISO 3166-1 alpha-2 */
      lines: string[] /* 0–5 of 1–150 */; locality?: string; region?: string /* ≤100 */; postalCode?: string /* ≤20 */ }
  | { type: 'contact'; kind: 'email' | 'telephone' | 'web' | 'electronic-address'; value: string; purposeCode: string }
export type AddressPurpose = 'registered' | 'principal' | 'trading' | 'billing' | 'delivery' | 'correspondence' | 'residential'

export interface NewAssertion { value: AssertionValue; period?: Period; source?: ExternalRef }
export type AssertionChange =
  | { op: 'add'; assertion: NewAssertion }
  | { op: 'succeed'; assertionId: Uuid; assertion: NewAssertion }   // a change in the world
  | { op: 'end'; assertionId: Uuid; to: Instant | CivilDate; zone?: string }
  | { op: 'correct'; assertionId: Uuid; assertion: NewAssertion; reason: string }   // the earlier value was wrong

export interface Assertion {
  assertionId: Uuid; originParty: PartyRef; value: AssertionValue; period?: Period
  qualification: Qualification; standing: AssertionStanding; temporal: TemporalState[]
  supersedesId?: Uuid; correctionOfId?: Uuid; evidenceIds: Uuid[]
  provenance: 'manual' | 'consumer' | 'import' | 'registry' | 'verification' | 'system'
  source?: ExternalRef; recordedAt: Instant
}
export interface Relationship { relationshipId: Uuid; type: 'branch-of' | 'subsidiary-of' | 'successor-of' | 'contact-for'
  target: PartyRef; period?: Period; qualification: Qualification; standing: AssertionStanding }

export interface PartyRecord {
  party: PartyRef; register: RegisterRef; kind: PartyKind; status: PartyStatus; revision: Revision
  displayName: string; jurisdiction?: string; mergedInto?: PartyRef; closureReason?: string; createdAt: Instant
  assertions: Assertion[]; relationships: Relationship[]
  evidence: EvidenceRecord[]
  links: LinkView[]                       // needs party.links:manage
  bindings: SourceBinding[]               // needs party.sources:manage
  withheld: ('restricted-identifiers' | 'residential-addresses' | 'links' | 'bindings')[]   // present but not disclosed to this caller
}
export interface EvidenceRecord extends NewEvidence { evidenceId: Uuid; reviewerId?: Uuid; reason?: string }
export interface SourceBinding { bindingId: Uuid; sourceCode: string; externalKey: string
  authoritativeFields: AuthoritativeField[]; lastObservedAt?: Instant; lastOutcome?: string }
export interface PartySummaryRow { party: PartyRef; register: RegisterRef; kind: PartyKind; status: PartyStatus
  displayName: string; lowestQualification: Qualification; updatedAt: Instant; revision: Revision }

export interface IdentifierScheme { code: string; revision: Revision; labelKey: string; kinds: PartyKind[]
  jurisdiction: 'required' | 'optional' | 'forbidden'; classification: 'standard' | 'restricted'
  uniqueWhenVerified: boolean; normalise(value: string): string; isValid(normalised: string, jurisdiction?: string): boolean }
```

Text is stored in Unicode NFC, trimmed, without control characters, in its recorded language and script. A party has exactly one current primary name. Recorded values are `declared`.

| Shipped scheme code | Classification | Unique when verified |
|---|---|---|
| `company-registration`, `charity-registration`, `vat`, `lei` (ISO 17442), `duns` | standard | yes |
| `business-tax`, `electronic-invoicing` (ISO 6523), `consumer-reference` | standard | no |
| `personal-tax`, `social-security` | restricted | no |

Passport, driving-licence and national identity numbers, biometrics, dates of birth, payment data and special-category data are refused with `DATA_NOT_PERMITTED` under any scheme. Valid syntax never means a true identifier.

Each party holds at most 50 names, 50 identifiers, 50 addresses, 50 contact points, 500 mandates, 500 relationships and 1,000 evidence records. Exceeding a limit is refused with `LIMIT_EXCEEDED`, never truncated.

### 4.3 `party-registry`

```ts
export interface PartyRegistry {
  listRegisters: Operation<PageQuery, Page<{ register: RegisterRef; personal: boolean; name: string | null; readOnly: boolean }>>
  searchParties: Operation<SearchInput, Page<PartySummaryRow>>
  registerParty: Operation<Command & RegisterInput, Committed<{ party: PartyRef; revision: Revision
    existing: boolean; reviewRequired: boolean; candidates: PartySummaryRow[] }>>
  discardParty: Operation<Change & { party: PartyRef }, Committed<Committing>>
  getParty: Operation<{ party: PartyRef; asOf?: Instant; knownAt?: Instant }, PartyRecord>
  getPartyHistory: Operation<PageQuery & { party: PartyRef }, Page<HistoryEntry>>
  changeAssertions: Operation<Change & { party: PartyRef; changes: AssertionChange[] /* 1–50, atomic */ }, Committed<Committing & { reviewRequired: boolean }>>
  setStatus: Operation<Change & { party: PartyRef; status: 'active' | 'inactive' | 'closed'; reason: string }, Committed<Committing>>
  bulkSetStatus: Operation<{ items: (Change & { party: PartyRef; status: 'active' | 'inactive' | 'closed'; reason: string })[] /* 1–100 */ },
    { results: PartyResult<Committed<Committing>>[] }>                       // same order; independent
  transferParty: Operation<Change & { party: PartyRef; target: RegisterRef; reason: string }, Committed<Committing>>
  addEvidence: Operation<Change & { party: PartyRef; assertionIds: Uuid[]; evidence: NewEvidence }, Committed<Committing & { evidenceId: Uuid }>>
  qualifyAssertion: Operation<Change & { assertionId: Uuid; qualification: 'reviewed' | 'verified'; evidenceIds: Uuid[]; reason: string }, Committed<Committing>>
  disputeAssertion: Operation<Change & { assertionId: Uuid; reason: string; evidence?: ExternalRef }, Committed<Committing>>
  resolveDispute: Operation<Change & { assertionId: Uuid; reason: string } & (
    { resolution: 'uphold' | 'withdraw' } | { resolution: 'correct'; assertion: NewAssertion }), Committed<Committing>>
  changeRelationship: Operation<Change & { party: PartyRef } & (
    { op: 'add'; type: Relationship['type']; target: PartyRef; period?: Period } |
    { op: 'end'; relationshipId: Uuid; to: Instant }), Committed<Committing & { relationshipId: Uuid }>>
}
export interface HistoryEntry { revision: Revision; recordedAt: Instant; actor: ExternalRef; action: string
  reason?: string; changedCategories: string[] }
export interface SearchInput extends PageQuery {
  registers: RegisterRef[]; text?: string; identifier?: { schemeCode: string; jurisdiction?: string; value: string }
  postalCode?: string; kind?: PartyKind; status?: PartyStatus[]; qualification?: Qualification
  sort?: 'name' | 'updated'; direction?: 'asc' | 'desc'
}
export interface RegisterInput { register: RegisterRef; kind: PartyKind; names: NewAssertion[] /* at least one */
  assertions?: NewAssertion[]; sourceReference?: { owner: string; key: string /* ≤128 */ } }
export interface NewEvidence { kind: 'verification' | 'registry' | 'document' | 'declaration'; source: ExternalRef
  issuer: string; method: string; observedAt: Instant; validUntil?: Instant
  outcome: 'supports' | 'contradicts' | 'revoked' | 'indeterminate' }
```

| Rule | Behaviour |
|---|---|
| Repeated `sourceReference` in one register | Returns the original party with `existing: true`; records nothing |
| Duplicates | Never block registration. Candidates appear only if the caller may view them; otherwise `reviewRequired` is false for that caller |
| Identifier search | Exact on the normalised value. A restricted scheme also needs `party.restricted-details:view` |
| Default listing | Excludes `inactive`, `merged` and `erased` unless requested |
| `discardParty` | Only the creator, within 24 hours, if no consumer has resolved or read it and nobody else has changed it; otherwise `STATE_CONFLICT`. Erases it |
| Evidence | Adding it never qualifies. Contradicting or revoked evidence disputes the assertion at once and opens a review item |
| `verified` | Needs a current supporting Verification finding or approved authoritative registry observation of that exact value; otherwise `STATE_CONFLICT` |
| Self-qualification | A caller cannot qualify their own mandate or account-link declaration, nor any own assertion where `party.review-independent` |
| Unique identifier already verified on another active party | Second qualification refused with `DUPLICATE_REVIEW_REQUIRED` |
| Successor value | Starts as `declared` unless its own evidence supports it |
| Relationships | Both ends in one register; branch, subsidiary and successor chains cannot cycle (`STATE_CONFLICT`). They convey no authority |
| Transfer | Same tenant, authority over both registers, no open merge case; ends relationships and mandates that would span registers; keeps the party ID |

Status transitions; any other returns `STATE_CONFLICT`:

| From | To | By |
|---|---|---|
| `active` | `inactive`, `closed` | `setStatus` |
| `inactive` | `active`, `closed` | `setStatus` |
| `closed` | `active`, with reason `erroneous-closure` | `setStatus` |
| `active`, `inactive`, `closed` | `restricted`, and back to the prior status on release | `applyDisposition` |
| `active`, `inactive` | `merged`, and back by split | merge operations |
| any | `erased`, terminal | `applyDisposition`, `discardParty` |

A party is usable for new business only while `active`. `closed` is read-only except correction, rights actions and erroneous-closure reversal. `restricted` allows only what its instruction permits.

### 4.4 `party-reference`

```ts
export interface PartyReference {
  resolveParties: Operation<{ parties: PartyRef[] /* 1–200 */ }, { results: (
    { requested: PartyRef; status: 'resolved'; current: PartyRef; register: RegisterRef; kind: PartyKind; partyStatus: PartyStatus; displayName: string } |
    { requested: PartyRef; status: 'erased'; current: PartyRef } |
    { requested: PartyRef; status: 'unavailable' })[] }>          // unknown and forbidden are not distinguished
  getSnapshot: Operation<{ party: PartyRef; purpose: PurposeCode; fields: SnapshotField[]
    asOf: Instant; knownAt?: Instant; minimumQualification?: Qualification }, Snapshot>
  listChanges: Operation<PageQuery & { register: RegisterRef; checkpoint?: string },
    { resynchronise: false; changes: PartyEvent[]; nextCheckpoint: string } | { resynchronise: true }>
}
export type PurposeCode = 'display' | 'transaction' | 'invoicing' | 'delivery' | 'employment' | 'contact' | 'representation' | (string & {})
export interface PurposeDeclaration { code: string; revision: Revision; narrows?: PurposeCode /* absent for a shipped purpose */; fields: SnapshotField[]; labelKey: string }
export type SnapshotField = 'displayName' | 'kind' | 'status' | 'legalNames' | 'tradingNames' | 'legalForm' | 'registeredStatus'
  | 'identifiers' | 'taxIdentifiers' | 'electronicInvoicingIdentifiers' | 'restrictedIdentifiers'
  | 'registeredAddress' | 'billingAddress' | 'deliveryAddress' | 'addresses' | 'billingContact' | 'deliveryContact' | 'contacts'

export interface Snapshot {
  requested: PartyRef; current: PartyRef; revision: Revision; asOf: Instant; knownAt: Instant
  purpose: PurposeCode; purposeRevision: Revision
  fields: { field: SnapshotField; values: { value: AssertionValue | PartyKind | PartyStatus | string
    qualification: Qualification; evidenceObservedAt?: Instant }[] }[]
  missing: { field: SnapshotField; reason: 'absent' | 'not-permitted' | 'unqualified' | 'stale' | 'disputed' | 'erased' }[]
  digest: { algorithm: 'sha-256'; value: string /* lowercase hex */ }
}
```

| Purpose | Maximum fields |
|---|---|
| `display` | `displayName`, `kind`, `status` |
| `transaction` | `legalNames`, `tradingNames`, `legalForm`, `identifiers`, `registeredAddress`, `billingAddress` |
| `invoicing` | `transaction`, `taxIdentifiers`, `electronicInvoicingIdentifiers`, `billingContact` |
| `delivery` | `legalNames`, `tradingNames`, `deliveryAddress`, `deliveryContact` |
| `employment` | `legalNames`, `addresses`, `contacts`, `restrictedIdentifiers` |
| `contact` | `displayName`, `contacts` |
| `representation` | `legalNames`, `kind`, `status`, `legalForm` |

A requested field outside the purpose is listed `not-permitted`. Every requested field appears in `fields` or `missing`. A lower qualification never stands in for the one asked for; `stale` does not satisfy `reviewed` or `verified`. `restrictedIdentifiers` and residential addresses also need `party.restricted-details:view`. The digest is over the RFC 8785 canonical form of the snapshot without `digest`. Party stores no snapshot: the consumer keeps only what its records require.

### 4.5 `representation-evidence`

```ts
export interface RepresentationEvidence {
  listMandates: Operation<PageQuery & { party: PartyRef; direction?: 'given' | 'held' }, Page<Mandate>>
  recordMandate: Operation<Change & { party: PartyRef /* represented */; mandate: NewMandate }, Committed<Committing & { mandateId: Uuid }>>
  endMandate: Operation<Change & { mandateId: Uuid; effectiveAt: Instant; reason: string }, Committed<Committing>>
  checkRepresentation: Operation<RepresentationQuery, RepresentationResult>
}
export interface NewMandate { representative: PartyRef
  capacity: 'director' | 'partner' | 'officer' | 'employee' | 'agent' | 'attorney' | 'guardian' | (string & {})
  actionCodes: string[]            // 1–50, each ≤96, namespaced such as order.accept
  limit?: Money; jointCount?: number /* 1–10, default 1 */; period?: Period
  conditions?: string /* ≤500 */; sourceMandateId?: Uuid; evidence?: NewEvidence[] }
export interface Mandate extends Omit<NewMandate, 'evidence' | 'jointCount'> { mandateId: Uuid; represented: PartyRef
  jointCount: number; qualification: Qualification; standing: AssertionStanding; temporal: TemporalState[]; evidenceIds: Uuid[] }

export interface RepresentationQuery {
  represented: PartyRef
  representative: { party: PartyRef } | { principalId: Uuid }   // a principal is resolved through an active link
  action: string; asOf: Instant; amount?: Money
  minimumQualification?: Qualification                          // default reviewed
  resource?: ExternalRef                                        // recorded with the result; never widens it
}
export interface RepresentationResult {
  outcome: 'supported' | 'not-supported' | 'indeterminate'
  reasons: RepresentationReason[]                  // empty only when supported
  furtherActorsRequired: number                    // 0 unless supported
  mandate?: { mandateId: Uuid; revision: Revision }
  conditions: string[]                             // to be judged by the consumer
  evidence: { evidenceId: Uuid; revision: Revision }[]
  resource?: ExternalRef; asOf: Instant; evaluatedAt: Instant
}
export type RepresentationReason =
  // not-supported
  | 'no-link' | 'no-mandate' | 'action-not-covered' | 'not-yet-effective' | 'ended' | 'withdrawn' | 'amount-exceeds-limit'
  // indeterminate
  | 'amount-required' | 'currency-not-comparable' | 'conditions-require-judgement' | 'below-qualification'
  | 'disputed' | 'stale' | 'party-restricted' | 'party-ceased' | 'source-unconfirmed'
```

Evaluation is deterministic:

1. A restricted, closed or dissolved party on either side gives `indeterminate`.
2. If any mandate from the representative for the represented party meets every condition, the result is `supported`, using the one that needs the fewest further actors (`jointCount - 1`), then the latest expiry.
3. Otherwise, if any mandate covering the action is blocked only by an indeterminate reason, the result is `indeterminate`.
4. Otherwise it is `not-supported`.

Action codes match exactly; there are no wildcards. A mandate with a limit and no `amount` given is `amount-required`; no currency is converted. A mandate with `conditions` is never `supported`. A party cannot represent itself. A sub-delegation cannot exceed its source's actions, limit or period, and fails when its source fails.

The result is evidence for the consumer's own decision, not permission, a signature or proof of legal capacity. `supported` with `furtherActorsRequired` above zero is not yet sufficient: the consumer collects the further acceptances, each checked by its own call.

### 4.6 `party-reconciliation`

```ts
export interface PartyReconciliation {
  listReviewItems: Operation<PageQuery & { register: RegisterRef; kind?: ReviewKind; state?: ReviewItem['state']; assigneeId?: Uuid }, Page<ReviewItem>>
  assignReviewItem: Operation<Change & { reviewId: Uuid; assigneeId: Uuid | null }, Committed<Committing>>
  dismissReviewItem: Operation<Change & { reviewId: Uuid; reason: string }, Committed<Committing>>
  proposeMerge: Operation<Command & { survivor: PartyRef; retired: PartyRef; reason: string }, Committed<MergeCase>>
  getMerge: Operation<{ mergeId: Uuid }, MergeCase>
  decideMerge: Operation<Change & { mergeId: Uuid; decision: 'approve' | 'reject'; reason: string }, Committed<MergeCase>>
  cancelMerge: Operation<Change & { mergeId: Uuid; reason: string }, Committed<MergeCase>>
  proposeSplit: Operation<Change & { mergeId: Uuid; allocation: { assertionId: Uuid; party: PartyRef }[]; reason: string }, Committed<MergeCase>>
}
export type ReviewKind = 'duplicate' | 'dispute' | 'expiry' | 'source-difference' | 'proposal' | 'link' | 'merge' | 'retention'
export interface ReviewItem { reviewId: Uuid; register: RegisterRef; kind: ReviewKind; targets: PartyRef[]
  signals: string[]; state: 'open' | 'resolved' | 'dismissed' | 'obsolete'; assigneeId?: Uuid; revision: Revision
  subject?: { type: 'assertion' | 'proposal' | 'link' | 'merge' | 'binding'; id: Uuid }   // what to act on
  proposal?: Proposal }                  // present for a proposal item
export interface MergeCase { mergeId: Uuid; kind: 'merge' | 'split'; survivor: PartyRef; retired: PartyRef
  state: 'proposed' | 'approved' | 'applied' | 'rejected' | 'cancelled' | 'split'; revision: Revision
  impact: { assertionsMoved: number; conflictingAssertionIds: Uuid[]; mandatesDisputed: number
    linksSuspended: number; restrictionCarried: boolean; holdsCarried: number } }
```

A candidate is **strong** (same scheme, jurisdiction and normalised value) or **possible** (same normalised name with a matching postcode, email or telephone), always within one register. Dismissal suppresses the pair until a signal changes. A merge needs the same register and kind. Where `party.merge-independent-approval` applies, the proposer cannot approve (`APPROVAL_REQUIRED`); a personal register with one person instead needs fresh authentication.

Applying a merge is atomic: the retired ID resolves to the survivor; assertions move keeping `originParty`, identical values consolidate with provenance and the survivor's values stay primary; conflicts stay visible; mandates and `contact-for` relationships naming the retired party become `disputed`; its account link is suspended until the subject confirms it, and two different linked subjects suspend both; the strongest restriction and every hold carry over. No merge gives an account or representative anything it did not have. A merge is refused while erasure is pending. Split restores assertions to their original party, needs an allocation for those added since, and follows the same approval rule. Consumers' snapshots are never rewritten.

### 4.7 `party-linking`

```ts
export interface PartyLinking {
  inviteLink: Operation<Change & { party: PartyRef; contactAssertionId: Uuid }, Committed<LinkView>>
  proposeLink: Operation<Change & { party: PartyRef; target: { type: LinkTarget; id: Uuid }; evidence: ExternalRef }, Committed<LinkView>>
  acceptLink: Operation<Command & ({ invitationSecret: string } | { linkId: Uuid }), Committed<LinkView>>
  decideLink: Operation<Change & { linkId: Uuid; decision: 'confirm' | 'reject'; reason: string }, Committed<LinkView>>
  revokeLink: Operation<Change & { linkId: Uuid; reason: string }, Committed<LinkView>>
  listMyLinkRequests: Operation<PageQuery, Page<LinkView>>   // links awaiting the caller's acceptance
  listMyRecords: Operation<PageQuery, Page<MyRecord>>
  getMyRecord: Operation<{ party: PartyRef }, MyRecord>
  proposeMyChange: Operation<Change & { party: PartyRef; changes: AssertionChange[] /* 1–20 */; note?: string }, Committed<Proposal>>
  withdrawMyChange: Operation<Change & { proposalId: Uuid }, Committed<Proposal>>
  decideProposal: Operation<Change & { proposalId: Uuid; reason: string } & (
    { decision: 'accept' | 'reject' } | { decision: 'accept-part'; acceptedIndexes: number[] }), Committed<Proposal>>
}
export type LinkTarget = 'principal' | 'group' | 'tenant'
export interface LinkView { linkId: Uuid; party: PartyRef; targetType: LinkTarget; targetId?: Uuid; method: 'evidence' | 'invitation'
  state: 'proposed' | 'accepted' | 'active' | 'rejected' | 'expired' | 'suspended' | 'revoked'; expiresAt?: Instant; revision: Revision }
export interface MyRecord { party: PartyRef; register: RegisterRef; revision: Revision; assertions: Assertion[]
  purposeStatement?: string; privacyContact?: string; linkId: Uuid; proposals: Proposal[] }
export interface Proposal { proposalId: Uuid; party: PartyRef; changes: AssertionChange[]
  state: 'pending' | 'accepted' | 'partly-accepted' | 'rejected' | 'withdrawn'; reason?: string; revision: Revision }
```

A person party links to a principal; an organisation party to a group or tenant. A principal has at most one active link in a register. Links are never inferred from a name or email. A link is made from qualified Identity or Verification evidence, or by invitation: single use, expiring after seven days, accepted by the authenticated recipient and then confirmed by a second officer action. A group or tenant link is accepted by its current owner, confirmed through Identity. The invitation secret is never returned to the officer, stored in clear or logged; every failed acceptance is `INVITATION_INVALID`.

A linked person sees their record's names, non-restricted identifiers, addresses and contacts, the register's purpose statement and privacy contact, and their proposals. They never see evidence, review reasons, duplicates, other parties or third parties' mandates. Only an officer's decision changes the record. Revocation by either side ends self-access immediately and changes nothing else.

### 4.8 `party-exchange`

```ts
export interface PartyExchange {
  lookupRegistry: Operation<{ register: RegisterRef; sourceCode: string; query: { name?: string; identifier?: string; jurisdiction?: string } },
    { candidates: RegistryCandidate[] }>                  // empty means not found; stores nothing
  applyObservation: Operation<Change & { party: PartyRef; sourceCode: string; externalKey: string; fields: AuthoritativeField[] }, Committed<Committing>>
  bindSource: Operation<Change & { party: PartyRef; sourceCode: string; externalKey: string; authoritativeFields?: AuthoritativeField[] },
    Committed<Committing & { bindingId: Uuid }>>
  unbindSource: Operation<Change & { bindingId: Uuid }, Committed<Committing>>
  refreshParty: Operation<Change & { party: PartyRef }, Committed<Committing & {
    observation: 'unchanged' | 'differences' | 'not-found' | 'dissolved' }>>
  validateImport: Operation<Command & { register: RegisterRef; format: 'csv' | 'json'; content: Uint8Array /* ≤10 MiB, ≤10,000 rows */
    mapping?: Record<string /* column */, CsvColumn> }, Committed<ImportBatch>>
  commitImport: Operation<Command & { importId: Uuid; digest: string }, Committed<{ jobId: Uuid }>>
  getImport: Operation<PageQuery & { importId: Uuid }, ImportBatch>
  cancelImport: Operation<Command & { importId: Uuid }, Committed<ImportBatch>>
  exportParties: Operation<PageQuery & { register: RegisterRef; filter?: { kind?: PartyKind; status?: PartyStatus[]; parties?: PartyRef[] }
    fields: SnapshotField[]; format: 'csv' | 'json' }, { format: 'csv' | 'json'; content: string; register: RegisterRef
    asOf: Instant; coverage: 'complete' | 'partial'; omissions: string[]; nextCursor?: string }>     // ≤5,000 parties
}
export interface RegistryCandidate { externalKey: string; sourceCode: string; values: AssertionValue[]
  registeredStatus: 'active' | 'dissolved' | 'insolvency' | 'unknown'; observedAt: Instant }
export interface ImportBatch { importId: Uuid; state: 'validated' | 'committing' | 'completed' | 'cancelled' | 'expired'
  digest: string; expiresAt: Instant; counts: Record<ImportOutcome, number>
  rows: Page<{ row: number; outcome: ImportOutcome; party?: PartyRef; errorCode?: PartyErrorCode; field?: string }> }
export type ImportOutcome = 'would-create' | 'source-match' | 'possible-duplicate' | 'error'      // validation
  | 'created' | 'unchanged' | 'updated' | 'rejected' | 'unknown'                                 // commit
export type CsvColumn = 'sourceOwner' | 'sourceKey' | 'partyId' | 'expectedRevision' | 'kind' | 'legalName' | 'tradingName'
  | 'legalForm' | `identifier:${string}` | `address:${AddressPurpose}:${'line1' | 'line2' | 'locality' | 'region' | 'postalCode' | 'country'}`
  | `contact:${'email' | 'telephone' | 'web'}`

export interface PartyExchangeDocument {       // JSON format `nuxt-layers.party`, version 1
  format: 'nuxt-layers.party'; version: 1
  parties: { sourceReference?: { owner: string; key: string }; partyId?: Uuid; expectedRevision?: Revision
    kind: PartyKind; status?: PartyStatus; assertions: (NewAssertion & { qualification?: Qualification; provenance?: string })[]
    relationships?: { type: Relationship['type']; targetPartyId: Uuid }[] }[]
}
```

A source outage is `SOURCE_UNAVAILABLE`, distinct from not found and dissolved. A refresh difference never overwrites a local value: it creates a successor proposal or contradicting evidence, except for fields approved as authoritative for that source, which are applied as `verified` successors with history kept.

Validation is a dry run. Commit applies only the validated digest within 24 hours, row by row, then deletes staged rows; an update needs a matching source reference and expected revision. Imported facts are `declared` whatever the file says; `status`, `relationships`, qualification, mandates and links are not imported, and the omissions are reported per row. CSV exports use the `CsvColumn` names and neutralise spreadsheet formulas. Exports carry no lookup digests or other registers' data. Moving records between tenants is an export then an import, creating new unrelated IDs.

### 4.9 `party-disposition` and `party-operations`

```ts
export interface PartyDisposition {
  exportSubjectData: Operation<{ party: PartyRef }, { party: PartyRef; generatedAt: Instant; records: PartyRecord[]
    history: HistoryEntry[]; mandates: Mandate[]; links: LinkView[]; evidence: EvidenceRecord[]
    sourceReferences: { owner: string; key: string }[]; coverage: 'complete' | 'partial' }>
  applyDisposition: Operation<Command & { party: PartyRef; action: 'restrict' | 'release' | 'erase' | 'hold' | 'release-hold'
    fields?: SnapshotField[]; authority: ExternalRef; reason: string }, Committed<Disposition>>
  getDisposition: Operation<{ dispositionId: Uuid }, Disposition>
}
export interface Disposition { dispositionId: Uuid; party: PartyRef; action: string
  state: 'pending' | 'completed' | 'partly-completed' | 'blocked' | 'unknown'
  live: DispositionPart; derived: DispositionPart; backups: DispositionPart }
export interface DispositionPart { state: 'pending' | 'completed' | 'partly-completed' | 'blocked' | 'unknown'
  retained: { field: string; reason: string }[] }

export interface PartyOperationsAdmin {
  getReportSource: Operation<{ registers: RegisterRef[]; measures: ReportMeasure[]; interval: 'day' | 'week' | 'month'; from: CivilDate; to: CivilDate },
    { asOf: Instant; rows: { register: RegisterRef; period: CivilDate; measure: ReportMeasure; dimensions: Record<string, string>; count: number | 'suppressed' }[] }>
  queryDiscoverySource: Operation<PageQuery & { register: RegisterRef; checkpoint?: string },
    { items: { party: PartyRef; register: RegisterRef; kind: PartyKind; displayName: string; revision: Revision }[]
      withdrawals: { party: PartyRef; revision: Revision }[]; nextCheckpoint: string }>          // server only
  getOperation: Operation<{ operationId: Uuid }, OperationReceipt>
  listJobs: Operation<PageQuery & { register?: RegisterRef }, Page<Job>>
  retryJob: Operation<Command & { jobId: Uuid }, Committed<Job>>
  cancelJob: Operation<Command & { jobId: Uuid }, Committed<Job>>
  runDueWork: Operation<Command & { kind?: DueWorkKind; register?: RegisterRef }, Committed<{ jobIds: Uuid[] }>>   // server only
  getReadiness: Operation<Record<string, never>, PartyReadiness>
  getCatalogue: Operation<Record<string, never>, { schemes: Omit<IdentifierScheme, 'normalise' | 'isValid'>[]
    purposes: PurposeDeclaration[]; sources: Omit<RegistrySource, 'connection'>[] }>   // any Party permission
}
export type ReportMeasure = 'parties' | 'assertions-stale' | 'assertions-disputed' | 'reviews-open' | 'review-age' | 'merges' | 'mandates-expiring' | 'import-results'
export type DueWorkKind = 'expiry-sweep' | 'registry-refresh' | 'retention-review' | 'import-commit' | 'outbox-relay'
export interface Job { jobId: Uuid; kind: DueWorkKind; state: 'queued' | 'running' | 'succeeded' | 'failed' | 'cancelled' | 'unknown'
  progress: number; attempts: number; nextAttemptAt?: Instant }
export interface PartyReadiness { checkedAt: Instant; modes: Record<'reads' | 'writes' | 'links' | 'lookup' | 'import' | 'relay', 'ready' | 'unavailable' | 'disabled'> }

export interface PartyOperations extends PartyRegistry, PartyReference, RepresentationEvidence,
  PartyReconciliation, PartyLinking, PartyExchange, PartyDisposition, PartyOperationsAdmin {}
```

Erasure covers the party and its merged aliases: it removes personal values, evidence references, links, bindings and derived entries, leaving a tombstone (ID, register, time) and a minimal receipt, and no reusable digest of an erased identifier. A hold blocks erasure and split and widens no access. Copies held by consumers remain their responsibility; `PartyErased` lets them act. Report cells that would disclose one person to a caller without record access are `suppressed`.

### 4.10 HTTP API

Base path `/api/party/v1`, served by the Nuxt layer for authenticated sessions and, with `serviceAuthentication`, services. Each route calls the operation of the same name with the same validation, authority and approval.

| Operation | Method and path |
|---|---|
| `listRegisters` | GET /registers |
| `searchParties` | POST /parties/search |
| `registerParty` | POST /parties |
| `discardParty` | DELETE /parties/:id |
| `getParty`, `getPartyHistory` | GET /parties/:id; GET /parties/:id/history |
| `resolveParties` | POST /references/resolve |
| `getSnapshot` | POST /parties/:id/snapshot |
| `changeAssertions` | POST /parties/:id/assertions |
| `setStatus`, `bulkSetStatus` | POST /parties/:id/status; POST /parties/status |
| `transferParty` | POST /parties/:id/transfer |
| `addEvidence` | POST /parties/:id/evidence |
| `qualifyAssertion`, `disputeAssertion`, `resolveDispute` | POST /assertions/:id/qualification; /dispute; /resolution |
| `listMandates`, `recordMandate` | GET and POST /parties/:id/mandates |
| `endMandate` | POST /mandates/:id/end |
| `checkRepresentation` | POST /representation/check |
| `changeRelationship` | POST /parties/:id/relationships |
| `listReviewItems` | GET /reviews |
| `assignReviewItem`, `dismissReviewItem` | POST /reviews/:id/assign; POST /reviews/:id/dismiss |
| `proposeMerge`, `getMerge` | POST /merges; GET /merges/:id |
| `decideMerge`, `cancelMerge`, `proposeSplit` | POST /merges/:id/decision; /cancel; /split |
| `inviteLink`, `proposeLink` | POST /parties/:id/links |
| `acceptLink`, `decideLink`, `revokeLink` | POST /links/accept; POST /links/:id/decision; POST /links/:id/revoke |
| `listMyRecords`, `getMyRecord` | GET /me/records; GET /me/records/:id |
| `proposeMyChange`, `withdrawMyChange` | POST /me/records/:id/proposals; POST /me/proposals/:id/withdraw |
| `decideProposal` | POST /proposals/:id/decision |
| `lookupRegistry` | POST /registry/lookup |
| `applyObservation`, `bindSource`, `unbindSource` | POST /parties/:id/observations; POST /parties/:id/bindings; DELETE /bindings/:id |
| `refreshParty` | POST /parties/:id/refresh |
| `validateImport`, `commitImport`, `getImport`, `cancelImport` | POST /imports; POST /imports/:id/commit; GET /imports/:id; POST /imports/:id/cancel |
| `exportParties` | POST /exports |
| `exportSubjectData` | POST /parties/:id/subject-export |
| `applyDisposition`, `getDisposition` | POST /dispositions; GET /dispositions/:id |
| `listChanges` | GET /changes |
| `getReportSource` | POST /reports/source |
| `getOperation` | GET /operations/:id |
| `listJobs`, `retryJob`, `cancelJob` | GET /jobs; POST /jobs/:id/retry; POST /jobs/:id/cancel |
| `getReadiness` | GET /health |
| `listMyLinkRequests` | GET /me/link-requests |
| `getCatalogue` | GET /catalogue |

| Wire rule | Behaviour |
|---|---|
| Input | The operation input as JSON, without what the path or headers carry. `:id` supplies the party, assertion, case or item ID. GET inputs are query parameters; a register is `tenantId` and `groupId` |
| Headers | `Idempotency-Key` for every command; `If-Match: "<revision>"` for every change to an existing record. `bulkSetStatus` items carry their own in the body |
| Files | `POST /imports` is `multipart/form-data` with parts `content` and `options` (JSON) |
| Success | 200; 201 for creation; 202 for jobs. Body is the operation value |
| Failure | RFC 9457 `application/problem+json` with `status`, `title`, `code`, `correlationId` and, where set, `field`, `currentRevision`, `retryAfterSeconds` (also `Retry-After`), `operationId` |
| Caching and origin | `Cache-Control: no-store` on party data; state-changing requests from another origin are refused |

`queryDiscoverySource` and `runDueWork` have no route.

### 4.11 Events

```ts
export interface PartyEvent {
  eventId: Uuid; version: 1
  type: 'PartyRegistered' | 'PartyAssertionChanged' | 'PartyRepresentationChanged' | 'PartyLinkChanged' | 'PartyMergedOrSplit'
      | 'PartyTransferred' | 'PartyStatusChanged' | 'PartyRestricted' | 'PartyErased'
  installationId: Uuid; register: RegisterRef; partyId: Uuid; revision: Revision
  sequence: number                       // per party, without gaps
  effectiveAt: Instant; recordedAt: Instant; correlationId: Uuid; causationId?: Uuid
  changedCategories: ('record' | 'name' | 'identifier' | 'legal' | 'address' | 'contact' | 'relationship' | 'mandate' | 'evidence' | 'link')[]
  otherPartyId?: Uuid; otherRegister?: RegisterRef      // merge, split or transfer
}
```

Events commit with the change and are delivered at least once, with no names, identifiers, contacts or evidence. Consumers deduplicate on `eventId`, detect gaps in `sequence`, ignore unknown fields and types, and re-read through authorised queries. `listChanges` replays them; `resynchronise: true` means the checkpoint has expired.

Party takes Identity lifecycle changes, Verification finding changes and rights instructions only through its ports, rechecks the source and ignores duplicates and stale order. An archived or restricted register-owning group makes its register read-only until transfer or lawful disposition.

### 4.12 Errors

`PARTY_ERRORS` is an Error Normalisation schema 1 catalogue: source `party`, revision `1`, `inputCode` equal to `code`, message key `party.error.<code>`. Severity is `warning` except where noted.

| `PartyErrorCode` | HTTP | Retry | Meaning and recovery |
|---|---|---|---|
| `INVALID_INPUT` | 400 shape, 422 rule | no | Correct the named field |
| `IDENTIFIER_INVALID` | 422 | no | Scheme, jurisdiction or check-digit rule failed |
| `DATA_NOT_PERMITTED` | 422 | no | Refused or disabled data category or register type |
| `AUTHENTICATION_REQUIRED` | 401 | conditional | Sign in, or provide the required assurance |
| `ACCESS_DENIED` | 403 | no | Known target; action not permitted |
| `PARTY_NOT_FOUND` | 404 | no | Missing, erased or concealed; also for other concealed Party resources |
| `REVISION_CONFLICT` | 409 | conditional | Re-read and reapply |
| `IDEMPOTENCY_CONFLICT` | 409 | no | Key reused with different input |
| `STATE_CONFLICT` | 409 | no | Not allowed in the current state |
| `DUPLICATE_REVIEW_REQUIRED` | 409 | conditional | Resolve the duplicate first |
| `APPROVAL_REQUIRED` | 403 | conditional | A different authorised person must decide |
| `RECORD_RESTRICTED` | 403 | no | A restriction or hold prevents the action |
| `INVITATION_INVALID` | 422 | no | Unknown, expired, used or wrong recipient; not distinguished |
| `LIMIT_EXCEEDED` | 429, or 413 for size | conditional | Reduce, or retry later |
| `SOURCE_UNAVAILABLE` | 503 | conditional | A registry or finding source cannot answer |
| `DEPENDENCY_UNAVAILABLE` | 503 | conditional | Identity, access, time, audit, settings or storage cannot be confirmed |
| `OUTCOME_UNKNOWN` | 503 | conditional | Read the receipt before acting again, under the same key |
| `INTEGRITY_FAILURE` | 500, critical | no | Inconsistent stored data; held for an operator |

Errors never contain values, other parties' identifiers, register names or provider text.

### 4.13 Consumer projections

Server-side shapes that consuming artefacts declare, so hosts write no adapter. Each factory takes `{ context: () => Promise<PartyResult<PartyContext>> }`: the caller's own context for a request, or a service context for unattended work. A projection adds no authority, data or route, and applies every rule above to that context; a reference outside its tenant or register is refused.

```ts
export interface PartyProjections {
  subscription(bind: Binding): SubscriptionPartyFacetV1.Service
  paymentGateway(bind: Binding): PaymentGatewayPartyPort      // Payment Gateway's PartyPort
  accounting(bind: Binding): AccountingPartyReferencePort     // Accounting's PartyReferencePort
  logistics(bind: Binding): LogisticsPartyObligation          // Logistics' obligations.party
  privacySourceOwner(bind: Binding): PrivacySourceOwner       // Privacy's SourceOwnerPort
}
export interface Binding { context: () => Promise<PartyResult<PartyContext>> }
```

```ts
export type PaymentGatewayPartyPort = PartyPort               // Payment Gateway contract
export type AccountingPartyReferencePort = PartyReferencePort // Accounting contract
export type LogisticsPartyObligation = Pick<NonNullable<LogisticsPorts['obligations']>, 'party'>
export type PrivacySourceOwner = SourceOwnerPort             // Privacy contract
```

`ReportSource` and `SearchSourceProvider` in §4.14 are Reporting's and Search's published types. A party `Ref` is `{ owner: 'party', type: 'party', id: partyId }`; a principal is `{ owner: 'identity', type: 'principal', id }`.

| Projection | Mapping |
|---|---|
| Party fact | `usable` or `verified` only while `active`; `inactive`, `closed` and `erased` are a verified negative (Accounting `withdrawn`); `restricted`, concealed or unconfirmed is `unknown` |
| Representation | `supported` with no further actor is positive; `not-supported` is a verified negative; `indeterminate` is `unknown` with the first reason as code |
| Joint actors | Subscription: `permitted: false`, reason `joint-actors-required`. Payment Gateway: `result: 'supported'` with the mandate in `outstanding` |
| Money and qualification | Minor units convert exactly by their exponent; an unknown qualification string is refused |
| Accounting label | `displayName`, or `null` |
| Logistics | `satisfied`, `not-satisfied` or `unknown` as above; `label` is `displayName` |
| Privacy | `coverage` lists Party's records for the target; `request` maps restriction, hold and erasure tasks to `applyDisposition`; `outcome` and `reconcile` read it, never repeat it. An unsupported task is `refused` |
| Validity | `validUntil` is never later than the request deadline or the earliest expiry relied on; a result is not reusable for a later request |

### Subscription consumption facet v1

Scope: party-reference, representation-evidence. Normative source: Party conceptual design (see [RESOURCES.md](RESOURCES.md)). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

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

Obtain it from `projections.subscription` (§4.13). Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Read permitted party facts only; no identity authentication or authorisation substitution. Representation must bind the exact representative, principal, scope, action and resource, effective interval and current mandate revision. A verified negative is distinct from unknown; direct action still needs independently qualified authority. Use records:view and representations:view; never return restricted-details without its separate permission.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.

### 4.14 Contributions

```ts
export interface PartyContributions {
  reportSource(bind: Binding): ReportSource            // Reporting's source contract
  searchSource(bind: Binding): SearchSourceProvider    // Search's source contract; display fields and withdrawals only
  tasks: { name: `party.${DueWorkKind}`; every: string; run(): Promise<void> }[]
  help: { source: 'party'; manifest: '@nuxt-layers/party/help/manifest.json' }     // Help resource contribution
  messages: Record<string /* BCP 47; en-GB complete */, Record<string /* party.* key */, string>>
}
```

| Task | Interval |
|---|---|
| `party.expiry-sweep` (review items for expiry within 30 days), `party.retention-review` | daily |
| `party.registry-refresh` | daily, refreshing bindings due under `party.lookup-refresh-days` |
| `party.outbox-relay` | 60 seconds or less |
| `party.import-commit` | on demand by Party's own worker; needs no Scheduler |

Native search and reports need neither Search nor Reporting. Help topics are `party.` followed by `registers`, `records`, `identifiers`, `qualification`, `representation`, `duplicates`, `merge-split`, `linking`, `my-details`, `rights`, `exchange`, `lookup` or `operations`.

## 5. Permissions

`PARTY_PERMISSIONS` is declared to Authorisation with owner `party`. The resource is a register, or one record where granted; the register's tenant and group are the decision context. Party assigns no role. Creating a record, or membership of a related group, grants nothing.

| Permission | Operations | Risk; register owner may delegate |
|---|---|---|
| `party.records:view` | `listRegisters`, `searchParties`, `getParty`, `getPartyHistory`, `listReviewItems`, `getMerge` | medium; yes |
| `party.records:create` | `registerParty`, `discardParty`, `lookupRegistry` | medium; yes |
| `party.records:change` | `changeAssertions`, `addEvidence`, `disputeAssertion`, `changeRelationship`, `decideProposal`, `refreshParty`, `lookupRegistry` | medium; yes |
| `party.records:close` | `setStatus`, `bulkSetStatus` | high; yes |
| `party.records:transfer` | `transferParty`, on both registers | high; yes |
| `party.restricted-details:view` | Restricted identifiers and residential addresses anywhere | high; yes |
| `party.snapshots:view` | `resolveParties`, `getSnapshot`, `listChanges`, `queryDiscoverySource` | medium; yes |
| `party.representations:view` | `listMandates`, `checkRepresentation` | medium; yes |
| `party.representations:manage` | `recordMandate`, `endMandate` | high; yes |
| `party.assertions:qualify` | `qualifyAssertion`, `resolveDispute`; `assignReviewItem`, `dismissReviewItem` for non-duplicate items | high; yes |
| `party.duplicates:review` | `assignReviewItem`, `dismissReviewItem` for duplicate items | medium; yes |
| `party.merges:propose` | `proposeMerge`, `cancelMerge`, `proposeSplit` | medium; yes |
| `party.merges:approve` | `decideMerge` | high; yes |
| `party.links:manage` | `inviteLink`, `proposeLink`, `decideLink`, `revokeLink` | high; yes |
| `party.sources:manage` | `applyObservation`, `bindSource`, `unbindSource` | high; yes |
| `party.exchange:import` | `validateImport`, `commitImport`, `getImport`, `cancelImport` | high; yes |
| `party.exchange:export` | `exportParties` | high; yes |
| `party.rights:manage` | `exportSubjectData`, `applyDisposition`, `getDisposition`; a trusted privacy or legal source may also call these | high; yes |
| `party.reports:view` | `getReportSource` | medium; yes |
| `party.operations:view` | `getReadiness`, `listJobs`, others' `getOperation` | medium; no |
| `party.operations:manage` | `retryJob`, `cancelJob`, `runDueWork` | high; no |
| `party.self:view` | `listMyRecords`, `getMyRecord` | low; self only |
| `party.self:change` | `proposeMyChange`, `withdrawMyChange`, own `disputeAssertion` and `revokeLink` | medium; self only |

`acceptLink` and `listMyLinkRequests` need the authenticated invited subject or a current owner of the group or tenant, and no permission. `getCatalogue` needs any Party permission. `getOperation` is open to the original caller. Editing a restricted value needs `records:change` and `restricted-details:view`; export includes restricted fields only with `exchange:export` and `restricted-details:view`. A register-owner delegation or grant is made through Authorisation; Party has no other sharing mechanism.

High-risk actions require AAL2. Export, merge approval, subject export, erasure, link confirmation and mandate changes also require authentication within 900 seconds. Authority is checked at each request, job effect and page, so revocation takes effect on the next one. A service acting for a person gets no more than both may access. There is no cross-tenant operation and no platform-wide directory.

## 6. Screens

Provided by `@nuxt-layers/party/nuxt`, using UI 1 and the semantic presentation theme, placed by the host sidebar. They use only §4 operations; the server decides authority. Disabling the layer leaves the core complete.

| Route | Content |
|---|---|
| `/parties` | Register selector, search, filters, sortable table (name, kind, status, lowest qualification, updated), bulk status |
| `/parties/new` | Kind, names, optional details, registry lookup, duplicate notice |
| `/parties/:id` | Overview with assertions, evidence, status, history, as-of view and rights actions; Representation and Account tabs |
| `/parties/reviews` | Queues, comparison, merge impact, proposals, source differences |
| `/parties/exchange` | Import mapping, dry run, commit and progress; export |
| `/account/party-records`, `/account/party-links/accept` | Own records, proposals, disputes, revocation; invitation acceptance |
| `/admin/parties` | Readiness, jobs, receipts, summary |

| Component | Props | Events | Slots |
|---|---|---|---|
| `PartyPicker` | `register: RegisterRef`; `modelValue: PartyRef \| null`; `label: string`; `kinds?: PartyKind[]`; `allowCreate?: boolean` (default false, and only with permission); `disabled?: boolean`; `required?: boolean` | `update:modelValue(PartyRef \| null)`; `created(PartyRef)`; `failed(PartyFailure)` | `option({ row: PartySummaryRow })`; `empty` |
| `PartySummary` | `party: PartyRef`; `showStatus?: boolean` (default true) | `failed(PartyFailure)` | `default({ status: 'resolved' \| 'erased' \| 'unavailable', displayName?: string, current?: PartyRef })` |
| `RepresentationStatus` | `result: RepresentationResult \| null`; `loading?: boolean` | none | none |

`PartyPicker` hides inactive parties and returns a `PartyRef`; consumers need no party screens of their own. Screens and components have loading, empty, no-match, unavailable, denied, success and failure states, keep entered data after a recoverable error, show pending or unknown outcomes with a receipt and require confirmation naming the consequences of merge, split, transfer, closure, erasure, export and revocation. They meet WCAG 2.2 AA, reflow at 320 CSS pixels, respect reduced motion, clear record state when register, tenant or account changes and keep personal data out of URLs, titles and client storage. Text comes from the `party` message namespace; party data is shown as recorded, never translated, with bidirectional isolation.

## 7. Headless surface

Every operation in §4 works without the Nuxt layer and, apart from the features §3.1 names, without any optional port. `getSnapshot`, `listChanges` and `queryDiscoverySource` are deliberately headless. Composition, operations, projections, contributions and events are the whole public surface: database schema, tables and internal modules are private, and consumers never read them.

## 8. Behaviour guarantees

| Subject | Guarantee |
|---|---|
| Transactions | A command commits its records, receipt and outbox event atomically, or nothing. No transaction spans another artefact |
| Concurrency | A stale `expectedRevision` is `REVISION_CONFLICT` with the current one. Uniqueness, merge, transfer and verified-identifier rules hold under concurrency |
| Idempotency | Same key and input returns the original result and receipt; different input is `IDEMPOTENCY_CONFLICT`. Receipts are kept at least 90 days |
| Unknown outcome | Never retried under a new key: resend with the same key, or read the receipt |
| Time | `asOf` is the effective time and `knownAt` the recorded time; omitted, both are now. Without trustworthy time, mutations and current results are refused |
| Deadline and cancellation | Synchronous operations have five seconds. Aborting or timing out does not imply rollback. A cancelled import stops before the next row and keeps committed rows |
| Retry | Confirmed transient job failures back off with jitter from 1 second to 15 minutes, at most eight times in 24 hours, then raise an operational exception |
| Isolation | Matching, uniqueness, search and relationships never cross registers without authority over each, and never cross tenants. The same person in two tenants is two unrelated records |
| Concealment | Unknown and forbidden are indistinguishable; lists expose no unauthorised count; duplicate signals follow view authority |
| Freshness | Records, decisions, representation results and snapshots are not cached |
| Audit | Export, subject export, restricted disclosure, merge, link confirmation and erasure need Audit custody of intent first; other changes commit with their evidence pending until Audit confirms. Audit failure never invents success |
| Failure isolation | One register, tenant or provider failing does not stop others |
| Recovery | Restore does not resurrect erased data, revoked links or withdrawn mandates; affected results are held until reconciled. Recovery point 15 minutes, recovery time four hours |
| Capacity | 100 tenants, 1,000,000 parties, 200,000 in a register, 200 reads and 20 writes per second. p95: resolution and snapshot 200 ms, representation 150 ms, 200-item batch 300 ms, search and writes 500 ms. A 10,000-row validation or commit completes within ten minutes |
| Limits | Pages 50, maximum 200; 200 batch reads or 100 status changes; 256 KiB request except import; 600 requests per minute per user and a configured quota per service; two concurrent imports per tenant. Cursors expire after 15 minutes |
| Security | Strict input schemas; no user-supplied URL is fetched; hostile files stay inert; TLS, encryption at rest and field encryption of restricted values with rotatable host keys; no secret or personal value in settings, events, errors, logs or audit records |

Audit event types are `party.record.registered`, `.changed`, `.status-changed`, `.transferred`, `.discarded`; `party.assertion.qualified`, `.disputed`, `.resolved`; `party.mandate.recorded`, `.ended`; `party.merge.proposed`, `.decided`, `.split`; `party.link.invited`, `.accepted`, `.decided`, `.revoked`; `party.source.changed`; `party.data.imported`, `.exported`; `party.subject.exported`; `party.restricted.viewed`; `party.representation.checked`; `party.disposition.applied`; `party.job.controlled` and `party.access.denied`. Logging codes are `party.log.` followed by `dependency_failed`, `source_failed`, `job_failed`, `outbox_delayed`, `outcome_reconciled`, `limit_reached`, `integrity_failed` or `configuration_invalid`, carrying no personal data.

Consumers must hold access to the register or record, state a genuine purpose, keep only what their records require, treat `indeterminate`, `unknown` and missing fields as unresolved and act on change events or the feed. Recording a person or contact establishes no consent or permission to market. The deploying organisation remains responsible for lawful basis, notices and retention schedules; Party claims no compliance.

## 9. Compatibility

Compatibility 1 covers the types, operations, routes, permissions, setting keys, events, error codes, exchange format and facets above. Additive optional fields, operations and event types are compatible; consumers treat an unknown error code as failure and an unknown result value as not positive. Changed or removed meaning needs a new major version with migration guidance and a deprecation period. Facets and the exchange format carry their own versions. Migrations are resumable and preserve IDs, aliases, history, receipts and outbox order.

## 10. Test substitutes and acceptance

```ts
export function createPartyFake(options?: {
  installationId?: Uuid; now?: () => Instant
  decide?: (caller: { principalId: Uuid }, permission: string, register: RegisterRef) => boolean   // default: deny
  settings?: Partial<Record<string, unknown>>
  seed?: PartyExchangeDocument & { register: RegisterRef }
}): PartyFake
export interface PartyFake extends PartyComposition {
  contextFor(caller: { principalId: Uuid; tenantId: Uuid | null; assurance: 'aal1' | 'aal2'; authenticatedAt: Instant }): PartyContext
  fail(dependency: keyof PartyPorts | 'uuid' | 'configuration' | 'errors', on: boolean): void
  events(): PartyEvent[]
}
```

The fake holds synthetic data in memory and reproduces the observable behaviour of this contract: results and errors, permission denial and concealment, register and tenant isolation, revisions, idempotency, status and link transitions, representation evaluation, limits and dependency failures. It offers no bypass, persists nothing and refuses to run when `NODE_ENV` is `production`. A consumer may write its own substitute to the same rules.

An implementation conforms when evidence shows:

| Area | Condition |
|---|---|
| Completeness | Every operation, route, permission, screen, component, setting, event, error, audit and log code, task, projection, help topic and message exists, with migrations and a storage register |
| Independent use | A consumer using only this document composes Party within the ADR-0012 ceiling and, headless with every optional port absent, registers a person and an organisation without accounts, qualifies by review, records and checks a mandate, takes a snapshot and reads changes |
| Isolation and authority | Negative tests across two tenants, sibling, parent and child groups and a personal register show no disclosure or effect by any surface; stale assurance, forged context and revoked access are refused, including queued jobs |
| Behaviour | Succession, correction, bitemporal reads, refused data, dispute and contradiction; all representation outcomes; duplicates, merge and split; linking and self views; import dry run and commit; hostile CSV; unavailable registries; restriction, hold and erasure |
| Reliability | Lost responses, duplicate delivery, interrupted jobs, Audit and Logging failure, restore and the stated workload on real providers |
| Presentation | Each journey by keyboard and assistive technology, including failure states and right-to-left content |
| Substitutes | The fake and the implementation pass the same contract scenarios. Fake evidence never accepts a real provider |

## 11. Consumers and dependency status

Consumers without a projection in §4.13 call the typed operations and keep their own shapes. To evidence representation they call `checkRepresentation` with an action code in their own namespace (Billing uses `billing.act`) and keep the returned mandate reference and revisions. Party assigns no billing, trading or employment role.

The consumed contracts are targets, not implementations: develop against substitutes and claim no operational compatibility until each provider is accepted. Consumers whose documents still describe Party as unpublished adopt this contract when they next revise; no existing shape changes.

## 12. You will hit this

- A `PartyRef` grants nothing. Every read needs access to the register, and a concealed party looks exactly like a missing one.
- `displayName` is not identification. Do not match parties by name or email.
- Treat `indeterminate`, `unknown`, `stale` and missing fields as unresolved, never as yes or no.
- `supported` with `furtherActorsRequired` above zero is not authority to proceed.
- A mandate with conditions or a limit needs your judgement or an `amount`; it will not return `supported` otherwise.
- Qualification belongs to one value: after a change, the new value is `declared` again.
- A merged reference still works and reports a new current ID; an erased one stays erased. Keep your own snapshot for historical truth.
- After `OUTCOME_UNKNOWN`, resend with the same idempotency key.
- A personal register, restricted identifiers and registry lookup are all off until configured.
