# Assessment consumer contract

> **In short:** one typed TypeScript service, with optional Nuxt HTTP routes and screens, that governs assessment instruments, controls their delivery and holds authoritative assessment results.

| Item | Status |
|---|---|
| Contract | `1.0.0-target`: a target contract stating intended public behaviour |
| Implementation | None: no package code exists |
| Release | None |
| Verification | None: no behaviour has been verified |
| Capability compatibility | `AssessmentService` 1 (declared, not yet provided) |

Everything a consumer needs is in this document: how to compose the capability, what to supply, what it guarantees, how it fails, and what a test double must reproduce. The words *must*, *never* and *only* are requirements on an implementation or, where stated, on a consumer.

Assessment owns question banks, items, instrument revisions, rubrics, outcome mappings, eligibility, attempts, delivered papers, responses and observations, adjustments, integrity incidents, marking, moderation, result revisions, appeals, reassessments and the local admissibility of external grades. It does not own curriculum, enrolment, attendance, competence or course completion, qualification awards, credentials, identity or access grants, governed policy custody, approval procedures, file bytes, safety screening, notifications, search, reporting or evidence custody. **A pass is neither course completion nor an award.**

## Install

| Entry | Holds |
|---|---|
| `@nuxt-layers/assessment` | `createAssessment`, `migrateAssessment`, all public types, `assessmentErrorCatalogue`, `assessmentSettingDeclarations`, `assessmentPolicyDefinitions`, `assessmentPermissions`, `assessmentFileContentTypes`. Framework independent. |
| `@nuxt-layers/assessment/nuxt` | Optional Nuxt layer: HTTP routes, screens, help and message resources |
| `@nuxt-layers/assessment/nuxt/server` | `provideAssessment`, the Nuxt composition call |
| `@nuxt-layers/assessment/testing` | Test substitutes for host ports; refused outside tests |

Nothing else is importable. Do not import source files or read the `assessment` database schema.

```bash
pnpm add github:nuxt-layers/assessment
```

Framework-independent composition:

```ts
import { createAssessment, migrateAssessment } from '@nuxt-layers/assessment'

await migrateAssessment({ pool: migrationPool })          // migration role, before start
const assessment = createAssessment({
  installationId, pool,                                    // runtime role
  clock, timeAssurance, newId, digest,
  decide, configuration, policy, audit, diagnostics, privacy, screening,
})
const readiness = await assessment.ready()
```

Nuxt composition:

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/ui', '@nuxt-layers/assessment/nuxt'] })
// server/plugins/assessment.ts
import { provideAssessment } from '@nuxt-layers/assessment/nuxt/server'
export default defineNitroPlugin(() => provideAssessment({ ...hostPorts, resolveCaller }))
```

`createAssessment` performs no input or output until `ready()` or an operation is called. Each composition must stay within 50 lines of capability-specific host code.

```ts
interface Assessment {
  ready(): Promise<Readiness>
  operations: AssessmentOperations                 // every operation below
  tasks: readonly { name: string; every: string; run(signal: AbortSignal): Promise<TaskReport> }[]
  relay(publish: (event: AssessmentEvent, signal?: AbortSignal) => Promise<{ accepted: boolean }>,
        options?: { limit?: number; signal?: AbortSignal }): Promise<{ published: number; remaining: number }>
  receiveUpstreamChange(change: UpstreamChange): Promise<Outcome<Receipt>>
  close(): Promise<void>                           // stop admission, checkpoint work, release connections
}
type AssessmentOperations = {          // one member per row of the operation tables, same name
  [name: string]: (call: Call, input: never) => Promise<Outcome<unknown>>   // exact I and R: see tables
}
interface Readiness {
  state: 'ready' | 'degraded' | 'unavailable'
  modes: readonly Mode[]                           // modes that can admit work now
  dependencies: readonly { name: string; state: 'ready' | 'degraded' | 'unavailable' | 'not-configured' }[]
}
interface TaskReport { processed: number; held: number; failed: number; remaining: number }
type Mode = 'standalone' | 'linked' | 'file' | 'external' | 'gui'
```

## Settings

No environment variables and no secrets of its own. Operational settings are declared in `assessmentSettingDeclarations` (owner `assessment`, version 1, each with a schema, default and validator) and read through the configuration port. Installation defaults may be overridden by a tenant and, where shown, an organisation or group. A candidate can never override. A mandatory value that is invalid or unavailable blocks the affected action; it is never replaced by the default.

| Key | Default | Range and effect |
|---|---|---|
| `assessment.enabled-modes` | `['standalone']` | Any of `standalone`, `linked`, `file`, `external`, `gui`; a mode also needs its ports. Change needs `assessment.settings:manage` |
| `assessment.max-items` | 100 | 1–200 per paper; applies at publication |
| `assessment.max-pool-items` | 1000 | 1–5000 |
| `assessment.max-text-bytes` | 65536 | 1–65536 UTF-8 bytes per text field or response |
| `assessment.max-file-bytes` | 26214400 | 1 byte–104857600; a lower provider cap wins |
| `assessment.max-files` | 5 | 0–10 per item response |
| `assessment.max-active-per-entitlement` | 1 | 1–5 |
| `assessment.max-attempts` | 1 | 1–100; an instrument may only tighten it |
| `assessment.max-duration-minutes` | 480 | 1–1440 |
| `assessment.default-appeal-days` | 14 | 0–90; 0 only where lawful |
| `assessment.max-grace-minutes` | 0 | 0–60 |
| `assessment.external-freshness-hours` | 24 | 1–720; issuer or risk may shorten it |
| `assessment.min-report-cell` | 10 | 5–100; privacy rules may raise it |
| `assessment.recent-assurance-minutes` | 5 | 1–5; a stricter access or security rule wins |
| `assessment.retention-schedule` | `[]` | List of `{ recordClass, trigger, durationDays, purpose, jurisdiction, onExpiry }`. Empty means not approved |
| `assessment.rate-limit` | 120 | 10–600 requests per actor per minute |
| `assessment.max-concurrent-work` | 8 | 1–64; per tenant and installation |
| `assessment.default-locale` | `en-GB` | BCP 47 tag |
| `assessment.enabled-locales` | `['en-GB']` | Approved interface and paper locales |

Settings are tenant-level except `max-attempts`, `max-duration-minutes`, `default-appeal-days`, `default-locale` and `enabled-locales`, which also accept group overrides.

**Retention.** `recordClass` is one of `paper`, `draft`, `evidence`, `result`, `appeal`, `external-snapshot`, `transfer`. Until a class has an approved entry, operations that would create records of that class fail with `assessment.policy-unavailable`. Recommended entries, which still need approval: unsubmitted drafts 30 days after expiry or cancellation; rejected staged files 7 days. Durations for results, evidence and appeals have no default. Retention starts at the later of closure, finality and the last appeal. A hold overrides disposal. Idempotency receipts are kept at least 30 days and until reconciled.

**Governed policy** is not a setting. `assessmentPolicyDefinitions` declares the facts and rules Assessment asks the policy port to hold and evaluate: entitlement and attempt count; scores, thresholds and bands; aids, timing, lateness, cancellation and expiry; blind marking, assessor qualification and conflict, single or double marking, tolerance, moderation sample (percentage 0–100 with a minimum case count) and reconciliation; adjustments and special consideration; release, feedback and finality; appeal admission and reliance; external issuer scope, freshness and equivalence; licence, disclosure and disposition. Defaults: no late acceptance, single marking, no moderation unless required, manual release, provisional until a 14-day appeal window closes, no external reliance until approved, latest admissible final result.

Precedence: security invariants and legal obligations, then applicable domain policy, then settings. An instrument revision pins the policy revisions in force at publication; current security, revocation, legal holds and disclosure rules always apply in addition.

## Host passes

Required unless marked. Ports receive only server-established values; a port that throws, times out or returns a malformed answer is treated as *unknown*, and unknown never permits. Every port call carries an `AbortSignal` with a bounded deadline.

| Option | Shape | Guarantee Assessment needs |
|---|---|---|
| `installationId` | `string` (UUID) | Stable for the life of the data |
| `pool` | `pg`-compatible pool, PostgreSQL 18, runtime role | Assessment owns schema `assessment`; `migrateAssessment` takes a separate migration-role pool |
| `clock` | `{ now(): string }` | UTC instant. No system-clock fallback |
| `timeAssurance` | `() => Promise<{ status: 'sufficient' \| 'insufficient' \| 'unknown'; reference?: string }>` | Independent assurance of the clock. Anything but `sufficient` holds timing-sensitive operations with `assessment.time-unavailable` |
| `newId` | `() => string` | Unique lower-case UUID |
| `digest` | `(bytes: Uint8Array) => Promise<{ profile: 'sha256-v1'; hex: string }>` | 64 lower-case hexadecimal characters |
| `resolveCaller` (Nuxt only) | `(event) => Promise<Caller \| null>` | Authenticated identity, tenant and assurance. Never built from request payload |
| `decide` | `(caller, action, resource) => Promise<{ allowed: boolean; reason: string }>` | Current authority, failing closed |
| `configuration` | `{ read(q): Promise<{ values, revisions }>; requestChange(c): Promise<{ state: 'applied' \| 'pending' \| 'rejected' \| 'unknown'; revision? }> }` | Effective values with provenance. `q` is `{ tenantId, groupId?, keys }` |
| `policy` | [`PolicyPort`](#policy-port) | Definition custody and evaluation |
| `audit` | `{ submit(assertion, context): Promise<{ status: 'accepted'; evidenceId: string; receivedAt: string } \| { status: 'uncertain' \| 'rejected' }> }` | Durable, integrity-protected custody, idempotent by `sourceEventId` |
| `diagnostics` | `{ log(entry: Diagnostic): void \| Promise<void> }` | Best effort |
| `privacy` | `{ disclosure(q): Promise<{ decision: 'permit' \| 'restrict' \| 'deny' \| 'unknown'; omit?: string[] }>; retention(q): Promise<{ hold: 'held' \| 'clear' \| 'unknown'; reasonRef?: string }> }` | Lawful purpose, disclosure and hold status |
| `screening` | `{ request(m): Promise<{ assessmentRef: string }>; result(assessmentRef): Promise<{ decision: 'eligible' \| 'ineligible' \| 'pending' \| 'unknown'; reason?: string; expiresAt?: string; evidenceRevision?: string }> }` | Safety verdict for an exact digest. Only `eligible` admits |

Conditional ports. Without one, the stated behaviour applies and nothing else changes.

| Option | Needed for | Shape | Without it |
|---|---|---|---|
| `course` | linked mode | `outcomes(ref) => Promise<{ status: 'current' \| 'withdrawn' \| 'unknown'; revision: string; outcomeRefs: ExternalRef[] }>` | Standalone only |
| `enrolment` | linked mode | `standing(q) => Promise<{ status: 'eligible' \| 'ineligible' \| 'unknown'; revision: string; expiresAt?: string }>` | Standalone only |
| `legal` | where law applies | `constraints(q) => Promise<{ status: 'established' \| 'not-applicable' \| 'unknown'; obligations?: string[]; hold?: boolean; revision?: string }>` | Only scopes with established non-applicability; no affected disposal |
| `workflow` | binding procedures | `outcome(q) => Promise<{ status: 'approved' \| 'refused' \| 'pending' \| 'unknown' }>`, where `q` binds procedure reference, action, resource, scope, input digest and policy revision | Actions with a binding procedure are refused |
| `verification` | external mode | `qualify(snapshot, purpose) => Promise<TrustResult>` | Native evidence only |
| `files` | file mode | The `StorageService` returned by `storageFor('assessment', { contentTypes: assessmentFileContentTypes })`, plus `dataRegion: string` | No file items |
| `assets` | media or published content | `admit(ref: AssetRef) => Promise<{ status: 'admitted' \| 'refused' \| 'unknown'; version: string; digest: string }>` | Native text content only |
| `notifications` | notices | `notify({ recipientSubjectId, template, data, deduplicationKey }) => Promise<void>` | Workspace status only |
| `signals` | monitoring | `(health: Health) => void` | `getHealth` only |

The host also runs `tasks` on its one scheduler and drains `relay` into its message transport. Without both, deadlines, scheduled release, event delivery and reconciliation do not progress; readiness reports `degraded`.

### Policy port

```ts
interface PolicyPort {
  register(definitions: readonly PolicyDefinition[]): Promise<{ state: 'registered' | 'refused' | 'unknown' }>
  evaluate(request: PolicyRequest): Promise<PolicyResult>
  simulate(request: PolicyRequest): Promise<PolicyResult>          // no change, no domain effect
  get(policyId: string, context: PortContext): Promise<PolicyRecord | 'not-found' | 'unknown'>
  requestChange(change: PolicyChange, context: PortContext):
    Promise<{ state: 'validated' | 'rejected' | 'pending' | 'activated' | 'unknown'; revision?: string }>
}
interface PortContext { caller: Caller; correlationId: string; signal: AbortSignal }
interface PolicyRequest extends PortContext {
  definitionId: string; action: string; purpose: string
  scope: { tenantId: string; organisationId?: string; groupId: string }
  resource: { type: string; id: string; revision?: number }
  at: string; pinnedRevisions?: string[]; facts: Readonly<Record<string, unknown>>
}
interface PolicyResult {
  outcome: 'applicable' | 'not-applicable' | 'conflict' | 'invalid' | 'unknown'
  revisions: string[]; effective?: { from: string; until?: string }
  rules: Readonly<Record<string, unknown>>; reasons: string[]
  procedure?: { required: boolean; reference?: string }
}
interface PolicyDefinition { id: string; version: number; facts: Readonly<Record<string, unknown>>;
  outcomes: string[]; invariants: string[] }
