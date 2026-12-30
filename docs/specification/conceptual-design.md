# Party — Conceptual design specification

Party is the register of the real-world people and organisations that a user, group or organisation deals with, including those who have no account. It records who they are, how reliably that is known and who may act for whom. Other artefacts use it to name customers, suppliers, payers, employers and beneficiaries without keeping their own contact books, matching people by guesswork or treating an unchecked assertion as fact.

## 1. Purpose and ownership

Party is an independently consumable domain capability with a complete headless core and optional Nuxt presentation (FAC-D01). It serves:

| User | Outcome |
|---|---|
| Register officer | Records a counterparty once, finds it again, keeps it accurate and resolves duplicates |
| Reviewer | Judges evidence, disputes, representation and merges |
| Consuming artefact | Holds a stable reference, obtains a purpose-limited snapshot and checks whether someone may act for a party |
| Recorded person | Sees what a register holds about them, proposes corrections and controls any link to their account |
| Privacy officer and operator | Restricts, erases and preserves records; imports, exports, recovers and monitors the service |

Party owns registers, party records, names, identifiers, legal form and status assertions, addresses and contact points for parties, relationships between parties, representation mandates, evidence references and qualification decisions, account-link assertions, duplicate, merge and split history, registry bindings, its correction and rights lifecycle, and its operation receipts, jobs and outbox.

| Responsibility outside Party | Owner and boundary |
|---|---|
| Principals, groups, tenants, memberships and digital ownership | Identity. A party is not an account, group or tenant |
| Sign-in and assurance; access decisions, roles and grants | Authentication; Authorisation. No Party fact grants access |
| Personal descriptors and preferences of account holders | Profile. A linked party does not copy them |
| Identity proofing, age and eligibility findings, attestations | Verification and competent external authorities |
| Registered facts | The external registry that records them |
| Customer, supplier, buyer, seller, employer, payer, payee and beneficiary roles; agreements | The transaction or engagement owner, such as Order, Invoice, Employment or Subscription |
| Appointments, positions and reporting lines | The authority that establishes them (ORG-01–06). Party records only representation evidence and legal relationships between parties |
| Bank and payment details; credit, sanctions and anti-money-laundering screening | Payment Gateway and competent providers; Verification and Legal Compliance |
| Sales pipeline, marketing, segmentation, notes and correspondence | Not Party functions |
| Documents and files | Storage, Media or the evidencing owner. Party keeps references only |
| Legal interpretation, privacy rights cases and consent | Legal Compliance; Privacy |

The host supplies trusted context, scoped resources, providers, the application shell and policy selection. It implements no matching, qualification, representation or lifecycle logic. Consumers keep a party reference and, where they need historical truth, their own snapshot; they do not read Party's storage.

Apply the Architecture, Capability, Identity and Access, Security, Privacy and Presentation Standards, the Information and Persistence models, the Installation Architecture and ADR-0001–0006, 0008–0013, 0016–0022.

## 2. Functional design and lifecycle

### 2.1 Registers and scope (PTY-01)

A **register** is the set of party records owned by one Identity group. It is identified by installation, tenant and owning group, and it needs no separate provisioning: it exists when the first record is created.

- An organisation or department register is owned by its group. A tenant wanting one shared register nominates a group and grants others access through Authorisation.
- A personal register is owned by a person's personal group and is private to that person. It exists only where `personalRegisters.enabled` permits. It uses the tenant scope Identity returns for that group and invents none.
- There is no platform-wide, installation-wide or public party directory. The installation operator's own counterparties belong to a register in its business tenant. Installation administrators manage settings and health, not record content.
- Group or tenant hierarchy, membership of a related group and creation of a record confer nothing. Sharing is an Authorisation grant on a register or record; Party has no second sharing mechanism.
- Matching, uniqueness, search and relationships never cross registers without current authority over each, and never cross tenants. The same real person in two tenants is two unrelated records with no shared identifier or comparable digest.

**Transfer** moves a record and its history to another register in the same tenant. It requires transfer authority over both, refuses open merge cases, ends relationships and mandates that would span registers, and keeps the party ID. Access then follows the new register; resource grants are re-evaluated by Authorisation from the published change. When a group is archived or restricted, its register becomes read-only until transfer or lawful disposition.

### 2.2 Recording parties (PTY-02)

A party is a `person` or an `organisation`. Organisations include companies, partnerships, charities, public bodies, trusts and unincorporated associations, described by legal form. A sole trader is a person with a trading name.

Registration needs a register, kind and at least one name. Everything else is optional. It records each supplied fact as declared and returns the party reference. A consumer may supply its own source reference: repeating it in the same register returns the original party, so guest checkout or an import cannot create a second record by retrying. A consumer may register a party only for a caller or service identity holding create authority in that register.

Names, identifiers, addresses, contact points, legal form, registered status, relationships and mandates are **assertions**. Changing the value of an assertion creates a successor and supersedes the old one; history is never overwritten. Ending an assertion records when it ceased to apply. Correcting a recording error records that the earlier value was wrong, which is distinct from a change in the world.

| Record status | Meaning and permitted transitions |
|---|---|
| active | In use. May become inactive, restricted, closed or merged |
| inactive | No longer dealt with; readable and excluded from pickers by default. May return to active |
| restricted | Processing limited under a rights, legal or dispute instruction. Only reads and actions the instruction permits; snapshots refused unless permitted. Release restores the prior status |
| closed | Permanently ceased, for example dissolved or deceased. Read-only except correction, rights action and erroneous-closure reversal |
| merged | Alias of a surviving party (§2.6). May return only through split |
| erased | Terminal tombstone holding ID, register and erasure time |

A party is usable for new business only while active. A reference to a merged party resolves to its survivor and reports the survivor's status.

Deletion means erasure (§2.9). The creator of a record made in error may discard it within 24 hours if no consumer has resolved or read it and nobody else has changed it. Discard erases it in the same way.

### 2.3 Identifiers, addresses and contacts (PTY-03)

An identifier has a scheme, value and, where the scheme requires, a jurisdiction. The scheme catalogue is declarative and versioned: code, label, party kinds, jurisdiction rule, normalisation, syntax and check-digit rules, classification and whether a verified value must be unique within a register. Ship at least company and charity registration, VAT and other business tax numbers, LEI (ISO 17442), electronic-invoicing endpoint (ISO 6523 scheme), D-U-N-S and a consumer-specific reference. Hosts may add schemes but cannot weaken a shipped scheme's classification.

A verified company or charity registration, VAT number, LEI or D-U-N-S number is unique within a register; the other shipped schemes are not. Valid syntax never means a true identifier. Personal tax and social-security numbers are restricted, accepted only when `restrictedIdentifiers.enabled` and a recorded purpose requires them. Passport, driving licence and national identity document numbers, biometrics, dates of birth, payment data and special-category data are refused; eligibility questions go to Verification.

