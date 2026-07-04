# Hands-On PostgreSQL Walkthrough: Building `medconnect`

This document is a **complete, runnable log** of building the `medconnect` database by hand
in `psql`, in the exact order we did it. It is written for someone new to databases —
every command is followed by **what it does and why**, and every misconception we ran
into along the way is captured so you don't have to relearn it.

> **How to use this file:** commands are numbered in the order to run them. If your
> database gets wiped or you want to start fresh, run every "Step" block top to bottom.
> Sections marked **🔜 Not done yet** are the planned next steps.

---

## Schema at a glance (all tables built so far)

A quick reference of every table that exists right now, before diving into the
step-by-step walkthrough below. `PK` = primary key column(s), `FK →` = foreign key
pointing at another table.

### `public.tenant`
| Column | Type | Notes |
|---|---|---|
| `id` **PK** | `TEXT` | manually chosen slug, e.g. `hosp-ada` |
| `name` | `TEXT` | |
| `region` | `TEXT` | e.g. `eu-west` |
| `type` | `TEXT` | `CHECK`: `hospital` \| `pharmacy` |

### `public."user"`
| Column | Type | Notes |
|---|---|---|
| `tenant_id` **PK, FK →** `tenant.id` | `TEXT` | |
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `role` | `TEXT` | `CHECK`: `doctor` \| `patient` \| `pharmacist` |
| `name` | `TEXT` | not unique — duplicates allowed |

### `public.timeslot`
| Column | Type | Notes |
|---|---|---|
| `tenant_id` **PK, FK →** `tenant.id` | `TEXT` | |
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `doctor_id` **FK →** `"user"(tenant_id, id)` | `TEXT` | composite FK |
| `start_at` | `TIMESTAMPTZ` | |
| `end_at` | `TIMESTAMPTZ` | |
| `status` | `TEXT` | `CHECK`: `open` \| `booked`, default `open` |
| — | | `UNIQUE (tenant_id, doctor_id, start_at)` — no duplicate slots |

### `public.appointment`
| Column | Type | Notes |
|---|---|---|
| `tenant_id` **PK, FK →** `tenant.id` | `TEXT` | |
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `doctor_id` **FK →** `"user"(tenant_id, id)` | `TEXT` | |
| `patient_id` **FK →** `"user"(tenant_id, id)` | `TEXT` | |
| `timeslot_id` **FK →** `timeslot(tenant_id, id)` | `TEXT` | |
| `status` | `TEXT` | `CHECK`: `scheduled` \| `completed` \| `cancelled`, default `scheduled` |
| `created_at` | `TIMESTAMPTZ` | default `now()` |
| — | | partial `UNIQUE INDEX (tenant_id, doctor_id, patient_id) WHERE status='scheduled'` — booking limit |

### `public.note`
| Column | Type | Notes |
|---|---|---|
| `tenant_id` **PK, FK →** `tenant.id` | `TEXT` | |
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `appointment_id` **FK →** `appointment(tenant_id, id)` | `TEXT` | only FK — doctor/patient reached via join |
| `text` | `TEXT` | full assembled note content |
| `source` | `TEXT` | `CHECK`: `manual` \| `dictation`, default `manual` |
| `status` | `TEXT` | `CHECK`: `complete` \| `incomplete`, default `complete` |
| `missing_chunks` | `INTEGER[]` | default `'{}'` — array of missing sequence numbers |
| `created_at` | `TIMESTAMPTZ` | default `now()` |

### `public.diagnosis`
| Column | Type | Notes |
|---|---|---|
| `tenant_id` **PK, FK →** `tenant.id` | `TEXT` | |
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `patient_id` **FK →** `"user"(tenant_id, id)` | `TEXT` | not unique — a patient can have many diagnoses |
| `disease` | `TEXT` | |
| `diagnosed_at` | `TIMESTAMPTZ` | default `now()` |
| `dismissed_at` | `TIMESTAMPTZ` **NULLable** | `NULL` = still active (soft delete) |

### `public.prescription`
| Column | Type | Notes |
|---|---|---|
| `tenant_id` **PK, FK →** `tenant.id` | `TEXT` | |
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `appointment_id` **FK →** `appointment(tenant_id, id)` | `TEXT` | |
| `patient_id` **FK →** `"user"(tenant_id, id)` | `TEXT` | |
| `medication` | `TEXT` | one row per drug, never combined |
| `issued_at` | `TIMESTAMPTZ` | default `now()` |
| `expires_at` | `TIMESTAMPTZ` | |
| `dispatched_at` | `TIMESTAMPTZ` **NULLable** | no stored `status` — derived on read |

### `registry.prescription` (separate schema — outside any single tenant)
| Column | Type | Notes |
|---|---|---|
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `issuing_tenant` **FK →** `tenant.id` | `TEXT` | which hospital published this |
| `hospital_prescription_id` | `TEXT` | link back to `public.prescription.id` |
| `medication` | `TEXT` | de-identified — no patient/appointment link |
| `expires_at` | `TIMESTAMPTZ` | |
| `published_at` | `TIMESTAMPTZ` | default `now()` |