interface PolicyRecord { id: string; revision: string; scope: PolicyRequest['scope'];
  rules: PolicyResult['rules']; effective: NonNullable<PolicyResult['effective']>; provenance: string }
interface PolicyChange { policyId: string; expectedRevision: string; scope: PolicyRequest['scope'];
  effective: NonNullable<PolicyResult['effective']>; rules: PolicyResult['rules']; purpose: string;
  procedureRef?: string }
```

`conflict`, `invalid` and `unknown` on a mandatory rule hold the action. Confirmed absence (`not-applicable`) differs from `unknown`. Neither side calls back into the other's pending operation.

### Provider contracts and ownership

The ports above are Assessment's statement of what it consumes. Where a provider publishes no matching public contract, the port shape is Assessment's requirement, not the provider's interface, and must be reconciled before that integration is accepted.

| Provider | Supplies (authoritative owner) | Contract position at `1.0.0-target` |
|---|---|---|
| IAM Integration | Caller and access decision | Published contract does not yet offer `resolveCaller` or `decide`. See also [access](#permissions) |
| Clock | Instants and temporal arithmetic (`@nuxt-layers/clock/core`, a package dependency) | Published |
| Configuration | Effective settings | Published; the host binds `read` and `requestChange` to it |
| Error Normalisation | Safe error projection, from `assessmentErrorCatalogue` (package dependency) | Published |
| Storage | File bytes | Published; `files` is a subset of its `StorageService` |
| Audit | Evidence custody | Published intake carries no actor or reason: see [accountability](#accountability-and-diagnostics) |
| Message Queue | Delivery of relayed events | Published; the host binds `relay` |
| Cryptographic | Content digests | Target contract only; `digest` is the consumer view |
| Policy, Logging, Privacy, Content Security, Scheduler | As named by each port | No public contract |
| Course, Enrolment, Legal Compliance, Verification, Media, Workflow, Notifications | As named by each port | No public contract |
| Publisher | Publication query | Published; no Assessment-specific operation agreed |
| Theme Manager, UI | Theme and components (GUI only) | UI published; Theme Manager composition not yet available |
| Search, Reporting, Observability, Localisation, Help, Integrations | Pull or push through Assessment's own surface | No port; see [provided to other artefacts](#provided-to-other-artefacts) |

Initialisation order: providers, then Assessment, then consumers and screens. No provider may require Assessment synchronously.

## Client and server functions

### Calling convention

Every operation is `(call: Call, input: I) => Promise<Outcome<R>>`. Expected failures are returned, never thrown.

```ts
interface Caller {
  tenantId: string
  subjectId: string | null                 // null: anonymous; only public operations
  assurance: { level: 'aal1' | 'aal2'; phishingResistant: boolean; authenticatedAt: string } | null
  actorKind?: 'person' | 'service'; delegationRef?: string
}
interface Call { caller: Caller; correlationId?: string; signal?: AbortSignal }
type Outcome<T> = { ok: true; value: T } | { ok: false; error: AssessmentError }

