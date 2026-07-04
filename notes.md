To clear the terminal scrren
CTRL+L
ENTER

PGPASSWORD=postgres psql -h localhost -U postgres -d postgres -c '\conninfo'

Create the medconnect database
PGPASSWORD=postgres psql -h localhost -U postgres -d postgres -c "CREATE DATABASE medconnect;"

List all database
PGPASSWORD=postgres psql -h localhost -U postgres -d postgres -c "\l"
\l

PGPASSWORD=postgres psql -h localhost -U postgres -d medconnect

CREATE TABLE tenant (
    id     TEXT PRIMARY KEY,
    name   TEXT NOT NULL,
    region TEXT NOT NULL,
    type   TEXT NOT NULL CHECK (type IN ('hospital', 'pharmacy'))
);


To know a particular table in database
\d tenant


Insert a real row to test it
INSERT INTO tenant (id, name, region, type) VALUES ('hosp-ada', 'Ada General Hospital', 'eu-west', 'hospital');


SELECT * FROM tenant;

INSERT INTO tenant (id, name, region, type) VALUES
    ('hosp-capio', 'Capio CityKliniken', 'eu-north-sweden', 'hospital'),
    ('pharm-lejonet', 'Apoteket Lejonet', 'eu-north-sweden', 'pharmacy'),
    ('pharm-hjartat', 'Apotek Hjärtat Triangeln', 'eu-north-sweden', 'pharmacy');

SELECT * FROM tenant;


CREATE TABLE "user" (
    tenant_id TEXT NOT NULL REFERENCES tenant(id),
    id        TEXT NOT NULL DEFAULT gen_random_uuid()::TEXT,
    role      TEXT NOT NULL CHECK (role IN ('doctor', 'patient', 'pharmacist')),
    name      TEXT NOT NULL,
    PRIMARY KEY (tenant_id, id)
);

medconnect=# \d user

                        Table "public.user"
  Column   | Type | Collation | Nullable |         Default         
-----------+------+-----------+----------+-------------------------
 tenant_id | text |           | not null | 
 id        | text |           | not null | gen_random_uuid()::text
 role      | text |           | not null | 
 name      | text |           | not null | 
Indexes:
    "user_pkey" PRIMARY KEY, btree (tenant_id, id)
Check constraints:
    "user_role_check" CHECK (role = ANY (ARRAY['doctor'::text, 'patient'::text, 'pharmacist'::text]))
Foreign-key constraints:
    "user_tenant_id_fkey" FOREIGN KEY (tenant_id) REFERENCES tenant(id)

medconnect=# \d tenant
             Table "public.tenant"
 Column | Type | Collation | Nullable | Default 
--------+------+-----------+----------+---------
 id     | text |           | not null | 
 name   | text |           | not null | 
 region | text |           | not null | 
 type   | text |           | not null | 
Indexes:
    "tenant_pkey" PRIMARY KEY, btree (id)
Check constraints:
    "tenant_type_check" CHECK (type = ANY (ARRAY['hospital'::text, 'pharmacy'::text]))
Referenced by:
    TABLE ""user"" CONSTRAINT "user_tenant_id_fkey" FOREIGN KEY (tenant_id) REFERENCES tenant(id)


medconnect=# SELECT * FROM "user";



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

SELECT * FROM "user" ORDER BY tenant_id, name;


----------------------------------------------------------------------------------------------




This says: "the pair (tenant_id, doctor_id) in this row must match an existing pair (tenant_id, id) in the user 
table — same tenant AND same doctor." This is what makes cross-tenant mix-ups structurally impossible, exactly like 
the docs describe.


The answer: uniqueness is necessary for a primary key, but it is not the only reason we choose one.
Three real reasons drive the composite choice, none of which is "id isn't unique enough":

Reason 1 — Forcing every query to be tenant-scoped (the security habit). If id alone were the primary key, this innocent-looking query would technically work:

SELECT * FROM timeslot WHERE id = 'xyz';   -- no tenant_id anywhere!

That's dangerous — a developer could write this by accident and never notice it's silently allowed 
to search across all hospitals at once. By making the primary key (tenant_id, id), we build a 
habit (and often a hard requirement) that tenant_id shows up everywhere, everytime.

Reason 2 — Physical sharding (from the docs, §7). When CockroachDB splits data across servers by region, it uses the 
first column of the primary key as the natural split point. Putting tenant_id first means all of one hospital's timeslots
 physically live together on one shard/region, and the database can route by tenant efficiently.

