# Database Design: MedConnect Healthcare Service

This document describes the database design for the `medconnect` service, translating the core domain (Appointments, Notes, Prescriptions, Live Updates) from the requirements into a scalable relational schema. 

It explicitly addresses the challenges of multi-tenancy, cross-organization data boundaries, and strict data consistency in healthcare.

---

## 1. Core Architecture Decisions

*   **Database Engine**: CockroachDB (or strictly compatible PostgreSQL).
    *   *Why?* The service needs **Serializable Transactions** to enforce absolute invariants (like "no double-booking"). It also requires distributed **Multi-Tenancy** handling up to 10M users per tenant. CockroachDB scales out dynamically and supports region pinning.
*   **Multi-Tenancy & Data Isolation Model**: 
    *   A "Tenant" defines a walled organization (e.g., Ada General Hospital). Data never crosses tenant boundaries natively. 
    *   *Edge Case 1 — Data Residency*: The `tenant` table includes a physical `region` flag (e.g., `eu-west`). The database ensures EU patient data physically resides on EU servers.
    *   *Edge Case 2 — External Pharmacies*: Pharmacists do **not** work for hospitals; they work for external pharmacies. Pharmacies are their own tenants. Prescriptions are published into a shared logical registry, allowing a pharmacist in Pharmacy Tenant B to fulfil a prescription issued by Hospital Tenant A safely.

---

## 2. Primary Keys & Identifier Constraints

*   **Global IDs (`tenant.id`)**: E.g., `hosp-ada`. There is only one Ada General Hospital globally. This ID is uniquely enforced across the entire system.
*   **Tenant-Scoped IDs (`user.id`)**: The Primary Key for all entity tables is a composite: `(tenant_id, id)`. 
    *   *Edge Case 3 — Duplicate Names in Same Hospital*: Two doctors can be named "Dr. Alice" in the exact same hospital. The `name` column has no uniqueness constraint. Every user gets an invisible, randomly generated 128-bit hex ID (`id: 3f7a1c9e...`).
    *   *Edge Case 4 — Doctors Working Multiple Places*: If Dr. Alice works at *both* Ada General and Bayview Clinic, she gets two entirely isolated `user` records: `(hosp-ada, id-1)` and `(hosp-bay, id-2)`.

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
    *   *Problem*: If Bob's appointment from last week is finished, he must be able to book Dr. Alice again.
    *   *Solution*: We use a **Partial Unique Constraints**: `UNIQUE (tenant_id, doctor_id, patient_id) WHERE status = 'scheduled'`. The constraint automatically rejects simultaneous concurrent bookings but ignores historical `completed` or `cancelled` ones.

### 3.3 Clinical Data: Dictation Streaming & Tracking
**`note`** (Appointment Notes)
*   **Columns**: `tenant_id` (PK), `id` (PK), `appointment_id` (FK), `source` (`manual` | `dictation`), `status` (`complete` | `incomplete`), `missing_chunks` (int[]), `text`
*   *Edge Case 6 — Out-of-Order/Dropped Transcription*: The stream sends chunks `0, 1, 2`. What if chunk `1` drops over the network and `isFinal: true` (chunk `2`) arrives?
    *   *Solution*: The app stores exactly what it receives. The `missing_chunks` array tracks the gap. The `status` becomes `incomplete`. We *never* stitch the note silently, because dropping a word like "not" ("patient does [not] report pain") is incredibly dangerous medically. 

**`diagnosis`** (Historical Charting)
*   **Columns**: `tenant_id` (PK), `id` (PK), `patient_id` (FK), `disease`, `diagnosed_at`, `dismissed_at` (null if active)
*   *Edge Case 7 — Dismissing a diagnosis*: We never `DELETE` rows. We set `dismissed_at` for a soft-close. This ensures Point-In-Time Historical Overview requirements are met flawlessly.

### 3.4 Prescriptions & Pharmacist Dispatch
**`prescription`** (Doctor's Order)
*   **Columns**: `tenant_id` (PK), `id` (PK), `appointment_id` (FK), `patient_id` (FK), `medication`, `expires_at`, `status` (`active`, `dispatched`, `expired`)
    *   A nightly recurring worker translates purely time-based expirations by setting status to `expired` where `expires_at < NOW()`.

**`dispatch`** (Fulfillment - *Junction Table*)
*   **Columns**: `tenant_id` (PK), `id` (PK), `prescription_id` (FK), `pharmacist_id` (FK), `pharmacy_id`, `dispatched_at`
*   *Edge Case 8 — Exact-Once Dispatch / Double Fulfillment*: To prevent two pharmacists from accidentally handing out the same medicine simultaneously.
    *   *Solution*: The Database has a `UNIQUE(tenant_id, prescription_id)` constraint on the `dispatch` table. A serializable transaction atomically checks `prescription.status == 'active'`, inserts the `dispatch` row, and updates `prescription.status = 'dispatched'`. If any concurrently executing pharmacist races it, the DB explicitly rolls back the loser.

### 3.5 Live Webhook Updates
**`webhook`** & **`webhook_event_type`** (Subscriptions)
*   **Tables**: Webhook holds URL/secrets. The `webhook_event_type` table serves as a pure many-to-many junction (e.g., patient wants BOTH `note_added` and `prescription_added`).
*   *Edge Case 9 — Webhook Delivery Failures & Timeouts*: If a remote patient's hook returns `503 Timeout`, the core appointment transaction *must not* fail. Webhooks are dispatched via a transactional outbox queue asynchronously. The core clinical action commits instantly; the webhook subsystem handles retries later.

### 3.6 Audit Trail & Usage Analytics
**`event`** (Immutable History Log)
*   **Columns**: `tenant_id` (PK), `id` (PK), `type` (`appointment_booked`, `note_added`), `actor_id` (who did it), `entity_ref` (target ID), `payload` (JSONB), `occurred_at`
*   *Solving the Requirements*:
    *   **Historical Overview & Audit**: Every change writes one immutable row. Want to know the exact state of Bob's record last month? Run a range scan on `occurred_at`. The history is instantly available and perfect.
    *   *Edge Case 10 — Heavy Analytics Load*: Hospital-wide usage stats (total appointments, active patients) heavily tax the primary relational schema. Querying the read-replica of this append-only `event` table allows exact analytics without locking active clinical operations.