interface Command<T> {                     // input of every state-changing operation
  idempotencyKey: string                   // 1–128 visible ASCII
  purpose: string                          // 1–256
  procedureRef?: string                    // required where policy binds a procedure
  expectedRevision?: number                // required when changing an existing record
  body: T
}
interface Receipt<R = unknown> {
  operationId: string
  state: 'accepted' | 'committed' | 'rejected' | 'held' | 'uncertain' | 'cancelled'
  certainty: 'certain' | 'uncertain'
  resource?: { type: string; id: string; revision: number }
  evidence: 'not-required' | 'pending' | 'acknowledged'
  reason?: { code: string; messageKey: string }
  result?: R
}
interface Query { groupId?: string; cursor?: string; limit?: number }   // limit 1–100, default 25
interface Page<T> { items: T[]; nextCursor?: string; asOf: string; restricted: boolean }
```

- **Authority** is taken from `caller` and `decide`, never from the body. Server code must pass the caller it resolved; it must never assemble one from request data.
- **Idempotency** is scoped to installation, tenant, subject and operation. The same key with identical input returns the original receipt; changed input fails with `assessment.idempotency-conflict`.
- **Concurrency** is optimistic. A stale `expectedRevision` fails with `assessment.revision-conflict`. Simultaneous start, save, mark, release or correction cannot both succeed; there is no last-write-wins.
- **Atomicity:** state, idempotency receipt, evidence intent and outbox entry commit together or not at all. Work spanning another owner is not a distributed transaction.
- **Timeout and cancellation** never imply rollback. Retry with the same key and input, or query `getOperation`. Aborting `signal` after admission does not cancel committed work.
- **Retry** only when the error says `conditional` (after fixing the cause) or `uncertain` (same key). Never retry a rejected decision unchanged.
- **Queries** filter by exact identifier, status, scope, version, assignment and due, release or recorded date; default order newest first, then identifier. Cursors are opaque, bound to scope, filter and revision, and expire after 15 minutes or on any authority change (`assessment.invalid-cursor`). No unauthorised totals are returned.

### HTTP

The Nuxt layer serves the same operations under `/api/assessment/v1`, with identical validation, authority and procedure checks. A command is sent as JSON `{ purpose, procedureRef?, expectedRevision?, body }` with an `Idempotency-Key` header. Path parameters supply the identifiers named in the tables and override nothing else. A query uses the query string. Reads have no side effects. Unknown fields are rejected. Mutations require a JSON content type and, for cookie sessions, a same-origin `Origin`. Request bodies are at most 1 MiB. Responses are `no-store`, except the public catalogue.

| Status | Meaning |
|---|---|
| 200, 201 | Read or completed command; committed creation |
| 202 | Durably accepted and pending; poll the returned operation |
| 400, 401, 403, 404 | Malformed; unauthenticated; forbidden where existence may be disclosed; otherwise absent or concealed |
| 409, 422, 429 | State, revision or idempotency conflict; domain validation; throttled, with `Retry-After` |
| 503 | Required dependency unavailable or outcome uncertain |

Errors are RFC 9457 `application/problem+json` with `status`, `title`, `code`, `messageKey`, `retry`, `outcome` and, where safe, `field` and `operationId`.

### Operations

`Command<X>` means the input is a command whose `body` is `X`. `R` means `Receipt<R>`. Identifiers in the path are also members of the input. Permissions omit the `assessment.` prefix. Types are defined under [models](#models) and [inputs](#inputs).

**Catalogue, banks and items**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `listPublicInstruments` | `GET /public/instruments` | none | `Query & { kind? }` → `Page<PublicInstrument>` |
| `listBanks` | `GET /banks` | `bank:read` | `Query & { status? }` → `Page<Bank>` |
| `getBank` | `GET /banks/:id` | `bank:read` | `{ id }` → `Bank` |
| `createBank` | `POST /banks` | `bank:manage` | `Command<BankFields & Owner>` → `Bank` |
| `reviseBank` | `PATCH /banks/:id` | `bank:manage` | `Command<Partial<BankFields>>` → `Bank` |
| `retireBank` | `POST /banks/:id/retire` | `bank:manage` | `Command<Reason>` → `Bank` |
| `listReuseGrants` | `GET /banks/:id/reuse-grants` | `bank:share` | `Query & { id }` → `Page<ReuseGrant>` |
| `grantReuse` | `POST /banks/:id/reuse-grants` | `bank:share` | `Command<GrantFields>` → `ReuseGrant` |
| `revokeReuse` | `POST /reuse-grants/:id/revoke` | `bank:share` | `Command<Reason>` → `ReuseGrant` |
| `listItems` | `GET /banks/:id/items` | `bank:read` | `Query & { id, status?, type? }` → `Page<ItemRevision>` |
| `getItem` | `GET /items/:id/versions/:version` | `bank:read` | `{ id, version }` → `ItemRevision` |
| `createItem` | `POST /banks/:id/items` | `bank:manage` | `Command<ItemFields>` → `ItemRevision` |
| `reviseItem` | `POST /items/:id/revisions` | `bank:manage` | `Command<ItemFields>` → `ItemRevision` |
| `retireItem` | `POST /items/:id/retire` | `bank:manage` | `Command<Reason>` → `ItemRevision` |

**Instruments**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `listInstruments` | `GET /instruments` | `instrument:read` | `Query & { status?, kind? }` → `Page<InstrumentRevision>` |
| `getInstrument` | `GET /instruments/:id/versions/:version` | `instrument:read` | `{ id, version }` → `InstrumentRevision` |
| `createInstrument` | `POST /instruments` | `instrument:manage` | `Command<InstrumentFields & Owner>` → `InstrumentRevision` |
| `reviseInstrument` | `POST /instruments/:id/revisions` | `instrument:manage` | `Command<InstrumentFields>` → `InstrumentRevision` |
| `validateInstrument` | `POST /instruments/:id/validate` | `instrument:manage` | `Command<{ version }>` → `ValidationReport` |
| `publishInstrument` | `POST /instruments/:id/publish` | `instrument:publish` | `Command<{ version; effectiveFrom? }>` → `InstrumentRevision` |
| `withdrawInstrument` | `POST /instruments/:id/withdraw` | `instrument:publish` | `Command<Withdrawal>` → `InstrumentRevision` |
| `retireInstrument` | `POST /instruments/:id/retire` | `instrument:publish` | `Command<{ version } & Reason>` → `InstrumentRevision` |

**Allocation and eligibility**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `allocateCandidate` | `POST /allocations` | `attempt:allocate` | `Command<AllocationFields>` → `Allocation` |
| `allocateBatch` | `POST /allocations/batch` | `attempt:allocate` | `Command<{ allocations: AllocationFields[] }>` (≤100) → `Receipt<Allocation>[]` |
| `listAllocations` | `GET /allocations` | `attempt:read` | `Query & { instrumentId?, candidateSubjectId?, status? }` → `Page<Allocation>` |
| `getAllocation` | `GET /allocations/:id` | `attempt:read` | `{ id }` → `Allocation` |
| `amendAllocation` | `PATCH /allocations/:id` | `attempt:allocate` | `Command<AllocationAmendment>` → `Allocation` |
| `revokeAllocation` | `POST /allocations/:id/revoke` | `attempt:allocate` | `Command<Reason>` → `Allocation` |
| `evaluateEligibility` | `POST /allocations/:id/eligibility` | `attempt:start` or `attempt:allocate` | `Command<{}>` → `EligibilityDecision` |
| `createReassessment` | `POST /attempts/:id/reassessment` | `attempt:allocate` | `Command<AllocationFields & Reason>` → `Allocation` |

**Attempts and evidence**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `createAttempt` | `POST /allocations/:id/attempts` | `attempt:start` | `Command<{}>` → `Attempt` (authorised) |
| `startAttempt` | `POST /attempts/:id/start` | `attempt:start` | `Command<{ acknowledgedInstructions: true; locale? }>` → `{ attempt: Attempt; paper: Paper }` |
| `listAttempts` | `GET /attempts` | `attempt:read` | `Query & { allocationId?, candidateSubjectId?, state? }` → `Page<Attempt>` |
| `getAttempt` | `GET /attempts/:id` | `attempt:read` | `{ id }` → `Attempt` |
| `getPaper` | `GET /attempts/:id/paper` | `attempt:respond` | `{ id }` → `Paper` |
| `saveResponse` | `PUT /attempts/:id/responses/:itemId` | `attempt:respond` | `Command<{ response: ResponseValue; responseVersion: number }>` → `Evidence` |
| `stageAttachment` | `POST /attempts/:id/attachments` | `attempt:respond` | `Command<AttachmentRequest>` → `StagedUpload` |
| `getEvidence` | `GET /evidence/:id` | `evidence:read` | `{ id }` → `Evidence & { content?: ResponseValue; download?: Download }` |
| `listEvidence` | `GET /attempts/:id/evidence` | `evidence:read` | `Query & { id, status? }` → `Page<Evidence>` |
| `submitAttempt` | `POST /attempts/:id/submit` | `attempt:respond` | `Command<{ manifestRevision: number }>` → `Submission` |
| `cancelAttempt` | `POST /attempts/:id/cancel` | `attempt:cancel` | `Command<Reason>` → `Attempt` |
| `pauseAttempt` | `POST /attempts/:id/pause` | `attempt:control` | `Command<Reason>` → `Attempt` |
| `resumeAttempt` | `POST /attempts/:id/resume` | `attempt:control` | `Command<Reason>` → `Attempt` |
| `holdAttempt` | `POST /attempts/:id/hold` | `attempt:control` | `Command<{ affected: HeldAction[] } & Reason>` → `Attempt` |
| `clearHold` | `POST /attempts/:id/clear-hold` | `attempt:control` | `Command<Reason>` → `Attempt` |
| `voidAttempt` | `POST /attempts/:id/void` | `attempt:control` | `Command<Reason>` → `Attempt` |
| `listSessionAttempts` | `GET /sessions/:sessionId/attempts` | `attempt:read` | `Query & { sessionId, state? }` → `Page<Attempt>` |

**Adjustments, observations and incidents**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `requestAdjustment` | `POST /adjustments` | `adjustment:request` | `Command<AdjustmentRequest>` → `Adjustment` |
| `decideAdjustment` | `POST /adjustments/:id/decision` | `adjustment:decide` | `Command<AdjustmentDecision>` → `Adjustment` |
| `listAdjustments` | `GET /adjustments` | `adjustment:read` | `Query & { candidateSubjectId?, state? }` → `Page<Adjustment>` |
| `getAdjustment` | `GET /adjustments/:id` | `adjustment:read` | `{ id }` → `Adjustment` |
| `recordObservation` | `POST /attempts/:id/observations` | `evidence:observe` | `Command<Observation>` → `Evidence` |
| `recordIncident` | `POST /attempts/:id/incidents` | `incident:record` | `Command<IncidentFields>` → `Incident` |
| `decideIncident` | `POST /incidents/:id/decision` | `incident:decide` | `Command<IncidentDecision>` → `Incident` |
| `listIncidents` | `GET /incidents` | `incident:read` | `Query & { attemptId?, state? }` → `Page<Incident>` |
| `getIncident` | `GET /incidents/:id` | `incident:read` | `{ id }` → `Incident & { submissions: CaseSubmission[] }` |
| `submitIncidentResponse` | `POST /incidents/:id/responses` | `incident:respond` | `Command<CaseResponse>` → `CaseSubmission` |
| `requestIncidentResponse` | `POST /incidents/:id/response-requests` | `incident:decide` | `Command<ResponseRequest>` → `Incident` |

**Marking and results**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `assignAssessor` | `POST /attempts/:id/assignments` | `marking:assign` | `Command<AssignmentFields>` → `Assignment` |
| `reassignAssessor` | `POST /assignments/:id/reassign` | `marking:assign` | `Command<AssignmentFields & Reason>` → `Assignment` |
| `listAssignments` | `GET /assignments` | `marking:read` | `Query & { state?, attemptId? }` → `Page<Assignment>` |
| `getAssignment` | `GET /assignments/:id` | `marking:read` | `{ id }` → `Assignment` |
| `getMarkingPaper` | `GET /assignments/:id/paper` | `marking:read` | `{ id }` → `MarkingPaper` |
| `getMark` | `GET /assignments/:id/mark` | `marking:read` | `{ id }` → `Mark` |
| `saveMark` | `PUT /assignments/:id/mark` | `marking:write` | `Command<MarkFields>` → `Mark` (draft) |
| `submitMark` | `POST /assignments/:id/mark/submit` | `marking:write` | `Command<{ markRevision: number }>` → `Mark` |
| `getModerationCase` | `GET /attempts/:id/moderation` | `marking:moderate` | `{ id }` → `ModerationCase` |
| `moderateMark` | `POST /attempts/:id/moderate` | `marking:moderate` | `Command<Moderation>` → `ModerationCase` |
| `unblindAttempt` | `POST /attempts/:id/unblind` | `marking:unblind` | `Command<Reason>` → `{ candidateSubjectId: string }` |
| `determineResult` | `POST /attempts/:id/determine` | `result:determine` | `Command<Determination>` → `AssessmentResult` |
| `releaseResult` | `POST /results/:id/release` | `result:release` | `Command<{ releaseAt? } & Reason>` → `AssessmentResult` |
| `finaliseResult` | `POST /results/:id/finalise` | `result:finalise` | `Command<Reason>` → `AssessmentResult` |
| `correctResult` | `POST /results/:id/correct` | `result:correct` | `Command<Correction>` → `AssessmentResult` |
| `withdrawResult` | `POST /results/:id/withdraw` | `result:withdraw` | `Command<Reason>` → `AssessmentResult` |
| `listResults` | `GET /results` | `result:read` | `Query & ResultFilter` → `Page<AssessmentResult>` |
| `getResult` | `GET /results/:id` | `result:read` | `{ id }` → `AssessmentResult` |
| `getResultHistory` | `GET /results/:id/history` | `result:history` | `Query & { id }` → `Page<AssessmentResult>` |

**Appeals and external evidence**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `fileAppeal` | `POST /results/:id/appeals` | `appeal:file` | `Command<AppealFields>` → `Appeal` |
| `listAppeals` | `GET /appeals` | `appeal:read` | `Query & { resultId?, state? }` → `Page<Appeal>` |
| `getAppeal` | `GET /appeals/:id` | `appeal:read` | `{ id }` → `Appeal & { submissions: CaseSubmission[] }` |
| `submitAppealResponse` | `POST /appeals/:id/responses` | `appeal:respond` | `Command<CaseResponse>` → `CaseSubmission` |
| `requestAppealResponse` | `POST /appeals/:id/response-requests` | `appeal:manage` | `Command<ResponseRequest>` → `Appeal` |
| `admitAppeal` | `POST /appeals/:id/admission` | `appeal:manage` | `Command<{ admit: boolean; exceptionalLate?: boolean } & Reason>` → `Appeal` |
| `assignAppeal` | `POST /appeals/:id/assignment` | `appeal:manage` | `Command<{ reviewerSubjectId; dueAt? }>` → `Appeal` |
| `decideAppeal` | `POST /appeals/:id/decision` | `appeal:decide` | `Command<AppealDecision>` → `{ appeal: Appeal; result: AssessmentResult }` |
| `closeAppeal` | `POST /appeals/:id/close` | `appeal:manage` | `Command<Reason>` → `Appeal` |
| `withdrawAppeal` | `POST /appeals/:id/withdraw` | `appeal:file` | `Command<Reason>` → `Appeal` |
| `importExternalEvidence` | `POST /external-evidence` | `external:import` | `Command<ExternalSnapshot & Owner>` → `ExternalEvidence` |
| `evaluateExternalAssessmentEvidence` | `POST /external-evidence/:id/evaluate` | `external:decide` | `Command<{ mappingRef?: string }>` → `ExternalEvidence` |
| `recheckExternalEvidence` | `POST /external-evidence/:id/recheck` | `external:decide` | `Command<{}>` → `ExternalEvidence` |
| `listExternalEvidence` | `GET /external-evidence` | `external:read` | `Query & { decision? }` → `Page<ExternalEvidence>` |
| `getExternalEvidence` | `GET /external-evidence/:id` | `external:read` | `{ id }` → `ExternalEvidence` |

**Data movement, reporting and administration**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `importInstruments` | `POST /imports` | `bank:manage` | `Command<InstrumentPackage & Owner>` → `WorkItem` |
| `exportAssessment` | `POST /exports` | `export:request` | `Command<ExportRequest>` → `WorkItem` |
| `getExportContent` | `GET /exports/:id/content` | `export:request` | `{ id }` → `ExportContent` |
| `getOperation` | `GET /operations/:id` | `operation:read` | `{ id }` → `WorkItem` |
| `cancelOperation` | `POST /operations/:id/cancel` | `operation:cancel` | `Command<Reason>` → `WorkItem` |
| `getReportSource` | `GET /report-source` | `report:read` | `ReportQuery` → `ReportSource` |
| `getDiscoveryProjection` | `GET /discovery` | `instrument:read`, or none for public entries | `Query & { sinceRevision? }` → `Page<DiscoveryEntry>` |
| `getSettings` | `GET /settings` | `settings:read` | `{ groupId? }` → `EffectiveSetting[]` |
| `changeSettings` | `PATCH /settings` | `settings:manage` | `Command<{ groupId?; values }>` → `EffectiveSetting[]` |
| `getPolicy` | `GET /policies/:id` | `policy:read` | `{ id }` → `PolicyRecord` |
| `previewPolicy` | `POST /policies/:id/preview` | `policy:manage` | `Command<{ scope; facts; at }>` → `PolicyResult` |
| `requestPolicyChange` | `POST /policies/:id/change` | `policy:manage` | `Command<PolicyChange>` → `{ state; revision? }` |
| `requestDisposition` | `POST /dispositions` | `privacy:manage` | `Command<Disposition>` → `WorkItem` |
| `getDisposition` | `GET /dispositions/:id` | `privacy:manage` | `{ id }` → `WorkItem` |
| `getHealth` | `GET /health` | `operations:manage` | `{}` → `Health` |
| `reconcileWork` | `POST /operations/:id/reconcile` | `operations:manage` | `Command<Reason>` → `WorkItem` |

### Models

`Id` is a lower-case UUID. `Instant` is UTC RFC 3339 with milliseconds. Text is UTF-8 and bounded by settings. Scores are non-negative integer **units**; an instrument's `scale` (0–4) is the number of decimal places a unit represents. Every record carries `id`, `revision` (positive, increasing), `scope` (`{ tenantId, organisationId?, groupId, platform? }`), `createdAt`, `updatedAt` and `actorRef`; the fields below are in addition. `?` marks an optional field.

```ts
interface Owner { groupId: Id; organisationId?: Id; platform?: boolean }  // tenant comes from the caller
interface Reason { reason: string }
interface ExternalRef { owner: string; type: string; id: string; revision?: string }
interface Content { text: string; lang: string; assets?: AssetRef[] }      // plain text, never markup
interface AssetRef { owner: 'storage' | 'media' | 'publisher'; id: string; version: string;
  digest: string; mediaType: string; alternativeText: string; transcript?: string }