Addresses have a purpose (registered, principal, trading, billing, delivery, correspondence or residential), ISO 3166 country and country-appropriate components. A person's residential address is restricted. Contact points are email, telephone (E.164), web or electronic address, each with a purpose. Store them only where the recording register has a purpose and no existing owner supplies the fact: for a linked account holder, consumers use Profile's disclosure instead. Recording a contact point is not permission to market or evidence that it reaches the party.

### 2.4 Qualification and evidence (PTY-04)

Every assertion carries:

| Dimension | Values |
|---|---|
| Qualification | `declared`, `reviewed` (an authorised reviewer examined referenced evidence), `verified` (a current Verification finding or an approved authoritative registry observation supports this exact value) |
| Standing | `current`, `disputed`, `withdrawn`, `superseded` |
| Derived at query time | `stale`, `not-yet-effective`, `ended` |

Evidence is a reference to a source record with its issuer, method, observation time, validity, outcome (supports, contradicts, revoked or indeterminate) and revision. A declaration, a matching email address or a payment is never verification.

- Qualification applies to one value. A successor starts as declared unless its own evidence supports it.
- Contradicting or revoked evidence makes the assertion disputed at once and opens a review item. Source outage or an indeterminate result changes nothing except that freshness continues to age.
- An assertion is stale when its supporting evidence has expired or is older than the effective freshness period. Staleness is calculated on read; no job is needed for correctness. A stale assertion does not satisfy a request for reviewed or verified information.
- A dispute records reason and evidence, suppresses positive representation results that depend on it, and is closed only by a reviewer upholding, correcting or withdrawing the assertion.
- A reviewer cannot qualify their own declaration of a mandate or account link. For other assertions this separation applies when `review.independent` is true.

### 2.5 Relationships and representation (PTY-05)

Relationships are `branch-of`, `subsidiary-of`, `successor-of` (a real legal succession, not a record merge) and `contact-for` (a person who is a point of contact for an organisation). Both ends are in one register. Branch, subsidiary and successor chains cannot be cyclic. A relationship conveys no access, liability or authority.

A **mandate** states that a representative party may act for a represented party. It records capacity (such as director, partner, officer, employee, agent, attorney or guardian), exact namespaced action codes (such as `order.accept`), optional monetary limit with currency, the number of representatives who must act jointly (default one), effective interval, territorial or textual conditions and evidence. Parties cannot represent themselves. Sub-delegation is recorded as its own mandate referring to its source and can never exceed the source's actions, limit or period.

A representation check names the represented party, the representative (a party, or a principal resolved through an active link), one action code, the effective instant and optionally an amount and minimum qualification (default `reviewed`). It returns:

- `supported`: a current mandate meets every condition, with the number of joint actors still required;
- `not-supported`: no mandate covers the action, instant or amount, or it is withdrawn or ended;
- `indeterminate`: evidence is disputed, stale or below the required qualification, currency cannot be compared, the party is restricted or ceased, or a required source cannot be confirmed.

A check may also name the resource concerned. Mandates are not limited to particular resources, so the resource is recorded with the result and never widens it. The joint actors still required are the mandate's number less the representative named; where several mandates qualify, the one needing fewest applies. A check is `indeterminate`, never `supported`, where the only otherwise qualifying mandates have a monetary limit and no amount is given, or carry territorial or textual conditions, which Party cannot evaluate. The conditions are returned for the consumer to judge.

Any mandate that meets every condition gives `supported`. Otherwise the result is `indeterminate` if a mandate covering the action is blocked only by a reason for indeterminacy, and `not-supported` if not.

Action codes match exactly; there are no wildcards. The result is evidence for the consumer's decision, not permission, a signature or proof of legal capacity. The consumer collects any joint acceptance.

### 2.6 Duplicates, merge and split (PTY-06)

Candidates are found within one register by explicit, explainable signals: **strong** (same identifier scheme, jurisdiction and normalised value) or **possible** (same normalised name together with a matching postcode, email or telephone). Detection runs on creation, amendment and import. It never blocks registration or reveals a candidate to a caller who cannot view it; it opens a review item. Two active parties in one register cannot both hold the same verified value of a uniqueness-bearing identifier: the second qualification is refused and sent for duplicate review.

A reviewer dismisses a candidate as distinct, which suppresses the pair until a signal changes, or proposes a merge. A merge requires the same register and kind, names the survivor and shows every consequence. With `merge.independentApproval`, a different authorised person approves it; a single-person personal register instead requires fresh confirmation. Applying it is atomic:

- the retired record becomes an alias resolving to the survivor; old references remain valid and report the current ID;
- assertions move with their original party recorded; identical values are consolidated without losing provenance, and the survivor's values stay primary;
- conflicting values remain visible for review;
- mandates and `contact-for` relationships naming the retired party become disputed until reconfirmed;
- an account link on the retired party is suspended until the subject confirms it; two different linked subjects suspend both;
- the strongest restriction and every hold carry to the result.

No merge therefore gives an account or representative anything it did not already have. A merge is refused while erasure is pending. **Split** reverses a merge while its lineage is retained, returns assertions to their original party and requires explicit allocation of those added afterwards, under the same approval rule. Consumers' snapshots are never rewritten.

### 2.7 Account links and self-service (PTY-07)

A link states that a person party corresponds to an Identity principal, or an organisation party to an Identity group or tenant. A principal has at most one active link in a register. Links are never inferred and confer no membership, role or access other than the narrow self-service below.

A person link is made by qualified linking evidence from Identity or Verification, or by invitation: an officer invites one recorded contact point; the single-use invitation expires after seven days; the authenticated recipient accepts; and a second officer action confirms the link after reviewing who accepted. Group or tenant links require acceptance by a current owner of that group or tenant, confirmed through Identity. States are proposed → accepted → active, with rejected, expired, suspended and revoked outcomes. Either side may revoke. Revocation ends self-access immediately and changes nothing else.

Invitations are delivered to an email or telephone contact through Party's own delivery contract, which the host meets with a transactional message provider; Notifications admits no raw address. A person invited, or a group or tenant owner, can list the links awaiting their acceptance.

A linked person may view the record's names, their own non-restricted identifiers, addresses and contacts, the register's configured privacy contact and purpose statement, and submit a correction proposal. They do not see internal evidence, review rationale, duplicates, other parties or third parties' mandates. A proposal is pending, accepted, partly accepted, rejected or withdrawn; only an officer's decision changes the record. Accountless people exercise rights through Privacy, which calls Party's rights operations.

### 2.8 External registries and exchange (PTY-08)

Registry lookup is optional and uses adapters connected through Integrations. Party defines the versioned registry operation and schemas that such a connector declares. A lookup returns attributed candidates and stores nothing. Applying a chosen result creates assertions with its source, observation time and qualification. A binding lets Party refresh a record on demand or on schedule. Differences never overwrite local values: they create a successor proposal for review, or add contradicting evidence. A source may be approved as authoritative for named fields, in which case its current values are applied as verified successors automatically and history is preserved. Report unavailable, not found and dissolved distinctly. No particular provider is required.

