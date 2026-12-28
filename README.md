# Inzira

> Care, all the way there. A ledger of open healthcare promises that works on any phone.

**Status:** planning. No code and no real patient data yet.

## The idea

- A referral is a promise with an owner and a deadline.
- A **care token** lets any provider confirm arrival by USSD or SMS, with no integration.
- When the promise slips, a person follows up and records **why** (the barrier).
- Inzira stores statuses and codes, not diagnoses.

## Read in this order

| # | Document | What it answers |
|---|---|---|
| 00 | [Executive summary](docs/00-executive-summary.md) | Should we build it, and what changed since the dossier |
| 01 | [Research](docs/01-research.md) | Global → Africa → East Africa → Rwanda → facility → person |
| 02 | [Product plan](docs/02-product-plan.md) | Users, MVP, gates, pilot, costs, risks |
| 03 | [High-level design](docs/03-hld.md) | Architecture and technology |
| 04 | [Low-level design](docs/04-lld.md) | Data model, state machine, tokens, APIs, USSD |
| 05 | [Decisions](docs/05-decisions.md) | Why each choice was made |
| 06 | [Sprint plan](docs/06-sprint-plan.md) | 36 two-week sprints with gates |
| 07 | [Project structure](docs/07-project-structure.md) | Folders, module rules, workflow |
| 08 | [Security, privacy, safety](docs/08-security-privacy-safety.md) | Law, threats, clinical boundary |
| Ref | [Original concept dossier](docs/reference/Inzira-concept-dossier.pdf) | Starting point (December 2026) |

## Start here

Do **Sprints 1–4** (field validation) before writing production code.