interface BankFields { name: string; description?: string; locale: string; licence: string }
interface Bank extends BankFields { status: 'active' | 'retired' }
interface GrantFields { itemId?: Id; itemVersion?: number; receiving: { tenantId: Id; groupId: Id };
  uses: ('select' | 'publish' | 'start')[]; from: Instant; until?: Instant; licence: string }
interface ReuseGrant extends GrantFields { bankId: Id; status: 'active' | 'revoked'; reason?: string }

type ItemType = 'single-choice' | 'multiple-choice' | 'matching' | 'ordering' | 'numeric'
  | 'short-text' | 'extended-text' | 'file' | 'observed'
interface Choice { id: string; content: Content }
interface Criterion { id: string; description: string; maxUnits: number; mandatory: boolean;
  thresholdUnits?: number; levels?: { units: number; descriptor: string }[] }
type ResponseRule =
  | { type: 'single-choice'; choices: Choice[]; correct: string }
  | { type: 'multiple-choice'; choices: Choice[]; correct: string[]; partial?: PartialCredit }
  | { type: 'matching'; left: Choice[]; right: Choice[]; pairs: [string, string][]; partial?: PartialCredit }
  | { type: 'ordering'; choices: Choice[]; order: string[]; partial?: PartialCredit }
  | { type: 'numeric'; expected: string; tolerance: string; unit?: string }
  | { type: 'short-text'; accepted: string[]; caseSensitive: boolean; collapseWhitespace: boolean }
  | { type: 'extended-text' }
  | { type: 'file'; maxFiles: number; maxFileBytes: number; contentTypes: string[] }
  | { type: 'observed'; instructions: Content; evidenceRequired: boolean }
interface PartialCredit { perCorrectUnits: number; perIncorrectUnits: number }  // penalty ≥ 0
interface ItemFields { prompt: Content; rule: ResponseRule; rubric: Criterion[];
  unanswered: 'zero' | 'missing-evidence'; feedback?: Content; licence: string; lang: string }
interface ItemRevision extends ItemFields { bankId: Id; version: number; status: RevisionStatus }
type RevisionStatus = 'draft' | 'validated' | 'published' | 'withdrawn' | 'superseded' | 'retired'

interface ItemRef { itemId: Id; version: number }
type Section = { title?: string; items: ItemRef[]; shuffle?: boolean }
  | { title?: string; pool: ItemRef[]; select: number; shuffle?: boolean }
interface InstrumentFields {
  title: string; description: string; kind: 'examination' | 'assignment' | 'practical'
  lang: string; variantOf?: { instrumentId: Id; version: number }
  sections: Section[]; instructions: Content; allowedAids: string; accessibility: Content
  outcomes?: { outcomeRef: ExternalRef; criterionIds: string[] }[]
  scoring: { scale: 0 | 1 | 2 | 3 | 4; pass: { units: number } | { percent: string };
             bands: { code: string; minUnits: number; maxUnits: number }[] }
  timing: { durationMinutes?: number; windowDays: number; graceMinutes: number;
            pause: { allowed: boolean; maxMinutes: number }; hardCloseAfterMinutes?: number }
  attempts: { max: number; summary: 'latest' | 'first' | 'highest' }
  marking: { blind: boolean; assessors: 1 | 2; toleranceUnits: number; reconciliation: 'mean' | 'moderator';
             moderation: 'none' | 'all' | 'risk' | { samplePercent: number; minimumCases: number } }
  release: { mode: 'manual' | 'immediate' | 'scheduled'; at?: Instant;
             feedback: ('overall' | 'item' | 'criterion' | 'keys')[] }
  appeal: { days: number; immediateFinality: boolean }
  publicListing: boolean; licence: string
}
interface InstrumentRevision extends InstrumentFields { version: number; status: RevisionStatus;
  effectiveFrom?: Instant; policyRevisions: string[] }
interface Withdrawal { version: number; reason: string; activeAttempts: 'continue' | 'hold' | 'void' }
interface ValidationReport { valid: boolean; findings: { field: string; code: string; messageKey: string }[] }
interface PublicInstrument { instrumentId: Id; version: number; title: string; description: string;
  kind: InstrumentFields['kind']; durationMinutes?: number; outcomes: ExternalRef[]; accessibility: Content }