Import accepts UTF-8 CSV with declared column mapping, or JSON format `nuxt-layers.party` version 1, up to 10,000 rows or 10 MiB. Validation is a dry run returning per-row creates, matches by source reference, possible duplicates and errors, and a digest. Commit applies only that validated digest within 24 hours, then deletes staged rows. Rows commit independently and report created, unchanged, updated (only by matching source reference and expected revision), rejected or unknown. Imported facts are declared, whatever the file claims; qualification, mandates and account links are never imported as active.

Export returns selected parties and fields as the same JSON format or formula-safe CSV, at most 5,000 parties per page, with register, as-of time, coverage and omissions. It includes provenance and qualification but no lookup digests or other registers' data. Moving records between tenants is an authorised export followed by an authorised import, creating new unrelated IDs.

### 2.9 Retention, rights and erasure (PTY-09)

For access and portability, a rights officer or trusted privacy source obtains everything a register holds about one party: assertions, history, mandates, links, evidence references and consumer source references, for review and redaction before release. Privacy, Legal Compliance or an authorised rights officer may instruct Party to restrict, release, erase, hold or release a hold, naming the record, fields and authority. Party returns completed, partly completed with retained fields and reason, blocked, or unknown, separately for live data, derived data and backups. A hold blocks erasure and split but does not widen access.

Erasure covers the party and the aliases merged into it. It removes personal values, evidence references, links, bindings and derived entries, leaving the tombstone and minimal receipt. It never leaves a reusable digest of an erased identifier. References resolve as `erased`. Data a consumer has copied stays that consumer's responsibility; the event lets it act.

Parties unused and unchanged for the inactivity review period are listed for review, not automatically removed. Closed-record and history retention follows the qualified schedule in force; no universal legal period is assumed. Expired invitations and import rows are deleted after 24 hours, lookup candidates are never stored, and operation receipts are kept at least 90 days.

### 2.10 Logical information model

The logical schema is `party`. Identifiers are UUIDs from UUID Generator, never reused and meaningless to consumers. Every stored record has `id`, `installationId`, `tenantId` (absent only for a personal register with no Identity tenant), `registerGroupId`, `revision` (positive, increasing), `createdAt`, `recordedAt`, `actorRef`, `provenance` (manual, consumer, import, registry, verification or system, with source reference) and `correlationId`. Text is Unicode NFC, trimmed, without control characters. A **ref** names owner, type, ID and, where known, revision. Effective periods are `[from, to)`, `from < to`.

Each **assertion** also has `partyId`, `originPartyId`, `from?`, `to?`, `qualification`, `standing`, `supersedesId?`, `correctionOf?` and `evidenceIds[]`.

| Model | Fields and constraints |
|---|---|
| Party | kind person/organisation (immutable); status §2.2; displayName (derived from the primary name); jurisdiction? (ISO 3166); mergedIntoId?; closureReason?; lastUsedAt |
| NameAssertion | kind legal/trading/former/known-as/transliteration; value 1–300; givenName?, familyName?; language BCP 47?; script ISO 15924?; primary boolean. One current primary per party; family-name structure is never required |
| IdentifierAssertion | schemeCode, schemeRevision, jurisdiction?, value 1–100 (encrypted when restricted), normalisedValue or register-keyed lookup digest, classification standard/restricted, purposeCode (required when restricted) |
| LegalAssertion | field legal-form/registered-status; legal form as ISO 20275 code or text ≤120; status active/dissolved/insolvency/unknown |
| AddressAssertion | purpose §2.3; lines 0–5 of 1–150; locality?, region? ≤100; postalCode? ≤20; country required |
| ContactAssertion | kind §2.3; value ≤254 (email), E.164, or HTTPS URL ≤500; purpose code |
| Relationship | type §2.5; targetPartyId; unique per type, pair and overlapping period |
| Mandate | representativePartyId; capacity; actionCodes 1–50 of ≤96; limit? (exact decimal, ISO 4217); jointCount 1–10; conditions? ≤500; sourceMandateId? |
| Evidence | kind verification/registry/document/declaration; sourceRef; issuer, method; observedAt; validUntil?; outcome; reviewerRef?, reason? ≤500. Append-only |
| AccountLink | partyId; targetType principal/group/tenant; targetRef; method evidence/invitation; state §2.7; invitationDigest?, expiresAt?; accepted and confirmed actors and times |
| ChangeProposal | partyId; proposerRef; proposed assertion changes (≤20); state §2.7; decision, reason |
| ReviewItem | kind duplicate/dispute/expiry/source-difference/proposal/link/merge/retention; target refs; signals; state open/resolved/dismissed/obsolete; assigneeRef?; resolution |
| MergeCase | survivorId, retiredId, state proposed/approved/applied/rejected/cancelled/split; reason; proposer, approver; lineage of moved records |
| SourceReference | consumer owner, key ≤128, partyId; unique per register, owner and key |
| RegistryBinding | partyId, sourceCode, externalKey, authoritativeFields[], lastObservedAt?, lastOutcome |
| Disposition | partyId, action, fields?, authorityRef, state, retained reasons, completedAt? |
| ImportBatch | digest, state validated/committing/completed/cancelled/expired, row results, expiresAt |
| OperationReceipt | idempotency key, command, caller, input digest, status accepted/completed/rejected/failed/unknown, resultRef?, errorCode?, retentionUntil |
| Job | kind, state queued/running/succeeded/failed/cancelled/unknown, progress, attempts, checkpoint, nextAttemptAt?, lease |
| OutboxEvent | eventId, type, version, partyId, revision, sequence, occurred and recorded times, changedCategories, delivery state |

`lastUsedAt` records the latest consumer resolution or snapshot, to day precision, without changing the revision.

A party has many assertions, links over time and at most one `mergedIntoId`; alias chains resolve to one survivor and cannot cycle. Default collection limits per party are 50 names, 50 identifiers, 50 addresses, 50 contact points, 500 mandates, 500 relationships and 1,000 evidence records; exceeding one is refused, never truncated.

### 2.11 Consistency, time, asynchronous work and recovery (PTY-10)

Each command commits its records, receipt and outbox event atomically. Mutations of existing records require the expected party revision; a stale revision is rejected with the current one. Repeating an idempotency key with the same input returns the receipt, and with different input is refused. Uniqueness, merge, transfer and verified-identifier invariants are enforced by the store under concurrency. An uncertain commit is reconciled from the receipt, never retried under a new key.

Queries take an effective time (`asOf`) and, for reconstruction, a recorded time (`knownAt`). Clock supplies UTC instants and date interpretation; a date-only period is interpreted in the recorded IANA zone. Without trustworthy time, refuse mutations and current qualification or representation results; labelled historical reads may continue.

