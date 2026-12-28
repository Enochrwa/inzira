# 04 · Low-level design

## 1. Data model

All ids are UUIDv7 generated in the application. All times are `timestamptz` in UTC; display in Africa/Kigali.

```sql
create table facility (
  id uuid primary key, name text not null, level text not null,
  sector_code text not null, registry_ref text unique);

create table actor (
  id uuid primary key, facility_id uuid references facility,
  role text not null check (role in ('chw','nurse','pharmacist','lab','navigator','lead','admin')),
  phone_hmac bytea unique, phone_enc bytea,
  status text not null default 'pending' check (status in ('pending','active','suspended')));

create table person (
  id uuid primary key, language text not null default 'rw',
  sector_code text, is_minor boolean not null default false,
  created_at timestamptz not null default now());

-- several people may share one phone
create table contact (
  id uuid primary key, person_id uuid not null references person,
  phone_hmac bytea not null, phone_enc bytea not null,
  relation text not null check (relation in ('self','guardian','household','chw')));
create index on contact (phone_hmac);

create table consent (
  id uuid primary key, person_id uuid not null references person,
  purpose text not null, granted boolean not null, given_by text not null,
  channel text not null, text_version text not null, at timestamptz not null);

create table programme (
  id uuid primary key, code text unique not null, config jsonb not null);

create table journey (
  id uuid primary key, person_id uuid not null references person,
  programme_id uuid not null references programme,
  opened_by uuid not null references actor, external_ref text,
  unique (programme_id, external_ref));

create table obligation (
  id uuid primary key, journey_id uuid not null references journey,
  action_class text not null,
  obligor_facility_id uuid references facility,
  owner_actor_id uuid not null references actor,
  status text not null check (status in
    ('open','scheduled','at_risk','escalated','fulfilled','lapsed','cancelled')),
  due_start timestamptz not null, due_end timestamptz not null,
  next_action_at timestamptz, version int not null default 1,
  check (due_end > due_start));
create index on obligation (next_action_at) where next_action_at is not null;
create index on obligation (owner_actor_id, status);

create table obligation_event (          -- append-only
  id uuid primary key, obligation_id uuid not null references obligation,
  from_status text, to_status text not null, reason text,
  actor_id uuid, at timestamptz not null);

create table token (
  id uuid primary key, obligation_id uuid not null references obligation,
  code_hmac bytea not null, pin_hmac bytea,
  status text not null check (status in ('active','redeemed','expired','revoked','locked')),
  failed_attempts int not null default 0,
  expires_at timestamptz not null,
  redeemed_by uuid references actor, redeemed_at timestamptz,
  visit_at timestamptz, assurance text check (assurance in ('pin','no_pin','late_report')));
create unique index on token (code_hmac) where status = 'active';

create table barrier (
  id uuid primary key, obligation_id uuid not null references obligation,
  code smallint not null check (code between 0 and 10),
  source text not null, note_enc bytea, at timestamptz not null);

create table rescue (
  id uuid primary key, obligation_id uuid not null references obligation,
  action text not null, assignment text not null check (assignment in ('human','random')),
  eligible_actions text[] not null, assigned_by uuid, at timestamptz not null);

create table inbound_message (           -- idempotency
  provider text not null, provider_msg_id text not null,
  received_at timestamptz not null, primary key (provider, provider_msg_id));

create table outbox (
  id uuid primary key, contact_id uuid, actor_id uuid,
  template text not null, params jsonb not null,
  dedupe_key text unique not null,
  status text not null default 'queued', attempts int not null default 0,
  send_after timestamptz not null, provider_msg_id text);

create table audit_event (               -- append-only
  id uuid primary key, actor_id uuid, action text not null,
  subject_type text not null, subject_id uuid, purpose text not null,
  at timestamptz not null);
```

The application database role gets no `UPDATE` or `DELETE` on `audit_event` and `obligation_event`.

## 2. State machine

