# 08 · Security, privacy and safety

_Not legal or clinical advice. A Rwandan lawyer and a licensed clinician must review this before real data._

## Law checklist (Law 058/2021)

- [ ] Register as controller or processor with NCSA.
- [ ] Appoint a data protection officer.
- [ ] Store data in Rwanda (Article 50), or hold authorisation.
- [ ] Data protection impact assessment.
- [ ] Parental consent for children under 16.
- [ ] Written agreement with each partner naming who controls the data.
- [ ] Check how the SMS/USSD aggregator processes and stores numbers and message text. A foreign aggregator may count as a transfer.
- [ ] Ethics approval before randomising or publishing.
- [ ] Rwanda FDA advice before any feature that asks clinical questions.

Health status is sensitive data. A referral under a hypertension programme reveals it, so treat every record as sensitive.

## Threats and controls

| Threat | Control |
|---|---|
| Token or PIN guessing | HMAC storage, lockouts, registered senders |
| False "arrived" to inflate results | Actor identity, anomaly report, random register audit |
| Spoofed SMS or callback | Prefer USSD; callback verification |
| Lost or reassigned staff phone | Suspend actor; quarterly re-verification |
| Shared patient phone | No names or conditions in messages |
| Phone-number lookup from a dump | Keyed HMAC and encryption; keys kept apart from database |
| Insider browsing | District scoping, purpose-logged reads, review |
| Data in logs | Structured logging with an allow-list |
| Backup theft | Encrypted backups; tested restore |

## Safety rules

1. Every patient menu and reminder footer makes clear: **in an emergency call 912**.
2. Inzira never says a person is well, or that they can stay home.
3. No reply is never treated as good news.
4. A barrier that suggests worsening illness goes to a human the same day.
5. Risk ranking only adds help; it never reduces service.

## Retention (proposal, confirm with the lawyer)

| Data | Keep |
|---|---|
| Phone numbers | Until 12 months after the last journey closes |
| Obligations and barriers | Study period, then aggregate or pseudonymise further |
| Audit log | As the law and ethics approval require |

## Incident response

Contain → assess → notify the data protection officer → notify authority and people within legal deadlines → fix → write up.
