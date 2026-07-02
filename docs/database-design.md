# Database Design: MedConnect Healthcare Service

This document describes the database design for the `medconnect` service, translating the core domain (Appointments, Notes, Prescriptions, Live Updates) from the requirements into a scalable relational schema. 

It explicitly addresses the challenges of multi-tenancy, cross-organization data boundaries, and strict data consistency in healthcare.

> **This is the canonical schema document.** The companion
> [database-design-thinking-process.md](database-design-thinking-process.md)
> explains *how* the schema was derived from the requirements, and
> [malmo-database-architecture.md](malmo-database-architecture.md) walks through a
> concrete worked example. If those ever disagree with this file, **this file
> wins.**

---

## 1. Core Architecture Decisions

*   **Database Engine**: CockroachDB (or strictly compatible PostgreSQL).
    *   *Why?* The service needs **Serializable Transactions** to enforce absolute invariants (like "no double-booking"). It also requires distributed **Multi-Tenancy** handling up to 10M users per tenant. CockroachDB scales out dynamically and supports region pinning.
*   **Multi-Tenancy & Data Isolation Model**: 
    *   A "Tenant" defines a walled organization (e.g., Ada General Hospital). Data never crosses tenant boundaries natively. 
    *   *Edge Case 1 — Data Residency*: The `tenant` table carries a `region` value (e.g., `eu-west`). **A column alone does not pin data** — the value is the *input* to CockroachDB's multi-region placement. We make tenant-scoped tables `REGIONAL BY ROW` using a `crdb_region` column derived from the tenant's `region`. CockroachDB then physically stores each row in the matching region, which is what actually keeps EU patient data on EU servers.
    *   *Edge Case 2 — External Pharmacies*: Pharmacists do **not** work for hospitals; they work for external pharmacies, which are their own tenants. This creates a genuine cross-boundary problem: a pharmacist in Pharmacy Tenant B must fulfil a prescription issued inside Hospital Tenant A, yet strict isolation says B can never read A's rows. **We resolve this exactly the way real countries do — with a national prescription registry that lives outside every hospital and pharmacy wall** — see [§3.4](#34-prescriptions--pharmacist-dispatch). The hospital publishes a minimal, de-identified prescription record into that shared registry; pharmacies read and dispatch from it. No foreign key ever crosses a tenant boundary, and no clinical record (notes, diagnoses) ever leaves the hospital.

---

## 2. Primary Keys & Identifier Constraints

*   **Global IDs (`tenant.id`)**: E.g., `hosp-ada`. There is only one Ada General Hospital globally. This ID is uniquely enforced across the entire system.
*   **Tenant-Scoped IDs (`user.id`)**: The Primary Key for all entity tables is a composite: `(tenant_id, id)`. 
    *   *Edge Case 3 — Duplicate Names in Same Hospital*: Two doctors can be named "Dr. Alice" in the exact same hospital. The `name` column has no uniqueness constraint. Every user gets an invisible, randomly generated 128-bit hex ID (`id: 3f7a1c9e...`).
    *   *Edge Case 4 — Doctors Working Multiple Places*: If Dr. Alice works at *both* Ada General and Bayview Clinic, she gets two entirely isolated `user` records: `(hosp-ada, id-1)` and `(hosp-bay, id-2)`.
*   **Foreign keys must also be composite.** Because the primary key of every table is `(tenant_id, id)`, a foreign key must carry *both* columns. For example `appointment.doctor_id` is really `FOREIGN KEY (tenant_id, doctor_id) REFERENCES user (tenant_id, id)`. Listing only `doctor_id` below is shorthand — the `tenant_id` is always part of the reference. This is what makes it *structurally impossible* to point a row at another tenant's data.

---

## 3. Schema & Edge Cases Handling

This section maps the specific features to database structures, highlighting how edge cases are protected.

### 3.1 Organizations & People
**`tenant`** (The Organization)
*   **Columns**: `id` (PK), `region`, `name`, `type` (`hospital` | `pharmacy`)

**`user`** (Doctors, Patients, Pharmacists)
*   **Columns**: `tenant_id` (PK), `id` (PK), `role` (`doctor` | `patient` | `pharmacist`), `name`
*   *Scenario*: Patients and Doctors live under a Hospital Tenant. Pharmacists live exclusively under a Pharmacy Tenant.