### `registry.dispatch` (separate schema)
| Column | Type | Notes |
|---|---|---|
| `id` **PK** | `TEXT` | auto: `gen_random_uuid()` |
| `registry_prescription_id` **UNIQUE, FK →** `registry.prescription.id` | `TEXT` | `UNIQUE` = exactly-once dispatch |
| `pharmacy_tenant` **FK →** `tenant.id` | `TEXT` | |
| `pharmacist_id` | `TEXT` | no FK — different tenant's `user`, isolation preserved |
| `dispatched_at` | `TIMESTAMPTZ` | default `now()` |

**Not yet built:** `webhook`, `webhook_event_type`, `event` (audit/analytics log),
`doctor_schedule` (recurring slot template). See "🔜 Tables not built yet" below.

---

## 0. Connecting to Postgres

### Concept: the dev container network

Because `.devcontainer/docker-compose.yml` sets `network_mode: service:db` on the `app`
container, Postgres is reachable at `localhost:5432` from the terminal **with no port
forwarding needed**. Port forwarding is only required if you want to connect from tools
running on your actual laptop (TablePlus, DBeaver, etc.), not from the terminal inside
the dev container.

### Command: one-shot connection test

```bash
PGPASSWORD=postgres psql -h localhost -U postgres -d postgres -c '\conninfo'
```

**Flag-by-flag:**

| Flag | Stands for | Meaning |
|---|---|---|
| `PGPASSWORD=postgres` | password (env var) | supplies the password so psql doesn't prompt for it |
| `psql` | the client program | the command-line tool that talks to Postgres |
| `-h localhost` | **h**ost | the machine running Postgres (here: the `db` container, reachable as `localhost`) |
| `-U postgres` | **U**ser | which database user to log in as |
| `-d postgres` | **d**atabase | which database inside the server to connect to (`postgres` is the default that always exists) |
| `-c '...'` | **c**ommand | run this one command, then exit immediately (no interactive session) |

**Mental model:** `-h` is the street address of the building, `-U` is your name badge,
`-d` is which room you walk into, `-c` is a sticky note of one thing to do before leaving.

### Misconception we hit: confusing `1` and `l`, and getting stuck mid-statement

- `\l` (lowercase **L**) lists databases. Typing `\1` (the number one) does nothing —
  they look identical in many fonts.
- If your prompt shows `postgres-#` instead of `postgres=#`, psql thinks your SQL
  statement is **unfinished** (missing a `;`). Type `;` and press Enter, or press
  `Ctrl+C`, to get back to a clean prompt.
- `\c medconnect` (inside psql) switches databases. Typing the bash command
  `psql -h ... -d medconnect` *while already inside psql* does **not** work — it gets
  swallowed as garbage input. Only run `psql ...` from a real bash shell.

### Clearing the screen inside psql

```
\! clear
```
or simply press `Ctrl+L`. (`\!` tells psql "run this as a shell command instead of SQL".)

---

## 1. Creating the database

```bash
PGPASSWORD=postgres psql -h localhost -U postgres -d postgres -c "CREATE DATABASE medconnect;"
```
Creates a brand new, empty database called `medconnect`, as a **sibling** of `postgres`
— not nested inside it. `CREATE DATABASE` is a server-level command; it doesn't matter
which database you're "in" when you run it.

```bash
PGPASSWORD=postgres psql -h localhost -U postgres -d postgres -c "\l"
```
Lists all databases on the server — confirms `medconnect` now exists alongside `postgres`.

**Connect directly to it for everything from here on:**
```bash
PGPASSWORD=postgres psql -h localhost -U postgres -d medconnect
```
Prompt should now read `medconnect=#`.

---

## 2. The `tenant` table (hospitals & pharmacies)

```sql
CREATE TABLE tenant (
    id     TEXT PRIMARY KEY,
    name   TEXT NOT NULL,
    region TEXT NOT NULL,
    type   TEXT NOT NULL CHECK (type IN ('hospital', 'pharmacy'))
);
```

**Line by line:**
- `id TEXT PRIMARY KEY` — a single-column primary key. Tenant ids are **manually chosen,
  meaningful slugs** (like `hosp-ada`), not auto-generated — hospitals sign up rarely and
  deliberately, unlike users who are created constantly.
- `CHECK (type IN (...))` — a **CHECK constraint**: Postgres rejects any row where
  `type` isn't exactly `'hospital'` or `'pharmacy'`.

**Inspect it:**
```sql
\d tenant
```

**Insert the first tenant:**
```sql
INSERT INTO tenant (id, name, region, type)
VALUES ('hosp-ada', 'Ada General Hospital', 'eu-west', 'hospital');
```

**Insert the rest in one multi-row statement (Malmö scenario):**
```sql
INSERT INTO tenant (id, name, region, type) VALUES
    ('hosp-capio', 'Capio CityKliniken', 'eu-north-sweden', 'hospital'),
    ('pharm-lejonet', 'Apoteket Lejonet', 'eu-north-sweden', 'pharmacy'),
    ('pharm-hjartat', 'Apotek Hjärtat Triangeln', 'eu-north-sweden', 'pharmacy');
```
`INSERT 0 3` means: 3 rows inserted (the `0` is a legacy OID field, always ignore it).

**View everything:**
```sql
SELECT * FROM tenant;
```

