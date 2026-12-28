# 01 · Research: global to individual

_Desk research, 28 December 2026. Labels: **V** = checked online for this plan, **D** = from the dossier, not re-checked, **I** = inference._

## 1. Global

| Point | Label |
|---|---|
| Referral loops are commonly open: arrival and feedback are often undocumented | V |
| Open tools already generate CHW follow-up tasks (Community Health Toolkit, CommCare); SMS-plus-nurse services exist (PROMPTS) | D |
| Therefore reminders and task lists are commodity features | I |

## 2. Africa

| Country | Evidence | Lesson | Label |
|---|---|---|---|
| DR Congo (Kananga) | Arrival not documented for 35% of referred patients | Arrival itself is a data gap | V |
| Ethiopia | Only 13.9% of hospital records matched health-centre referral logs | Matching needs a shared identifier | V |
| Lesotho | CHW-led hypertension care beat facility referral in a trial | Track "care at home" too, not only travel | D |
| Malawi, Zimbabwe | Two-way SMS follow-up has been trialled | Two-way beats one-way reminders (hypothesis for us) | I |

## 3. East Africa

| Country | Evidence | Lesson | Label |
|---|---|---|---|
| Tanzania | Escalating SMS reminders to CHWs, then to supervisors, improved promptness | Escalation ladder is worth copying | V |
| Uganda | In one child-illness programme, 90% of self-reported referral visits appeared in facility records | Records can miss visits; audit both sides | V |
| Kenya / Uganda | CHW-facilitated telehealth for severe hypertension has been trialled | Local care is a valid way to close an obligation | V |

**Caution:** child fever referrals and symptom-free hypertension referrals behave very differently. Do not reuse completion rates across conditions.

## 4. Rwanda: national

### Verified

- **Turambe cascade:** 499,475 → 63,291 (12.7%) → 4,537 (7.2% recorded) → 2,873 confirmed.
- **cEMR:** 14 districts by March 2026, expansion to 17 under way, all 30 targeted by end 2026.
- **CHW smartphones:** national rollout launched February 2026.
- **e-Ubuzima:** reported in 349 health centres and 200+ small clinics, with all facilities targeted by June 2026. Actual completion not confirmed.
- **d-IDS** (digital screening in cEMR): referrals fell 24.2%; 55.1% of 3,060 cases were managed in the community.
- **Referral paperwork:** one urban-hospital study found average counter-referral field completeness of 3.9% on the most used form.
- **Babyl:** 450 facilities and two million enrolees; suspended September 2023.

### Competitive landscape

| Player | What it does | Overlap | Our response |
|---|---|---|---|
| cEMR / CHWApp | CHW decision support and referrals | High on issuing referrals | Integrate or sit beside; never replace |
| e-Ubuzima | National EMR and patient app | High inside its own network | Cover only what it cannot see |
| **E-Vuzi CarePath** | Raises exceptions for missed referral steps from cEMR / e-Ubuzima events | **Very high** | Talk, then collaborate or differentiate |
| **Oystar** | Clinician referral and answer loop, flags non-arrivals | Medium to high | Its focus is specialist advice; ours is community-to-primary-care |
| 912 / e-Banguka | Emergency dispatch | None wanted | Stay out |
| Virtual Hospital | Remote specialist care | Low | Stay out |

**Still apparently open (I):** any-phone arrival receipt across non-connected providers, plus structured barrier reasons. This must be proved in interviews.

## 5. District and facility

| Actor | Daily reality | What Inzira must do | Label |
|---|---|---|---|
| District health team | Learns about lapses late | Weekly list with reasons | I |
| Health centre nurse | Crowded mornings; dual paper and digital work | Under 30 seconds per arrival, no new login | I |
| Pharmacy / private clinic | May be outside public systems | Redeem by USSD, free to them | I |
| Laboratory | Result turnaround is a separate promise | Later obligation type | D |

Older data: 410 patients at five health centres spent about 3.5 hours per visit (collected 2018) (D).

## 6. Community and the individual

| Person | Need | Design consequence |
|---|---|---|
| CHW (volunteer, has cEMR) | Less work, to know who arrived | SMS digest; no second data entry |
| Rural adult with hypertension, no symptoms | Reason to go, a feasible day, medicine when there | Re-timing and barrier capture |
| Person sharing a phone | Privacy | No condition names in messages; PIN, not phone digits, where needed |
| Person with no phone | Not to be excluded | CHW acts as contact; printed slip |
| Caregiver of a child | Consent and fast action | Guardian consent; emergencies routed to 912 first |
| Person with low literacy | Understandable prompts | Numbered Kinyarwanda menus; CHW fallback; voice later |

Households: 85% own a phone, 34% a smartphone (D).

## 7. Corrections to the dossier

| Dossier says | Finding |
|---|---|
| Seams are unowned | At least two projects now work on referral follow-through |
| SMS costs RWF 20–30 | Africa's Talking lists RWF 8–12 (MTN) and 6–10 (Airtel) by volume |
| Production USSD prices unknown | Shared: RWF 86,500 setup, 26,000 monthly, 13 per session, 90,600 deposit. Dedicated: 259,500 monthly per telco, plus setup fees and RWF 1,300,000 yearly RURA fee |
| District node keeps working offline | Only local web pages would; USSD and SMS need the aggregator to reach us |
| Babyl halted when its parent collapsed | A December 2026 article also describes it as suspended for redesign; a study cites weak integration and financing |

Prices are a stored copy of the provider's page. Get a written quote.

## 8. Not yet known

- Which parts of the Rwanda health information exchange are live.
- Whether partners can get an e-Ubuzima or cEMR interface.
- Whether private clinics and pharmacies already report arrivals.
- Real adoption of E-Vuzi and Oystar.
- Kinyarwanda comprehension of any proposed message.

## Sources

- Turambe: https://pmc.ncbi.nlm.nih.gov/articles/PMC13613720/
- d-IDS: https://pmc.ncbi.nlm.nih.gov/articles/PMC12917523/
- cEMR pilot (UNICEF): https://www.unicef.org/rwanda/stories/piles-registers-digital-care-community-health-workers-rwanda-adopt-digital-health-rec
- cEMR coverage and CHW smartphones: https://journals.plos.org/plosntds/article?id=10.1371%2Fjournal.pntd.0014853
- e-Ubuzima rollout: https://aenewslive.com/rwanda-to-roll-out-e-ubuzima-system-nationwide-by-june-2026/
- E-Vuzi CarePath: https://github.com/Aime-Serge/E-Vuzi-Care
- Oystar: https://oystar.app/
- Referral letters in Rwanda: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9706939/
- DR Congo and Ethiopia comparison: https://www.dovepress.com/stewardship-bottlenecks-in-referral-and-counter-referral-pathways-a-cr-peer-reviewed-fulltext-article-JHL
- Uganda referral completion: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6198464/
- Tanzania CHW reminders: https://www.researchgate.net/publication/254006143_Improving_Community_Health_Worker_Performance_Through_Automated_SMS
- Kenya/Uganda telehealth: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12165344/
- Babyl (December 2026): https://allafrica.com/stories/202612090101.html
- Data protection: https://www.dlapiperdataprotection.com/index.html?c=RW&t=law
- Prices: https://africastalking.com/pricing