Reason 3 — Consistency with the rest of the schema. Since user's primary key is (tenant_id, id), and every other 
clinical table follows the same pattern, keeping timeslot consistent means every foreign key in the system has the same 
predictable shape — easier for you (and future engineers) to reason about.


So to directly answer "does the primary key have to be unique?" — yes, always. (tenant_id, id) together is unique 
(in fact, id alone already would have been). We chose the wider combination on purpose, for isolation and scaling — not because id needed help.

How to logically decide PK vs FK, in general:

Question to ask about a column set	If yes →	Example in timeslot
"Does this uniquely identify this row itself?"	Primary key	(tenant_id, id) — this row is a specific timeslot
"Does this column point at / borrow the identity of a row living in another table?"	Foreign key	(tenant_id, doctor_id) — this timeslot belongs to a doctor defined elsewhere in user


3. Why PRIMARY KEY (tenant_id, id) and not (tenant_id, doctor_id, id)?
Because a primary key should contain the minimum set of columns needed for uniqueness — nothing extra. Adding doctor_id in would be:

3.1. Mathematically redundant. (tenant_id, id) is already guaranteed unique on its own (thanks to the random UUID). Throwing doctor_id in adds zero additional uniqueness — it can't make something "more unique."

3.2 Conceptually wrong. doctor_id describes who this slot belongs to — that's an attribute of the row (a fact about it), not part of what the row fundamentally is. Compare to a library book analogy: a book's identity is its own barcode (tenant_id, id), not "barcode + which shelf it's currently on." The shelf (doctor_id) is useful information, but doesn't define the book's identity.

3.3 It would create ripple damage elsewhere. The upcoming appointment table will need to reference a specific timeslot: appointment.timeslot_id. If timeslot's primary key were the 3-column (tenant_id, doctor_id, id), then every table that references a timeslot would be forced to also carry doctor_id alongside it just to satisfy the foreign key rule — even in places where it's irrelevant. Keeping the primary key minimal keeps every future foreign key minimal too.


Mathematically redundant. (tenant_id, id) is already guaranteed unique on its own (thanks to the random UUID). Throwing doctor_id in adds zero additional uniqueness — it can't make something "more unique."

Conceptually wrong. doctor_id describes who this slot belongs to — that's an attribute of the row (a fact about it), not part of what the row fundamentally is. Compare to a library book analogy: a book's identity is its own barcode (tenant_id, id), not "barcode + which shelf it's currently on." The shelf (doctor_id) is useful information, but doesn't define the book's identity.

It would create ripple damage elsewhere. The upcoming appointment table will need to reference a specific timeslot: appointment.timeslot_id. If timeslot's primary key were the 3-column (tenant_id, doctor_id, id), then every table that references a timeslot would be forced to also carry doctor_id alongside it just to satisfy the foreign key rule — even in places where it's irrelevant. Keeping the primary key minimal keeps every future foreign key minimal too.



ALTER TABLE timeslot
    ADD CONSTRAINT timeslot_tenant_id_fkey
    FOREIGN KEY (tenant_id) REFERENCES tenant(id);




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




INSERT INTO timeslot (tenant_id, doctor_id, start_at, end_at, status)
SELECT tenant_id, id, '2026-07-06 09:00+00', '2026-07-06 09:45+00', 'open'
FROM "user"
WHERE tenant_id = 'hosp-ada' AND name = 'Dr. Anna';

INSERT INTO timeslot (tenant_id, doctor_id, start_at, end_at, status)
SELECT tenant_id, id, '2026-07-06 10:00+00', '2026-07-06 10:45+00', 'open'
FROM "user"
WHERE tenant_id = 'hosp-ada' AND name = 'Dr. Anna';


SELECT t.start_at, t.end_at, t.status, u.name AS doctor_name
FROM timeslot t
JOIN "user" u ON t.tenant_id = u.tenant_id AND t.doctor_id = u.id
ORDER BY t.start_at;

FOREIGN KEY (tenant_id, doctor_id) REFERENCES "user" (tenant_id, id)
             ↑            ↑                            ↑        ↑
     columns in the CURRENT table          columns in the TABLE BEING REFERENCED
        (appointment)                          (must be its PRIMARY KEY, or
                                                 something declared UNIQUE)