### Misconception: "does the CHECK constraint actually protect us?"
Yes — try `INSERT INTO tenant (...) VALUES ('bad-1', 'Fake Corp', 'eu-west', 'bank');`
and Postgres rejects it with `violates check constraint "tenant_type_check"`.

### Why isn't `tenant.id` auto-generated like other tables will be?
Tenant ids are rare, deliberate, and human-readable on purpose (like choosing a
username at signup) — there's no collision risk worth solving with randomness. Contrast
this with `user.id` below, which **must** be random because doctors/patients are created
constantly and can share names.

---

## 3. The `user` table (doctors, patients, pharmacists)

### ⚠️ Gotcha: `user` is a reserved SQL keyword

You must wrap it in double quotes — `"user"` — every time you reference it, or Postgres
gets confused with its built-in meaning ("the current logged-in database user").

```sql
CREATE TABLE "user" (
    tenant_id TEXT NOT NULL REFERENCES tenant(id),
    id        TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    role      TEXT NOT NULL CHECK (role IN ('doctor', 'patient', 'pharmacist')),
    name      TEXT NOT NULL,
    PRIMARY KEY (tenant_id, id)
);
```

**New concepts introduced here:**

- **`REFERENCES tenant(id)` = a foreign key.** The keyword `REFERENCES` is what creates
  it. It means: *"any value in this column must already exist as an `id` in `tenant` —
  otherwise, reject the insert."* Confirmed by `\d "user"` showing
  `"user_tenant_id_fkey" FOREIGN KEY (tenant_id) REFERENCES tenant(id)`.
- **`DEFAULT gen_random_uuid()::TEXT` = auto-generated id.** If you don't supply an `id`,
  Postgres invents a random 128-bit value automatically. `::TEXT` converts it from
  Postgres's native `uuid` type to plain text, matching `tenant.id`'s type.
- **`PRIMARY KEY (tenant_id, id)` = a composite (multi-column) primary key**, unlike
  `tenant`'s single-column one. Written as its own line at the bottom, not inline on one
  column, because uniqueness here is only guaranteed by the **pair** of columns together.

**Inspect it:**
```sql
\d "user"
```

