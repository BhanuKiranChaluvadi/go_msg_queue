# PostgreSQL Healthcare Architecture: The Malmö Scenario

This document visually explains how a relational database (PostgreSQL) is structured to handle a real-world healthcare scenario, designed for someone learning about databases. 

We are focusing heavily on **data isolation**, **GDPR (European privacy laws)**, **HIPAA (medical data security)**, and strict **audit trails**. 

---

## 1. The Scenario: Healthcare in Malmö, Sweden

To understand the database, we first need to understand the real people and organizations using it. 

### The Organizations (Tenants)
In our database, an organization is called a **"Tenant"**. Data from one tenant must *never* leak into another.
*   🏥 **Skåne University Hospital (SUS)**: A massive public hospital.
*   🏥 **Capio CityKliniken Malmö**: A private clinic.
*   💊 **Apoteket Lejonet**: A local street pharmacy.
*   💊 **Apotek Hjärtat Triangeln**: A pharmacy in a shopping mall.

### The People (Users)
*   **Doctors at SUS**: Dr. Anna (Cardiology), Dr. Björn (General Practice), Dr. David (Consultant)
*   **Doctors at Capio**: Dr. Clara (Orthopedics), Dr. David (Consultant)
*   **Patients**:
    *   **Erik**: A patient who visits both SUS and Capio.
    *   **Frida**: A patient who only visits SUS.
    *   **Gustav**: A patient who only visits Capio.
*   **Pharmacists**:
    *   **Hanna**: Works at Apoteket Lejonet.
    *   **Johan**: Works at Apotek Hjärtat Triangeln.

### The Story
1. **Erik** visits **Dr. Anna** at **SUS** for chest pain. Dr. Anna writes a note and prescribes Heart Medication. 
2. Erik walks to the mall and visits **Johan** at **Apotek Hjärtat** to pick up his medication. 
3. Later, Erik twists his ankle and visits **Dr. Clara** at **Capio**. 
4. **Data Security Rule**: Dr. Clara at Capio *cannot* see the heart notes from SUS. They are completely separated by the database walls. Johan at the pharmacy can only see the "prescription order", not the medical notes.

---

## 2. GDPR, HIPAA, and Data Security Rules

Before drawing tables, here is how the database is designed to be legal and secure:

1.  **Row-Level Isolation (Multi-Tenancy)**: Every single table has a `tenant_id` column. If you log in as Dr. Clara, the software automatically adds `WHERE tenant_id = 'Capio'` to every single database lookup. It is mathematically impossible for her to accidentally see SUS data.2.  **Audit Logs (HIPAA Requirement)**: HIPAA requires knowing *exactly* who looked at or changed medical data (PHI - Protected Health Information). Real medical databases never overwrite data. Instead, they append to an "Event Log". If Dr. Anna changes a diagnosis, we keep the old one and log the new one.
3.  **Data Minimization (GDPR)**: Pharmacists are structurally blind to doctor's notes. The database tables are intentionally split so an external pharmacy only sees the `prescription` table, not the `appointment` or `note` tables.
4.  **No "Hard" Deletes**: Medical records cannot just be "deleted" if someone clicks the wrong button. The database uses "Soft Deletes" (e.g., setting a `dismissed_at` date instead of wiping the row).

---

## 3. The Database Tables (Step-by-Step)

Here is how the scenario looks inside PostgreSQL tables. *Note: In reality, IDs are long random scrambles (like `9e8d7c6b...`) but we are using short readable IDs here to help you learn.*

### Step 1: Organizations (`tenant` table)
This defines the walls of our database. 

| id (Primary Key) | name | type | region |
| :--- | :--- | :--- | :--- |
| `hosp-sus` | Skåne University Hospital | hospital | eu-north-sweden |
| `hosp-capio` | Capio CityKliniken | hospital | eu-north-sweden |
| `pharm-lejonet` | Apoteket Lejonet | pharmacy | eu-north-sweden |
| `pharm-hjartat` | Apotek Hjärtat Triangeln | pharmacy | eu-north-sweden |

