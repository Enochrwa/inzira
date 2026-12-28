# 05 · Decision records

Status is **Accepted** (by this plan) or **Proposed** (needs the founder).

| # | Decision | Why | Cost accepted | Revisit when | Status |
|---|---|---|---|---|---|
| 1 | Modular monolith | One builder, small load | Careful module rules | Separate teams exist | Accepted |
| 2 | PostgreSQL does jobs too | Fewer parts to run | Own retry code | Queue lag appears | Accepted |
| 3 | USSD first, SMS second | Keypad phones; postpaid USSD is free to users | Short sessions | Usability says otherwise | Accepted |
| 4 | No CHW app | cEMR is rolling out nationally | Depends on import or double entry | Partner asks and cEMR cannot | Accepted |
| 5 | Numeric token with check digit | Faster and safer to type | Smaller code space, offset by PIN and limits | Volume passes 1M active | Accepted |
| 6 | Pointers, not records | Less harm if breached | Less clinical analysis | Never without legal review | Accepted |
| 7 | State table plus event log, not full event sourcing | Simpler queries with history | Two writes per change | Audit needs grow | Accepted |
| 8 | Uniform randomisation, no bandit yet | Too little data to learn | No adaptive benefit | Thousands of rescues | Accepted |
| 9 | Defer Safety-Net Contract | Clinical and regulatory risk | Night-fever story not served | Clinician owner and Rwanda FDA advice | Accepted |
| 10 | No district nodes | Cannot receive telecom traffic offline | Relies on central host | Offline web demand appears | Accepted |
| 11 | Licence: AGPL-3.0 code, CC BY 4.0 specification | Protects against closed forks | Some adopters avoid AGPL | Partner or legal objection | **Proposed** |
| 12 | Company form and governance seat | Affects adoption | Legal cost | Before G2 | **Proposed** |

No licence file is committed until decision 11 is made. The repository is public, so confirm that is intended.