interface AllocationFields {
  candidateSubjectId: Id; instrument: { instrumentId: Id; version: number }; issuerGroupId: Id
  source: { kind: 'standalone' } | { kind: 'enrolment'; course: ExternalRef; enrolment: ExternalRef }
  window: { opensAt: Instant; closesAt: Instant }; attemptLimit: number; sessionRef?: ExternalRef
  previousAttemptId?: Id
}
interface AllocationAmendment { window?: AllocationFields['window']; attemptLimit?: number;
  sessionRef?: ExternalRef; reason: string }
interface Allocation extends AllocationFields { status: 'authorised' | 'revoked' | 'expired'; consumed: number }
interface EligibilityDecision { allocationId: Id; decision: 'allowed' | 'denied' | 'unknown';
  reasons: string[]; evaluatedAt: Instant; expiresAt: Instant; sources: ExternalRef[] }

type AttemptState = 'planned' | 'authorised' | 'active' | 'paused' | 'submitted' | 'under-review'
  | 'determined' | 'expired' | 'cancelled' | 'held' | 'void'
type HeldAction = 'respond' | 'submit' | 'mark' | 'release' | 'rely'
interface Attempt { allocationId: Id; candidateSubjectId: Id; number: number; previousAttemptId?: Id
  state: AttemptState; hold?: { priorState: AttemptState; affected: HeldAction[]; reason: string }
  startedAt?: Instant; deadlineAt?: Instant; endedAt?: Instant; adjustmentIds: Id[];
  currentResultId?: Id; counted: boolean }
interface Paper { attemptId: Id; revision: number; lang: string; instructions: Content; allowedAids: string
  adjustmentInstructions: string[]; deadlineAt?: Instant; serverTime: Instant
  items: { itemId: Id; version: number; position: number; type: ItemType; prompt: Content;
    choices?: Choice[]; matches?: Choice[]; unit?: string; maxUnits: number;
    files?: { maxFiles: number; maxFileBytes: number; contentTypes: string[] } }[] }  // never keys
type ResponseValue =
  | { type: 'choice'; choiceIds: string[] } | { type: 'matching'; pairs: [string, string][] }
  | { type: 'ordering'; order: string[] } | { type: 'numeric'; value: string; unit?: string }
  | { type: 'text'; text: string } | { type: 'files'; evidenceIds: Id[] }
type EvidenceStatus = 'pending' | 'accepted' | 'rejected' | 'quarantined' | 'removed'
interface Evidence { attemptId: Id; itemId?: Id; kind: 'response' | 'attachment' | 'observation' | 'case';
  responseVersion?: number; digest: string; submittedBy: Id; receivedAt: Instant; status: EvidenceStatus;
  reason?: string }
interface AttachmentRequest { itemId?: Id; caseRef?: Id; contentType: string; sizeBytes: number;
  sha256: string; filename?: string }
interface StagedUpload { evidenceId: Id; url: string; method: 'PUT'; headers: Record<string, string>;
  expiresAt: Instant }
interface Download { url: string; expiresAt: Instant }
interface Submission { attemptId: Id; submittedAt: Instant; origin: 'candidate' | 'deadline' | 'authorised'
  completeness: 'complete' | 'partial' | 'pending'; digest: string
  manifest: { itemId: Id; responseVersion: number | null; evidenceIds: Id[]; status: EvidenceStatus | 'omitted' }[] }

type AdjustmentType = 'extra-time' | 'break' | 'alternate-format' | 'alternate-paper'
  | 'assistive-technology' | 'reader-scribe' | 'alternate-evidence' | 'special-consideration'
interface AdjustmentRequest { candidateSubjectId: Id; target: { allocationId: Id } | { attemptId: Id };
  type: AdjustmentType; request: string; evidenceIds?: Id[] }
interface AdjustmentDecision { grant: boolean; instruction?: string; extraMinutes?: number;
  from?: Instant; until?: Instant; consideration?: 'extension' | 'resubmission' | 'rubric-adjustment'
    | 'void-and-reassess' | 'no-change'; reason: string }
interface Adjustment extends AdjustmentRequest { state: 'requested' | 'granted' | 'refused';
  decision?: AdjustmentDecision }
interface Observation { kind: 'identity-check' | 'assistance' | 'observation' | 'practical';
  text: string; occurredAt: Instant; itemId?: Id; evidenceIds?: Id[] }
interface IncidentFields { type: string; source: 'invigilator' | 'provider' | 'system' | 'candidate';
  description: string; evidenceIds?: Id[] }
interface IncidentDecision { finding: 'substantiated' | 'unsubstantiated' | 'indeterminate';
  consequence: string; reason: string }
interface Incident extends IncidentFields { attemptId: Id; state: 'open' | 'reviewed' | 'closed';
  responseDeadline?: Instant; decision?: IncidentDecision }
interface CaseResponse { statement?: string; evidenceIds?: Id[]; caseRevision: number }  // one is required
interface ResponseRequest { from: Id; question: string; respondBy: Instant }
interface CaseSubmission { caseRef: Id; caseRevision: number; authorSubjectId: Id; statement?: string;
  evidenceIds: Id[]; receivedAt: Instant; admissibility: EvidenceStatus }

interface AssignmentFields { assessorSubjectId: Id; role: 'marker' | 'moderator' | 'reviewer';
  dueAt?: Instant; conflictDeclaration: 'none' | 'declared' }
interface Assignment { attemptId: Id; role: AssignmentFields['role']; assessorSubjectId: Id;
  blindLabel?: string; state: 'queued' | 'accepted' | 'submitted' | 'reassigned' | 'cancelled'; dueAt?: Instant }
interface CriterionScore { itemId: Id; criterionId: string; units: number | null; reason?: string }
interface MarkFields { scores: CriterionScore[]; feedback?: string; evidenceIds?: Id[] }  // null: not assessable
interface Mark extends MarkFields { assignmentId: Id; attemptId: Id; state: 'draft' | 'submitted';
  proposedByRule: boolean }
interface MarkingPaper { assignmentId: Id; blindLabel?: string; paper: Paper; rubric: { itemId: Id;
  criteria: Criterion[] }[]; evidenceIds: Id[] }
interface ModerationCase { attemptId: Id; marks: Mark[]; disputed: { itemId: Id; criterionId: string }[];
  toleranceUnits: number; state: 'awaiting-marks' | 'pending' | 'complete' }
interface Moderation { scores: CriterionScore[]; reason: string }
interface Determination { markIds: Id[]; reason: string }
interface Correction { scores: CriterionScore[]; determination?: AssessmentResult['determination']; reason: string }

interface AssessmentResult {                  // an immutable revision
  attemptId: Id; candidateSubjectId: Id; instrument: { instrumentId: Id; version: number }
  version: number; predecessorId?: Id; current: boolean
  determination: 'undetermined' | 'pass' | 'fail' | 'not-assessable'
  publication: 'withheld' | 'scheduled' | 'released' | 'withdrawn'
  finality: 'provisional' | 'final' | 'superseded'
  reliance: 'admissible' | 'restricted' | 'held' | 'invalidated'
  score?: { totalUnits: number; maxUnits: number; scale: number; band?: string; criteria: CriterionScore[] }
  outcomes: { outcomeRef: ExternalRef; met: boolean | null }[]
  feedback?: { overall?: string; items?: { itemId: Id; text: string }[] }
  reason?: string; decidedAt: Instant; releaseAt?: Instant; releasedAt?: Instant; effectiveAt: Instant
  appealClosesAt?: Instant; externalAcceptanceId?: Id
}
interface ResultFilter { candidateSubjectId?: Id; instrumentId?: Id; attemptId?: Id;
  finality?: AssessmentResult['finality']; reliance?: AssessmentResult['reliance']; releasedSince?: Instant }

interface AppealFields { ground: 'mark' | 'process' | 'adjustment' | 'integrity' | 'clerical';
  statement: string; evidenceIds?: Id[]; remedySought: string; lateReason?: string }
interface AppealDecision { decision: 'uphold' | 'amend' | 'set-aside' | 'reassess' | 'no-determination';
  reason: string; scores?: CriterionScore[] }
interface Appeal extends AppealFields { resultId: Id; appellantSubjectId: Id; reviewerSubjectId?: Id
  state: 'filed' | 'admitted' | 'rejected' | 'reviewing' | 'decided' | 'closed' | 'withdrawn'
  decision?: AppealDecision; responseDeadline?: Instant }

interface ExternalSnapshot { issuer: ExternalRef; sourceId: string; sourceVersion: string; subjectId: Id
  claim: string; grade?: string; scale?: string; instrumentOrOutcome: ExternalRef; method: string
  purpose: string; proof: { type: string; value: string }; sourceStatus: string; effectiveAt: Instant
  transferBasis: string; digest: string }
interface TrustResult { result: 'sufficient' | 'insufficient' | 'rejected' | 'indeterminate'
  verifiedAt: Instant; expiresAt?: Instant; status: 'current' | 'expired' | 'revoked' | 'unknown'
  issuerMandate: string; assurance: string; method: string; evidenceRefs: string[]; policyRevision: string;
  limits: string[] }
interface ExternalEvidence { snapshot: ExternalSnapshot; trust?: TrustResult
  decision?: 'accepted' | 'held' | 'rejected' | 'requires-review'
  mapping: { ruleRef: string; version: string; grade: string } | 'unknown'
  lastVerifiedAt?: Instant; expiresAt?: Instant; reasons: string[]; restrictions: string[] }

interface WorkItem { state: 'queued' | 'running' | 'held' | 'succeeded' | 'failed' | 'cancelled' | 'uncertain'
  kind: string; attempts: number; nextDueAt?: Instant; progress?: { done: number; total?: number }
  rows?: { row: number; outcome: 'accepted' | 'rejected' | 'held'; code?: string }[]
  download?: Download; reason?: string }
interface InstrumentPackage { schema: 'assessment.instruments'; version: 1;
  items: ItemFields[]; instruments: InstrumentFields[]; validateOnly: boolean }
interface ExportRequest { selection: 'instruments' | 'results' | 'history' | 'measures'; format: 'json' | 'csv';
  filter?: Record<string, string> }
