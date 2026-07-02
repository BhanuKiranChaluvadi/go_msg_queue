# How to Think Like a Database Designer: Solving the MedConnect Requirements

If you look at a massive list of database tables and feel overwhelmed, that is normal. Database designers don't memorize schemas; they **derive** them by following a logical process, tackling requirements one sentence at a time.

In this document, we will walk through the exact prompt provided in `Question.md`. We will read it line-by-line, extract the logic, and deduce *why* each table in the final architecture exists.

By following this step-by-step framework, you'll learn how to transform a vague feature request into a concrete, GDPR/HIPAA-compliant relational database schema.

---

## Phase 1: Building the Foundation (Multi-Tenancy & Actors)

Before we can build medical features, we have to establish the physical world our users exist inside.

### Thinking for Table 1: The Walled Garden (`tenant`)
*   **Reading `Question.md` (Feature 8):** *"Each hospital organization will have their own independent system. Tenants can be distributed across different regions. Tenants can have up to 10 million users."*
*   **The Logic:** If hospitals have completely independent systems, they can never see each other's data. In a database, we achieve this "independence" without actually spinning up a new database server for every hospital by using **Row-Level Security / Multi-Tenancy**. We need a table to represent these organizations.
*   **The Deduction:**
    *   Table: **`tenant`**. Every single data table in the future *must* include a `tenant_id` column to physically wall off the data.
    *   Columns needed: `id`, `name`, `region` (because the prompt mentions distribution across regions), and `type` (is it a hospital or a pharmacy?).

### Thinking for Table 2: The People (`user`)
*   **Reading `Question.md` (Intro & Features 1, 5):** *"Connects doctors and patients." / "Allow pharmacists to dispatch..."*
*   **The Logic:** We have three types of human beings: Doctors, Patients, and Pharmacists. Should we create three separate tables? A `doctor` table, `patient` table, and `pharmacist` table? 
    *   *Design check:* They all share the exact same properties. They all have a name, they all need an ID, and they all belong to an organization (Tenant). Creating three tables is redundant. We just need one table with a "label" explaining their job.
*   **The Deduction:**
    *   Table: **`user`**.
    *   Columns needed: `tenant_id` (Who do they work for/visit?), `id` (Their unique system ID), `name`, and `role` (`doctor` | `patient` | `pharmacist`).

---

## Phase 2: Core Workflows (Appointments & Notes)

Now we look at the actual clinical operations the prompt asks us to build.

### Thinking for Tables 3 & 4: Scheduling & Booking (`timeslot`, `appointment`)
*   **Reading `Question.md` (Feature 1):** *"Doctors register available timeslots. Patients... book up to one appointment with a doctor."*
*   **The Logic:** 
    1.  *Verb:* "Register timeslots". A doctor blocks off 9:00 AM on their calendar. This is a physical block of time owned by the doctor. So, we need a **`timeslot`** table.
    2.  *Verb:* "Book an appointment." When a Patient claims that Timeslot, it combines three things: The Doctor, the Patient, and the Time. When multiple nouns combine to perform an action, the action becomes a "Bridge" or "Junction" table. This is the **`appointment`** table.