### Step 2: The People (`user` table)
Everyone must belong to a tenant. The "Primary Key" (the unique identifier) combines the `tenant_id` and the `id`.

| tenant_id | id | name | role |
| :--- | :--- | :--- | :--- |
| `hosp-sus` | `doc-anna` | Dr. Anna | doctor |
| `hosp-sus` | `doc-bjorn` | Dr. Björn | doctor |
| `hosp-sus` | `doc-david` | Dr. David | doctor |
| `hosp-sus` | `doc-david2` | Dr. David | doctor |
| `hosp-sus` | `pat-erik` | Erik | patient |
| `hosp-sus` | `pat-frida` | Frida | patient |
| `hosp-capio` | `doc-clara` | Dr. Clara | doctor |
| `hosp-capio` | `doc-david` | Dr. David | doctor |
| `hosp-capio` | `pat-erik` | Erik | patient |
| `pharm-lejonet`| `pharm-hanna` | Hanna | pharmacist |
| `pharm-hjartat`| `pharm-johan` | Johan | pharmacist |

*Notice:* 
1. **Both Erik (Patient) and Dr. David (Doctor) exist twice across hospitals!** 
    *   **Patients at multiple hospitals:** Erik goes to both SUS and Capio. Because hospitals are strictly isolated, he has a separate profile in each. Capio doesn't know about Erik's profile at SUS.
    *   **Doctors at multiple hospitals:** Dr. David is a consultant who works shifts at both SUS and Capio. Just like the patient, his doctor profile is duplicated across organizations. When he logs into SUS, he cannot accidentally see his Capio patients or schedule, ensuring a strict "Chinese wall" of data security is maintained.
2. **Two doctors have the exact same name in the same hospital!**
    *   Look at `doc-david` and `doc-david2` inside `hosp-sus`. They are both named "Dr. David". The database doesn't care about human names; it only cares about the unique `id`. In a real hospital, it is completely normal to have two doctors with the same name. Because the system assigns them completely different internal IDs (`doc-david` and `doc-david2`), the database never gets confused about which Dr. David wrote a specific note.

### Step 3: Doctor Schedules (`timeslot` table)
Doctors publish when they are available.

| tenant_id | id | doctor_id | start_time | status |
| :--- | :--- | :--- | :--- | :--- |
| `hosp-sus` | `slot-1` | `doc-anna` | Monday 09:00 | booked |
| `hosp-sus` | `slot-2` | `doc-anna` | Monday 10:00 | open |
| `hosp-capio`| `slot-3` | `doc-clara`| Tuesday 14:00| booked |

### Step 4: The Meetings (`appointment` table)
When a patient books a timeslot, it bonds the Doctor, Patient, and Timeslot together. 

| tenant_id | id | doctor_id | patient_id | timeslot_id | status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `hosp-sus` | `apt-1` | `doc-anna` | `pat-erik` | `slot-1` | completed |
| `hosp-capio`| `apt-2` | `doc-clara`| `pat-erik` | `slot-3` | scheduled |

### Step 5: Medical Records (`note` and `diagnosis` tables)
Highly sensitive Protected Health Information (PHI).

**`note` table** (What the doctor wrote)
| tenant_id | id | appointment_id | content |
| :--- | :--- | :--- | :--- |
| `hosp-sus` | `note-1` | `apt-1` | "Patient reports chest pain." |

**`diagnosis` table** (The official disease)
| tenant_id | id | patient_id | disease | diagnosed_at | dismissed_at |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `hosp-sus` | `diag-1`| `pat-erik` | Arrhythmia | Oct 10 09:15 | (null) |

*Security check:* Notice they all have `hosp-sus`. If Capio queries notes for Erik, they will ask for `tenant_id = hosp-capio`. They will never see `note-1`.

### Step 6: Medicine (`prescription` tables)
This is an order for medicine. It exists as **two records**: the hospital's private clinical copy, and a de-identified copy published into the **national prescription registry** so external pharmacies can fulfil it.

**Hospital's private copy** (`prescription`, inside `hosp-sus`)
| tenant_id | id | patient_id | medication | issued_at | expires_at | dispatched_at |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `hosp-sus` | `rx-1` | `pat-erik` | Beta Blockers | Oct 10 09:15 | Nov 10 | Oct 10 11:30 |

