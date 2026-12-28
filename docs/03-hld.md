# 03 · High-level design

## Principles

- Any phone first. Zero-integration entry.
- Humans decide; software tracks.
- Store pointers and statuses, not clinical records.
- One deployable and one database until evidence demands more.
- Emergencies bypass the system.

## Context

```mermaid
flowchart LR
  P[Patient or caregiver] -- USSD/SMS --> G[Aggregator]
  C[CHW] -- USSD/SMS --> G
  N[Nurse or pharmacist] -- USSD/SMS --> G
  G <--> I[Inzira]
  V[Navigator / programme lead] -- HTTPS --> I
  I -. later, with authorisation .-> E[cEMR / e-Ubuzima]
```

## Containers

```mermaid
flowchart TB
  G[Africa's Talking] --> CA[Caddy TLS proxy]
  W[Navigator web, React] --> CA
  CA --> API[API process, FastAPI]
  API --> DB[(PostgreSQL in Rwanda)]
  WK[Worker process: timers and outbox] --> DB
  WK --> G
  DB --> BK[Encrypted backups in Rwanda]
```

The API and worker are the **same codebase and image**, started with different commands.

## Modules (modular monolith)

| Module | Owns | May call |
|---|---|---|
| `identity` | persons, contacts, actors, facilities | audit |
| `consent` | consent records, opt-outs | audit |
| `obligations` | journeys, state machine, events | consent, audit |
| `tokens` | issue and redeem | obligations |
| `barriers` | barrier codes | obligations |
| `rescue` | actions, assignment | obligations, barriers |
| `messaging` | templates, outbox, inbound | consent |
| `channels` | USSD and SMS adapters | application services only |
| `reporting` | read-only aggregates | database views |
| `audit` | append-only log | none |

Modules talk through service interfaces, never through each other's tables.

## Main flow

```mermaid
sequenceDiagram
  participant C as CHW
  participant I as Inzira
  participant P as Patient
  participant N as Nurse
  C->>I: Register referral
  I->>P: SMS with token and next step
  I-->>P: Reminder when at risk
  P->>I: "Can't go" + barrier code
  I->>C: Follow-up task
  C->>I: Rescue action recorded
  P->>N: Shows token
  N->>I: USSD redeem
  I->>C: Arrived
```

## How a referral enters Inzira

The dossier does not settle this, and it decides CHW workload.

| Option | CHW effort | Dependency | When |
|---|---|---|---|
| CHW dials USSD after referring in cEMR | Double entry | None | Pilot fallback |
| Navigator uploads a programme CSV export | None | Partner export | **Preferred for pilot** |
| cEMR event adapter | None | Ministry authorisation | Later |

Confirm in Sprint 2 which the partner can provide. A daily upload delays token delivery by up to a day.

## Technology

| Layer | Choice | Reason |
|---|---|---|
| Language | Python 3.12+ | Fast to build, strong data and ML tools |
| API | FastAPI + Pydantic | Typed, generates OpenAPI |
| Data | SQLAlchemy 2, Alembic | Explicit SQL and migrations |
| Database | PostgreSQL | Data, job locking and reporting in one place |
| Jobs | Own worker using `FOR UPDATE SKIP LOCKED` | No Redis or broker |
| Web | React, TypeScript, Vite, TanStack Query | Matches the builder's skills |
| Telecom | Africa's Talking behind a `Gateway` interface | Rwanda support, sandbox |
| Proxy | Caddy | Automatic TLS |
| Packaging | Docker Compose | One small server |
| Tests | pytest, Hypothesis, testcontainers, Playwright | State machine and real database |
| CI | GitHub Actions | Lint, types, tests, scan |
| Python tooling | uv, Ruff, mypy | Speed and strictness |
| Logs and metrics | structlog, Prometheus-format metrics | No personal data in logs |

Pin exact versions in lockfiles in Sprint 5.

## Quality targets

| Attribute | Target |
|---|---|
| USSD response | p95 < 2 s (provider limit is about 10 s) |
| Pilot load | 3,000 obligations; test at 100× |
| Availability | 99.5% monthly during pilot |
| Recovery | Lose ≤ 15 min of data, restore ≤ 4 h |
| Accessibility | Web meets WCAG 2.1 AA basics |

## Environments

| Env | Data | Location |
|---|---|---|
| Local | Synthetic | Laptop |
| Demo | Synthetic, labelled | Any host, sandbox gateway |
| Production | Real, pseudonymous | Licensed host in Rwanda |

## Failure behaviour

| Failure | Behaviour |
|---|---|
| Gateway down | Outbox retries with backoff; console shows delay |
| Facility has no signal | Nurse notes the token; redeems later with visit date, marked self-reported |
| Server down | Paper slip still works; redeem afterwards |
| Company stops | Documented export, restore runbook, named successor in the agreement |

A district server is **not** in the design: it could not receive USSD or SMS while offline.