interface ExportContent { contentType: string; filename: string; body: ReadableStream<Uint8Array> }
interface ReportQuery { from: Instant; to: Instant; timeZone: string; measures: string[];
  dimensions?: ('instrument' | 'version' | 'kind' | 'group' | 'finality' | 'reliance' | 'assessor' | 'source')[] }
interface ReportSource { asOf: Instant; revision: string; coverage: 'complete' | 'partial' | 'unknown'
  rows: { measure: string; dimensions: Record<string, string>; value: number | null;
          denominator?: number; suppressed: boolean }[] }
interface DiscoveryEntry { instrumentId: Id; version: number; title: string; description: string;
  kind: string; public: boolean; withdrawn: boolean; revision: string }
interface EffectiveSetting { key: string; value: unknown; source: string; revision: string }
interface Disposition { kind: 'access' | 'export' | 'restrict' | 'rectify' | 'erase' | 'hold' | 'release-hold';
  subjectId?: Id; recordIds?: Id[]; instructionRef: string }
interface Health { state: 'ready' | 'degraded' | 'unavailable'; observedAt: Instant
  dependencies: Readiness['dependencies']; backlog: number; oldestPendingSeconds: number
  deadlineLagSeconds: number; pendingAudit: number; pendingScreening: number; pendingTrust: number }
```

### Inputs

The rules that a consumer or a test double must apply.

**Authoring.** Item, instrument and rubric lifecycle is `draft → validated → published → superseded | retired`; withdrawal stops new use of a published revision. Published revisions are frozen: change by creating a revision. Validation requires complete instructions, permitted licence and reuse, safe content, a valid response rule, unique criterion identifiers, feasible pool selection, correct totals, outcome mappings and effective policy. Every variant a pool can produce must have the same maximum score, mandatory outcomes and coverage. Selection is without replacement, unpredictable and server-controlled; the selected versions and option order are fixed at start. Historical attempts stay pinned. Withdrawal requires an explicit choice for active attempts. A revoked reuse grant stops future selection, publication and start, and leaves history intact. Sharing never exposes candidate records or other items.

**Scoring.** Closed types (`single-choice` to `short-text`) have exactly one criterion, scored by rule; a proposal, not a determination. Partial credit and penalties are bounded to 0–`maxUnits`. Numeric answers use exact decimal arithmetic in the stated unit with inclusive tolerance. Short text applies only the stated case, whitespace and variant rules. `extended-text`, `file` and `observed` need a human marker; no automated or generative judgement is used. An unanswered item scores zero only under `unanswered: 'zero'`; otherwise missing evidence prevents determination. Units are summed once; the total must be a safe integer. Pass needs the total threshold and every mandatory criterion threshold; percentages compare exactly, before display rounding. Bands are disjoint, contiguous and cover 0 to the maximum.

**Allocation and eligibility.** A candidate is a verified IAM subject; an enrolment source needs current course outcomes and enrolment standing. A booked seat or session is not eligibility. Eligibility grants and reserves nothing and is re-evaluated at start. Attempt numbers are assigned atomically within the limit and active cap. Amendment affects only the future: it cannot change candidate or instrument, erase attempts, go below consumed entitlement or alter an active deadline. Revocation denies new starts; active attempts need an explicit control. A resit is a new linked attempt; `summary` selects which admissible final result summarises the set, and all are kept.

**Attempt lifecycle.**

| From | To | Trigger and condition |
|---|---|---|
| `planned` | `authorised` | Valid allocation and `allowed` eligibility; no paper access |
| `authorised` | `active` | Start: current authority, window, limit, eligibility, qualified time. Freezes paper, rules, adjustments and deadline |
| `active` | `active` | Valid save |
| `active` ↔ `paused` | | Authorised pause and resume; time extends only by approved measured pause, within the hard window |
| `active`, `paused` | `submitted` | Candidate confirmation, or the deadline handler with saved responses |
| `active`, `paused` | `expired` | Deadline with no admissible response. Not a fail |
| `planned`, `authorised`, `active`, `paused` | `cancelled` | Permitted withdrawal or intervention; paper access ends |
| `submitted` | `under-review` → `determined` | Admissible evidence, marking, moderation and procedure complete. Not released |
| any but `void` | `held` | Records prior state and held actions; clearing resumes only a valid transition |
| any | `void` | Terminal; reliance becomes `invalidated` |

Any other transition fails with `assessment.invalid-state`. Unstarted allocations expire when the window closes. The server deadline is authoritative even if the scheduler is late; late work is rejected unless published grace or an authorised adjustment permits it, and receipt time is never backdated. The candidate timer is informational and there is no offline submission. Cancellation, expiry and void never produce pass or fail.

**Adjustments** may target an allocation (applies to eligible attempts in its period) or one attempt. They are pinned at start; an in-flight change needs a reason and authority and updates the deadline atomically. A granted adjustment is never retrospectively reduced. Markers and invigilators see only the operational instruction, never a diagnosis. An alternative paper preserves the construct and rubric or is validated separately. Special consideration never invents marks.

**Evidence.** Only `accepted` evidence is gradeable. An answer is never acknowledged before it is durably stored. Text responses are accepted on validation. Files are staged: `stageAttachment` returns a signed upload. The first `saveResponse` or case response that references the `evidenceId` verifies the uploaded checksum and requests screening, leaving the evidence `pending` until `eligible`; a missing or mismatched upload fails with `assessment.invalid-evidence`. A timely pending receipt may be admitted later; a later file cannot replace it. Submission freezes the manifest; determination is held while items are pending. Unsafe evidence is quarantined and disposed of lawfully. There is no continuous video or biometric surveillance and no automatic penalty. A candidate may answer an incident before its decision, or through appeal afterwards; silence is not guilt.

**Marking.** Markers need current scope, qualification and no conflict; nobody marks or reviews their own work or holds incompatible roles. Blind mode supplies a pseudonymous label and omits subject, group and identifying metadata, including in titles and exports. Each criterion is scored or `null`. Submitted marks are immutable. With two assessors, neither sees the other's mark until both submit; they agree when mandatory decisions match and differences are within tolerance. `mean` reconciliation rounds half-up to a unit; otherwise a moderator decides each disputed criterion with a reason. Sample moderation is deterministic and auditable, taken at submission or cohort close. Required moderation completes before release.

**Results.** The four dimensions are independent. Release is manual unless the instrument says otherwise. A released result stays `provisional` until the appeal window closes with no open appeal or hold, unless the instrument permits immediate finality, which removes no appeal right. Scheduling a release is not authority to disclose: the check is repeated at release time. Any material change creates a successor revision; exactly one is `current` per attempt. A candidate sees only their own released result and permitted feedback. **Consumers must not treat `provisional` as final, or `held` or `withheld` as failed.**

**Appeals** cite one exact result revision, within the window unless admitted late with reason. `filed → admitted | rejected → reviewing → decided → closed`; withdrawal closes without erasing. The decider is independent of the disputed decision. Submissions are attributed and immutable. An admitted appeal does not by itself invalidate a released result; any reliance restriction is recorded explicitly. A correction can itself be appealed. Repeated identical grounds against the same revision may be rejected.

**External evidence.** A signature or trusted peer alone is insufficient. Acceptance needs `sufficient` fresh trust, permitted reuse and an approved versioned mapping where a grade is mapped; without one the mapping stays `unknown` and the source grade is preserved. Each receiving scope decides for itself. The same issuer, source version and digest returns the original record; a different digest for that version is quarantined (`assessment.duplicate-source-conflict`). Stale or unavailable status holds future reliance without claiming revocation. History is appended, never replaced.

**Reports** count unique attempts and current revisions. Measures: `allocated`, `started`, `submitted`, `expired`, `cancelled`, `void`, `completion-rate`, `pass-rate` (final admissible pass over pass plus fail), `score-distribution`, `mean-score-ratio` (excluding void and undetermined), `marking-backlog`, `marking-elapsed`, `moderation-disagreement`, `appeal-volume`, `appeal-outcomes`, `adjustment-uptake`, `external-held`, `external-rejected`, `overdue-work`. Cells below the minimum, and values that would reveal them, are suppressed. Periods are half-open, at most 366 days, in the stated zone. No demographic or health dimensions. Derived figures are at most 60 seconds stale.

**Import and export.** JSON round-trips instruments, items and rubrics without candidate data or executable content. CSV carries authorised results and measures with spreadsheet formulas neutralised. Every export states schema, scope, revision, time, provenance, coverage and omitted fields. Imports validate first and report each row; nothing is silently overwritten. Only uncommitted work can be cancelled. Downloads expire after five minutes and re-check access. At most 100,000 rows per job. Unsupported or lossy formats fail with `assessment.unsupported-format`.

**Rights and disposal.** Held evidence is never erased and history is never falsified. Eligible online data is removed within 30 days or any shorter legal limit; backups age out. A restore reapplies erasure, hold and revocation records before any access.

### Errors

`code` and `messageKey` are both `assessment.<suffix>`. `assessmentErrorCatalogue` is an Error Normalisation catalogue (schema 1, source `assessment`).

```ts
interface AssessmentError { code: string; messageKey: string; category: ErrorCategory
  retry: 'no' | 'conditional' | 'unknown'; outcome: 'not_committed' | 'rejected' | 'uncertain' | 'unknown'
  field?: string; operationId?: string; retryAfterSeconds?: number }
type ErrorCategory = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict'
  | 'throttled' | 'unavailable' | 'internal'