*   **The Deduction:**
    *   Table: **`timeslot`** (`tenant_id`, `id`, `doctor_id`, `start_time`, `end_time`, `status='open/booked'`).
    *   Table: **`appointment`** (`tenant_id`, `id`, `doctor_id`, `patient_id`, `timeslot_id`, `status='scheduled'`). (Notice how we connect `doctor_id` and `patient_id` directly, fulfilling the prompt's rule that we must track doctor-patient limits).

### Thinking for Table 5: Dictation (`note`)
*   **Reading `Question.md` (Feature 2):** *"Doctors start dictating notes... chunks are streamed back. The service assembles chunks in sequence order and stores the complete notes... isFinal: true"*
*   **The Logic:** A doctor writes a medical note attached to an appointment. We need a place to put that text. But the prompt specifically mentions *streaming chunks* that can arrive in sequences. What happens if a network fails and chunk 2 drops, but chunk 3 (`isFinal: true`) arrives? In medicine, stitching a broken sentence together is lethal (e.g., dropping the word "not"). We must store the exact status of the stream.
*   **The Deduction:**
    *   Table: **`note`**
    *   Columns: `tenant_id`, `id`, `appointment_id`, `text`, `source='dictation'`, `status='complete/incomplete'`, `missing_chunks` (to record exactly which sequence numbers failed to arrive before the socket closed).

### Thinking for Table 6: Historical Tracking (`diagnosis`)
*   **Reading `Question.md` (Feature 4):** *"Diagnose a new disease. Dismiss a diagnosis. Get an overview of the patient at any point in time."*
*   **The Logic:** A diagnosis is a noun. It attaches to a patient. But look at the verb "Dismiss". In normal software, "Dismiss" means `DELETE FROM table`. In healthcare, deleting records violates malpractice laws! To fulfill "at any point in time," we must never delete. We must *soft-close*.
*   **The Deduction:**
    *   Table: **`diagnosis`**
    *   Columns: `tenant_id`, `id`, `patient_id`, `disease`, `diagnosed_at`, and `dismissed_at`. (If `dismissed_at` is empty/null, the disease is still active. If we want to look at history, we simply check the dates!).

---

## Phase 3: Pharmacy Workflows (Crossing Borders)

### Thinking for Tables 7 & 8: Issuing & Giving Medicine (`prescription`, `dispatch`)
*   **Reading `Question.md` (Feature 5):** *"Make follow-up prescriptions... Allow pharmacists to dispatch medicines based on active prescriptions. Prescriptions have an expiration date. Becomes unavailable after dispatch."*
*   **The Logic:** 
    1.  *Noun:* A doctor writes a prescription. It belongs to a patient and has an expiration date. We need a **`prescription`** table.
    2.  *Verb:* A pharmacist *dispatches* it. The prompt says "becomes unavailable after dispatch." We can't just change `status = dispatched` on the prescription itself because we also need to know *who* gave the medicine and *when* (for legal audit!). Therefore, the action of dispensing the drug is a Bridge Table joining the Prescription to the Pharmacist.
*   **The Deduction:**
    *   Table: **`prescription`** (`tenant_id`, `id`, `patient_id`, `appointment_id`, `medication`, `issued_at`, `expires_at`, `dispatched_at`). *Status (`active`/`dispatched`/`expired`) is **derived on read** from `dispatched_at` + `expires_at`, not stored — a stored status goes stale the moment a prescription expires. See [database-design.md §3.4](database-design.md).*
    *   Table: **`dispatch`** (`id`, `registry_prescription_id`, `pharmacy_tenant`, `pharmacist_id`, `dispatched_at`). *Because an external pharmacy is a **different tenant**, prescriptions destined for external fulfilment are published into a **national prescription registry** that lives outside every hospital and pharmacy wall, and the dispatch receipt is written **there** — never inside the issuing hospital's rows, which a pharmacist legally cannot read. See [database-design.md §3.4](database-design.md).*

---

## Phase 4: Systems & Compliance (Webhooks, Audits, Analytics)

### Thinking for Tables 9 & 10: Webhooks (`webhook`, `webhook_event_type`)
*   **Reading `Question.md` (Feature 3):** *"Patients register a webhook URL to receive real-time updates... note_added | prescription_added"*
*   **The Logic:** A patient registers a URL. That's a `webhook` table. But a patient can subscribe to *multiple* event types simultaneously (notes AND prescriptions). In relational databases, when one thing maps to many things, we use a Junction Table.
*   **The Deduction:**
    *   Table: **`webhook`** (`tenant_id`, `id`, `patient_id`, `url`).
    *   Table: **`webhook_event_type`** (`tenant_id`, `webhook_id`, `event_type`).

### Thinking for Table 11: The Ultimate Record (`event` / Audit Log)
*   **Reading `Question.md` (Features 6 & 7):** *"All changes must be auditable... track who made changes and when." / "Usage Analytics... track usages for every hospital... total appointments, active patients."*
*   **The Logic:** Feature 6 demands an iron-clad legal audit trail. Feature 7 demands querying total usage statistics. If we run analytics directly on the `appointment` and `prescription` tables, we will lock up the database and slow down the doctors currently working. How do we solve both? 
    *   We create a single, append-only **Ledger**. Every time *anything* happens in the system, we insert a standardized row into this ledger. This acts as both the HIPAA audit trail AND a massive log we can safely query for Analytics without crashing the core medical tables.
*   **The Deduction:**
    *   Table: **`event`**
    *   Columns: `tenant_id`, `id`, `type` (e.g., 'appointment_booked'), `actor_id` (who clicked the button), `entity_ref` (the ID of the appointment they changed), `payload` (JSON of the details), `occurred_at`.

---

## Final Review: Did We Solve It?

By reading the prompt sentence by sentence and applying Noun/Verb logic, Data Isolation, and Medical Compliance rules, we have perfectly derived the exact schema structure required to implement the entire prompt!

Here is the final derived structure visualized with an example "Story" running through it:

### The Resulting Tables & Example Data

**1. `tenant` & `user` (The Foundation)**
| tenant_id | id | name | role |
|---|---|---|---|
| `hosp-ada` | `doc-alice` | Dr. Alice | `doctor` |
| `hosp-ada` | `pat-bob` | Bob | `patient` |

**2. `timeslot` & `appointment` (The Booking)**
| tenant_id | id | doctor_id | patient_id | timeslot_id | status |
|---|---|---|---|---|---|
| `hosp-ada` | `appt-1` | `doc-alice` | `pat-bob` | `slot-9` | `scheduled` |

**3. `note` & `diagnosis` (Clinical Records)**
| tenant_id | id | appointment_id | content | status | missing_chunks |
|---|---|---|---|---|---|
| `hosp-ada` | `note-1` | `appt-1` | "Slight headache..." | `complete` | `{}` |

**4. `prescription` (hospital) & `dispatch` (national registry)**
| where | id | prescription | pharmacy_tenant | pharmacist_id | dispatched_at |
|---|---|---|---|---|---|
| `registry` | `disp-1` | `reg-rx-1` | `pharm-hjartat` | `pharm-johan` | 2027-03-01 10:05 |

**5. `webhook` (Live Pings) & `event` (Audit/Analytics Log)**
| tenant_id | id | type | actor_id | occurred_at |
|---|---|---|---|---|
| `hosp-ada` | `evt-1` | `appointment_booked` | `pat-bob` | 2027-03-01 08:55 |
| `hosp-ada` | `evt-2` | `note_added` | `doc-alice` | 2027-03-01 10:00 |