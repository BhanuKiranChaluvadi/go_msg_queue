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

#### Is dividing a doctor's time into individual slot rows actually practical?

Yes — this is exactly how every real patient-facing booking platform works: **Doctolib** (Europe's largest, used by France's healthcare system), **ZocDoc** (US), **NHS e-Referral Service** (UK), and **Epic's scheduling module** (the dominant hospital EHR) all use stored individual slot rows.

But here is the critical nuance: **doctors never manually create each row**. In practice there are two parts to the system:

**Part 1 — The schedule template (configured once by the doctor or admin):**

| tenant_id | doctor_id | day_of_week | start_time | end_time | slot_duration_mins | appointment_type |
|---|---|---|---|---|---|---|
| `hosp-ada` | `doc-alice` | Monday | 09:00 | 12:00 | 45 | `checkup` |
| `hosp-ada` | `doc-alice` | Monday | 13:00 | 17:00 | 20 | `follow-up` |
| `hosp-ada` | `doc-alice` | Tuesday | 09:00 | 17:00 | 45 | `checkup` |

This table captures the doctor's recurring work pattern. Notice: different appointment types get different durations — 45 minutes for a checkup, 20 minutes for a quick follow-up. This is impossible to express in a "working hours only" model.

**Part 2 — The generated timeslot rows (created automatically by the system):**

A background job reads the template and generates the actual `timeslot` rows for the next rolling window (e.g. the next 8 weeks). When Dr. Alice opens her schedule on Monday, the system has already created these rows:

| tenant_id | id | doctor_id | start_at | end_at | type | status |
|---|---|---|---|---|---|---|
| `hosp-ada` | `slot-1` | `doc-alice` | Mon 09:00 | Mon 09:45 | `checkup` | `open` |
| `hosp-ada` | `slot-2` | `doc-alice` | Mon 09:45 | Mon 10:30 | `checkup` | `open` |
| `hosp-ada` | `slot-3` | `doc-alice` | Mon 10:30 | Mon 11:15 | `checkup` | `booked` |
| `hosp-ada` | `slot-4` | `doc-alice` | Mon 11:15 | Mon 12:00 | `checkup` | `open` |
| `hosp-ada` | `slot-5` | `doc-alice` | Mon 13:00 | Mon 13:20 | `follow-up` | `open` |
| ... | ... | ... | ... | ... | ... | ... |

A patient then picks one, which flips its `status` to `booked` and creates an `appointment` row pointing at it. The doctor can also manually block individual slots (e.g. "block slot-4 for a team meeting") — something that is impossible with a working-hours-only approach.

#### Why not skip the stored rows and just compute availability on the fly?

