# 06 · Sprint plan

36 sprints × 2 weeks, starting Monday 4 January 2027.

**Assumptions:** one full-time builder, part-time help for field work, legal and clinical advice. Dates are targets; ethics approval, short codes and partner timelines can move them. **A failed gate stops the plan.**

**Every sprint:** plan on Monday, demo on the second Friday, retro, update risks. Keep 20% of capacity free.

## Overview

| Sprints | Phase | Gate |
|---|---|---|
| 1–4 | Validate | G0 (S4) |
| 5–7 | Foundation | |
| 8–11 | Core domain | |
| 12–14 | Channels and console | G1 (S14) |
| 15–18 | Pilot readiness | G2 (S18) |
| 19–28 | Pilot | G3 (S28) |
| 29–34 | Evaluate | G4 (S34) |
| 35–36 | Next | |

**Start now (long lead time):** lawyer, ethics contact, NCSA registration, USSD code, partner agreement.

## Phase 0 · Validate

### Sprint 1 · Listen: community
_04 Jan 2027 – 15 Jan 2027_

- **Build:** Problem one-pager; interview notes template.
- **Field and compliance:** Interview 4 CHWs, 3 nurses.
- **Done when:** 7 interviews written up.

### Sprint 2 · Listen: system
_18 Jan 2027 – 29 Jan 2027_

- **Build:** Map current referral flow and data fields.
- **Field and compliance:** e-Health unit, E-Vuzi author, programme staff; confirm how referrals can be fed in.
- **Done when:** Feed option chosen; overlap understood.

### Sprint 3 · Prototype on paper
_01 Feb 2027 – 12 Feb 2027_

- **Build:** Clickable USSD mock; message drafts.
- **Field and compliance:** Test with 2 nurses, 2 CHWs; meet pharmacy and private clinic; start ethics and university contact.
- **Done when:** Top 5 usability problems listed.

### Sprint 4 · Gate 0
_15 Feb 2027 – 26 Feb 2027_

- **Build:** Decision memo; revise scope.
- **Field and compliance:** Collect 3 letters of intent.
- **Done when:** G0 passed, pivoted or stopped.

## Phase 1 · Foundation

### Sprint 5 · Repository and CI
_01 Mar 2027 – 12 Mar 2027_

- **Build:** uv project, Compose, Postgres, Ruff, mypy, pytest, secret scan, import rules.
- **Field and compliance:** Draft data agreement; engage lawyer.
- **Done when:** Green CI on a health endpoint.

### Sprint 6 · Data model
_15 Mar 2027 – 26 Mar 2027_

- **Build:** Alembic schema, UUIDv7, append-only grants, audit writer.
- **Field and compliance:** Start NCSA registration.
- **Done when:** Migrations run clean; audit tables reject updates.

### Sprint 7 · Identity and registry
_29 Mar 2027 – 09 Apr 2027_

- **Build:** Facilities, actors, roles, login, district scoping.
- **Field and compliance:** Obtain facility list; recruit clinical adviser.
- **Done when:** Authorisation tests for every role.

## Phase 2 · Core domain

### Sprint 8 · Obligation state machine
_12 Apr 2027 – 23 Apr 2027_

- **Build:** Pure transition function; event log; property tests.
- **Field and compliance:** Agree hypertension windows with partner.
- **Done when:** Every state/event pair tested.

### Sprint 9 · Timers and outbox
_26 Apr 2027 – 07 May 2027_

- **Build:** Worker, SKIP LOCKED claims, retries, quiet hours, dead-letter.
- **Field and compliance:** Apply for ethics review.
- **Done when:** Double tick creates no duplicates.

### Sprint 10 · Care tokens
_10 May 2027 – 21 May 2027_

- **Build:** Issue, check digit, PIN, redeem, lockout, late report.
- **Field and compliance:** Order printed slips sample.
- **Done when:** Concurrent redeem yields one success.

### Sprint 11 · Consent and privacy
_24 May 2027 – 04 Jun 2027_

- **Build:** Consent records, STOP, phone HMAC and encryption, log scrubber.
- **Field and compliance:** Test consent script in Kinyarwanda.
- **Done when:** Scanner finds no personal data in logs.

## Phase 3 · Channels and console

### Sprint 12 · USSD flows
_07 Jun 2027 – 18 Jun 2027_

- **Build:** Gateway interface, sandbox adapter, staff redeem, patient next step.
- **Field and compliance:** Apply for shared USSD code.
- **Done when:** Full loop on simulator, p95 under 2 s.

### Sprint 13 · SMS and barriers
_21 Jun 2027 – 02 Jul 2027_

- **Build:** Templates, replies, barrier capture, idempotent inbound.
- **Field and compliance:** Native-speaker review of all text.
- **Done when:** Duplicate callback creates one barrier.

### Sprint 14 · Console and Gate 1
_05 Jul 2027 – 16 Jul 2027_

- **Build:** Work list, detail, rescue log, CSV import.
- **Field and compliance:** Usability round with 10+ users.
- **Done when:** G1: 8 of 10 nurses redeem unaided.

## Phase 4 · Pilot readiness

### Sprint 15 · Security hardening
_19 Jul 2027 – 30 Jul 2027_

- **Build:** Rate limits, MFA for staff web, backups, threat review.
- **Field and compliance:** External reviewer.
- **Done when:** No open high findings.

### Sprint 16 · Simulator and load
_02 Aug 2027 – 13 Aug 2027_

