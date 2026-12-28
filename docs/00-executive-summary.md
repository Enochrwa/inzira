# 00 · Executive summary

_Written 28 December 2026._

## Verdict

**Validate before building.** The problem is real and verified. The claim that nobody else is working on it no longer holds.

## What the research confirmed

- Turambe: 499,475 screened, 63,291 referred, 4,537 (7.2%) recorded as completing, 2,873 confirmed hypertensive.
- Personal data must be stored in Rwanda unless NCSA has authorised otherwise.
- Babyl shows that reach and clinical quality do not guarantee survival.

## What changes the plan

| Finding | Effect |
|---|---|
| **E-Vuzi CarePath**, a public repo, targets missed referral steps by reading cEMR / e-Ubuzima events | Do not build a watcher over national EMR events. Contact its author early. |
| **Oystar** says it is live in Rwanda, returns specialist answers and flags patients who never arrive | "Flag non-arrivals" alone is not a differentiator. |
| cEMR was in 14 districts by March 2026, with all 30 targeted by end 2026; CHW smartphone rollout began February 2026 | Do not build a separate CHW app. |
| Bulk SMS is listed at RWF 6–12, not 20–30; shared USSD is RWF 26,000 a month | A pilot is cheaper than the dossier feared. |
| A district server cannot receive USSD or SMS while offline | "District nodes run alone" is dropped from the MVP. |
| 10–20% random assignment in a small pilot yields too little data to learn from | Replace the bandit with simple uniform randomisation; learn later. |

## The narrowed wedge

1. **Proof of arrival** from providers who are outside, or do not use, the referring system, on any phone.
2. **Barrier Ledger:** coded reasons for non-completion.
3. **A navigator work list** that turns both into action.

## Explicitly not in the MVP

Safety-Net Contract, night triage, capacity beacons, home codes, transport booking, bandit, voice, FHIR adapters, district nodes, CHW app.

## The three questions validation (Sprints 1–4) must answer

1. Does the cEMR / e-Ubuzima already return arrival receipts from every provider a CHW refers to?
2. Will nurses and pharmacists actually send a redemption, and who pays for their 10 seconds?
3. Which programme partner will run a pilot and share a baseline?

If the answer to 1 is **yes**, pivot to the Barrier Ledger as a service on top of existing systems.

## Limits of this research

- Desk research only. No interviews and no field visits.
- E-Vuzi and Oystar were assessed from search excerpts; their real adoption is unknown.
- Nothing here is legal or clinical advice.