### 3.2 Appointments Management
**`timeslot`** (Doctor's availability)
*   **Columns**: `tenant_id` (PK), `id` (PK), `doctor_id` (FK), `start_at`, `end_at`, `status` (`open` | `booked`)

**`appointment`** (The Booking - *Junction Table*)
*   **Columns**: `tenant_id` (PK), `id` (PK), `doctor_id` (FK), `patient_id` (FK), `timeslot_id` (FK), `status` (`scheduled`, `completed`, `cancelled`), `created_at`
*   *Recursion Model*: The `appointment` table links two different `user` rows (doctor ↔ patient).
*   *Edge Case 5 — The Booking Limit Rule*: Requirement states users can "book up to one appointment with a doctor." 
    *   *Interpretation (state it explicitly):* "up to one" means **one *live* appointment per patient–doctor pair at a time** — not one ever. Once an appointment reaches `completed` or `cancelled`, the patient may book that doctor again.
    *   *Problem*: If Bob's appointment from last week is finished, he must be able to book Dr. Alice again.
    *   *Solution*: We use a **partial unique index**: `UNIQUE (tenant_id, doctor_id, patient_id) WHERE status = 'scheduled'`. It rejects a second simultaneous *scheduled* booking but ignores historical `completed`/`cancelled` rows.

### 3.3 Clinical Data: Dictation Streaming & Tracking
**`note`** (Appointment Notes)
*   **Columns**: `tenant_id` (PK), `id` (PK), `appointment_id` (FK), `source` (`manual` | `dictation`), `status` (`complete` | `incomplete`), `missing_chunks` (int[]), `text`
*   *Edge Case 6 — Out-of-Order/Dropped Transcription*: The stream sends chunks `0, 1, 2`. What if chunk `1` drops over the network and `isFinal: true` (chunk `2`) arrives?
    *   *Solution*: The app stores exactly what it receives. The `missing_chunks` array tracks the gap. The `status` becomes `incomplete`. We *never* stitch the note silently, because dropping a word like "not" ("patient does [not] report pain") is incredibly dangerous medically. 

**`diagnosis`** (Historical Charting)
*   **Columns**: `tenant_id` (PK), `id` (PK), `patient_id` (FK), `disease`, `diagnosed_at`, `dismissed_at` (null if active)
*   *Edge Case 7 — Dismissing a diagnosis*: We never `DELETE` rows. We set `dismissed_at` for a soft-close. This ensures Point-In-Time Historical Overview requirements are met flawlessly.

### 3.4 Prescriptions & Pharmacist Dispatch

This is the one place where strict tenant isolation genuinely has to be crossed:
a doctor at **Ada General Hospital** writes a prescription, and a pharmacist at
an **independent pharmacy** (a different organization, a different tenant) has to
dispatch it. In the real world this is exactly how national e-prescription systems
work — Sweden's *e-hälsomyndigheten* prescription registry, Denmark's FMK, the UK's
EPS. The prescription is **not** emailed hospital-to-pharmacy; it is published into
a **national prescription registry** that every licensed pharmacy can query.

We model that registry directly.

> **The rule that keeps isolation intact:** a hospital's private clinical tables
> (`appointment`, `note`, `diagnosis`) never leave the hospital wall. Only a
> **minimal, purpose-built prescription record** is published into a **shared
> registry schema** that lives *outside* every hospital and pharmacy tenant. No
> foreign key ever crosses a tenant boundary — the registry is its own
> independently-governed store, and both hospitals (write) and pharmacies (read +
> dispatch) are granted scoped access to it.

**`hospital.prescription`** (the private clinical order — lives in the hospital tenant)
*   **Columns**: `tenant_id` (PK), `id` (PK), `appointment_id` (FK), `patient_id` (FK), `medication`, `issued_at`, `expires_at`, `dispatched_at` (nullable)
*   This row carries the clinical context (which appointment, which patient) and never leaves the hospital. When the doctor issues it, the same transaction publishes a projection into the shared registry (below) via a **transactional outbox**, so the two stay consistent even if the registry is briefly unreachable.
*   *Deriving status — don't store it:* `active` / `dispatched` / `expired` is **computed on read**, not stored in a mutable column:
    *   `dispatched` → `dispatched_at IS NOT NULL`
    *   `expired`   → `dispatched_at IS NULL AND now() >= expires_at`
    *   `active`    → otherwise.
    *   *Why not a nightly worker that flips `status = 'expired'`?* Between the moment a prescription expires and the moment the batch job runs, a stored `status` column would still read `active` — a stale, potentially dangerous lie. Deriving on read is always correct and needs no background job.

**`registry.prescription`** (the shared, national registry record — lives *outside* any tenant)
*   **Columns**: `id` (PK), `issuing_tenant`, `hospital_prescription_id`, `patient_national_id` (the cross-hospital patient identifier the pharmacy uses to look the patient up), `medication`, `expires_at`, `status` (derived), `published_at`
*   Deliberately **de-identified of clinical context**: it contains *what drug, for whom, until when* — never the note text, diagnosis, or appointment. A pharmacist sees the order, not the medical record (data minimization / GDPR).

**`registry.dispatch`** (fulfilment receipt — lives in the shared registry, **not** in `hosp-ada`)
*   **Columns**: `id` (PK), `registry_prescription_id` (FK, within the registry), `pharmacy_tenant`, `pharmacist_id`, `dispatched_at`
*   *Edge Case 8 — Exact-Once Dispatch / Double Fulfillment*: two pharmacies must never both hand out the same medicine.
    *   *Solution*: a `UNIQUE(registry_prescription_id)` constraint on `registry.dispatch`. A serializable transaction in the registry atomically checks the prescription is still `active`, inserts the `dispatch` row, and stamps its `dispatched_at`. If a second pharmacy races it, the unique constraint (or the serializable conflict) rolls back the loser — **exactly one winner, nationwide.** The issuing hospital's private `prescription.dispatched_at` is then reconciled from the registry (again via the outbox), so the hospital's own record reflects fulfilment without the pharmacy ever having touched hospital-tenant data.

### 3.5 Live Webhook Updates
**`webhook`** & **`webhook_event_type`** (Subscriptions)
*   **Tables**: Webhook holds URL/secrets. The `webhook_event_type` table serves as a pure many-to-many junction (e.g., patient wants BOTH `note_added` and `prescription_added`).
*   *Edge Case 9 — Webhook Delivery Failures & Timeouts*: If a remote patient's hook returns `503 Timeout`, the core appointment transaction *must not* fail. Webhooks are dispatched via a transactional outbox queue asynchronously. The core clinical action commits instantly; the webhook subsystem handles retries later.

### 3.6 Audit Trail & Usage Analytics
**`event`** (Immutable History Log)
*   **Columns**: `tenant_id` (PK), `id` (PK), `type` (`appointment_booked`, `note_added`), `actor_id` (who did it), `entity_ref` (target ID), `payload` (JSONB), `occurred_at`
*   *Solving the Requirements*:
    *   **Historical Overview & Audit**: Every change writes one immutable row. Want to know the exact state of Bob's record last month? Run a range scan on `occurred_at`. The history is instantly available and perfect.
    *   *Edge Case 10 — Heavy Analytics Load*: Hospital-wide usage stats (total appointments, active patients) heavily tax the primary relational schema. Querying a **read-replica** of this append-only `event` table spreads the *load* off the primary.
*   **Append-only enforcement (CockroachDB caveat).** The Malmö doc mentions Postgres `TRIGGERS` to reject `UPDATE`/`DELETE` on the log. CockroachDB historically has limited/no trigger support, so on CockroachDB we enforce immutability differently: (a) grant the app role **INSERT/SELECT only** (no UPDATE/DELETE) on `event`, and (b) chain each row with a hash of the previous row's `(id, occurred_at, hash)` so any tampering breaks the chain and is detected by a periodic verifier. Use Postgres triggers only if the engine is actually Postgres.

### 3.7 Indexes (make the common queries fast)

The schema above defines *correctness*; these indexes define *speed*. Without them, common reads degrade to full-table scans as tenants grow toward 10M users. Every index is prefixed with `tenant_id` so it stays inside one tenant's data.

| Query the app runs | Index |
|---|---|
| Open timeslots for a doctor | `(tenant_id, doctor_id, status)` on `timeslot` |
| A doctor's next appointments | `(tenant_id, doctor_id, start_at)` on `appointment` |
| A patient's appointments | `(tenant_id, patient_id)` on `appointment` |
| Enforce ≤1 live booking | partial unique `(tenant_id, doctor_id, patient_id) WHERE status='scheduled'` |
| Notes for an appointment | `(tenant_id, appointment_id)` on `note` |
| A patient's diagnoses | `(tenant_id, patient_id)` on `diagnosis` |
| Prescriptions due to expire / by patient | `(tenant_id, patient_id)` and `(tenant_id, expires_at)` on `prescription` |
| Point-in-time / audit range scan | `(tenant_id, occurred_at)` on `event` |
| Audit "everything about entity X" | `(tenant_id, entity_ref)` on `event` |

### 3.8 Analytics at 10M users — pre-aggregate, don't scan

Answering "how many *active patients*?" by scanning the whole `event` log is `O(all events)` — far too slow at scale, even on a replica. Real systems keep **rollup tables** that are incremented as events are written (or refreshed as materialized views):

*   `usage_daily(tenant_id, day, appointments_total, prescriptions_total, active_patients)` — updated in the same transaction that appends the event, or by a streaming rollup job.
*   The analytics endpoint then reads a handful of small rows instead of scanning millions. The event log remains the auditable source of truth; the rollup is a fast, disposable projection you can always rebuild from it.