| Activity | Behaviour |
|---|---|
| Expiry sweep, daily | Opens review items for evidence and mandates expired or expiring within 30 days; correctness never depends on it |
| Registry refresh, per `lookup.refreshDays` | Bounded, rate-limited pages per source; unchanged results record observation only |
| Retention review, daily | Lists inactivity candidates and deletes expired transient data |
| Import commit | Durable job run by Party's own worker, without needing Scheduler; cancellation stops before the next row and keeps committed rows |
| Outbox relay and reconciliation, every 60 seconds or less | Delivers committed events and resolves interrupted jobs |

Scheduler triggers these handlers; an authorised operator may run them manually. One run per job kind and register is active; missed runs coalesce; repeated delivery is harmless. Confirmed transient failures retry with jittered exponential backoff from 1 second to 15 minutes, at most eight times in 24 hours, then raise an operational exception. An unattended job acts under a service identity limited to its register and purpose and rechecks authority, settings, holds and revision before each effect.

Failure in one register, tenant or provider does not stop others. Without an optional provider, only its feature is unavailable. Restore does not resurrect erased data, revoked links or withdrawn mandates: reapply dispositions and revocations, reconcile the outbox and sources, and hold affected results until confirmed. Target recovery point is 15 minutes and recovery time four hours under the agreed backup profile.

### 2.12 Capacity and performance

Design for 100 tenants, one million parties, 200,000 in the largest register, 200 reads and 20 writes per second and 50 concurrent interactive users. On a 4 vCPU, 8 GiB application and database allocation, excluding remote providers, p95 is at most 200 ms for reference resolution and snapshots, 150 ms for representation checks, 300 ms for a 200-item batch and 500 ms for search and writes. A 10,000-row validation or commit completes within ten minutes without raising interactive p95 above twice its target. Synchronous deadline is five seconds.

Limits: page 50, maximum 200; batch 200 reads or 100 status changes; request 256 KiB except import; 600 requests per minute per user and a configured service quota per consumer; two concurrent import jobs per tenant. Excess work is refused with retry guidance. Handlers are stateless and scale horizontally; workers are bounded and tenant-fair.

No record cache is required. Optional Caching may hold only public scheme and purpose definitions and message resources. Party records, access decisions, representation results and snapshots are not cached, so revocation and restriction take effect on the next request.

## 3. Public interfaces

All operations are asynchronous typed server operations taking a trusted caller context, supplied by the host from the authenticated request or a verified service identity, never from payload fields. Interfaces are `party-registry`, `party-reference`, `representation-evidence`, `party-reconciliation`, `party-linking`, `party-exchange`, `party-disposition` and `party-operations`.

### 3.1 Consumer contract

A **PartyRef** is `{installationId, partyId}`. It is opaque, survives merge and transfer, and grants nothing.

`getSnapshot` takes a PartyRef, purpose code, requested fields, `asOf`, optional `knownAt` and minimum qualification. Purpose declarations fix the maximum fields: `display` (display name, kind, status), `transaction` (legal and trading names, legal form, standard identifiers, registered or billing address), `invoicing` (transaction fields, tax and electronic-invoicing identifiers, billing contact), `delivery` (names, delivery address and contact), `employment` (legal name, addresses, contacts and permitted restricted identifiers), `contact` (display name and contact points) and `representation` (legal names, kind, status and legal form). A composed consumer may declare a narrower purpose; widening requires host approval and a new purpose revision.

It returns current party ID, party revision, `asOf`, `knownAt`, each field with value, qualification and evidence time, and for every requested field not supplied a reason: `absent`, `not-permitted`, `unqualified`, `stale`, `disputed` or `erased`. A SHA-256 digest of the canonical (RFC 8785) content lets the consumer freeze and later check its copy. Party does not store snapshots. Missing data is never replaced by a lower qualification.

Consumers must hold access to the register or record, state a genuine purpose, keep only what their records require, treat `indeterminate` and missing fields as unresolved, and act on change events or the change feed. A service acting for a person gets no more than both may access.

Party also publishes server-side projections of these operations in the shapes consuming artefacts declare, so hosts write no adapters. A projection adds no authority, data or HTTP route.

The party-reference interface supports Qualification as a protected purpose in addition to the existing Subscription-facing facet. A bounded getPartyReference read binds exact party reference, optional asOf, purpose and actual permitted scope. Return party reference, party kind (person or organisation), source standing, current indicator and permitted qualified value references; no raw personal fields, identity inference or awarding authority. Use the native getParty operation and existing access rules; representation, where relevant, is a separate checkRepresentation finding, never an IAM grant. Preserve the existing Subscription facet and its legal scope.

For this protected source projection, the caller is authenticated by the selected IAM port, and the owner verifies the actual source scope, subject, declared purpose and field-level sharing grant. The source reference preserves owner, resource type, ID, actual installation/tenant/group scope (where applicable) and opaque native revision; never fabricate a group or translate revisions by guessing. A complete response carries exact value and source revision, actual scope, observedAt, asOf and freshUntil; partial/stale responses carry limitations and no positive current inference; concealed, denied, unavailable and unknown carry a safe code and correlation ID only. Historical or superseded facts are not current proof. A changed source revision invalidates reliance and requires an authorised reread. No consumer store access or reverse dependency.

### 3.2 Typed operations and HTTP mapping

Base path `/api/party/v1`. Permissions omit the `party.` prefix. Every command takes an idempotency key; changes to existing records also take the expected revision (`If-Match`). Lists take register, cursor and limit, use stable ID tie-breaks, return no unauthorised counts and expire cursors after 15 minutes. Commands return a receipt and the permitted resulting revision.

