# HelpBot Widget


![HelpBot Widget — documented workflow diagram](docs/portfolio-cover.svg)


[العربية](README.ar.md) · English edition

<!-- DS9-discovery -->
**FAQ chatbot and customer support widget — source code and local demo.**

Local FAQ management and embeddable help search; not a generative AI chatbot. Explore the documented setup, workflow and scope before adapting it; local portfolio MVP, not a hosted production service.
<!-- /DS9-discovery -->

<!-- DS9-visitor-intro -->
**Put useful answers where people need them.**

Configure a synthetic FAQ and explore search and embeddable help behaviour without a paid AI service.

[Explore the demo instructions](#local-development) · [Source ZIP](https://github.com/shakaleita/helpbot-widget/archive/refs/heads/main.zip) · [DS9 engineering portfolio](https://github.com/shakaleita)

**Start with synthetic data on your own machine.** Read the setup and security limitations below before running or adapting the software. If the project is useful, star the repository and share a reproducible suggestion for improvement.
<!-- /DS9-visitor-intro -->


**Customer Self-service** · Python · Flask · JavaScript · Portfolio case study

> Embeddable FAQ search widget backed by a Flask REST API and admin FAQ form.

### At a glance

| | |
| --- | --- |
| **Core workflow** | FAQ admin → keyword search → embeddable widget |
| **Highlights** | Searchable FAQ catalogue and portable FAQ widget |
| **Persistence** | Local SQLite database |
| **Maturity** | Functional portfolio MVP — not production hardened |


## Engineering edition: measurable behaviour

- **Live read-only reporting:** `GET /api/insights` derives aggregates from stored business data (not hard-coded numbers).
- **Review path:** [Five-minute walkthrough](docs/DEMO.md) · [API reference](docs/API.md) · [Engineering decisions](docs/ENGINEERING.md).
- **License:** MIT. **Operational maturity:** local educational MVP, not an internet-facing production service.
- **Container:** `docker compose up --build` binds the demo to `127.0.0.1` and stores its SQLite file in a persistent named volume.

## Product capabilities

- Create and list FAQ entries
- Search FAQ questions and answers using case-insensitive matching
- Embed a floating help widget on other pages
- Simple demo page and JSON API

## Architecture

```mermaid
flowchart LR
  UI[Responsive web UI] --> API[Domain-specific routes]
  API --> VAL[Validation & workflows]
  VAL --> DB[Relational database]
```

### Design decisions

- **Domain-specific modelling:** the entities and routes reflect a real customer self-service workflow rather than generic records.
- **Portable setup:** the application can be run locally with documented tooling; no paid external API keys are required.
- **Explicit boundaries:** this is a demonstrable MVP. Auth, tenancy, logging, scalability and operational security need additional engineering before production use.

## Local development

```bash
python -m venv .venv
# Activate it, then:
pip install -r requirements.txt
python app.py
```
Open http://localhost:5000 for the FAQ admin and widget demo.

### Embed
On any page on the same origin, include `<script src="/static/widget.js" defer></script>`. For a different origin, host the widget and API together or configure CORS deliberately; the demo avoids permissive wildcard CORS.

## Tests

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

The GitHub Actions workflow runs integration tests of real API behaviour. These tests cover representative workflows and validations; they do not imply comprehensive security or load testing.

## API and UX

The project provides a browser-based demo with JSON API endpoints. See the application source for concrete endpoints. No hosted demo is claimed.

## Roadmap

- Semantic retrieval; multi-language support.
- Authentication, authorisation, secure secrets management, and deployment configuration.
- Database migrations and backups where not already available, along with comprehensive accessibility and end-to-end testing.

## Security and scope

Local demonstration only; do not deploy publicly with real customer data as-is. The `.env.example` documents configuration; do not commit `.env`, credential files, database files, or third-party API keys. See [SECURITY.md](SECURITY.md).

## Project maintenance

- [CONTRIBUTING.md](CONTRIBUTING.md) — development conventions and review expectations
- [.github/workflows/checks.yml](.github/workflows/checks.yml) — automated checks
- [CHANGELOG.md](CHANGELOG.md) — release notes


## SQLite recovery lab

The repository includes a standalone Python 3 utility for verifying an existing SQLite database and creating a separate verified copy.

```bash
python tools/sqlite_recovery.py verify /path/to/database.sqlite
python tools/sqlite_recovery.py snapshot /path/to/database.sqlite /path/to/new-backup.sqlite
python tools/sqlite_recovery.py self-test
```

Snapshot destinations must support hard links (for example, NTFS or ext4). The tool flushes a verified staging file before publishing the new filename. If publication fails, use a compatible local volume and retry with a fresh name.

**Stop the application and all database writers first.** Use a trusted, local, ordinary SQLite file; the tool refuses WAL, SHM and rollback-journal sidecars. Never delete those files manually to make a check pass. The destination must be a new filename in an existing directory. Keep copies private: they may include credentials, sessions and other data. The utility checks SQLite structure, declared foreign keys and the copied file's SHA-256. It does not establish application-level recoverability, encrypt data or replace a database-specific restore drill. If a copy fails, do not use its partial output. For MySQL or another database engine use its supported backup tools instead. [Recovery CI](.github/workflows/sqlite-recovery.yml).