```

| Suffixes | Category | Retry and outcome |
|---|---|---|
| `invalid-input`, `invalid-score`, `invalid-mapping`, `invalid-instrument`, `invalid-cursor` | invalid | No; correct the input |
| `unsafe-content`, `invalid-evidence`, `licence-restricted`, `trust-insufficient`, `unsupported-format` | invalid | No, unless new qualified evidence |
| `unauthenticated`, `assurance-required` | unauthenticated | Conditional on signing in or stepping up |
| `forbidden`, `wrong-scope`, `disclosure-prohibited`, `separation-required`, `procedure-required` | forbidden | Conditional on authority or completion |
| `not-found` | not_found | No; also used to conceal records |
| `revision-conflict`, `idempotency-conflict`, `invalid-state`, `attempt-limit`, `deadline-passed`, `ineligible`, `appeal-window`, `held`, `duplicate-source-conflict` | conflict | Conditional after correction or reconciliation |
| `eligibility-unknown`, `time-unavailable`, `policy-unavailable`, `provider-unavailable`, `screening-pending`, `trust-unknown`, `evidence-custody-pending`, `dependency-incompatible` | unavailable | Conditional |
| `capacity-exceeded` | throttled | Conditional, after `retryAfterSeconds` |
| `outcome-uncertain`, `recovery-required` | unavailable | Unknown, `uncertain`; query or replay the same operation |
| `internal-error` | internal | Unknown unless an outcome is established |

Errors never carry candidate identity, keys, secrets, raw provider text, stacks or the existence of another tenant's record.

### Events

Delivered at least once by `relay`, from a transactional outbox.

```ts
interface AssessmentEvent {
  id: string; type: `assessment.${string}`; schema: 1; installationId: string
  scope: { tenantId: string; organisationId?: string; groupId: string }
  aggregate: { type: string; id: string; revision: number }; sequence: number
  effectiveAt: string; recordedAt: string; correlationId: string; causationId?: string
  status: string; predecessorId?: string
}
interface UpstreamChange { source: string; eventId: string; type: string; tenantId: string;
  resource: ExternalRef; occurredAt: string }
```

Suffixes: `instrument-published`, `instrument-withdrawn`, `allocation-changed`, `attempt-started`, `attempt-submitted`, `attempt-cancelled`, `attempt-held`, `attempt-voided`, `evidence-status-changed`, `adjustment-decided`, `incident-decided`, `mark-submitted`, `moderation-completed`, `result-determined`, `result-released`, `result-finalised`, `result-corrected`, `result-withdrawn`, `reliance-changed`, `appeal-opened`, `appeal-decided`, `reassessment-created`, `external-acceptance-changed`, `disposition-completed`.

Events carry no answers, scores, health details or questions, and grant no access. A consumer deduplicates by `id`, applies only a newer revision, and on a `sequence` gap queries the current record. `receiveUpstreamChange` accepts authenticated changes from Enrolment, Events, Content Security, Verification, Policy, Configuration, IAM, Privacy and Legal Compliance; it triggers a recheck and never itself grants permission or changes a grade.

### Scheduled work

`tasks` entries use five-field cron expressions in UTC. Each run re-checks authority, revision, policy and time, coalesces overlaps and recovers missed work in due order.

| Task | `every` | Does |
|---|---|---|
| `assessment.deadlines` | `* * * * *` | Closes attempts and allocations; applies due release and finality |
| `assessment.reconcile` | `* * * * *` | Delivers evidence intents, settles screening and uncertain work |
| `assessment.rechecks` | `* * * * *` | External trust and upstream rechecks; marking and appeal reminders |
| `assessment.disposition` | `0 2 * * *` | Retention, staged files and disposal |

Healthy deadline transitions happen within 60 seconds. Transient failures retry after 1, 5, 15 and 60 minutes, then hourly to 24 hours, then are held for an operator.

### Accountability and diagnostics

For each accountable action Assessment submits `{ sourceEventId, type, version: 1, targetType, targetId, outcome, occurrenceTime, observationTime, correlation?, sourceSequence? }` with `type` `assessment.audit.<name>`. `outcome` uses `attempted`, `denied`, `authorised`, `committed`, `failed`, `cancelled`, `unconfirmed` or `pending`. Actor, authority, assurance, policy, procedure, reason and predecessor are kept in Assessment's own record under the same `sourceEventId`.

Names: `bank.share`, `bank.revoke`, `instrument.publish`, `instrument.withdraw`, `allocation.authorise`, `allocation.amend`, `allocation.revoke`, `attempt.start`, `attempt.submit`, `attempt.control`, `attempt.void`, `adjustment.decide`, `evidence.admit`, `evidence.access`, `evidence.export`, `evidence.dispose`, `incident.respond`, `incident.request-response`, `incident.decide`, `assessor.assign`, `assessor.unblind`, `mark.submit`, `mark.moderate`, `result.determine`, `result.release`, `result.finalise`, `result.correct`, `result.withdraw`, `result.access`, `appeal.admit`, `appeal.respond`, `appeal.request-response`, `appeal.decide`, `external.accept`, `external.recheck`, `policy.change`, `settings.change`, `access.denied`, `work.reconcile`, `disposition.execute`.

Release, correction, withdrawal, unblinding and disposal take effect only after custody is acknowledged; risk-selected protected access and export require custody before disclosure. Meanwhile the receipt is `held` with `evidence: 'pending'`, or the call fails with `assessment.evidence-custody-pending`; authority is re-checked before the effect.

```ts
interface Diagnostic { source: 'assessment'; type: `assessment.log.${string}`;
  severity: 'info' | 'warning' | 'error' | 'critical'; at: string; resource?: { type: string; id: string };
  operationId?: string; code?: string; durationMs?: number; correlationId?: string; dependency?: string }