```mermaid
stateDiagram-v2
  [*] --> open
  open --> scheduled: date agreed
  open --> at_risk: risk timer
  scheduled --> at_risk: risk timer
  at_risk --> scheduled: re-timed
  at_risk --> escalated: escalation timer
  escalated --> scheduled: re-timed
  open --> fulfilled: evidence
  scheduled --> fulfilled: evidence
  at_risk --> fulfilled: evidence
  escalated --> fulfilled: evidence
  open --> lapsed: window closed
  scheduled --> lapsed: window closed
  at_risk --> lapsed: window closed
  escalated --> lapsed: window closed
  lapsed --> fulfilled: late evidence
  open --> cancelled: human reason
  scheduled --> cancelled: human reason
  at_risk --> cancelled: human reason
  escalated --> cancelled: human reason
  fulfilled --> [*]
  cancelled --> [*]
```

- "Rescued" is not a state: it is `fulfilled` with a rescue on record.
- A lapse always has a barrier; code 0 means unknown.
- Transitions are one pure function: `(obligation, event, now) -> (obligation, effects)`.
- Writes use `version` for optimistic locking.

Default hypertension config (agree with the programme): at risk on day 7, escalate on day 10, window closes on day 14, evidence accepted late to day 30.

## 3. Care token

The dossier's mixed letters and digits are slow on keypad phones. Use digits.

| Property | Value |
|---|---|
| Format | 8 random digits + 1 Verhoeff check digit, shown `123 456 789` |
| Source | `secrets.randbelow`; regenerate on collision |
| Storage | HMAC-SHA-256 with a server key; never plaintext |
| Second factor | 4-digit PIN sent to the patient, or told by the CHW |
| Expiry | Programme-defined, default 30 days |
| Lockout | 5 wrong PINs lock the token; 10 bad codes per hour suspend a sender |

```python
D = [[0,1,2,3,4,5,6,7,8,9],[1,2,3,4,0,6,7,8,9,5],[2,3,4,0,1,7,8,9,5,6],
     [3,4,0,1,2,8,9,5,6,7],[4,0,1,2,3,9,5,6,7,8],[5,9,8,7,6,0,4,3,2,1],
     [6,5,9,8,7,1,0,4,3,2],[7,6,5,9,8,2,1,0,4,3],[8,7,6,5,9,3,2,1,0,4],
     [9,8,7,6,5,4,3,2,1,0]]
P = [[0,1,2,3,4,5,6,7,8,9],[1,5,7,6,2,8,3,0,9,4],[5,8,0,3,7,9,6,1,4,2],
     [8,9,1,6,0,4,3,5,2,7],[9,4,5,3,1,2,6,8,7,0],[4,2,8,6,5,7,3,9,0,1],
     [2,7,9,3,8,0,6,4,1,5],[7,0,4,6,9,1,3,2,5,8]]
INV = [0,4,3,2,1,5,6,7,8,9]

def check_digit(body: str) -> str:
    c = 0
    for i, ch in enumerate(reversed(body)):
        c = D[c][P[(i + 1) % 8][int(ch)]]
    return str(INV[c])

def is_well_formed(token: str) -> bool:
    if len(token) != 9 or not token.isdigit():
        return False
    c = 0
    for i, ch in enumerate(reversed(token)):
        c = D[c][P[i % 8][int(ch)]]
    return c == 0
```

The check digit catches all single-digit errors and adjacent swaps (tested on 3,000 random tokens).

### Redemption algorithm

1. Sender must be an `active` actor; otherwise hold for navigator review.
2. Check form and check digit (does not count as a guess against a token).
3. In one transaction, `SELECT ... FOR UPDATE` the active token.
4. Verify expiry and PIN. No PIN available → accept as `no_pin`, flag for audit.
5. Mark redeemed; move obligation to `fulfilled`; write event and audit.
6. Queue CHW notice. Reply with the action class only.
7. A repeat from the same actor returns the same success message.

## 4. Channels

### USSD