**Insert real people (note: no `id` column supplied — it's auto-generated):**
```sql
INSERT INTO "user" (tenant_id, role, name) VALUES
    ('hosp-ada', 'doctor', 'Dr. Anna'),
    ('hosp-ada', 'doctor', 'Dr. David'),
    ('hosp-ada', 'patient', 'Erik');

INSERT INTO "user" (tenant_id, role, name) VALUES
    ('hosp-capio', 'doctor', 'Dr. David'),
    ('hosp-capio', 'patient', 'Erik');

INSERT INTO "user" (tenant_id, role, name) VALUES
    ('pharm-lejonet', 'pharmacist', 'Hanna'),
    ('pharm-hjartat', 'pharmacist', 'Johan');
```
**Key demonstration:** "Dr. David" and "Erik" each now exist as **two separate rows** —
one per hospital, each with its own random `id`. Same name, same human, but completely
independent, isolated profiles — "duplication is isolation."

```sql
SELECT * FROM "user" ORDER BY tenant_id, name;
```

### Misconceptions clarified here

**"Does `id` need to be unique? Can two people be named Alice?"**
Yes to both, and they don't conflict — `name` and `id` are different columns with
different rules. `name` is never checked for uniqueness (two "Dr. Alice" rows are fine).
Only `id` — the invisible random value — must be unique (scoped to the tenant), because
it's what other tables (`note`, `prescription`, etc.) will point at to say *exactly*
which row they mean.

**"Two indexes in one line?"**
```
Indexes:
    "user_pkey" PRIMARY KEY, btree (tenant_id, id)
```
This is **one index**, covering **two columns together** — not two separate indexes.
Reading it: `"user_pkey"` = the index's name, `PRIMARY KEY` = what kind of rule it
enforces, `btree` = the internal data structure (a sorted tree, the default and most
common kind), `(tenant_id, id)` = both columns it spans, as one combined value (like a
phone book sorted by last name, then first name — one structure, two fields).

**"Why is the FK named `user_tenant_id_fkey` and not just `tenant_id`?"**
A **column name** labels a data slot. A **constraint name** labels a *rule* applied to
it. One column can have several rules stacked on it (e.g. `role` has both `NOT NULL`
and a `CHECK`), so each rule needs its own name to be individually addressed (e.g. to
drop just one later: `ALTER TABLE "user" DROP CONSTRAINT user_tenant_id_fkey;`).
Postgres auto-generates names as `<table>_<column>_<type>`.

**"Is an index different from the column itself?"**
Yes, completely. A **column** stores your actual data. An **index** is a separate,
hidden helper structure Postgres builds to make *searching* that data fast — like the
alphabetical index at the back of a book vs. the book's actual pages. A column can have
zero, one, or even multiple indexes on it.

---

## 4. The `timeslot` table (doctor availability)

```sql
CREATE TABLE timeslot (
    tenant_id TEXT NOT NULL,
    id        TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    doctor_id TEXT NOT NULL,
    start_at  TIMESTAMPTZ NOT NULL,
    end_at    TIMESTAMPTZ NOT NULL,
    status    TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'booked')),
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id) REFERENCES tenant(id),
    FOREIGN KEY (tenant_id, doctor_id) REFERENCES "user" (tenant_id, id)
);
```

### New concept: composite foreign keys

```
FOREIGN KEY (tenant_id, doctor_id) REFERENCES "user" (tenant_id, id)
             ↑            ↑                            ↑        ↑
     columns in THIS table (timeslot)         columns in THAT table (user)
                                             (must be its PRIMARY KEY / UNIQUE)
```

Why not just `FOREIGN KEY (doctor_id) REFERENCES "user"(id)`? Two reasons:
1. **Postgres won't allow it.** A foreign key must point at something already declared
   unique on the other side. Only the *pair* `(tenant_id, id)` is unique in `user` — `id`
   alone has no such guarantee, so Postgres would reject a single-column reference.
2. **It's the actual security mechanism.** Chaining `tenant_id` alongside `doctor_id`
   guarantees the doctor belongs to the *same* tenant as this timeslot — preventing a
   timeslot in one hospital from ever pointing at a doctor from a different hospital.

**Verify:**
```sql
\d timeslot
```

### Adding a direct foreign key to `tenant` (belt-and-suspenders)

Since the table already existed, we used `ALTER TABLE` to add a second, independent FK
directly to `tenant` (a table can have multiple foreign keys, even ones touching the
same column indirectly):

```sql
ALTER TABLE timeslot
    ADD CONSTRAINT timeslot_tenant_id_fkey
    FOREIGN KEY (tenant_id) REFERENCES tenant(id);
```

### Inserting timeslots without knowing the doctor's random `id`

```sql
INSERT INTO timeslot (tenant_id, doctor_id, start_at, end_at, status)
SELECT tenant_id, id, '2026-07-06 09:00+00', '2026-07-06 09:45+00', 'open'
FROM "user"
WHERE tenant_id = 'hosp-ada' AND name = 'Dr. Anna';

INSERT INTO timeslot (tenant_id, doctor_id, start_at, end_at, status)
SELECT tenant_id, id, '2026-07-06 10:00+00', '2026-07-06 10:45+00', 'open'
FROM "user"
WHERE tenant_id = 'hosp-ada' AND name = 'Dr. Anna';
```

**New concept: `INSERT ... SELECT`.** Instead of typing literal `VALUES`, we `SELECT`
values from another table at insert time — here, looking up Dr. Anna's real `tenant_id`
and `id` and feeding them straight into the new row. Essential whenever you don't know a
random id by heart.

**Verify with a JOIN (shows doctor names instead of raw UUIDs):**
```sql
SELECT t.start_at, t.end_at, t.status, u.name AS doctor_name
FROM timeslot t
JOIN "user" u ON t.tenant_id = u.tenant_id AND t.doctor_id = u.id
ORDER BY t.start_at;
```

### Mistake we made and fixed: accidental duplicate row

Pasting the second `INSERT ... SELECT` twice created **two identical 10:00 slots**
(different random `id`s, same time/doctor). Nothing was stopping it — no rule existed
yet. Fix:

```sql
-- delete by the specific duplicate's id (NOT by start_at — both duplicates share that!)
DELETE FROM timeslot WHERE id = '<the-duplicate-uuid>';
```

**Then prevent it from recurring:**
```sql
ALTER TABLE timeslot
    ADD CONSTRAINT timeslot_no_duplicate_slot
    UNIQUE (tenant_id, doctor_id, start_at);
```
A `UNIQUE` constraint on inserting the *same* doctor + same start time twice now fails
with `duplicate key value violates unique constraint`, instead of silently duplicating.

### Misconception: "why did `UNIQUE` show under 'Indexes', not 'Check constraints'?"
Because `CHECK` is a simple yes/no expression on one row (no need to look at other
rows), but `UNIQUE` must compare against *every other row* — which requires Postgres to
build a hidden **index** behind the scenes to do that check quickly. `PRIMARY KEY` works
the same way. `CHECK` never needs a supporting index; `UNIQUE`/`PRIMARY KEY` always do.

### Why not merge `timeslot` and `appointment` into one table?
(See docs/database-design-thinking-process.md for the full walkthrough with tables.)
Short version: a timeslot is the doctor's *offer* ("I'm free at 9am"); an appointment is
the patient's *claim* on it. Merging forces every open slot to have NULL patient
columns and every booked slot to lose its "not yet claimed" meaning — a sign two
different real-world facts were mashed into one table.

### 🔜 Not done yet: the `doctor_schedule` recurring template + lazy generation
For real scale, doctors don't hand-create every slot — they configure a recurring
weekly template, and a background job auto-generates rows for a rolling window (see
`database-design-thinking-process.md` for the full design). We have not built this
table yet; every timeslot above was inserted by hand for learning purposes.

---

## 5. The `appointment` table (the booking)

```sql
CREATE TABLE appointment (
    tenant_id   TEXT NOT NULL,
    id          TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    doctor_id   TEXT NOT NULL,
    patient_id  TEXT NOT NULL,
    timeslot_id TEXT NOT NULL,
    status      TEXT NOT NULL DEFAULT 'scheduled' CHECK (status IN ('scheduled', 'completed', 'cancelled')),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id) REFERENCES tenant(id),
    FOREIGN KEY (tenant_id, doctor_id) REFERENCES "user" (tenant_id, id),
    FOREIGN KEY (tenant_id, patient_id) REFERENCES "user" (tenant_id, id),
    FOREIGN KEY (tenant_id, timeslot_id) REFERENCES timeslot (tenant_id, id)
);
```
```sql
\d appointment
```

**`DEFAULT now()`** — a built-in function returning the current timestamp; Postgres
stamps `created_at` automatically, we never set it ourselves.

### Misconception: "why not one combined FK for doctor_id + patient_id?"
i.e. why not `FOREIGN KEY (tenant_id, doctor_id, patient_id) REFERENCES "user" (tenant_id, id)`?
Two reasons it's wrong:
1. **Column-count mismatch** — 3 columns on the left, only 2 on the right. Invalid SQL.
2. **Conceptually broken even if counts matched** — it would ask Postgres to find *one*
   `user` row where `id` equals **both** `doctor_id` and `patient_id` simultaneously,
   meaning the doctor and patient would have to be the same person. They're two
   independent relationships into the same table and need **two separate** FK
   constraints — like looking up mom's number and dad's number as two separate
   contacts-app searches, not one combined search.

### Misconception: "why does `appointment` duplicate `doctor_id` when `timeslot` already has it?"
This IS a deliberate exception to "don't duplicate," for three concrete, provable reasons:
1. **The booking-limit index needs it locally** — an index can only be built on columns
   physically in the same table; it can't reach into `timeslot`.
2. **"Doctor's next appointments" is a frequent, latency-sensitive query** — having
   `doctor_id` directly avoids a mandatory join for a very common lookup.
3. **Resilience** — if a timeslot is ever archived/deleted later, the appointment's
   history (who the doctor was) survives independently.

Contrast: `note` does **not** duplicate `doctor_id`/`patient_id` from `appointment`,
because none of these three justifications apply there — no index needs it, no
hot-path query needs it, nothing about `note`'s lifecycle depends on it. **Normalize by
default; only duplicate when you can point to a concrete need.**

### The booking-limit rule: a partial unique index

```sql
CREATE UNIQUE INDEX appointment_one_active_per_doctor_patient
    ON appointment (tenant_id, doctor_id, patient_id)
    WHERE status = 'scheduled';
```

**New concept: partial index.** The `WHERE` clause means the uniqueness rule only
applies to rows where `status = 'scheduled'` — a patient can rebook the same doctor
later, as long as the earlier appointment is `completed`/`cancelled`. A plain `UNIQUE`
constraint (no `WHERE`) is not allowed at the table-constraint level — partial rules
require `CREATE UNIQUE INDEX ... WHERE` directly.

### New concept: `\gset` — saving query results as psql variables

```sql
SELECT id AS doctor_id FROM "user" WHERE tenant_id = 'hosp-ada' AND name = 'Dr. Anna' \gset
SELECT id AS patient_id FROM "user" WHERE tenant_id = 'hosp-ada' AND name = 'Erik' \gset
SELECT id AS timeslot_id FROM timeslot WHERE tenant_id = 'hosp-ada' AND start_at = '2026-07-06 09:00+00' \gset
```
`\gset` is psql-only (not standard SQL): it stores a query's output columns into psql
variables (`:doctor_id`, `:patient_id`, `:timeslot_id`) for reuse in later commands.

> **⚠️ Mistake we hit: paste them ONE AT A TIME.** Pasting all three lines together
> caused psql to misparse — only the *first* `\gset` bound correctly, and the rest of
> the pasted text was swallowed as stray arguments (visible as repeated
> `\gset: extra argument "..." ignored` errors). **Run each line separately, pressing
> Enter after each one.** Verify before continuing:
> ```sql
> \echo :doctor_id
> \echo :patient_id
> \echo :timeslot_id
> ```
> Each should print a real UUID, never the literal text `:doctor_id`.

**Book the appointment, and mark the timeslot booked:**
```sql
INSERT INTO appointment (tenant_id, doctor_id, patient_id, timeslot_id, status)
VALUES ('hosp-ada', :'doctor_id', :'patient_id', :'timeslot_id', 'scheduled');

UPDATE timeslot SET status = 'booked' WHERE id = :'timeslot_id';
```
(`:'doctor_id'` — the colon substitutes the variable; the quotes insert it safely as text.)

**Verify the whole booking, readably:**
```sql
SELECT a.status AS appointment_status, d.name AS doctor, p.name AS patient, t.start_at, t.status AS slot_status
FROM appointment a
JOIN "user" d ON d.tenant_id = a.tenant_id AND d.id = a.doctor_id
JOIN "user" p ON p.tenant_id = a.tenant_id AND p.id = a.patient_id
JOIN timeslot t ON t.tenant_id = a.tenant_id AND t.id = a.timeslot_id;
```

---

## 6. The `note` table (clinical notes)

```sql
CREATE TABLE note (
    tenant_id      TEXT NOT NULL,
    id             TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    appointment_id TEXT NOT NULL,
    text           TEXT NOT NULL,
    source         TEXT NOT NULL DEFAULT 'manual' CHECK (source IN ('manual', 'dictation')),
    status         TEXT NOT NULL DEFAULT 'complete' CHECK (status IN ('complete', 'incomplete')),
    missing_chunks INTEGER[] NOT NULL DEFAULT '{}',
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id) REFERENCES tenant(id),
    FOREIGN KEY (tenant_id, appointment_id) REFERENCES appointment (tenant_id, id)
);
```
```sql
\d note
```

**New concept: array type.** `INTEGER[]` holds a *list* of integers (e.g. `{2, 5}`),
used to record which dictation chunk sequence numbers never arrived. `DEFAULT '{}'` is
an empty list — normal for a complete, non-dictated note.

**Only ONE foreign key here** (to `appointment`) — no `doctor_id`/`patient_id` columns.

### Misconception: "why no doctor_id / patient_id columns on `note`?"
Because that's already reachable via `note → appointment → (doctor_id, patient_id)`.
Duplicating it would risk an **update anomaly**: if a doctor were ever reassigned, you'd
have to remember to update it in every note too, or the note would silently disagree
with the appointment about who wrote it. Reach it with a join instead:
```sql
SELECT n.text, n.status, a.doctor_id, a.patient_id
FROM note n
JOIN appointment a ON a.tenant_id = n.tenant_id AND a.id = n.appointment_id;
```

### Misconception: "does `note.text` hold the whole transcribed text?"
Yes — the **final, fully-assembled** text, whether typed manually or streamed via
dictation. Individual streaming chunks are **never stored as separate rows** — they
live briefly in an in-memory "assembler," get ordered by `sequence`, and only the final
merged string is written once to `text`. If a chunk goes missing, `text` still holds
whatever *was* assembled, but `status = 'incomplete'` and `missing_chunks` records which
sequence numbers are absent — the note is never silently treated as finished.

**Insert a note (looking up the appointment id safely, by name rather than reusing old variables):**
```sql
SELECT a.id AS appointment_id
FROM appointment a
JOIN "user" d ON d.tenant_id = a.tenant_id AND d.id = a.doctor_id
JOIN "user" p ON p.tenant_id = a.tenant_id AND p.id = a.patient_id
WHERE a.tenant_id = 'hosp-ada' AND d.name = 'Dr. Anna' AND p.name = 'Erik' \gset

INSERT INTO note (tenant_id, appointment_id, text, source, status)
VALUES ('hosp-ada', :'appointment_id', 'Patient reports mild chest discomfort. Recommended follow-up EKG.', 'manual', 'complete');
```

**Verify, joining all the way to doctor and patient names:**
```sql
SELECT n.text, n.source, n.status, d.name AS doctor, p.name AS patient
FROM note n
JOIN appointment a ON a.tenant_id = n.tenant_id AND a.id = n.appointment_id
JOIN "user" d ON d.tenant_id = a.tenant_id AND d.id = a.doctor_id
JOIN "user" p ON p.tenant_id = a.tenant_id AND p.id = a.patient_id
WHERE n.tenant_id = 'hosp-ada';
```

---

## 7. The `diagnosis` table (patient history)

```sql
CREATE TABLE diagnosis (
    tenant_id    TEXT NOT NULL,
    id           TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    patient_id   TEXT NOT NULL,
    disease      TEXT NOT NULL,
    diagnosed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    dismissed_at TIMESTAMPTZ,
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id) REFERENCES tenant(id),
    FOREIGN KEY (tenant_id, patient_id) REFERENCES "user" (tenant_id, id)
);
```
```sql
\d diagnosis
```

### Correct use of NULL (contrast with the earlier "bad NULL" example)
`dismissed_at` has **no `NOT NULL`**, on purpose. Unlike the earlier merged
timeslot+appointment example (where NULL was a symptom of mashing two different things
into one table), here NULL has exactly **one clear meaning**: *"not dismissed yet."*
This is the **soft-delete pattern** — we never `DELETE` a diagnosis, we just set
`dismissed_at`, preserving full history for the point-in-time overview feature.

**Insert:**
```sql
INSERT INTO diagnosis (tenant_id, patient_id, disease)
SELECT tenant_id, id, 'Arrhythmia'
FROM "user"
WHERE tenant_id = 'hosp-ada' AND name = 'Erik';
```

**Verify, deriving "is this active?" on the fly:**
```sql
SELECT p.name AS patient, d.disease, d.diagnosed_at, d.dismissed_at,
       (d.dismissed_at IS NULL) AS is_active
FROM diagnosis d
JOIN "user" p ON p.tenant_id = d.tenant_id AND p.id = d.patient_id
WHERE d.tenant_id = 'hosp-ada';
```

### Misconception: "can a patient have multiple diagnoses?"
Yes — `patient_id` is not unique in this table, only `(tenant_id, id)` is. A patient
accumulates diagnoses over their lifetime; each is its own independent row:
```sql
INSERT INTO diagnosis (tenant_id, patient_id, disease)
SELECT tenant_id, id, 'Seasonal Allergy'
FROM "user"
WHERE tenant_id = 'hosp-ada' AND name = 'Erik';
```

### Misconception: "why not merge `note` and `diagnosis` into one table?"
Same pattern as the timeslot/appointment discussion:
- `note` attaches to **one appointment** (a single visit); `diagnosis` attaches to
  **the patient directly**, spanning potentially years and many visits.
- `note` is created once and rarely revisited; `diagnosis` has a genuine **span** —
  `diagnosed_at` → maybe `dismissed_at`.
- Feature 4 in the brief explicitly lists "Diagnosed diseases," "Active prescriptions,"
  and "Appointments with notes" as three **separate** categories for the overview —
  mapping naturally onto three separate tables.
- Merging would force half the columns in every row to be irrelevant NULLs — the same
  red flag as the merged timeslot+appointment example.

---

## 8. The `prescription` table (medication orders)

```sql
CREATE TABLE prescription (
    tenant_id      TEXT NOT NULL,
    id             TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    appointment_id TEXT NOT NULL,
    patient_id     TEXT NOT NULL,
    medication     TEXT NOT NULL,
    issued_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at     TIMESTAMPTZ NOT NULL,
    dispatched_at  TIMESTAMPTZ,
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id) REFERENCES tenant(id),
    FOREIGN KEY (tenant_id, appointment_id) REFERENCES appointment (tenant_id, id),
    FOREIGN KEY (tenant_id, patient_id) REFERENCES "user" (tenant_id, id)
);
```
```sql
\d prescription
```

### Key design point: no stored `status` column — derive it on read
Instead of a `status` text column (which can go **stale** — e.g. still say `'active'`
the morning after it expired), we store only the raw facts (`expires_at`,
`dispatched_at`) and compute status fresh every time:
```sql
SELECT medication, issued_at, expires_at, dispatched_at,
    CASE
        WHEN dispatched_at IS NOT NULL THEN 'dispatched'
        WHEN now() >= expires_at THEN 'expired'
        ELSE 'active'
    END AS status
FROM prescription
WHERE tenant_id = 'hosp-ada';
```

**Insert a prescription (subquery instead of a separate `\gset` lookup):**
```sql
INSERT INTO prescription (tenant_id, appointment_id, patient_id, medication, expires_at)
VALUES ('hosp-ada', :'appointment_id',
        (SELECT id FROM "user" WHERE tenant_id = 'hosp-ada' AND name = 'Erik'),
        'Beta Blockers 50mg', now() + INTERVAL '30 days');
```
`(SELECT ...)` embedded directly as a value is a **subquery** — an alternative to
`\gset` when you only need one value inline. `now() + INTERVAL '30 days'` is Postgres
date arithmetic — "30 days from this exact moment."

### Misconception: "if a patient gets 2 drugs, is that 2 rows?"
Yes, always — **one row per medication**, never comma-joined into one field. Each drug
has its own independent lifecycle: different `expires_at`, and critically, dispatching
one must **never** affect the other (a pharmacist might have Aspirin in stock today but
not Beta Blockers). The rule of thumb: a row's identity should be the smallest fact with
its own independent lifecycle — that's one medication order, not "everything from one visit."

```sql
INSERT INTO prescription (tenant_id, appointment_id, patient_id, medication, expires_at)
VALUES ('hosp-ada', :'appointment_id',
        (SELECT id FROM "user" WHERE tenant_id = 'hosp-ada' AND name = 'Erik'),
        'Aspirin 100mg', now() + INTERVAL '90 days');
```

Verify both prescriptions share the same `appointment_id` but are otherwise fully
independent:
```sql
SELECT medication, issued_at, expires_at, dispatched_at,
    CASE
        WHEN dispatched_at IS NOT NULL THEN 'dispatched'
        WHEN now() >= expires_at THEN 'expired'
        ELSE 'active'
    END AS status
FROM prescription
WHERE tenant_id = 'hosp-ada' AND appointment_id = :'appointment_id';
```

---

## 9. The national prescription registry (cross-tenant dispatch)

### New concept: schemas

Every table so far lives in Postgres's default `public` schema. A **schema** is a
namespace *inside* a database — like a folder — that can hold its own tables, separate
from `public`. This maps directly onto the design docs' idea that the national
prescription registry is **not owned by any single hospital** — it's a separate,
independently-governed system. We model that as a second schema, `registry`.

```sql
CREATE SCHEMA registry;
```

**The de-identified registry copy of a prescription:**
```sql
CREATE TABLE registry.prescription (
    id                       TEXT PRIMARY KEY DEFAULT gen_random_uuid()::TEXT,
    issuing_tenant           TEXT NOT NULL REFERENCES tenant(id),
    hospital_prescription_id TEXT NOT NULL,
    medication               TEXT NOT NULL,
    expires_at               TIMESTAMPTZ NOT NULL,
    published_at             TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
`registry.prescription` — schema name, dot, table name; this is how you always refer to
a table outside `public`. Notice what's **missing** versus the hospital's own
`prescription` table: no `appointment_id`, no link to a specific `user` row, no note
text — just *what drug, issued by whom, until when*. This is **data minimization**: a
pharmacist never sees clinical context, only the fulfillable order.

```sql
\d registry.prescription
```

**The fulfilment / exactly-once dispatch table:**
```sql
CREATE TABLE registry.dispatch (
    id                        TEXT PRIMARY KEY DEFAULT gen_random_uuid()::TEXT,
    registry_prescription_id  TEXT NOT NULL UNIQUE REFERENCES registry.prescription(id),
    pharmacy_tenant           TEXT NOT NULL REFERENCES tenant(id),
    pharmacist_id             TEXT NOT NULL,
    dispatched_at             TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**The key line:**
```sql
registry_prescription_id TEXT NOT NULL UNIQUE REFERENCES registry.prescription(id)
```
Does two jobs: `REFERENCES` is the usual foreign key; `UNIQUE` is the **exactly-once
dispatch rule** — no two rows in `dispatch` can share the same
`registry_prescription_id`, so a second pharmacist trying to dispatch an
already-dispatched prescription gets **structurally rejected** by Postgres itself, not
by application logic.

**Notice `pharmacist_id` has no foreign key** — the pharmacist lives in a *different*
tenant (a pharmacy), and the registry schema deliberately does not reach into a specific
pharmacy's `user` table, preserving isolation. We only record which pharmacy tenant acted.

```sql
\d registry.dispatch
```

### 🔜 Not done yet
- Publish Erik's Beta Blockers prescription from `prescription` (hospital, `public`
  schema) into `registry.prescription`.
- Have a pharmacist (`pharm-johan` at `pharm-hjartat`) dispatch it via
  `registry.dispatch`.
- Try dispatching the **same** registry prescription twice, and watch the `UNIQUE`
  constraint reject the second attempt — proving exactly-once fulfilment.
- Reconcile the hospital's own `prescription.dispatched_at` once the registry confirms
  dispatch (via the "transactional outbox" idea from the design docs).

---

## 🔜 Tables not built yet (planned)

Based on `docs/database-design.md`, the remaining pieces of the schema are:

1. **`webhook`** — a patient's subscription for live updates (`patient_id`, `url`,
   event types, secret). Needs a many-to-many junction (`webhook_event_type`) since a
   patient can subscribe to multiple event types at once.