**Published registry copy** (`registry.prescription`, *outside* every tenant)
| registry_prescription_id | issuing_tenant | medication | expires_at |
| :--- | :--- | :--- | :--- |
| `reg-rx-1` | `hosp-sus` | Beta Blockers | Nov 10 |

*Note:* there is **no stored `status` column**. Whether a prescription is `active`, `dispatched`, or `expired` is **derived on read** from `dispatched_at` and `expires_at` — so it can never go stale (e.g. read "active" the morning after it expired). The registry copy carries *what drug, for whom, until when* — never the note or diagnosis.

### Step 7: The Pharmacy Handover (`dispatch` table)
When Erik goes to the mall, Johan (the pharmacist at Hjärtat) looks up the prescription and hands Erik the meds. The database creates a "receipt" of this action.

> **Important:** the `dispatch` row does **not** live inside the hospital's wall.
> Johan works for `pharm-hjartat` and, by our own isolation rule, cannot read or
> write rows tagged `tenant_id = hosp-sus`. So cross-pharmacy fulfilment happens in
> a **national prescription registry** that lives *outside* every hospital and
> pharmacy tenant (in Sweden this is literally *e-hälsomyndigheten*'s registry).
> The hospital *publishes* a minimal, de-identified copy of the prescription into
> the registry, and the `dispatch` receipt is written there — never inside
> `hosp-sus`. The clinical record (notes, diagnosis) never leaves the hospital.
> See [database-design.md §3.4](database-design.md) for the schema.

| registry_prescription_id | dispatch_id | pharmacy_tenant (Fulfilled By) | pharmacist_id |
| :--- | :--- | :--- | :--- |
| `reg-rx-1` | `disp-1` | `pharm-hjartat` | `pharm-johan` |

*How it works*: The registry's `dispatch` table has a `UNIQUE(registry_prescription_id)` constraint. When the hospital issued `rx-1`, it published `reg-rx-1` into the national registry. Johan (at `pharm-hjartat`) fulfils it *there*. If Hanna at Apoteket Lejonet tries to fulfil `reg-rx-1` five seconds later, the unique constraint (under a serializable transaction) rejects her — exactly one winner, nationwide. The hospital's private copy is then reconciled to show `dispatched`, without Johan ever touching `hosp-sus` data.

### Step 8: The Audit Trail Log (`audit_event` table)
This is the most critical table for GDPR/HIPAA. It acts as an undisputable black box recorder of *everything* that happened. 

| tenant_id | event_id | action | performed_by | target_record | timestamp |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `hosp-sus` | `evt-100` | `appointment_booked` | `pat-erik` | `apt-1` | Oct 1 12:00 |
| `hosp-sus` | `evt-101` | `note_created` | `doc-anna` | `note-1` | Oct 10 09:10 |
| `hosp-sus` | `evt-102` | `prescription_issued`| `doc-anna` | `rx-1` | Oct 10 09:15 |
| `hosp-sus` | `evt-103` | `prescription_filled`| `pharm-johan` | `rx-1` | Oct 10 11:30 |

*How `evt-103` gets here:* the fill itself happened in the **national registry** (that is where Johan acted). The registry has its own audit log; the hospital then **reconciles** that fill back into its own trail as `evt-103` so the hospital's history is complete. Johan never wrote directly into `hosp-sus`.

If auditors ask, "Who authorized Erik's heart medication and who picked it up?", the system reads this exact table.

---

## Summary of the Journey

By looking at the tables above, you can trace Erik's exact journey:
1. Erik (`pat-erik`) booked `slot-1` with Dr. Anna (`doc-anna`) at SUS (`hosp-sus`), creating `apt-1`.
2. During the meeting, Dr. Anna wrote `note-1`, diagnosed him with Arrhythmia (`diag-1`), and ordered Beta Blockers (`rx-1`).
3. Later that day, Johan (`pharm-johan`) at Apotek Hjärtat (`pharm-hjartat`) locked the prescription by executing `disp-1`.
4. Everything was rigorously tracked in the `audit_event` table, keeping the whole process HIPAA compliant and safe.

---

## 4. The Calendar Sync Dilemma (A Real-World Edge Case)

**Question:** *If Dr. David and Erik exist in both SUS and Capio, can the database synchronize their calendars across hospitals? After all, they can only physically be in one place at a time.*

**Answer:** By database design, **NO**. And this is a feature, not a bug! 

Here is why, and how the real world handles it without breaking security:

### For Patients (Erik)
If the database automatically blocked Erik's 14:00 timeslot at Capio because he booked a 14:00 timeslot at SUS, **Capio just learned that Erik is receiving medical care somewhere else**. In healthcare, even the mere *knowledge that an appointment exists* is highly sensitive Protected Health Information (PHI). 
*   **GDPR/HIPAA Rule**: We cannot leak a patient's schedule across hospital walls. Allowing one tenant to query another tenant—even just to check "is this person busy?"—violates strict data isolation. Erik is treated as an adult and is responsible for managing his own schedule so he doesn't double-book himself.

### For Doctors (Dr. David)
This is a real operational problem. Dr. David can't be physically double-booked across two separate hospital systems working at the same time. However, we *still* cannot let Capio's database secretly talk to SUS's database to check his schedule, because it compromises the database architecture.
*   **The Real-World Solution**: External Calendar Sync.
    Dr. David connects his SUS account to his personal Outlook or Google Calendar. He also connects his Capio account to that same external calendar. 
    1. If he opens a timeslot and books a surgery at SUS, the SUS system pushes a "Busy" calendar block to his Outlook via an API.
    2. The Capio system reads from his Outlook, sees a "Busy" block at that time, and refuses to let Capio patients book that slot.
    *Result:* The databases never query each other. The "Chinese Wall" remains fully intact, but Dr. David's physical time is securely managed using a third-party synchronization tool.

---

## 5. Advanced HIPAA & GDPR Edge Cases

To truly design a healthcare database, you must assume people will try to abuse it or assert conflicting legal rights. Here is how the database architecture handles three massive real-world legal and security challenges:

### Case 1: The GDPR "Right to be Forgotten" vs. Medical Malpractice Laws
**Scenario:** Erik is angry with SUS. He sends an email invoking his GDPR "Right to be Forgotten" and demands: *"Delete all my data from your database immediately."*

**The Dilemma:** GDPR says you must delete him. However, Medical Laws (like Patientdatalagen in Sweden or HIPAA in the US) state that clinical records MUST be kept for ~10 years to prevent doctors from covering up medical malpractice. If Dr. Anna gave Erik the wrong medicine, Erik cannot be allowed to delete the proof!
*   **The Database Rule:** Medical Law trumps GDPR for clinical data. We **ABSOLUTELY CANNOT** run `DELETE FROM user WHERE id = 'pat-erik';`. If we did, the database would break because `note` and `prescription` tables rely on his `patient_id`.
*   **The Database Solution (Pseudonymization):**
    1. We delete his row from the `webhook` table (so he stops getting text messages — standard GDPR).
    2. We wipe his name, email, and phone number from the `user` table. 
    3. We update his name to `Deleted_User_12893`. 
    4. The clinical records (`note`, `diagnosis`, `prescription`) remain untouched, safely linking back to a random ID `pat-erik` that no longer holds his phone number or personal identity. We satisfied privacy laws without breaking the medical integrity ledger!

### Case 2: "Break The Glass" (Emergency Override)
**Scenario:** Erik is brought into the Capio ER unconscious after a car crash. Dr. Clara urgently needs to know if Erik has any heart conditions or is on Beta Blockers. However, Erik’s heart records are locked behind the `hosp-sus` tenant wall. Erik cannot give consent because he is unconscious.

**The Dilemma:** The strict `WHERE tenant_id = 'hosp-capio'` rule prevents Dr. Clara from seeing the SUS database. A database designer cannot just "remove the wall"—that destroys the whole architecture. 
*   **The Real-World Solution:** A shared emergency interface (like the *Nationell Patientöversikt* in Sweden). 
    *   The database has a highly restricted API endpoint specifically for cross-tenant emergencies. Dr. Clara clicks an aggressive red button on her screen: **"Break The Glass (Life-Threatening Emergency)"**.
    *   The system *temporarily* allows access to `rx-1` and `diag-1`, but simultaneously fires off a massive alert.
    *   It forcefully writes a specialized row into the `audit_event` table: `action: EMERGENCY_BREAK_GLASS_ACCESS`. 
    *   *Result:* Privacy was breached to save a life, but the **Audit Log** captured the exact timestamp, doctor identity, and justification. Hospital lawyers and security teams review "Break Glass" database logs every single morning. If Dr. Clara was just snooping on a celebrity patient, she gets fired and prosecuted.

### Case 3: Rogue Administrators (Protecting the Audit Log)
**Scenario:** A Database Administrator (DBA) working at SUS's server facility is bribed. They are asked to cover up an illegal medical procedure by changing the log in the `audit_event` table. They log directly into PostgreSQL and try to run `UPDATE audit_event SET action = '...' WHERE id = 'evt-101';`.

**The Dilemma:** If someone with master database access can rewrite the logs, the hospital fails its HIPAA security audit. Logs must be mathematically irrefutable.
*   **The Database Solution (Immutable Ledger):** 
    1. **Append-only permissions:** the application's database role is granted **INSERT and SELECT only** on `audit_event` — no `UPDATE`, no `DELETE`. A rogue admin's `UPDATE` is rejected because the privilege simply does not exist.
    2. **Engine-specific enforcement:** on **PostgreSQL** you can additionally install a `TRIGGER` that hard-rejects any `UPDATE`/`DELETE` on the table. On **CockroachDB** (our chosen engine), trigger support is limited/absent, so we rely on the permission model above plus the hash chain below rather than triggers.
    3. **Cryptographic Hashing:** each new row includes a hash of the *previous* row's `(id, occurred_at, hash)` (like a blockchain). If anyone alters `evt-101`, the mathematical link to `evt-102` breaks, and a periodic verifier detects the tampering immediately — this works on *any* engine.

---

## 6. Why Not a Centralized "Persona" Table?

**Question:** *Why duplicate Erik and Dr. David across hospitals? Why not create a single `persona` table holding everyone in the world `(id, name, role)`, and then use a "bridge table" to connect the Persona to the Hospital Tenant?*

**Answer:** If this were Facebook or Uber, a central `persona` table is exactly what you would do. But in HealthTech, creating a global centralized "Persona" table violates strict Multi-Tenancy security rules. 

Here are the reasons why healthcare databases intentionally avoid global user tables:

### Problem 1: GDPR "Right to be Forgotten" Collisions
Imagine Erik invokes his GDPR rights against **Capio** (he wants Capio to delete his data). 
If Erik exists in a central `persona` table, updating or deleting that central row would instantly affect his records at **SUS**. But Erik did *not* invoke his GDPR rights against SUS! A central table inextricably links the legal lifecycle of the patient across hospitals. By giving him completely separate roles per tenant, Capio can locally pseudonymize their "Erik" without touching or corrupting the SUS "Erik".

### Problem 2: Bypassing the Data Wall
If the primary key of a user is a global `persona_id`, developers will inevitably write SQL queries that join clinical records across hospitals. 
*   `SELECT * FROM diagnosis WHERE persona_id = 'erik_global'`. 
That perfectly valid SQL query just pulled Erik's heart condition from SUS and his sprained ankle from Capio onto the same screen. The multi-tenant isolation wall has been completely breached at the database layer. By forcing the Primary Key to explicitly require `tenant_id`, developers *must* state which hospital they are querying, making accidental cross-hospital leaks mathematically impossible at the SQL level.

### Problem 3: Malicious Alterations
What if a malicious actor gains access to Capio's system and changes Dr. David's global Persona name to "Mickey Mouse"? Because Dr. David at SUS points to the exact same global Persona row, his name at SUS officially becomes Mickey Mouse too. An attack on one hospital should *never* compromise the data integrity of another hospital. 

**Conclusion:** 
In strict Multi-Tenant systems where hospitals legally own their siloed data, **"Duplication is Isolation"**. We intentionally duplicate the user profile so that each hospital holds 100% legal, logical, and structural ownership over their version of that person. By giving each tenant their own localized copy of the person, a hospital has 100% legal and structural ownership over their data.

### The Payoff: What Do We Actually Gain?

Duplicating the persona (having a separate "Erik" row in every hospital he visits) might seem inefficient at first glance, but here is exactly what we get in return for doing it this way:

1. **GDPR Compliance (Granular Control):** Erik legally holds separate contracts with SUS and Capio. Duplicated rows mean Erik can grant, modify, or revoke consent (e.g., "Right to be Forgotten") at Capio independently, without accidentally breaking his ongoing care at SUS. The data perfectly mirrors the real-world legal boundaries.
2. **HIPAA Compliance (Perfect Isolation):** By completely lacking a centralized connecting table, there is no "God View" in the database. Even if a hacker compromises Capio's system, there is no relational link to follow to discover that Erik is *also* a patient at SUS. The blast radius of a breach is contained.
3. **Computational Complexity (Faster Local Queries):** A global `persona` table would quickly become a massive bottleneck containing hundreds of millions of rows. By duplicating users into their local tenant walls, the database can easily "shard" (slice) the data. If Capio is in Malmö, all Capio users can be stored physically on a Malmö server. Queries are blazingly fast because the database only ever searches within the isolated Capio slice, never scanning globally.
4. **Coding Simplicity:** Software Engineers don't have to write complex `JOIN` statements across massive global bridge tables just to load a patient's name on a screen. Every single query is simply scoped by `tenant_id`. It dramatically lowers the cognitive load on developers, reducing the chance of a programmer making a mistake that leaks data.

### The Trade-offs: What Are the Negatives?

There are no perfect solutions in software architecture, only trade-offs. By choosing strict isolation and duplication instead of a central table, we accept the following downsides:

1. **The Burden of Updates (Data Sync):** If Erik changes his phone number or moves to a new house, he must update his profile at both SUS *and* Capio independently. There is no magical "central profile" that updates everywhere at once. 
2. **No "Single Pane of Glass" for the Patient:** If Erik logs into a single mobile app and wants to see his prescriptions from both hospitals on one screen, the database cannot do it. Building a unified patient portal requires entirely separate, highly regulated federation APIs (like national health gateways) that pull from multiple databases one-by-one and merge the results on the screen.
3. **Extra Storage Space:** We are storing the string "Erik" and his details twice, taking up more disk space. However, in modern cloud computing, storage arrays are incredibly cheap, whereas HIPAA violation fines are incredibly expensive. We trade cheap disk space for expensive legal security.

---

## 7. Distributed Databases: Can a table live on multiple servers?

**Question:** *If a hospital chain has 10 million users spanning multiple cities, does one giant physical server sit in a room holding the entire table? Can parts of a table be placed on different servers?*

**Answer:** YES! This is exactly how modern databases actually handle massive scale, and it is called **Horizontal Partitioning** (or **Sharding**). 

Because we smartly designed the Primary Key of every table to start with `tenant_id`, modern distributed databases (like CockroachDB or clustered PostgreSQL) can easily slice a single table into physically separated pieces:

*   **The Magic of Sharding:** Imagine the `user` table has 500 million rows across 50 different hospital tenants. The database engine automatically cuts the table vertically with an invisible knife based on the `tenant_id`.
*   **Geographic Pinning (Data Residency):** The database takes the "slice" (shard) of data belonging to `tenant_id = 'hosp-sus'` and physically stores it on a server rack located in Malmö. It takes the slice belonging to a hospital in Stockholm and physically stores it on a server in Stockholm. 
*   **The Developer Illusion:** To a software engineer, this partitioning is completely invisible! They just write standard SQL like `SELECT * FROM user`, and it looks like one massive, unbroken table on their screen. The database engine acts as a magic traffic cop behind the scenes, instantly routing the query to the correct physical server in the correct city based on the `tenant_id`.

This physical splitting of tables is exactly how modern architectures handle infinite scaling without crashing, ensuring that local data physically stays on local servers!