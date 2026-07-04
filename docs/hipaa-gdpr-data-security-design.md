# HIPAA, GDPR & Data Security: Why the `medconnect` Tables Are Shaped This Way

This document exists for one purpose: to make explicit, table by table and
decision by decision, **which HIPAA rule or GDPR article forced which column,
constraint, or index** in the schema described in
[database-design.md](database-design.md) and built hands-on in
[postgres-hands-on-walkthrough.md](postgres-hands-on-walkthrough.md).

It also answers a question the other docs don't: **the walkthrough runs on
plain PostgreSQL, not CockroachDB.** Several design choices only make sense
once you know the *reason* is "so this survives a future move to
CockroachDB for regional and horizontal scale" — not because Postgres itself
needs them today. This document calls those out explicitly so a future
engineer doesn't "clean up" a decision that looks redundant on Postgres but
is load-bearing for the Cockroach migration.

> **Relationship to other docs:** [database-design.md](database-design.md) is
> still the canonical schema. This document is the canonical explanation of
> *why*, specifically for compliance and security. If you add a column for a
> compliance reason, it belongs in both places.

---

## 1. The regulatory model, translated into database language

Regulations don't talk about columns. You have to translate. Here is the
translation table this whole schema is built from.

### 1.1 HIPAA Technical Safeguards (45 CFR §164.312) → schema mechanism