| Typed operation | HTTP method and path | Permission | Input → result |
|---|---|---|---|
| listRegisters | GET /registers | records:view | Caller → accessible registers |
| searchParties | POST /parties/search | records:view | Register(s), text, identifier, postcode, kind, status, qualification, sort name or updated → page. Identifier search is exact; a restricted identifier also needs restricted-details:view. POST keeps personal terms out of URLs |
| registerParty | POST /parties | records:create | §2.2 → party, duplicate review indicator, candidates only if viewable |
| discardParty | DELETE /parties/:id | records:create | Creator, undisclosed, within 24 hours → discarded |
| getParty | GET /parties/:id | records:view | ID, asOf, knownAt → permitted record; restricted fields need restricted-details:view |
| getPartyHistory | GET /parties/:id/history | records:view | Page of revisions, sources and reasons |
| resolveParties | POST /references/resolve | snapshots:view | ≤200 refs → current ID, display name, kind, status, or unavailable without distinguishing unknown from forbidden |
| getSnapshot | POST /parties/:id/snapshot | snapshots:view | §3.1 |
| changeAssertions | POST /parties/:id/assertions | records:change | Add, succeed, end or correct up to 50 assertions atomically → revision |
| setStatus | POST /parties/:id/status | records:close | active, inactive, closed or reversal; reason |
| bulkSetStatus | POST /parties/status | records:close | ≤100 items → independent per-item receipts |
| transferParty | POST /parties/:id/transfer | records:transfer on both | Target register, reason |
| addEvidence | POST /parties/:id/evidence | records:change | Assertion IDs and source reference → evidence; does not itself qualify |
| qualifyAssertion | POST /assertions/:id/qualification | assertions:qualify | Evidence, outcome, reason |
| disputeAssertion | POST /assertions/:id/dispute | records:change or self:change | Reason, evidence reference |
| resolveDispute | POST /assertions/:id/resolution | assertions:qualify | Uphold, correct or withdraw |
| listMandates | GET /parties/:id/mandates | representations:view | Filters → mandates given and held |
| recordMandate | POST /parties/:id/mandates | representations:manage | §2.5 → declared mandate |
| endMandate | POST /mandates/:id/end | representations:manage | Effective time, reason |
| checkRepresentation | POST /representation/check | representations:view | §2.5 → result, reasons, mandate and evidence revisions |
| changeRelationship | POST /parties/:id/relationships | records:change | Add or end |
| listReviewItems | GET /reviews | records:view | Kind, state, assignee → items the caller may resolve or view |
| assignReviewItem, dismissReviewItem | POST /reviews/:id/assign; POST /reviews/:id/dismiss | duplicates:review for duplicates; assertions:qualify otherwise | Assignee or reason |
| proposeMerge | POST /merges | merges:propose | Survivor, retired, reason → case with impact |
| getMerge | GET /merges/:id | records:view | Case and impact |
| decideMerge | POST /merges/:id/decision | merges:approve | Approve and apply, or reject |
| cancelMerge | POST /merges/:id/cancel | merges:propose | Unapplied case |
| proposeSplit | POST /merges/:id/split | merges:propose | Allocation → new case decided by decideMerge |
| inviteLink, proposeLink | POST /parties/:id/links | links:manage | Contact assertion, or target and evidence |
| acceptLink | POST /links/accept | Authenticated invited subject or verified group or tenant owner | Invitation or link ID → accepted |
| decideLink | POST /links/:id/decision | links:manage | Confirm or reject |
| revokeLink | POST /links/:id/revoke | links:manage or self:change | Reason |
| listMyRecords, getMyRecord | GET /me/records; GET /me/records/:id | self:view | Own linked records, self projection |
| proposeMyChange, withdrawMyChange | POST /me/records/:id/proposals; POST /me/proposals/:id/withdraw | self:change | Proposal |
| decideProposal | POST /proposals/:id/decision | records:change | Accept whole or part, or reject with reason |
| lookupRegistry | POST /registry/lookup | records:create or records:change | Source and query → candidates |
| applyObservation, bindSource, unbindSource | POST /parties/:id/observations; POST /parties/:id/bindings; DELETE /bindings/:id | sources:manage | Source selection, authority fields |
| refreshParty | POST /parties/:id/refresh | records:change | → observation and differences |
| validateImport | POST /imports | exchange:import | File and mapping → batch |
| commitImport, getImport, cancelImport | POST /imports/:id/commit; GET /imports/:id; POST /imports/:id/cancel | exchange:import | Digest → job, rows |
| exportParties | POST /exports | exchange:export | Register, filter, fields, format → page |
| exportSubjectData | POST /parties/:id/subject-export | rights:manage, or a trusted privacy source | §2.9 → structured subject record |
| applyDisposition, getDisposition | POST /dispositions; GET /dispositions/:id | rights:manage, or a trusted privacy or legal source | §2.9 |
| listChanges | GET /changes | snapshots:view | Register, checkpoint → ordered minimal changes, tombstones and next checkpoint; an expired checkpoint requires resynchronisation |
| getReportSource | POST /reports/source | reports:view | Measures, dimensions, period → aggregates |
| queryDiscoverySource | Server only | snapshots:view | Checkpoint → display names, kind, register, revision and withdrawals for an approved discovery index |
| getOperation | GET /operations/:id | Original caller or operations:view | Receipt |
| listJobs, retryJob, cancelJob | GET /jobs; POST /jobs/:id/retry; POST /jobs/:id/cancel | operations:view; operations:manage | State and control |
| runDueWork | Server only | operations:manage or bound service identity | §2.11 handler |
| getReadiness | GET /health | operations:view | Safe dependency and mode status |
| listMyLinkRequests | GET /me/link-requests | Authenticated invited subject or group or tenant owner | Links awaiting the caller's acceptance |
| getCatalogue | GET /catalogue | Any Party permission | Identifier schemes, purposes and enabled registry sources |

Success is 200, 201 for creation or 202 for jobs. Errors are RFC 9457 problem details through Error Normalisation: 400 or 422 invalid, 401, 403, 404 for missing or concealed resources, 409 conflict, 413, 429 and 503. No route bypasses a typed operation's validation, authority or approval. Responses containing party data are `Cache-Control: no-store`.

### 3.3 Events

`party-events` publishes `PartyRegistered`, `PartyAssertionChanged`, `PartyRepresentationChanged`, `PartyLinkChanged`, `PartyMergedOrSplit`, `PartyTransferred`, `PartyStatusChanged`, `PartyRestricted` and `PartyErased`, version 1. Each carries event ID, installation, tenant, register, party ID, revision, per-party sequence, effective and recorded times, correlation and causation, changed categories and, for merge or transfer, the other ID or register. It carries no names, identifiers, contacts or evidence.

Events commit with the change and are delivered at least once through Message Queue. Consumers deduplicate by event ID, detect sequence gaps, and re-read through authorised queries. `listChanges` supports replay and hosts without a broker. Party consumes Identity principal, group and tenant lifecycle changes, Verification finding changes and rights instructions as authenticated inputs through its ports; it rechecks the source and treats a duplicate or out-of-order input as harmless.

### 3.4 Errors

`party-errors` is an Error Normalisation schema 1 catalogue with source `party`, revision `1`; each `inputCode` equals `code` and its message key is `party.error.<code>`. Unknown or malformed failures use the library's unclassified fallback. Severity is `warning` unless noted.

| Code | Category, retry | Meaning and recovery |
|---|---|---|
| `INVALID_INPUT` | invalid, no | Shape, field or limit breach; correct the safe field |
| `IDENTIFIER_INVALID` | invalid, no | Scheme, jurisdiction or check-digit rule failed |
| `DATA_NOT_PERMITTED` | invalid, no | Refused or disabled data category or register type |
| `AUTHENTICATION_REQUIRED` | unauthenticated, conditional | Sign in or provide required assurance |
| `ACCESS_DENIED` | forbidden, no | Known target, action not permitted |
| `PARTY_NOT_FOUND` | not_found, no | Missing, erased to this caller or concealed |
| `REVISION_CONFLICT` | conflict, conditional | Re-read and reapply |
| `IDEMPOTENCY_CONFLICT` | conflict, no | Key reused with different input |
| `STATE_CONFLICT` | conflict, no | Operation not allowed in current state |
| `DUPLICATE_REVIEW_REQUIRED` | conflict, conditional | Verified unique identifier or merge condition needs review |
| `APPROVAL_REQUIRED` | forbidden, conditional | A different authorised person must decide |
| `RECORD_RESTRICTED` | forbidden, no | Restriction or hold prevents the action |
| `INVITATION_INVALID` | invalid, no | Unknown, expired, used or wrong recipient, without distinguishing |
| `LIMIT_EXCEEDED` | throttled, conditional | Reduce or retry later |
| `SOURCE_UNAVAILABLE` | unavailable, conditional | External registry or finding source cannot answer |
| `DEPENDENCY_UNAVAILABLE` | unavailable, conditional | Identity, access, time, audit, settings or storage cannot be confirmed |
| `OUTCOME_UNKNOWN` | unavailable, conditional | Read the receipt before acting again |
| `INTEGRITY_FAILURE` | internal, no, critical | Stored data or digest inconsistent; affected action held for operator |