```

Names: `validation-rejected` (info), `revision-conflict` (info), `access-denied`, `provider-unavailable`, `screening-delayed`, `trust-stale`, `deadline-missed`, `work-retry`, `outbox-delayed`, `capacity-limited` (warning), `audit-pending`, `reconciliation-failed`, `unexpected-failure` (error), `migration-failed`, `integrity-failed` (critical). Diagnostics never contain responses, keys, diagnoses or tokens. A logging failure degrades health and reverses nothing.

### When a dependency fails

| Unavailable | Effect |
|---|---|
| Database | Refuse affected operations; never fall back to memory |
| `decide` or caller resolution | Refuse protected operations |
| Time assurance | Hold start, save, submit, release and deadline work; reconcile actual receipt times |
| `policy`, mandatory configuration, `privacy` | Refuse or hold the affected action |
| `audit` | Hold evidence-gated effects |
| `screening`, `files` | Evidence stays `pending`; determination is held; other items continue |
| Scheduler or relay | Deadlines still enforced on access; work and events wait in order |
| `course`, `enrolment` | Block linked starts; standalone unaffected |
| `verification` | External reliance held |
| `legal` where applicable | Hold the affected action and any disposal |
| `diagnostics`, `notifications` | Continue; report degraded |

### Provided to other artefacts

Assessment calls none of these consumers back, and each makes its own decision.

| Consumer | Uses | Purpose and owned decision |
|---|---|---|
| Course | `getInstrument`; instrument events | Verify an exact instrument version and status. No learner results or marking access |
| Enrolment, Recruitment | `getResult`, `listResults`, `getResultHistory`; result events | Selected evidence for recognition or selection; they own their decisions |
| Training, Qualification | The same, including `outcomes`, `finality`, `reliance` | Competence, completion, equivalence and awards |
| Credentials | The same, under its authorised source arrangement | Claim facts; a pass does not authorise issuance |
| Reporting | `getReportSource` | Rendering and scheduling |
| Search | `getDiscoveryProjection`; withdrawal events | Approved metadata only; live access is re-checked |
| Scheduler, Message Queue | `tasks`, `relay` | Execution and transport, not business rules |
| Help, host presentation | Layer resources and screens | Display |

Calls use a service caller with its own granted permissions. A consumer keeps the identifier and `version` it relied on, re-reads after `reliance-changed`, `result-corrected` or `result-withdrawn`, and treats an unavailable Assessment as *unknown*, not as no result.

### Test doubles

`@nuxt-layers/assessment/testing` exports `createTestPorts(overrides?)`: in-memory `clock`, `timeAssurance`, `newId`, `digest`, `resolveCaller`, `decide` (denies unless granted), `configuration`, `policy`, `audit`, `diagnostics`, `privacy`, `screening` and every conditional port, each able to be set to fail or return `unknown`. It throws outside a test environment. It is not real-provider acceptance.

A consumer's double of `operations` may implement only what it calls, and must:

- use the types, error codes and HTTP statuses here, and add none;
- deny anonymous, unpermitted and wrong-tenant callers, conceal with `not-found`, and require step-up where [permissions](#permissions) says so;
- honour idempotency, expected revision and the attempt and appeal state tables;
- keep determination, publication, finality and reliance independent, and results immutable by revision;
- be able to produce `outcome-uncertain`, `provider-unavailable`, `held`, pending receipts and `reliance-changed`, duplicate and out-of-order events;
- be excluded from production code. No switch may bypass authority in a real composition.

### Verification and limits

An implementation is accepted only when this contract is demonstrated: independent composition from this document; each operation valid, invalid, denied, stale and oversized; each item type and score vector; lifecycle, fairness, appeal and external-evidence paths; wrong-tenant, revoked, missing-procedure and missing-step-up refusals; duplicate, concurrent, timeout, restart, replay, overlap and restore behaviour; isolation of reports and exports; and the screen requirements below.

Reference workload: 100 concurrent candidates, 20 assessors, 200 items per paper, 50,000 attempts, 500,000 response revisions, 20 saves per second for ten minutes and 100 saves in five seconds. Targets on a reference host with real providers: p95 save or read ≤500 ms, start or submit ≤2 s, mark ≤1 s; 99% of deadline transitions within 60 seconds; a durable receipt for pending external work within 2 s. Bounds: batch 100, queued work 10,000 per tenant. Recovery point ≤15 minutes, recovery time ≤4 hours under an approved recovery profile.

### Compatibility

Within capability compatibility 1, identifiers, meanings, event and export schemas, pinned rubrics and lineage are preserved. Fields and enumeration values may be added only in a minor contract revision; consumers must tolerate unknown fields and treat an unknown enumeration value as not permitting reliance. Removal or changed meaning needs a new major version with stated migration and coexistence. Deprecation is announced in this contract and the changelog before removal.

## Permissions

`assessmentPermissions` lists each as `{ name, description, risk, effect }`. Names are `<resource>:<action>`. `decide` receives the name, and a resource `{ type, id, tenantId, owningGroupId, attributes }` in which `type` is the part before the colon and `attributes` may hold `candidateSubjectId`, `assessorSubjectId` and `sessionRef`. Creation uses `id: 'new'`.

| Permission | Risk | Effect | Constraint Assessment adds |
|---|---|---|---|
| `assessment.bank:read`, `assessment.instrument:read` | medium | view | Keys only to authors and markers |
| `assessment.bank:manage`, `assessment.instrument:manage` | medium | change | |
| `assessment.bank:share` | high | change | Source-owner authority and any procedure |
| `assessment.instrument:publish` | critical | change | Step-up |
| `assessment.attempt:read` | medium | view | |
| `assessment.attempt:allocate`, `assessment.attempt:cancel`, `assessment.attempt:control` | high | change | Reason recorded |
| `assessment.attempt:start`, `assessment.attempt:respond` | medium | change | Candidate's own or delegated |
| `assessment.adjustment:read`, `assessment.evidence:read`, `assessment.incident:read` | high | view | Purpose-limited; own or assigned case |
| `assessment.adjustment:request`, `assessment.incident:respond` | medium | change | Own or authorised party |
| `assessment.adjustment:decide`, `assessment.evidence:observe`, `assessment.incident:record`, `assessment.incident:decide` | high | change | Independent decision |
| `assessment.marking:read` | high | view | Assigned case |
| `assessment.marking:assign`, `assessment.marking:write`, `assessment.marking:moderate` | high | change | Separation and conflict rules |
| `assessment.marking:unblind` | critical | view | Step-up and legitimate need |
| `assessment.result:read`, `assessment.result:history` | medium, high | view | Own released, or authorised scope |
| `assessment.result:determine` | high | change | |
| `assessment.result:release`, `assessment.result:finalise`, `assessment.result:correct`, `assessment.result:withdraw` | critical | change | Step-up |
| `assessment.appeal:read` | high | view | Own or assigned |
| `assessment.appeal:file`, `assessment.appeal:respond`, `assessment.appeal:manage` | medium, medium, high | change | Own or assigned |
| `assessment.appeal:decide` | critical | change | Step-up; independent reviewer |
| `assessment.external:read`, `assessment.external:import` | medium | view, change | Receiving scope and purpose |
| `assessment.external:decide` | critical | change | Step-up to accept |
| `assessment.export:request` | critical | view | Step-up and custody |
| `assessment.report:read` | medium | view | |
| `assessment.operation:read`, `assessment.operation:cancel` | low, high | view, change | Own, or operator scope; step-up to cancel another's work |
| `assessment.operations:manage` | critical | change | Step-up for intervention; no candidate content |
| `assessment.settings:read`, `assessment.policy:read` | low | view | |
| `assessment.settings:manage`, `assessment.policy:manage` | critical | change | Step-up and any procedure |
| `assessment.privacy:manage` | critical | change | Hold check and step-up |

**Step-up** means `assurance.phishingResistant` with `authenticatedAt` within `assessment.recent-assurance-minutes`; otherwise `assessment.assurance-required`. A qualified service caller performs only scheduled effects already authorised and recorded; it never impersonates the approver.

**Access rules.** A permission is necessary, never sufficient. Candidate operations also require that the verified subject is the candidate, or an authorised delegate. Assessor operations also require the assignment. No organisation ancestry or installation administration implies access. Platform templates use a separately granted platform scope, never a tenant wildcard. Every protected call, cursor, download and report is checked at the time of use.

How a candidate who is not a member of the owning group obtains access to their own allocation is a matter for the access provider behind `decide`; it must be settled with that provider before candidate delivery is accepted.

## Screens

The Nuxt layer supplies an embeddable workspace under `/assessment`, using only the public operations above. Set `assessment: { presentation: false }` to omit it, or `assessment: { basePath }` to move it. The host owns global navigation, authentication pages and theme selection; screens require `@nuxt-layers/ui` and an effective Theme Manager theme.

| Path | Purpose | Help context |
|---|---|---|
| `/` | Public catalogue; approved metadata only | `assessment.catalogue` |
| `/banks`, `/banks/:id` | Banks, items, preview, reuse grants | `assessment.item-bank` |
| `/instruments/:id` | Paper, scoring, timing, validation and publication | `assessment.instrument` |
| `/allocations` | Allocation, eligibility, batch and resit | `assessment.allocation` |
| `/my` | A candidate's assessments, resume and released results | `assessment.candidate` |
| `/attempts/:id` | Taking and submitting a paper | `assessment.attempt` |
| `/adjustments` | Requests and decisions | `assessment.adjustments` |
| `/sessions/:id` | Invigilation roster, observations and control | `assessment.invigilation` |
| `/marking`, `/moderation` | Marking queue and moderation | `assessment.marking`, `assessment.moderation` |
| `/results`, `/results/:id` | Results, history and release | `assessment.results` |
| `/appeals`, `/appeals/:id` | Appeal cases | `assessment.appeals` |
| `/external` | External evidence decisions | `assessment.external-evidence` |
| `/reports`, `/settings`, `/operations` | Measures, settings and policy, health and recovery | `assessment.reporting`, `assessment.administration`, `assessment.operations` |

Message keys: `assessment.screen.<context>.<title|description|empty|loading|unavailable>`, `assessment.field.<model>.<field>.<label|hint|validation>`, `assessment.action.<operation>.<label|confirm|success|pending|failure>`, `assessment.state.<state>`, `assessment.accessibility.<control>.<label|announcement>` and each error `messageKey`. A complete `en-GB` catalogue ships with the layer; a host may override any key. Parameters are limited to field names, counts, durations, instants and enumerated values. Paper language changes only to an approved variant; there is no silent machine translation.

Required behaviour:

- Show loading, empty, unavailable or stale (with observation time), validation, pending and uncertain states distinctly. An unavailable result is never shown as empty, unpublished as failed, or unsaved as saved.
- Navigation shows only authorised destinations but is not access control. Clear protected state on sign-out, scope change or lost permission. Warn before leaving unsaved work or an active attempt. No personal data in URLs or titles.
- The attempt screen is free of promotion and gamification: question position, time remaining, save and connection state per response, a navigator, flag for review, omitted and pending summary and explicit confirmation before submission, then a durable receipt. Enter never submits the paper. Timer warnings are restrained and not announced continuously.
- Irreversible actions state target and consequence and require confirmation.
- Meet WCAG 2.2 AA from 320 to 1920 CSS pixels and at 200% text, with keyboard and screen-reader operation, non-drag alternatives for ordering and matching, targets of about 44 × 44 CSS pixels and no status by colour alone.
- Colour, type, spacing and motion come only from the theme; controls from the shared UI library. Essential instructions work without Help.

## Headless surface

Without screens, every capability remains available through `operations` or HTTP with identical rules. A replacement screen must: obtain the paper only from `getPaper` or `startAttempt`; use `serverTime` and `deadlineAt`, not the device clock; reuse the same idempotency key on reconnection; show each response as saved only after its receipt; make unsaved and pending states visible; never cache papers, keys or results in shared or persistent browser storage; show the four result dimensions honestly; confirm irreversible actions; and meet the accessibility rules above.

## You will hit this

- No assured time, no start: `clock` alone is not enough; `timeAssurance` must say `sufficient`.
- An empty retention schedule holds record-creating operations.
- `gui`, `linked`, `file` and `external` are off until enabled **and** their ports are supplied.
- Publication, release, correction, unblinding, appeal decisions, exports and administration need step-up.
- Release can sit `held` until Audit acknowledges custody.
- You cannot edit anything published or decided; create a revision, adjustment, correction or appeal.
- Uploading a file does not save it: call `saveResponse` with its `evidenceId` before the deadline.
- Permission names use a colon (`assessment.bank:read`); setting keys use kebab case (`assessment.max-items`).
- The host must run `tasks` and `relay`, or deadlines close late and nothing is published.
- Every tenant record has one owning group.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Credentials-facing result reliance facet (compatibility 1, additive)

Assessment's approved assessment-results interface provides final assessment outcomes to authorised source consumers. This scoped server projection supplements, not replaces, `getResult` and its history. It does not confer competence, completion, award or credential. No direct dependency on Credentials.

```ts
export namespace AssessmentCredentialsV1 {
 export type Scope = {installationId:string;tenantId:string;ownerGroupId:string}
 export type Ref = {owner:string;type:string;id:string;scope:Scope;revision?:number}
 export type Input = {result:Ref;subject:Ref;issuer:Ref;purpose:string;asOf?:Instant}
 export type Projection = { result:Ref; instrument:Ref; subject:Ref; issuer:Ref;
   attempt:Ref; version:number; current:boolean; determination:'undetermined'|'pass'|'fail'|'not-assessable';
   publication:'withheld'|'scheduled'|'released'|'withdrawn';
   finality:'provisional'|'final'|'superseded';
   reliance:'admissible'|'restricted'|'held'|'invalidated';
   outcomes:readonly {outcomeRef:ExternalRef;met:boolean|null}[];
   effectiveAt:Instant;recordedAt:Instant; evidence:readonly Ref[];
   observedAt:Instant;asOf:Instant;freshUntil:Instant;scope:Scope }
 export type Answer = {state:'complete';value:Projection}
   | {state:'partial'|'stale'|'concealed'|'denied'|'unavailable'|'unknown';code:string}
 export interface Service { getResultForCredential(call:Call,input:Input):Promise<Answer> }
}
```

Projection from the same authorised source read as `getResult` (result:read), with independently verified actual owner group, issuer and candidate, immutable result/instrument revisions, qualified observation and current reliance. Input refs never establish caller/scope. No new HTTP route; retain existing result endpoint. Explicit purpose and field permission govern disclosure; concealed/denied protected records indistinguishable. A complete current final released admissible pass or other expressly approved exact outcome may be relied upon solely as an assessment claim; fail/unknown, withheld, held, invalidated, superseded or under-review evidence cannot establish favourable reliance. A historical result never establishes present status. No invented source evidence or freshness; if required metadata cannot be confirmed, return partial/unknown. Corrections, appeal and state-change events trigger authorised lookup, deduplication and gap recovery; no event grants permission or changes a credential directly. Test substitutes reproduce complete, negative, pending, stale, scope mismatch, withdrawal, unknown and corrected revisions. Existing operations and error semantics unchanged; no implementation or release claim.
