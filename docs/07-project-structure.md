# 07 · Project structure

Created as needed from Sprint 5. Do not add empty folders early.

```text
inzira/
├── README.md
├── docs/                      # plan, designs, runbooks
│   ├── adr/                   # one file per new decision
│   ├── runbooks/
│   └── reference/
├── spec/                      # public: token, barrier codes, openapi.yaml
├── backend/
│   ├── pyproject.toml
│   ├── alembic/
│   ├── src/inzira/
│   │   ├── main.py            # API entry
│   │   ├── worker.py          # worker entry
│   │   ├── core/              # config, db, crypto, clock, logging
│   │   ├── modules/
│   │   │   ├── identity/      # domain.py service.py repo.py api.py
│   │   │   ├── consent/
│   │   │   ├── obligations/
│   │   │   ├── tokens/
│   │   │   ├── barriers/
│   │   │   ├── rescue/
│   │   │   ├── messaging/
│   │   │   ├── reporting/
│   │   │   └── audit/
│   │   └── channels/
│   │       ├── gateway.py     # interface
│   │       ├── africastalking/
│   │       ├── ussd/
│   │       └── sms/
│   └── tests/{unit,integration,contract}/
├── web/src/{app,features,shared}/   # navigator console
├── sim/                       # synthetic data, USSD simulator, load
├── deploy/                    # compose, Caddyfile, backup scripts
├── .github/workflows/
└── .env.example               # names only, never secrets
```

## Rules

- `domain.py` has no framework or database imports.
- A module imports another module's `service.py` only; CI enforces this with import-linter.
- Web features do not import from each other.

## Workflow

| Topic | Rule |
|---|---|
| Branches | Short-lived branches into `main`, via pull request |
| Commits | Conventional Commits |
| Done | Tests, types, lint, docs, no personal data in logs |
| Secrets | Environment or secret store; secret scanning in CI |
| Migrations | Forward only; back up before production |