| HIPAA requirement | What it means in practice | Where it lives in the schema |
|---|---|---|
| Unique user identification | Every person acting on PHI must be individually identifiable — no shared logins | `user.id` (random, per-tenant, never reused) + `Actor.ID` on every request context |
| Emergency access procedure | A way to get to PHI when normal access controls would block a life-threatening situation | **Gap today** — see [§5.4](#54-break-glass-as-a-real-table-not-just-a-policy) |
| Automatic logoff | Sessions expire | App/session layer, not a DB concern — noted for completeness |
| Encryption and decryption (addressable) | PHI unreadable to anyone who bypasses the app | **Partially addressed** — tenant isolation, not yet column-level encryption. See [§5.1](#51-encryption-at-rest-and-in-transit) |
| Audit controls | Record and examine activity in systems containing PHI | `event` table (append-only, hash-chained) — see [§4.8](#48-event--the-audit-and-analytics-ledger) |
| Integrity controls | Detect improper alteration/destruction of PHI | Hash-chained `event` rows + append-only grants (`database-design.md §3.6`) |
| Transmission security | PHI protected in transit | TLS to Postgres, TLS + HMAC-signed webhook payloads (`internal/webhooks/dispatcher.go`) — **but see the SSRF gap in §5.5** |

### 1.2 GDPR Article 5 principles → schema mechanism

| Principle | Schema mechanism |
|---|---|
| Lawfulness, fairness, transparency | **Gap** — no `consent` table yet recording legal basis per data category. See [§5.3](#53-consent-tracking-a-missing-table) |
| Purpose limitation | `registry.prescription` deliberately strips clinical context (§3.4 of `database-design.md`) — a pharmacy only gets "what drug, until when," never notes/diagnoses |
| Data minimization | Same as above; also `webhook` stores only a URL + event type subscriptions, not patient clinical data |
| Storage limitation | **Gap** — no documented retention/purge schedule per table. See [§5.6](#56-retention-and-purge-schedule) |
| Integrity and confidentiality | Tenant isolation (`tenant_id` composite PK), audit hash chain, (missing) encryption at rest |
| Accountability | `event` audit trail + this document itself (demonstrating the "privacy by design" paper trail regulators ask for) |
| Right to erasure vs. medical retention law | Pseudonymization pattern in `malmo-database-architecture.md §5, Case 1` — soft-anonymize `user`, never touch `note`/`diagnosis`/`prescription` |
| Right to access / data portability (Art. 15/20) | **Gap** — no export mechanism. See [§5.3](#53-consent-tracking-a-missing-table) |

The rest of this document walks the actual tables and fills in every "Gap" above with a concrete design.

---

## 2. Why PostgreSQL now, CockroachDB later — and what that costs today

The walkthrough builds everything on plain PostgreSQL because that's what's
actually running in this dev container. But `database-design.md` chose
CockroachDB as the target engine specifically for **Feature 8 (multi-tenancy
at 10M users/tenant, region distribution)**. That means some schema
decisions in the Postgres walkthrough look over-engineered *for Postgres*
but are exactly what CockroachDB requires. Getting this wrong in either
direction is a real risk, so here is the explicit list.

### 2.1 Decisions made now, specifically to keep the Cockroach door open

| Decision (visible in the Postgres walkthrough) | Why it looks unnecessary on Postgres alone | Why it matters for CockroachDB |
|---|---|---|
| Every PK is composite `(tenant_id, id)`, `tenant_id` **always first** | Postgres would happily use a plain surrogate `id UUID PRIMARY KEY` with `tenant_id` as just another indexed column | CockroachDB's `REGIONAL BY ROW` tables physically place a row by the **leading key column**. If `tenant_id` (→ region) isn't first, row placement can't be derived from the key at all |
| `id` generated with `gen_random_uuid()`, never `SERIAL`/`BIGSERIAL` | Postgres sequences work fine at this scale | Auto-increment sequences are a **write hotspot** in any distributed SQL database — every insert fights over the next integer from one place. Random UUIDs spread inserts across the keyspace. This is already correct in the walkthrough — don't "optimize" it to `SERIAL` later |
| `tenant.region` stored as plain data on day one | Not consumed by anything in Postgres yet | This is the literal input CockroachDB needs for `crdb_region` / `REGIONAL BY ROW`. Capturing it now means the later migration is a rename + `ALTER TABLE ... SET LOCALITY REGIONAL BY ROW`, not a data-modeling project |
| No stored procedures, no reliance on Postgres `TRIGGER`s for the audit chain (see `database-design.md §3.6`) | Postgres triggers work great and would be the "normal" way to enforce append-only | CockroachDB has limited/no trigger support historically. Building the append-only guarantee out of **grants (INSERT/SELECT only) + application-computed hash chaining** instead means the mechanism is engine-agnostic from day one |
| Outbox tables (webhook delivery queue, prescription→registry publish) instead of `LISTEN`/`NOTIFY` | Postgres `LISTEN`/`NOTIFY` would be simpler | CockroachDB does not support `LISTEN`/`NOTIFY`. A polled/leased outbox row (`status`, `available_at`, `attempts`) works identically on both engines |
| Foreign keys used freely, including composite FKs | No difference | CockroachDB supports FKs fully (unlike some distributed NoSQL/NewSQL engines) — this one is "free," not a trade-off. Worth stating explicitly so nobody strips FKs "for scale" reasons that don't apply here |
| Partial unique indexes (`WHERE status = 'scheduled'`) rather than a check-then-insert in app code | Slightly more Postgres-specific syntax knowledge required | CockroachDB supports partial indexes identically. Keeping the invariant *in the constraint* rather than app logic means it survives the engine swap without a rewrite |
| No cross-tenant joins anywhere in the query patterns (every join already carries `tenant_id`) | Postgres could join across tenants trivially, nothing stops it except discipline | CockroachDB `REGIONAL BY ROW` tables physically live on different nodes per region. A cross-tenant join would silently become a slow cross-region scatter-gather. The current discipline of "every FK and every query includes `tenant_id`" is what keeps a future query planner from ever needing to do that |

### 2.2 What Postgres genuinely *cannot* do yet that the target design assumes

Be honest about this gap rather than pretending `region` on Postgres does
anything physical:

* **No automatic regional row placement.** `tenant.region = 'eu-west'` today
  is just a string. Until this becomes CockroachDB (or Postgres is sharded
  behind something like Citus), **nothing physically stops an EU tenant's
  rows from being stored on a US disk** if the whole Postgres instance
  happens to run in `us-east`. Data residency is enforced procedurally today
  (which Postgres instance the whole cluster runs in), not per-row.
* **Interim mitigation, in order of effort:**
  1. **One Postgres cluster per region** (simplest, matches current
     single-tenant-per-hospital reality) — route tenants to the correct
     regional cluster using a small `tenant_region_routing` lookup service
     outside the per-region databases, and never let application code hold
     a single connection pool spanning regions.
  2. **Postgres native declarative partitioning by `region`** if all tenants
     must share one cluster short-term — coarse, and only "physical" if each
     partition also gets its own `TABLESPACE` on region-local storage.
  3. **CockroachDB migration** (the real fix) — at that point `region`
     becomes `crdb_region`, tables get `REGIONAL BY ROW`, and the composite
     `(tenant_id, id)` PK ordering already done in step 2.1 pays for itself.
* **No multi-region synchronous consistency story on Postgres.** CockroachDB
  gives serializable transactions across regions; Postgres alone does not.
  Until migrated, keep every transaction scoped to one tenant / one region
  — never design a feature (e.g. cross-hospital analytics rollups) that
  assumes a single ACID transaction spanning two regions.

---

## 3. Table-by-table: the compliance decision behind every column

This section is the detailed version of §1's translation table, walked
against the actual schema.

### 3.1 `tenant`
* **`region`** — GDPR data residency (Art. 44-49, restrictions on transferring
  personal data outside the EEA without safeguards). Exists as plain data
  today; becomes the CockroachDB placement key later (§2.1).
* **`type` (`hospital` \| `pharmacy`)** — GDPR purpose limitation: a pharmacy
  tenant is structurally never granted a schema that contains clinical notes
  or diagnoses; only the `registry` schema. The type isn't just descriptive —
  it should also **gate which schemas/roles a tenant's users can ever connect
  as** (see §5.2).

### 3.2 `user`
* **Composite `(tenant_id, id)` PK, no global identity table** — this is the
  entire justification in `malmo-database-architecture.md §6`: GDPR's
  independent right to erasure *per controller*. If Erik invokes his GDPR
  rights against Capio, Capio's row must be independently mutable without
  touching SUS's row for the same human. A global `persona` table would make
  every hospital's erasure request touch every other hospital's copy.
* **`role` CHECK constraint** — HIPAA minimum-necessary-access principle
  starts here: role is the first input to authorization, before any
  application-layer RBAC decision.
* **No email/phone/SSN column in the walkthrough yet** — when these are
  added (they will be needed for real patient contact), they should be
  isolated into a **separate `user_pii` table** keyed 1:1 to `user`, not
  inline columns. Reason: GDPR erasure (§4 below, pseudonymization) only
  needs to null/scramble a *small*, clearly-bounded table, instead of hoping
  every future column added to `user` remembers to be included in the
  erasure procedure.

### 3.3 `timeslot` / `appointment`
* **`timeslot` has no `patient_id`** — not just a modeling choice
  (`database-design-thinking-process.md`), it's also a **minimization**
  decision: an unbooked slot carries zero PHI. Only a booked `appointment`
  row links a real patient to a real time, and that row is the one protected
  by tenant isolation + audit logging.
* **Partial unique index for "one live booking per doctor-patient pair"**
  enforces a *business* rule, but it also has a security property: it
  prevents a bug or race condition from silently creating duplicate PHI-bearing
  rows that would need separate erasure/audit handling later.
* **No cross-hospital calendar sync (§4 of `malmo-database-architecture.md`)**
  — this is a GDPR decision as much as an architectural one: the mere fact
  that a timeslot is busy is PHI-adjacent (implies "receiving care
  somewhere"). The schema is designed so it is *structurally impossible* to
  query, not just policy-forbidden.

### 3.4 `note`
* **`missing_chunks` + `status = 'incomplete'`** — this is a patient-safety
  control that doubles as a HIPAA integrity control: the schema refuses to
  silently present a stitched-together note as complete. A clinician (or
  auditor) can always tell, from the row itself, whether they're looking at
  the whole clinical picture.
* **No `doctor_id`/`patient_id` duplicated on `note`** — minimizes the
  "blast radius" of the table: `note` alone (joined only to `appointment`)
  cannot answer "which patients has this doctor treated," reducing what's
  exposed if this one table were ever over-permissioned.

### 3.5 `diagnosis`
* **`dismissed_at`, never `DELETE`** — this is the direct schema answer to
  HIPAA/state medical-malpractice retention law overriding a naive "just
  delete it" interpretation of a dismissal. See §4 for how this interacts
  with GDPR erasure requests.

### 3.6 `prescription` (hospital) + `registry.prescription` / `registry.dispatch`
* **Derived `status`, never stored** — an integrity control: a stored status
  column can lie (still say `active` after expiry until a batch job runs).
  For a controlled substance record, "possibly stale but technically wrong"
  is not an acceptable state.
* **The `registry` schema strips clinical context** — this is GDPR data
  minimization made structural, not procedural: a pharmacist's role can be
  granted access to `registry.*` and nothing in `public.*` at the database
  role level (see §5.2), so there is no clinical data *available* to leak,
  regardless of application bugs.
* **`UNIQUE(registry_prescription_id)` on `registry.dispatch`** — beyond the
  "no double medicine" safety rule, this is also the HIPAA/controlled-substance
  audit answer to "who dispensed this, exactly once, provably."

### 3.7 `webhook` / `webhook_event_type`
* **Event-type junction table, not a bitmask/enum column** — lets a patient
  subscribe to `note_added` without also being forced to receive
  `prescription_added`, which is a small but real GDPR data-minimization
  choice: only push the categories of PHI-adjacent notifications the patient
  actually asked for.
* **Known, currently-unresolved gap:** the webhook `secret` is stored and
  used as plaintext for HMAC signing (`internal/webhooks/dispatcher.go`,
  `internal/domain/types.go: Secret string`). See §5.5 for the fix.
* **Known, currently-unresolved gap:** `validateURL` in
  `internal/webhooks/registry.go` explicitly comments that private/loopback
  hosts are *not* blocked yet — a documented SSRF hole. See §5.5.

### 3.8 `event` (audit + analytics ledger)
* **Append-only via grants, not triggers** — see §2.1; this is the
  CockroachDB-portable way to satisfy HIPAA's audit-control and
  integrity-control requirements simultaneously.
* **Hash chain (`(id, occurred_at, hash)` of the previous row)** — detects
  tampering by a privileged actor (rogue DBA scenario,
  `malmo-database-architecture.md §5 Case 3`) even though grants alone
  would already stop a normal app-level UPDATE.
* **Read-replica for analytics (§10 of `database-design.md`)** — a security
  property too: the analytics endpoint's blast radius (a bug, an injection,
  a compromised credential) is contained to a replica that holds the same
  data but isn't the transactional source of truth for clinical writes.

---

## 4. Erasure vs. retention, worked precisely against these tables

`malmo-database-architecture.md §5 Case 1` describes pseudonymization in
prose. Here is the exact table-by-table mechanical effect, because "we
handle GDPR erasure" is not credible without naming every table it touches.

| Table | On a GDPR erasure request against patient X | Why |
|---|---|---|
| `user` | Overwrite `name` (and any future PII columns) with a tombstone value (`Deleted_User_<id>`) | Directly identifying, not needed for clinical/legal retention |
| `webhook` | Hard-delete the patient's rows | Pure convenience data, no legal retention requirement, and it stops live delivery of notifications immediately |
| `appointment`, `timeslot` | **Untouched** | Needed to reconstruct clinical history; only identifies X via `user.id`, which is now pseudonymous |
| `note`, `diagnosis`, `prescription` | **Untouched** | Legally required retention (malpractice statutes / controlled-substance audit); already contain no directly-identifying string once `user.name` is scrubbed |
| `event` | **Untouched, ever** | It's the audit log; even the erasure action itself must be logged here, immutably |
| `registry.prescription`, `registry.dispatch` | **Untouched** | Already de-identified by design (§3.4); nothing to erase |

**The one-line rule this produces:** *erasure deletes or scrambles the
columns that exist purely to identify a human; it never touches a row whose
existence is itself the legally-required record.*

---

## 5. Gaps in the current design and concrete fixes

Everything above described what the schema already gets right. This section
is the honest "not good enough yet" list, in the order it should be tackled.

### 5.1 Encryption at rest and in transit
**Gap:** no column-level encryption; TLS to Postgres isn't enforced anywhere
in the walkthrough (`psql -h localhost` runs over the dev container's
internal network, unencrypted, which is fine for `localhost` but must not be
copied into a real deployment).

**Fix:**
* Transport: require `sslmode=verify-full` for any non-loopback Postgres
  connection; terminate TLS in front of the API for webhooks/inbound traffic.
* At rest: enable disk/volume encryption at the infrastructure layer
  (standard on managed Postgres/CockroachDB) as the baseline — this alone
  satisfies HIPAA's "addressable" encryption safeguard for data at rest.
* Column-level, for the highest-sensitivity free-text fields specifically
  (`note.text`, `diagnosis.disease`): consider `pgcrypto`'s `pgp_sym_encrypt`
  with an application-managed key (via a KMS, e.g. AWS KMS / GCP KMS),
  decrypting only in the service layer. This protects against a stolen
  backup or a compromised read-replica credential even if tenant isolation
  is somehow bypassed. Rotate keys on a documented schedule and record the
  key version alongside the ciphertext.

### 5.2 Database roles and least privilege (defense in depth beyond app code)
**Gap:** the walkthrough connects as the `postgres` superuser for everything.
Tenant isolation today is **entirely an application-layer discipline**
(every query includes `WHERE tenant_id = ...`). A single missed `WHERE`
clause, or a SQL-injection bug, bypasses isolation completely — there is no
second line of defense at the database engine itself.

**Fix — Postgres Row-Level Security (RLS) as a second, independent gate:**
```sql
ALTER TABLE appointment ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON appointment
    USING (tenant_id = current_setting('app.tenant_id')::text);
```
The application sets `SET app.tenant_id = '<caller's tenant>'` once per
connection/transaction. Now, even if a query forgets its own `WHERE`
clause, or an attacker achieves SQL injection, Postgres itself refuses to
return or modify rows outside the session's tenant. This is not
CockroachDB-portable as-is (Cockroach's RLS support and syntax differ by
version), so treat it as a Postgres-specific hardening layer to be
re-implemented, not silently dropped, at migration time.

Also, connect the application as a **role with only the grants it needs**
(`INSERT, SELECT, UPDATE` on clinical tables; `INSERT, SELECT` only on
`event`; no `DROP`/`ALTER`/`TRUNCATE` anywhere), never as `postgres`.
Separately, a pharmacist-facing service should hold a role that can reach
`registry.*` and nothing in `public.*` — enforced by `GRANT`, not just by
convention in application code.

### 5.3 Consent tracking (a missing table)
**Gap:** nothing in the schema records *why* the service is allowed to
process a given patient's data (GDPR Art. 6/9 legal basis), or tracks a
right-to-access/portability request.

**Fix:**
```sql
CREATE TABLE consent (
    tenant_id   TEXT NOT NULL REFERENCES tenant(id),
    id          TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    patient_id  TEXT NOT NULL,
    purpose     TEXT NOT NULL,   -- e.g. 'treatment', 'webhook_notifications'
    legal_basis TEXT NOT NULL CHECK (legal_basis IN
        ('contract', 'vital_interest', 'explicit_consent', 'legal_obligation')),
    granted_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at  TIMESTAMPTZ,     -- NULL = still in effect (same soft-close pattern as diagnosis)
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id, patient_id) REFERENCES "user" (tenant_id, id)
);

CREATE TABLE data_subject_request (
    tenant_id    TEXT NOT NULL REFERENCES tenant(id),
    id           TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    patient_id   TEXT NOT NULL,
    request_type TEXT NOT NULL CHECK (request_type IN ('access', 'portability', 'erasure')),
    status       TEXT NOT NULL DEFAULT 'received'
                 CHECK (status IN ('received', 'in_progress', 'completed', 'rejected')),
    requested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at TIMESTAMPTZ,
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id, patient_id) REFERENCES "user" (tenant_id, id)
);
```
`data_subject_request` gives GDPR's 30-day response obligation something
concrete to be measured against, and doubles as evidence for accountability
(Art. 5(2)) if a regulator ever asks "show me you handle these requests."

### 5.4 Break-glass as a real table, not just a policy
**Gap:** `malmo-database-architecture.md §5 Case 2` describes emergency
override in prose; nothing enforces that it's logged, time-limited, or
reviewed.

**Fix:**
```sql
CREATE TABLE break_glass_access (
    id            TEXT PRIMARY KEY DEFAULT gen_random_uuid()::TEXT,
    actor_tenant  TEXT NOT NULL REFERENCES tenant(id),   -- e.g. hosp-capio
    actor_id      TEXT NOT NULL,                          -- Dr. Clara
    target_tenant TEXT NOT NULL REFERENCES tenant(id),    -- e.g. hosp-sus
    target_patient_id TEXT NOT NULL,
    justification TEXT NOT NULL,                          -- mandatory, free text
    granted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at    TIMESTAMPTZ NOT NULL,                   -- short-lived, e.g. +1 hour
    reviewed_by   TEXT,                                   -- filled in by next-morning review
    reviewed_at   TIMESTAMPTZ
);
```
The emergency read is only permitted while a row here is active
(`now() BETWEEN granted_at AND expires_at`), and every such read is itself
written to `event` as `EMERGENCY_BREAK_GLASS_ACCESS`. `justification` being
`NOT NULL` means the system structurally cannot grant silent access — a
reason must exist before the grant does.

### 5.5 Webhook-specific hardening (SSRF + secret storage)
Two gaps already flagged in code comments, worth resolving together since
they're both about the same feature:

1. **SSRF:** `validateURL` (`internal/webhooks/registry.go`) accepts any
   `http(s)://host` including private/loopback/link-local addresses. A
   malicious patient could register `http://169.254.169.254/...` (a cloud
   metadata endpoint) or an internal service address, and the server would
   dutifully POST signed requests to it. **Fix:** resolve the host at
   registration time and reject RFC1918/loopback/link-local/multicast
   ranges; re-check at delivery time too (DNS rebinding), not just at
   registration.
2. **Secret storage:** `webhook.secret` is generated once and used
   thereafter to HMAC-sign every delivery — but if stored as plaintext in
   the database, a read-only credential leak reveals every patient's
   webhook secret at once. **Fix:** store `secret_hash` (e.g.
   HMAC-SHA256 of the secret with a server-side pepper) for verification of
   inbound admin operations, but note the *signing* secret itself must
   remain retrievable in plaintext by the dispatcher to sign outbound
   payloads — so the real fix is encrypting the `secret` column at rest
   (§5.1's `pgcrypto` approach) rather than hashing it, since hashing is
   one-way and the dispatcher needs the original value back.

### 5.6 Retention and purge schedule
**Gap:** no table states how long data is kept. GDPR's storage-limitation
principle requires *some* documented answer, even if the answer for
clinical tables is "as long as medical law requires."

**Fix — document per table, then automate:**

| Table | Retention | Purge mechanism |
|---|---|---|
| `event` (audit log) | Minimum 6 years (HIPAA), longer if local law requires | Never auto-purged in the live table; archive to cold storage after N years, keep hash chain intact |
| `note`, `diagnosis`, `prescription` | Per local medical-record retention law (commonly 10 years) | Archive, never delete, past the active window — same partition-and-archive pattern already designed for `timeslot` in `database-design-thinking-process.md` |
| `timeslot` (unbooked, past) | No PHI, short-lived | Already covered by the rolling-window archive design |
| `webhook` | Lifetime of the subscription | Hard-deleted on patient request or account closure — no legal reason to retain |
| `break_glass_access`, `consent`, `data_subject_request` | Same as audit log (accountability evidence) | Never purged |

A background job enforcing this table is itself an `event`-logged action —
"data was archived/purged" is exactly the kind of change HIPAA's audit
control expects to see.

### 5.7 Backups: encrypted, and residency-aware
**Gap:** not discussed anywhere yet. A perfectly designed live schema is
worthless if a backup of an EU tenant's database ends up unencrypted in a
US storage bucket.

**Fix:** backups must be (a) encrypted with a key managed separately from
the database credentials, (b) stored in the **same region/jurisdiction**
as the tenant's live data (this is a real, separate residency requirement —
`region` on `tenant` should drive backup target location, not just live
row placement), and (c) restore-tested on a schedule, not just taken.

---

## 6. Priority checklist

Ranked by (regulatory risk if missing) × (implementation cost), cheapest
high-value items first:

1. **RLS policies on every tenant-scoped table** (§5.2) — a few hours of
   work, closes the single biggest "one bad WHERE clause" risk.
2. **SSRF fix on webhook URL validation** (§5.5) — small, already flagged
   in code, currently exploitable.
3. **Least-privilege DB roles** (§5.2) — stop connecting as `postgres`.
4. **Retention/archive schedule documented and automated** (§5.6) — mostly
   policy + a scheduled job, reuses the partitioning design already planned
   for `timeslot`.
5. **`consent` and `data_subject_request` tables** (§5.3) — needed before
   this is a real product, not just a design exercise.
6. **`break_glass_access` table** (§5.4) — needed before any cross-tenant
   emergency-access feature ships, not after.
7. **Column-level encryption for `note.text` / `diagnosis.disease`** (§5.1) —
   higher effort (key management), highest sensitivity payoff.
8. **Encrypted, residency-aware backups** (§5.7) — infra/ops task, do before
   production launch regardless of where the rest of this list stands.
9. **CockroachDB migration itself** (§2) — only once real scale numbers
   (approaching the 10M-users/tenant or multi-region requirement) justify
   it; the schema decisions in §2.1 are what make this migration a
   mechanical exercise instead of a redesign.