2. **`event`** — the append-only audit/analytics log (`type`, `actor_id`, `entity_ref`,
   `payload` JSON, `occurred_at`). Powers Historical Overview, Audit Trail, and Usage
   Analytics from one structure.
3. **Indexes for performance** (§3.7 of `database-design.md`) — e.g.
   `(tenant_id, doctor_id, status)` on `timeslot`, `(tenant_id, occurred_at)` on `event`.
4. **Analytics rollup tables** (§3.8) — pre-aggregated counters instead of scanning the
   whole `event` log for every analytics query.
5. **The `doctor_schedule` recurring template** — auto-generating `timeslot` rows for a
   rolling window instead of hand-inserting each one.

---

## Glossary of concepts introduced so far

| Concept | First seen | One-line meaning |
|---|---|---|
| `PRIMARY KEY` (single-column) | `tenant` | one column alone uniquely identifies a row |
| `PRIMARY KEY` (composite) | `user` | two+ columns *together* uniquely identify a row |
| `FOREIGN KEY` | `user.tenant_id` | this value must exist in another table's key |
| composite `FOREIGN KEY` | `timeslot.doctor_id` | both columns must match together in the other table |
| `CHECK` constraint | `tenant.type` | a yes/no rule on one row, no lookup needed |
| `UNIQUE` constraint | `timeslot` | no two rows may share these column values; backed by an index |
| partial `UNIQUE INDEX` | `appointment` | a `UNIQUE` rule that only applies to rows matching a `WHERE` clause |
| `DEFAULT` | `user.id`, `appointment.created_at` | auto-fill a value if none is given |
| `gen_random_uuid()` | `user.id` | generates a random 128-bit id |
| index vs. column | throughout | a column stores data; an index is a separate lookup structure |
| `INSERT ... SELECT` | `timeslot` | insert rows computed by looking up another table |
| subquery `(SELECT ...)` | `prescription` | embed a single looked-up value directly in a statement |
| `\gset` | `appointment` | psql-only: save a query's result into reusable variables |
| array type (`INTEGER[]`) | `note` | one column holding a list of values |
| derive-on-read status | `prescription` | compute status from raw facts instead of storing a stale value |
| soft delete (`dismissed_at`) | `diagnosis` | never `DELETE`; mark a timestamp instead, preserving history |
| schema (`CREATE SCHEMA`) | `registry` | a namespace inside a database, like a folder for tables |
| normalization | `note`, `diagnosis` | store each fact once; reach related facts via a JOIN |
| deliberate denormalization | `appointment.doctor_id` | duplicate a value only when an index/hot-query/lifecycle reason justifies it |

---

## Common mistakes recap (so you don't repeat them)

1. **Typing `\1` instead of `\l`** — they look alike; `\l` (letter L) lists databases.
2. **Running `psql ...` from inside psql itself** — use `\c dbname` instead.
3. **Pasting multiple `\gset` lines together** — run each one separately, then verify
   with `\echo :varname` before continuing.
4. **Deleting a duplicate row by a shared column (like `start_at`)** — always delete by
   the row's own unique `id`, since the duplicate columns are, by definition, identical.
5. **Forgetting the reserved word quoting** — always `"user"`, never bare `user`.