Public errors never contain values, other parties' identifiers, register names or provider text. Outcome is stated only when known.

## 4. Roles, permissions and data protection

### 4.1 Permissions

Party declares these to Authorisation. Resource scope is a register, or a single record where granted. Roles are assigned through Authorisation; Party hard-codes none. Suggested bundles are officer (view, create, change), reviewer (qualify, duplicates, merges, representation), rights officer and operator.

| Permission | Purpose | Risk; delegable by register owner |
|---|---|---|
| `party.records:view` | Search and read records and history | medium; yes |
| `party.records:create` | Register and discard own error | medium; yes |
| `party.records:change` | Change assertions, evidence, disputes, proposals, refresh | medium; yes |
| `party.records:close` | Change record status | high; yes |
| `party.records:transfer` | Move between registers | high; yes |
| `party.restricted-details:view` | Restricted identifiers and residential addresses | high; yes |
| `party.snapshots:view` | Purpose-limited consumer reads | medium; yes |
| `party.representations:view` | Read and check mandates | medium; yes |
| `party.representations:manage` | Record and end mandates | high; yes |
| `party.assertions:qualify` | Qualify and resolve disputes | high; yes |
| `party.duplicates:review` | Dismiss candidates and manage their queue | medium; yes |
| `party.merges:propose` | Propose merge or split | medium; yes |
| `party.merges:approve` | Apply merge or split | high; yes |
| `party.links:manage` | Invite, confirm and revoke links | high; yes |
| `party.sources:manage` | Registry observations and bindings | high; yes |
| `party.exchange:import` | Import | high; yes |
| `party.exchange:export` | Export | high; yes |
| `party.rights:manage` | Restrict, erase and hold | high; yes |
| `party.reports:view` | Aggregate reports | medium; yes |
| `party.operations:view` | Readiness, jobs and receipts | medium; no |
| `party.operations:manage` | Control jobs and due work | high; no |
| `party.self:view` | Own linked record | low; self only |
| `party.self:change` | Own proposals, disputes and link revocation | medium; self only |

Editing a restricted value needs both `records:change` and `restricted-details:view`. Export includes restricted fields only with both. Operations permissions expose no record content.

### 4.2 Enforcement

Every operation establishes caller, installation, tenant, register and current resource facts, then asks Authorisation for the exact action; list and search obtain the permitted register and record scope from Authorisation before querying, so results, pages, facets and timing do not expose excluded records. Party supplies resource descriptors (register, status, revision, linked-subject where relevant) and rechecks at execution, at each job effect and at each page. A supplied tenant, group or party ID is never authority.

High-risk actions use Authorisation's AAL2 requirement; export, merge approval, subject export, erasure, link confirmation and mandate changes also require authentication within 900 seconds. Unknown identity, standing, access, restriction or time fails closed. Departure or revocation takes effect on the next request and stops pending jobs; records stay with the register, not their creator. Break-glass access follows ADR-0007 and grants nothing by itself. Cross-tenant operations are Not Applicable; a support officer needs their own scoped, time-limited grant.

Party's approval rules (§2.6, §2.7) are its own invariants. Where a governed policy also requires a procedure for a Party action (ADR-0018), execution waits for confirmed completion from Workflow and rechecks authority and revision; an unknown requirement holds the action. Commercial entitlement is Not Applicable.

### 4.3 Security and privacy

| Risk | Required control |
|---|---|
| Enumeration and existence disclosure | Scoped queries, indistinguishable concealment, rate limits, no unauthorised counts or duplicate signals |
| Cross-register or tenant correlation | Register-scoped keys and digests, no global matching |
| Impersonation through records, links or mandates | Declared by default, independent confirmation, no matching by name or email, no privilege from links or merge |
| Bulk extraction | Purpose-limited snapshots, batch and export limits, high-risk export, audit and alerts |
| Injection and hostile files | Strict schemas, plain-text rendering, CSV formula neutralisation, bounded parsing, no archive or macro formats |
| Registry and callback abuse | Approved Integrations connections only; no user-supplied URLs are fetched; untrusted responses validated |
| Secret and sensitive-data exposure | TLS, encryption at rest and field encryption for restricted values through Cryptographic, host-managed keys supporting rotation (ADR-0020); no secrets in settings, events, errors or logs |

Party is used under the register owner's lawful purpose; recording someone establishes no consent. Minimise fields, record provenance and purpose, and support access, rectification, objection, restriction, erasure and portability through §2.9, §2.8 and self-service. Apply UK GDPR and the Data Protection Act 2018, as amended including by the Data (Use and Access) Act 2025, and other law qualified by Legal Compliance. Controller responsibilities, lawful basis, notices and retention schedules remain with the deploying organisation; Party makes no compliance claim. Apply OWASP ASVS 5.0.0 Level 2, with Level 3 controls for restricted data, export and representation.

### 4.4 Audit and logging

Each committed change produces a source outbox assertion for Audit: actor, service and delegation, register, party, revision, action, outcome, reason code, correlation and changed categories, never values. Types are `party.record.registered`, `.changed`, `.status-changed`, `.transferred`, `.discarded`; `party.assertion.qualified`, `.disputed`, `.resolved`; `party.mandate.recorded`, `.ended`; `party.merge.proposed`, `.decided`, `.split`; `party.link.invited`, `.accepted`, `.decided`, `.revoked`; `party.source.changed`; `party.data.imported`; `party.disposition.applied`; `party.job.controlled`. Disclosures also audited are `party.data.exported`, `party.subject.exported`, `party.restricted.viewed` and `party.representation.checked`; denied high-risk attempts are `party.access.denied`. Export, subject export, restricted disclosure, merge, link confirmation and erasure require Audit custody of intent before the effect or release; other changes commit with their outbox and report evidence pending until Audit confirms. Audit failure never invents success or repeats a source effect.

Logging receives `party.log.dependency_failed`, `source_failed`, `job_failed`, `outbox_delayed`, `outcome_reconciled`, `limit_reached`, `integrity_failed` and `configuration_invalid`, with code, severity, operation, duration, opaque correlation and safe counts. It receives no names, identifiers, addresses, contacts, search terms, file rows or tokens. Logging failure does not change outcomes; drop or bounded-buffer and count losses. Reading audit or log records uses those owners' permissions.

## 5. Dependencies and composition