This is Model B — store only working hours, and at query time subtract booked appointments to figure out what is free. Some systems (e.g. Google Calendar's scheduling feature) do this. Here is why healthcare does not:

| | **Model A: Stored slots (our design)** | **Model B: Computed availability** |
|---|---|---|
| Block a specific slot for lunch | ✅ flip one row to `blocked` | ❌ needs a separate "block" table anyway |
| Different durations by appointment type | ✅ each row carries its own `end_at` | ❌ hard to express per-slot variation |
| Double-booking prevention | ✅ `UNIQUE` constraint + `status` | ❌ needs `SELECT … FOR UPDATE` + careful locking |
| Patient sees exact times to pick | ✅ query open rows | ✅ compute on the fly (slow at scale) |
| Ad-hoc one-off availability (extra Saturday) | ✅ insert a few rows manually | ❌ awkward without a slot concept |
| Used by real healthcare platforms | ✅ Doctolib, ZocDoc, NHS, Epic | ❌ not used for clinical scheduling |

The stored-slot model wins for healthcare on every axis that matters clinically.

---

> **Our choice: Model A — stored slots auto-generated from a schedule template.**
>
> `doctor_schedule` (configured once) → background job → `timeslot` rows (rolling window) → patient books → `appointment` row created.
>
> This is the same model used by Doctolib, ZocDoc, NHS e-Referral, and Epic. We do not compute availability on the fly.

---

#### What about the size of the timeslot table at scale?

This is a legitimate concern. One row per slot per doctor adds up fast. Let's put real numbers on it.

A single doctor, 8 hours/day, 45-minute slots, 5 working days/week, 3 months booking window ahead:

$$\frac{8 \times 60}{45} \approx 10 \text{ slots/day} \times 65 \text{ working days} = 650 \text{ future rows per doctor}$$

Scale to a full tenant:

| Scenario | Doctors | Future slots | 5 yrs history | Total rows |
|---|---|---|---|---|
| Small clinic | 20 | 13 000 | 260 000 | ~275 000 |
| Large hospital | 500 | 325 000 | 6.5 million | ~6.8 million |
| Max tenant (1% of 10M users are doctors) | 100 000 | 65 million | 1.3 billion | ~1.4 billion |

At maximum scale this reaches billions of rows. The instinct that this is large is correct. Here are the three standard fixes used in every real scheduling system:

### Fix 1: Partition the table by date (the main fix)

**What partitioning means in plain English:** imagine the `timeslot` table is a filing cabinet. Instead of one giant drawer with every slot ever, the database automatically creates a separate drawer for each month. To the software developer writing SQL it *looks* like one table — they still write `SELECT * FROM timeslot` — but the database engine physically only opens the drawer for the month being asked about.

```
timeslot  (looks like one table to the developer)
  ├── partition: 2025-01  ← drawer for Jan 2025 (sealed, moved to cold/cheap storage)
  ├── partition: 2025-02  ← drawer for Feb 2025 (sealed, cold storage)
  ├── ...
  ├── partition: 2026-06  ← drawer for Jun 2026 (recent history, warm disk)
  ├── partition: 2026-07  ← drawer for Jul 2026 (current month, fast SSD)
  └── partition: 2026-08  ← drawer for Aug 2026 (near future, fast SSD)
```

**The result:** a patient searching for Dr. Alice's open slots in August never causes the database to open any drawer before July 2026. It does not matter if there are 1.4 billion total rows across all drawers — the query only touches the two hot drawers, which together might hold a few hundred thousand rows. The query is fast.

**In SQL** (PostgreSQL/CockroachDB):
```sql
CREATE TABLE timeslot (
    tenant_id   TEXT,
    id          TEXT,
    doctor_id   TEXT,
    start_at    TIMESTAMPTZ NOT NULL,
    end_at      TIMESTAMPTZ NOT NULL,
    status      TEXT
) PARTITION BY RANGE (start_at);

-- Each month gets its own physical partition:
CREATE TABLE timeslot_2026_07 PARTITION OF timeslot
    FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');
```
A background job creates the next month's partition automatically before it is needed.

### Fix 2: Archive sealed past data

**What "sealed" means:** once a month ends, every slot in it is either `booked` (the appointment happened) or `open` (it passed without anyone booking it — a missed slot). Either way, that slot will *never* be shown to a scheduling patient again. It is historical data only.

**The fix:** at the start of each month, the database moves the previous month's partition to a cold `timeslot_archive` table on cheap, slow storage (e.g. S3-backed object storage). The live `timeslot` table gets smaller by one month's worth of rows every month, so it never grows without bound.

```
Each month-end:
  live timeslot_2026_06  →  moved to  timeslot_archive_2026_06 (cold storage)
  live timeslot table now only holds: 2026-07, 2026-08 (the rolling window)
```

If a doctor or auditor ever needs to look up a slot from 2023, they query `timeslot_archive` — which is allowed to be slow because it is rare.

### Fix 3: Don't pre-generate all slots — generate lazily

**The problem with generating too far ahead:** if the system pre-generates 3 months of slots for every doctor the moment they set up their schedule, you get a spike of millions of inserts up front, and rows sitting unused for months.

**The fix — rolling window generation:** the `doctor_schedule` template describes the pattern. A background job (runs nightly) only ever generates slots for the **next 8 weeks**, not 3 months. As real time advances, the job generates one more week at the far end and lets the oldest week fall off to archive. The live table always holds exactly ~8 weeks of rows per doctor — a constant size, not a growing one.

```
Today is 2026-07-02. Live window: 2026-07-02 → 2026-08-27

Nightly job tomorrow:
  - Generate: week of 2026-08-28 (new far end)
  - Archive:  week of 2026-07-02 (oldest, now in the past)

Result: window is still 8 weeks. Table size stays constant.
```

This also means a patient who books 3 months in advance is fine — the system generates that future week when it gets to it, and the booking simply targets a slot that will exist by the time the job runs tonight.

### The index does the heavy lifting day-to-day

Even before any of the above, a well-designed index on the `timeslot` table means the database never scans rows it does not need.

```sql
CREATE INDEX idx_timeslot_lookup
    ON timeslot (tenant_id, doctor_id, start_at, status);
```

**What this index does in plain English:** it is like an alphabetical index at the back of a book. Instead of reading every page to find "Dr. Alice's open slots this week", the database jumps directly to the Alice section, then forward from today's date, and stops when `status` is not `open`. It reads only the relevant rows — maybe 50 — out of millions.

A 6-million-row hospital table answers "Alice's open slots this week" in **under a millisecond** with this index.

### Summary: concerns vs reality

| Your concern | Reality |
|---|---|
| "Huge table" | Yes, it grows large — this is **expected and normal** for any scheduling system |
| "Will it be slow?" | No — partitioning + indexes confine every query to a tiny slice of data |
| "Billions of rows at max scale" | Fixed by lazy generation (constant live window) + monthly archiving |
| "How do real systems cope?" | Partitioning by date + lazy slot generation + archiving old rows — all three together |

**The bottom line:** the timeslot table being large is not a design flaw. It is a solved problem at every layer of the database stack. The design is correct; it just needs the standard production treatment when you actually reach that scale.

#### Why not one combined `timeslot + appointment` table?

This is the natural question — why not just put `patient_id` directly on the timeslot row? Here is what that merged table looks like:

| tenant_id | id | doctor_id | start_at | end_at | status | patient_id | booked_at |
|---|---|---|---|---|---|---|---|
| `hosp-ada` | `slot-1` | `doc-alice` | 09:00 | 09:45 | `open` | **NULL** | **NULL** |
| `hosp-ada` | `slot-2` | `doc-alice` | 09:45 | 10:30 | `open` | **NULL** | **NULL** |
| `hosp-ada` | `slot-3` | `doc-alice` | 10:30 | 11:15 | `booked` | `pat-bob` | Mon 08:55 |

It looks fine at first. Here is why it breaks:

1.  **Half the rows have holes (`NULL`).** Every open slot must write `patient_id = NULL`. In relational databases, NULL means *"this column does not apply"* — a red flag that you have merged two different real-world things into one table. An open slot has no patient by definition. A booked appointment has no concept of "not yet claimed." They are genuinely different facts.

2.  **The booking rule becomes fragile.** The rule "a patient can hold at most one live appointment with a doctor" is enforced by a partial unique index on the `appointment` table:
    ```sql
    UNIQUE (tenant_id, doctor_id, patient_id) WHERE status = 'scheduled'
    ```
    In the merged table you must write `WHERE status = 'booked' AND patient_id IS NOT NULL`. If a bug ever inserts a row with `status = 'booked'` but no `patient_id`, the constraint silently fails to protect you.

3.  **Notes and prescriptions would point at a slot, not a booking.** Every `note` and `prescription` references `appointment_id`. In the merged table, `slot-3` *is* the appointment — so a note references the same row that also holds `start_at`/`end_at`. Now imagine a cancellation: do you null out `patient_id` to reopen the slot? That destroys the prescription references. With two tables, cancelling an appointment leaves the `timeslot` row intact (`status → open` again) and marks the `appointment` row as `cancelled`. Notes and prescriptions on the cancelled appointment are safely preserved for the audit trail.

4.  **Querying is noisier.** "Give me all of Bob's appointments" becomes `WHERE patient_id = 'pat-bob'` on the clean `appointment` table. On the merged table, every query must remember to filter out NULLs and open slots — easy to forget, impossible to get wrong when they are separate.

**The one-sentence rule:** a **timeslot** is the doctor's *offer* ("I am free at 9am"). An **appointment** is the patient's *claim* ("I am taking that slot"). Different owners, different lifecycles, different data — two tables.

*   **The Deduction:**
    *   Table: **`doctor_schedule`** (`tenant_id`, `id`, `doctor_id`, `day_of_week`, `start_time`, `end_time`, `slot_duration_mins`, `appointment_type`). The doctor's recurring template. Configured once. A background job reads this and auto-generates `timeslot` rows for the rolling booking window.
    *   Table: **`timeslot`** (`tenant_id`, `id`, `doctor_id`, `start_at`, `end_at`, `appointment_type`, `status='open/booked/blocked'`). One row per concrete bookable window, generated from the template. Doctors can also block or add individual rows manually.
    *   Table: **`appointment`** (`tenant_id`, `id`, `doctor_id`, `patient_id`, `timeslot_id`, `status='scheduled/completed/cancelled'`, `created_at`). Connecting `doctor_id` and `patient_id` directly is what lets us enforce the "at most one live booking per patient-doctor pair" rule with a single index.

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

`timeslot` — Dr. Alice's published availability:
| tenant_id | id | doctor_id | start_at | end_at | status |
|---|---|---|---|---|---|
| `hosp-ada` | `slot-9` | `doc-alice` | Mon 10:30 | Mon 11:15 | `booked` |

`appointment` — Bob's claim on that slot:
| tenant_id | id | doctor_id | patient_id | timeslot_id | status | created_at |
|---|---|---|---|---|---|---|
| `hosp-ada` | `appt-1` | `doc-alice` | `pat-bob` | `slot-9` | `scheduled` | Mon 08:55 |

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