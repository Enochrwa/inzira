# 02 · Product plan

## Goal

Show, with independently audited data, that more referred people reach care, without adding work for CHWs and nurses.

## First use case

**Community hypertension referral → confirmatory assessment at a health centre.** One district, one programme partner.

## Users and jobs

| Role | Job | Channel |
|---|---|---|
| Patient / caregiver | Know the next step; say "can't go" and why | SMS, USSD |
| CHW | See who has not arrived; follow up | SMS digest, USSD |
| Receiving nurse / pharmacist | Confirm arrival | USSD (free), SMS |
| Navigator | Work the at-risk list | Web |
| Programme lead | See completion and barriers | Web, CSV |
| Administrator | Register facilities and actors | Web |

## Scope

| Release | Includes |
|---|---|
| **MVP** | Journeys, obligations, timers, tokens, USSD redeem, reminders, barrier capture, rescue log, navigator list, consent, audit |
| **Pilot+** | Randomised rescue, registry audit tool, programme dashboard, CSV export |
| **Later, gated** | cEMR adapter, beacons, maternal programme, voice, bandit, Safety-Net Contract |

## MVP acceptance criteria

- A nurse redeems a token in under 30 seconds on a basic phone.
- No message or screen on the patient side names a condition.
- Every overdue obligation has a named owner.
- Every read of a person's data is logged.
- "Stop" ends non-essential messages.
- Messages sent twice by the network create one event.

## Gates

| Gate | When | Pass if | Else |
|---|---|---|---|
| G0 Problem | Sprint 4 | 3 stakeholders would pilot; 10 providers would redeem; no existing tool does the whole job | Pivot to Barrier Ledger add-on, or stop |
| G1 Usability | Sprint 14 | 8 of 10 nurses redeem unaided; Kinyarwanda tested with 10+ users | Redesign flows |
| G2 Legal | Sprint 18 | NCSA registration, DPIA, ethics approval, data agreement, in-country host | No real data |
| G3 Pilot | Sprint 28 | Redemption ≥ 60% of audited arrivals; no unreviewed safety event | Fix adoption before scaling |
| G4 Outcome | Sprint 34 | Audited completion improves; CHW time not higher; a payer is interested | Stop or change direction |

The 60% and other thresholds are starting proposals. Agree them with the partner before the pilot.

## Pilot design

- **Primary outcome:** completion within 30 days, checked against facility registers.
- **Design:** stepped rollout across health-centre catchments in random order.
- **Sample size reality** (10% → 20%, 80% power, α 0.05):

| Design | Needed per arm |
|---|---|
| Individual comparison | 199 |
| Clusters of 30, ICC 0.01 | 257 |
| Clusters of 75, ICC 0.01 | 347 |
| Clusters of 30, ICC 0.05 | 488 |
| Clusters of 75, ICC 0.05 | 936 |

- The ICC values are assumptions. A statistician must set the real design; a stepped rollout needs its own calculation.
- The dossier's 1,500 obligations may be too few. Turambe's volume averaged about **811 referrals per district per month**, so plan for 3,000 if the partner's volume allows.
- **Rescue randomisation:** uniform between at most two acceptable actions. It never withholds required follow-up.

## Metrics

| Metric | Why |
|---|---|
| Audited completion within 30 days | The outcome that matters |
| Redeemed ÷ audited arrivals | Is the token measuring reality |
| Lapsed with a barrier code (target > 70%) | Is the "why" being captured |
| Median time to completion | Speed |
| CHW minutes per referral | Workload |
| Cost per completed referral | Viability |

## Running cost, MVP (communications only)

| Item | RWF | Note |
|---|---|---|
| Shared USSD setup | 86,500 | once |
| Shared USSD deposit | 90,600 | session costs |
| Shared USSD monthly | 26,000 | |
| Per referral: 3 SMS at 12 + 2 sessions at 13 | 62 | assumed usage |
| 3,000 referrals | 186,000 | variable total |

Excludes SMS short-code fees, inbound SMS, hosting, staff time, phones and audit labour.

## Business model

- Keep redemption free for providers and patients.
- First payer to test: an NGO or donor programme, per district.
- Price per verified completion is an open hypothesis; test willingness during validation.
- Never sell personal data.

## Risks

| Risk | Early signal | Response |
|---|---|---|
| National systems or E-Vuzi cover it | Validation interviews | Partner, or pivot |
| Nurses do not redeem | < 30% in usability round | CHW or patient fallback |
| Tool looks like extra work | CHW complaints | Remove steps; digest only |
| Completion "rises" only because recording improved | Audit disagrees | Judge on audit |
| Solo founder overload | Two missed sprint goals | Cut scope; find a clinical co-lead |
| Name clash | Registrar or trademark check | Check before branding |

## Validation field kit

**Ask everyone:** "What happens after you refer someone, and how do you find out whether they got care?"

| Who | Count | Extra questions |
|---|---|---|
| CHWs | 4 | What does cEMR show you after referral? |
| Nurses | 3 | Would you dial a code per arrival? What stops you? |
| Private clinic / pharmacy | 2 | Do you receive referrals? Who do you tell? |
| District / programme staff | 3 | How is completion measured? |
| e-Health unit, E-Vuzi author | 2 | What exists, and what is planned? |
| Data protection adviser, researcher | 2 | What must precede real data? |

Ask for consent to take notes, and record no patient identities.

### Outreach message (adapt)

> Hello, I am researching what happens after a community health referral in Rwanda. Could I have 30 minutes to learn how you follow up today? I will not ask for any patient information.