| Dependency | Public contract | Applicability and behaviour when unavailable |
|---|---|---|
| Identity | standing-query | Required: principal standing. Refuse affected action |
| Identity | governance-facts | Optional: group and tenant links; unavailable otherwise |
| Identity | directory-query | Required: group and tenant facts (register owner, tenant and state) and register names. Refuse affected action |
| Authentication | authentication-assertion | Required: caller and assurance. Refuse |
| Authentication | service-authentication | Optional: remote consumers and unattended work; otherwise neither |
| Authorisation | access-decision, access-scope-query | Required: decisions and permitted scope. Fail closed |
| Clock | current-time, temporal-validation | Required: §2.11 |
| UUID Generator | generate-uuid, validate-uuid | Required |
| Configuration | setting-declaration, effective-settings | Required. Use a last confirmed restrictive value only while Configuration declares it valid; otherwise refuse dependent actions |
| Error Normalisation | normalise-error | Required safe projection; generic fallback |
| Cryptographic | content-digests, authenticated-encryption | Required: digests and restricted values; never store unprotected |
| Audit | evidence-intake | Required: §4.4 |
| UI, Theme Manager | component-library, effective-theme | Optional: required only by the presentation entry; headless use is unaffected |
| Logging | diagnostic-intake | Optional: host diagnostic sink otherwise |
| Privacy | disclosure-constraint, retention-coordination | Optional where no constraint applies; a required unknown constraint holds disclosure or disposal |
| Legal Compliance | qualified-constraint, hold-instruction | As above |
| Verification | qualified-finding | Optional: evaluation and status of an existing finding; without it, no `verified` qualification from findings and review remains |
| Integrations | connection-management, provider-operation | Optional: registry lookup and refresh |
| Notifications | notice-intake | Optional: without it, no notices; review queues remain |
| Workflow | approval-outcome, procedure-requirement-evidence | Optional: only where a governed procedure applies; hold that action if completion cannot be confirmed |
| Message Queue | message-handoff | Optional: outbox retained; consumers use listChanges |
| Scheduler | schedule-registration, occurrence-dispatch | Optional: expiry stays correct on read; operator runs due work |

Profile, Order, Invoice, Billing, Employment, Subscription, Membership and other consumers call Party or receive host-supplied facts; Party requires none of them. Help, Search, Reporting and Organisation Console consume contributions. Verification receives Party facts as supplied data and is never called while waiting on Party. Required dependencies are acyclic.

The host supplies a scoped PostgreSQL-compatible connection with separate migration and runtime authority, encryption key references and backup under the infrastructure catalogue. Party owns its schema, migrations and outbox. It needs no other store. Invitations additionally need a host-supplied transactional message provider; without one there are none, and evidence linking remains.

### 5.1 Configuration

Declare under `party.` through Configuration, writing each setting below in Configuration's key form (`personalRegisters.enabled` is declared as `party.personal-registers-enabled`). Precedence is register, tenant, installation, default. The installation sets any value it is scoped for; for a setting marked †, a tenant or register may only make the inherited value stricter. Changes apply prospectively with an effective revision and never rewrite history. Invalid values are rejected. Configuration manages approval and history; Party exposes no separate settings store and holds no secrets there.

| Setting | Type and default | Scope and constraint |
|---|---|---|
| `personalRegisters.enabled` † | boolean, false | installation, tenant; disabling makes existing ones read and export only |
| `personRecords.enabled` † | boolean, true | installation, tenant, register; false refuses new person parties |
| `restrictedIdentifiers.enabled` † | boolean, false | installation, tenant, register |
| `contactData.enabled` † | boolean, true | installation, tenant, register |
| `review.independent` † | boolean, false | tenant, register |
| `review.freshnessDays` † | integer 30–1825, 365 | installation, tenant, register; lower is stricter |
| `duplicates.possibleEnabled` | boolean, true | tenant, register; strong detection cannot be disabled |
| `merge.independentApproval` † | boolean, true | tenant, register |
| `lookup.enabledSources` † | list of declared source codes, empty | installation, tenant |
| `lookup.refreshDays` | integer 1–365, 90 | tenant, register |
| `retention.inactivityReviewMonths` | integer 6–120, 24 | tenant, register |
| `register.purposeStatement` | text ≤500, absent | register; shown to linked people |
| `register.privacyContact` | text ≤254, absent | register; published contact for linked people, not a secret |

Scope, field and authority rules in this specification are not configurable. Management uses `configuration` permissions. A missing value takes the default; a setting that cannot be read or is invalid follows the Configuration dependency rule above.

### 5.2 Composition, lifecycle and operations

One documented composition operation accepts ports and the host authority, registers permissions, settings, purposes, identifier schemes, errors, messages, help, events, task handlers and optional presentation, and returns typed operations and readiness. A second Nuxt layer entry adds routes and components. The core is framework-independent TypeScript (ADR-0019) and meets ADR-0012's integration ceiling. Extension is limited to declared identifier schemes, narrower purposes, registry adapters and presentation slots.

Startup validates resources, migrations, contract versions and keys, then reports readiness separately for reads, writes, links, lookup, import and relay. Incompatible schema blocks writes. Shutdown stops admission, settles or releases leases and leaves durable work resumable. Maintenance permits safe reads only. Metrics are request rate, latency and errors by operation, job and outbox age, open review count, source health and limit refusals, with no party or tenant-identifying labels beyond authorised operator views.

Report measures are party counts by kind, status and qualification; stale and disputed assertions; open reviews and their age; merges; expiring mandates; and import results, by register and day, week or month. They are computed from authoritative records at a stated as-of time, scoped to registers the caller may report on; cells that would disclose a single person to a caller without record access are suppressed. Native summaries need no Reporting; Reporting consumes `party-report-source`. Search is optional and receives only `display` projections with register access facts and withdrawals; native search remains authoritative.

Public contracts and the export format are versioned. Additive fields are compatible; changed meaning needs a new major version with migration guidance and a deprecation period. Event consumers ignore unknown fields. Migrations are resumable and preserve IDs, aliases, history, receipts and outbox order. Existing approved interface identifiers remain.

### Quality cooperation