- **Build:** Synthetic referrals at 100x pilot; chaos tests for gateway loss.
- **Field and compliance:** Write training cards.
- **Done when:** Targets in HLD met.

### Sprint 17 · Production in Rwanda
_16 Aug 2027 – 27 Aug 2027_

- **Build:** Licensed host, TLS, encrypted backups, alerts, restore drill, runbooks.
- **Field and compliance:** Sign hosting contract.
- **Done when:** Restore completed within 4 h.

### Sprint 18 · Gate 2: legal and go-live
_30 Aug 2027 – 10 Sep 2027_

- **Build:** DPIA final; release candidate.
- **Field and compliance:** NCSA certificate, ethics approval, data agreement.
- **Done when:** G2 passed (no real data before this).

## Phase 5 · Pilot

### Sprint 19 · Baseline audit
_13 Sep 2027 – 24 Sep 2027_

- **Build:** Audit capture form; analysis script.
- **Field and compliance:** Register audit in pilot catchments before switch-on.
- **Done when:** Baseline completion measured.

### Sprint 20 · Onboard wave 1
_27 Sep 2027 – 08 Oct 2027_

- **Build:** Admin import; live USSD check.
- **Field and compliance:** Train nurses and CHWs in first catchments.
- **Done when:** Every actor has done one test redeem.

### Sprint 21 · Go live wave 1
_11 Oct 2027 – 22 Oct 2027_

- **Build:** Daily health checks; support log.
- **Field and compliance:** On-site support.
- **Done when:** First 50 real obligations tracked.

### Sprint 22 · Fix adoption
_25 Oct 2027 – 05 Nov 2027_

- **Build:** Top friction fixes only.
- **Field and compliance:** Shadow nurses and CHWs.
- **Done when:** Redemption rate reported weekly.

### Sprint 23 · Rescue randomisation
_08 Nov 2027 – 19 Nov 2027_

- **Build:** Uniform assignment among eligible actions; override reasons.
- **Field and compliance:** Train navigator.
- **Done when:** Assignment log reconciles with cases.

### Sprint 24 · Onboard wave 2
_22 Nov 2027 – 03 Dec 2027_

- **Build:** Scale checks.
- **Field and compliance:** Next catchments in random order.
- **Done when:** Wave 2 live on schedule.

### Sprint 25 · Programme reporting
_06 Dec 2027 – 17 Dec 2027_

- **Build:** Completion and barrier reports with small-group suppression.
- **Field and compliance:** Monthly review with district.
- **Done when:** Partner uses report in a meeting.

### Sprint 26 · Onboard wave 3
_20 Dec 2027 – 31 Dec 2027_

- **Build:** Performance tuning.
- **Field and compliance:** Next catchments; pharmacy redemption trial.
- **Done when:** Wave 3 live.

### Sprint 27 · Mid-pilot audit
_03 Jan 2028 – 14 Jan 2028_

- **Build:** Token vs register reconciliation.
- **Field and compliance:** Random register audit; safety review.
- **Done when:** Recording gap quantified.

### Sprint 28 · Gate 3
_17 Jan 2028 – 28 Jan 2028_

- **Build:** Adoption and safety report.
- **Field and compliance:** Partner steering meeting.
- **Done when:** G3: redemption 60%+ of audited arrivals; safety clear.

## Phase 6 · Evaluate

### Sprint 29 · Complete rollout
_31 Jan 2028 – 11 Feb 2028_

- **Build:** Remaining catchments; bug budget.
- **Field and compliance:** Refresher training.
- **Done when:** All pilot catchments live.

### Sprint 30 · Integration discovery
_14 Feb 2028 – 25 Feb 2028_

- **Build:** cEMR/e-Ubuzima adapter design; FHIR mapping draft.
- **Field and compliance:** Request interface from Ministry.
- **Done when:** Written answer or documented refusal.

### Sprint 31 · Publish specification
_28 Feb 2028 – 10 Mar 2028_

- **Build:** Token, barrier codes, OpenAPI in spec/.
- **Field and compliance:** Invite partner review.
- **Done when:** Version 0.1 published.

### Sprint 32 · Continuity drill
_13 Mar 2028 – 24 Mar 2028_

- **Build:** Full export and restore by another person.
- **Field and compliance:** Name successor operator.
- **Done when:** Outsider restores from runbook.

### Sprint 33 · Analyse
_27 Mar 2028 – 07 Apr 2028_

- **Build:** Pre-registered analysis; cost per completed referral.
- **Field and compliance:** Final register audit after 30-day follow-up.
- **Done when:** Results with uncertainty intervals.

### Sprint 34 · Gate 4
_10 Apr 2028 – 21 Apr 2028_

- **Build:** Public summary; decision memo.
- **Field and compliance:** Present to partner, district, Ministry.
- **Done when:** G4: scale, pivot or stop.

## Phase 7 · Next

### Sprint 35 · Second programme design
_24 Apr 2028 – 05 May 2028_

- **Build:** Programme config for maternal care, reusing the engine.
- **Field and compliance:** Interview maternal stakeholders.
- **Done when:** Design approved or rejected on evidence.

### Sprint 36 · Next year plan
_08 May 2028 – 19 May 2028_

- **Build:** Roadmap for voice, beacons, bandit, each with entry criteria.
- **Field and compliance:** Funding and payer proposals.
- **Done when:** Funded plan or clean close-down.