- Callback: `POST /gateway/ussd` with session id, phone number and cumulative `text` (`1*2*...`).
- Reply starts `CON` (continue) or `END`.
- Parsing is stateless from `text`. Sessions die after about 180 s of inactivity.

```text
Staff (registered number)          Patient
1 Confirm arrival                  1 My next step
  > Enter token                    2 I cannot go
  > Enter PIN (0 = none)             > 1 Transport  2 Cost  3 No service/drug
  < Confirmed. CHW informed.           4 Other -> more reasons
2 My waiting list                  3 Stop messages
3 Register referral                4 Language
```

- At most four options per screen; "Other" pages the rest.
- A shared phone lists steps by date, never by name or condition.

### SMS

| Inbound | Meaning |
|---|---|
| `A <token> <pin>` | Redeem |
| `A <token> <pin> <ddmm>` | Late report with visit date |
| `1` / `2` | Reply to "did you go?" |
| `STOP` / `HAGARARA` | Opt out of non-essential messages |

Kinyarwanda wording must be written and tested with native speakers; `HAGARARA` is a placeholder to confirm.

### Barrier codes

0 unknown · 1 transport · 2 cost · 3 no service or drug · 4 long wait · 5 felt better · 6 did not understand · 7 fear or stigma · 8 went elsewhere · 9 family or work · 10 other

## 5. HTTP API (`/v1`)

| Method and path | Role | Purpose |
|---|---|---|
| POST `/auth/login`, `/auth/refresh` | staff | Session |
| POST `/journeys` | chw, navigator | Open with first obligation and consent |
| POST `/imports/referrals` | navigator | CSV upload, idempotent on `external_ref` |
| GET `/obligations?status=&owner=&cursor=` | navigator | Work list |
| GET `/obligations/{id}` | scoped | Detail and history |
| POST `/obligations/{id}/reschedule` | chw, navigator | New window |
| POST `/obligations/{id}/cancel` | navigator | With reason |
| POST `/obligations/{id}/barriers` | chw, navigator | Record reason |
| POST `/obligations/{id}/rescues` | chw, navigator | Record action |
| POST `/redemptions` | facility | Web redeem |
| GET `/reports/completion`, `/reports/barriers` | lead | Aggregates; groups under 5 hidden |
| POST `/admin/actors`, `/admin/facilities` | admin | Registry |
| POST `/gateway/ussd`, `/gateway/sms`, `/gateway/delivery` | provider | Callbacks |

- Errors use RFC 9457 problem details.
- Writes accept `Idempotency-Key`.
- Every query is filtered by the caller's district and facility.
- Protect callbacks with whatever verification the provider offers, plus secret paths and an IP allow-list.

## 6. Worker

```text
every 30 s:
  claim due obligations (next_action_at <= now) FOR UPDATE SKIP LOCKED
    apply timer event -> save -> queue messages
  claim queued outbox rows
    check consent and quiet hours (20:00-07:00)
    send; on failure back off 1m, 5m, 30m, 2h; then dead-letter and alert
```

Running a tick twice must change nothing the second time.

## 7. Rescue assignment (Pilot+)

- Navigator selects the eligible actions for the case.
- If the programme has randomisation on and two or more are eligible, assign uniformly and record it.
- The CHW can override with a reason; analyse by assigned action.

## 8. Test strategy

| Level | Focus |
|---|---|
| Unit and property | Every state and event pair; token check digit |
| Integration | Real PostgreSQL: locking, double redeem, duplicate callbacks |
| Contract | Recorded gateway payloads; OpenAPI diff in CI |
| End to end | USSD simulator; navigator flows in Playwright |
| Load | 100× pilot volume |
| Privacy | Logs and messages scanned for names, numbers, condition words |

## 9. FHIR mapping (later)

`obligation`→`Task` · referral→`ServiceRequest` · `facility`→`Organization`/`Location` · `consent`→`Consent` · `audit_event`→`AuditEvent`