Supply the purpose-bound party reference/status, authorised representation or relationship evidence where applicable through existing party-reference and representation reads; no identity duplication, broad grant or public disclosure. The canonical minimum exchange shape, source mapping, failure semantics and independent acceptance obligations are in [Quality — qualified cross-owner exchange](../quality/capability-record.md#qualified-cross-owner-exchange-compatibility-1). This is conditional information exchange under the existing ownership and public interface families, not a required runtime dependency, new permission or change to an existing consumer contract.

## 6. Presentation, help and internationalisation

### 6.1 Presentation

The optional presentation uses the shared workspace, UI components and Theme Manager, is placed through the host sidebar and can be disabled without affecting the core. It uses only §3 operations. Controls reflect permission but the server decides.

| Screen and route | Content and actions | Operations |
|---|---|---|
| Parties `/parties` | Register selector, search, filters, sortable table (name, kind, status, lowest qualification, updated), bulk status | listRegisters, searchParties, bulkSetStatus |
| New party `/parties/new` | Kind, names, optional details, registry lookup; duplicate notice | registerParty, lookupRegistry, applyObservation |
| Overview `/parties/:id` | Summary, assertions with qualification and dates; edit, dispute, evidence, status, transfer, discard, refresh, as-of view, history, rights actions | getParty, changeAssertions, addEvidence, qualifyAssertion, disputeAssertion, resolveDispute, setStatus, transferParty, discardParty, refreshParty, bindSource, unbindSource, getPartyHistory, exportSubjectData, applyDisposition, getDisposition |
| Representation tab | Mandates given and held, relationships, record or end, check authority | listMandates, recordMandate, endMandate, checkRepresentation, changeRelationship |
| Account tab | Link state, invite, confirm, revoke | inviteLink, proposeLink, decideLink, revokeLink |
| Reviews `/parties/reviews` | Queue by kind; side-by-side comparison, merge impact, proposals, source differences | listReviewItems, assignReviewItem, dismissReviewItem, proposeMerge, getMerge, decideMerge, cancelMerge, proposeSplit, decideProposal |
| Import and export `/parties/exchange` | Upload, mapping, dry-run results, commit, progress; export fields and format | validateImport, commitImport, getImport, cancelImport, exportParties |
| My details `/account/party-records` | Linked records, proposals, dispute, revoke; accept invitation at `/account/party-links/accept` | listMyRecords, getMyRecord, proposeMyChange, withdrawMyChange, disputeAssertion, revokeLink, acceptLink |
| Operations `/admin/parties` | Readiness, jobs, receipts, summary | getReadiness, listJobs, retryJob, cancelJob, runDueWork, getOperation, getReportSource |

Embeddable components are `PartyPicker` (authorised search, inactive hidden, create when permitted, returns a PartyRef), `PartySummary` (resolved reference with status, including merged, erased and unavailable) and `RepresentationStatus` (the three results with reasons). Consumers thus need no party screens of their own. `getSnapshot`, `listChanges` and `queryDiscoverySource` are deliberately headless; `resolveParties` serves `PartySummary`.

Every screen has loading, empty, no-match, unavailable, denied, success and failure states. Preserve entered data after recoverable errors, show conflicts with current values, report bulk and import results per item, and show pending or unknown outcomes with a receipt. Merge, split, transfer, closure, erasure, export and revocation require a confirmation naming the consequences.

Meet WCAG 2.2 AA: full keyboard and touch operation, visible focus and logical order, labelled fields with programmatic errors and summary, status and qualification in text not colour alone, announced asynchronous results, accessible comparison and picker combobox behaviour, reflow to 320 CSS pixels and reduced motion. Clear all record state when register, tenant or account changes; keep personal data out of URLs, titles and client persistence.

### 6.2 Help

Party owns versioned help contributed to Help, with stable topics `party.registers`, `party.records`, `party.identifiers`, `party.qualification`, `party.representation`, `party.duplicates`, `party.merge-split`, `party.linking`, `party.my-details`, `party.rights`, `party.exchange`, `party.lookup` and `party.operations`. Each screen, state and error family has contextual guidance, visible only to its permitted audience, matching the release. It explains that qualification is not certainty, representation is not permission and a link is not access. The root `CONTRACT.md` and developer documentation cover composition, ports, operations, purposes, events, errors, limits, storage and recovery; `STORAGE-REGISTER.md` lists all stores.

### 6.3 Internationalisation and localisation

All interface, help, error, confirmation and accessibility text uses the `party` namespace with complete `en-GB` source and validated BCP 47 variants, plural forms and typed parameters (counts, dates, bounded authorised names). Fall back through approved locale matching to `en-GB`; never show raw keys. Format dates, times, numbers and money through Clock and the host's locale settings.

Party data is not translated. Keep names, addresses and legal forms in their recorded language and script, allow transliterations as additional names, make no assumption of given and family name order, apply bidirectional isolation, format addresses by country and search without regard to case or common diacritics while preserving the original. Country, legal-form and scheme labels are localised. Localisation workflow is optional and not a runtime dependency.

## 7. Acceptance criteria

| Gate | Outcome | Acceptance condition |
|---|---|---|
| G2 | Complete implementation (§1–6) | Every operation, route, permission, screen, component, setting, event, error, audit and log code, handler, help topic and message is implemented and mapped to verification, with migrations, root contract and storage register; no placeholder or fixture-only path |
| G3 | Independent use | A minimal consumer using only `CONTRACT.md` composes Party within the ADR-0012 ceiling and, headless and with every optional dependency absent, registers an accountless person and organisation, qualifies by review, records and checks representation, takes a snapshot and reads changes |
| G3 | Isolation (PTY-01) | Negative tests across two tenants, sibling, parent and child groups and a personal register show no disclosure or effect through typed calls, HTTP, search, cursors, duplicates, batch resolution, events, reports, discovery, errors or timing-independent response differences; identical people are not correlated |
| G3 | Authority (§4) | Every protected operation refuses missing permission, stale assurance, wrong register, forged context and revoked access, including direct HTTP calls and queued jobs; unknown dependencies fail closed |
| G3 | Assertions and qualification (PTY-02–04) | Succession, correction, bitemporal reads, check digits, refused data categories, dispute, expiry and contradiction behave as specified; a changed value never inherits qualification |
| G3 | Representation (PTY-05) | All three results are demonstrated, including limits, joint actors, sub-delegation, staleness and ceased parties |
| G3 | Duplicates and merge (PTY-06) | No candidate leaks; concurrent verification and merge preserve invariants; aliases resolve; split restores origin; no account or representative gains access |
| G3 | Linking and self-service (PTY-07) | Wrong, reused and expired invitations fail; revocation is immediate; self views contain only the permitted projection |
| G3 | Exchange and sources (PTY-08) | Dry run matches commit, retries create no duplicates, hostile CSV is inert, conflicting or unavailable registries never overwrite or invent data |
| G3 | Rights (PTY-09) | Restriction, hold, partial and complete erasure and restored backups give truthful receipts and no resurrected data |
| G3 | Reliability and performance (PTY-10, §2.12) | Lost responses, duplicate delivery, interrupted jobs, Audit and Logging failure and restore meet §2.11; the stated workload meets latency and recovery targets on real providers |
| G3 | Presentation (§6) | Every journey in §6.1 works with keyboard and assistive technology in supported layouts, including failure states and right-to-left content; owner visual approval |
| G4 | Integrated journeys | With real IAM, Audit, Help and selected providers: a guest order creates one party and an invoice freezes its snapshot through later correction, merge and erasure; a representative accepts and then loses authority; a supplier is imported, checked against a registry, merged, split and exported; a linked person corrects their record; a departed officer loses access |
| G4 | Composition integrity | Both directions of the operation, route, permission, screen, responsibility and dependency mappings are verified; consumers hold references and snapshots without private access or duplicate party registers |
