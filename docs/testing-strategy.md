# Testing Strategy

This document describes how the application will be tested. It follows the structure set in ADR-004: a modular monolith on PostgreSQL with row-level security (RLS). No code exists yet, so this is a plan that the first code slices must follow and that will change as they teach us more.

## Goals

- Every business rule (BR01 to BR40) that the code implements has at least one test.
- Tests cover failures and edge cases, not only the happy path.
- One clinic can never read or change another clinic's data, and CI proves it on every change.
- Tests are fast enough to run often, and they give the same result every time.

## Test levels

| Level | What it answers | What it covers | Database |
| --- | --- | --- | --- |
| Unit | Is the rule right? | Pure business rules: slot calculation, availability precedence (time off > extra hours > weekly hours), deadlines, state changes | None |
| Integration | Does it work with the real database? | Repositories, constraints, transactions, RLS policies, concurrency | Real PostgreSQL |
| Contract | Do we read and write the outside formats correctly? | WhatsApp Cloud API webhook payloads and outgoing messages, LLM function calls | None |
| End-to-end | Does a whole journey work? | A few critical journeys, starting with UC-01, from an incoming webhook to the outgoing reply | Real PostgreSQL |

Most tests are unit tests. Integration tests get more weight than in a classic test pyramid, because the riskiest rules in this system live at the database boundary: clinic isolation and double-booking protection. A fake database cannot prove either of them.

A unit test never touches the database. A test that needs PostgreSQL is an integration test and is marked as one.

## Critical areas

### Clinic isolation (RLS)

Integration tests connect with the application role, not the owner role, and check that:

- With the setting for clinic A, queries return no rows from clinic B.
- Without the clinic setting, queries return no rows.
- Writing a row for clinic B while set to clinic A fails.
- Every table except `BUSINESS` has RLS enabled and forced. This test reads the PostgreSQL system catalog (`pg_class`), so a new table that forgets RLS fails CI.
- The application role is not a superuser, does not own the tables and does not have `BYPASSRLS`.

### Concurrency (BR01, BR09)

Two parallel database transactions try to hold or book the same slot. The test asserts both properties:

- **Safety:** never two holds or two appointments for the same dentist and time.
- **Liveness:** exactly one attempt succeeds, and the other gets a handled refusal that the conversation can turn into a new offer.

A unit test cannot catch this bug, because the race happens between checking that a slot is free and saving the hold.

### Webhook events

The handler is tested for events that arrive more than once, for example when a delivery is retried after a lost response, or out of order. Receiving the same event twice must not create a second hold, appointment or message. Signature checks are covered in the security overview.

### Language model

Tests never call a real language model. Contract tests use recorded model outputs and check that every function call is validated before it reaches the business rules, and that an invalid call is rejected. Measuring the quality of the model's answers is a separate concern and is out of scope for this document.

## Tracing rules to tests

The rule ID goes in the test name, for example `test_br09_only_one_hold_wins_under_concurrency`. Running `pytest -k br09` selects the tests for one rule, because `-k` matches test names without regard to case.

- Rule IDs are never renumbered or reused. If a rule is removed, its ID is marked as removed in `docs/business-rules.md`.
- A pull request that implements a rule must include a test with its ID. The reviewer checks this.
- When checking this by hand becomes costly, the project will move to a registered pytest marker, such as `@pytest.mark.rule("BR09")`, and a report of rules without tests.

## Test database

- **Locally:** PostgreSQL runs with Docker Compose. The same `compose.yaml` serves development and tests, and the database stays visible for debugging.
- **In CI:** PostgreSQL runs as a GitHub Actions service container with a health check.
- Both use the same pinned image tag, never `latest`, so local runs and CI test the same PostgreSQL version.
- Test data is always fictitious. Tests never use real names, phone numbers or CPFs.

Testcontainers was considered and rejected for now. It starts the database from inside the test suite, which adds a dependency and hides the database from the developer. It becomes worth it if forgetting to start the database becomes common friction, or if parallel runs need a separate database each.

## Controlling time

Many rules depend on the clock: slot holds (BR03), conversation timeouts (BR25), reminders (BR38) and data deletion (BR23, BR39). Tests cannot wait for them.

- Business rules receive `now` as a parameter. The application reads the clock in one place and passes it down.
- There is a single source of time. Queries that apply a time rule receive `now` as a parameter and do not call PostgreSQL's `now()`. In PostgreSQL, `now()` returns the start of the current transaction and cannot be frozen from Python.
- All timestamps are stored as `timestamptz` in UTC. The clinic's time zone is used only to compute and show local times.
- Libraries that freeze the clock, such as time-machine or freezegun, are used only for third-party code that reads the clock by itself.

## Pre-commit and CI

| Check | Pre-commit | CI |
| --- | --- | --- |
| Ruff lint (`ruff-check`, with fixes) and Ruff format (`ruff-format`) | Yes | Yes |
| mypy | Yes | Yes |
| Secret scan | Yes | Yes |
| Unit tests | Yes | Yes |
| Import Linter (module boundaries) | No | Yes |
| Integration and end-to-end tests | No | Yes |

- **Pre-commit is fast feedback.** The whole run must take about 10 seconds or less. If unit tests push it past that, they move to the `pre-push` stage.
- **CI is the gate.** It runs every check on each pull request. A pull request is not merged while CI fails.
- The lint hook runs before the format hook, as the Ruff docs recommend when fixes are on.
- pre-commit runs mypy in an isolated environment without the project's dependencies, so the hook must list the typed dependencies it needs.
- Skipping hooks (`--no-verify` or `SKIP`) is not part of the normal workflow. CI runs the same checks anyway.
- Coverage is measured with coverage.py, including branch coverage, as a signal and not a goal. The report is used to find untested code, not as a target. There is no coverage threshold for now.

## Open points

- **Secret scanner.** Gitleaks is now feature complete and will only receive security fixes. Its maintainer points to Betterleaks, which uses its own configuration format. The choice will be made when the tooling is set up.
- **Versions.** The PostgreSQL image tag and tool versions will be pinned in the code repository (ADR-004 open point).
- **Language model quality.** Measuring answer quality will be covered with ADR-005.

## References

- pytest, how to invoke tests: https://docs.pytest.org/en/stable/how-to/usage.html
- pytest, custom markers: https://docs.pytest.org/en/stable/how-to/mark.html
- pre-commit: https://pre-commit.com/
- mypy pre-commit mirror: https://github.com/pre-commit/mirrors-mypy
- Ruff pre-commit: https://github.com/astral-sh/ruff-pre-commit
- GitHub Actions, PostgreSQL service containers: https://docs.github.com/en/actions/use-cases-and-examples/using-containerized-services/creating-postgresql-service-containers
- Docker Official Image for PostgreSQL: https://hub.docker.com/_/postgres
- Docker Compose: https://docs.docker.com/compose/
- Testcontainers for Python: https://testcontainers-python.readthedocs.io/
- PostgreSQL, `pg_class` catalog: https://www.postgresql.org/docs/current/catalog-pg-class.html
- coverage.py: https://coverage.readthedocs.io/
- PostgreSQL, date and time types: https://www.postgresql.org/docs/current/datatype-datetime.html
- PostgreSQL, date and time functions: https://www.postgresql.org/docs/current/functions-datetime.html
- time-machine: https://github.com/adamchainz/time-machine
- freezegun: https://github.com/spulec/freezegun
- Gitleaks: https://github.com/gitleaks/gitleaks
- Betterleaks: https://github.com/betterleaks/betterleaks
