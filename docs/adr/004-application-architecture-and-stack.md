# ADR-004: Application architecture and stack

- **Status:** Accepted
- **Date:** 2026-12-30

## Context and problem

The requirements phase is complete: vision, UC-01, business rules BR01 to
BR40 and the data model. Before any code exists, the application needs a
structure and a stack that keep each clinic's data isolated and that one
developer can build, test and operate.

This is also a portfolio project. Learning value is a real goal, but it only
decides between options that already meet the requirements. It never
justifies adding tools the project does not need.

## Decision drivers

Knockout criterion (an option that fails is discarded):

1. Each clinic's data stays isolated from other clinics

Trade-off criteria, in order:

1. Learning value and relevance to the job market
2. Simplicity for one developer to build, test and operate
3. Hosting cost for small clinics

## Considered options

- Structure: layered monolith, modular monolith, separate services
- Backend: FastAPI, Django with Django REST framework
- Isolation: filter in the code; filter in the code plus PostgreSQL
  row-level security (RLS); one schema per clinic; one database per clinic

## Pros and cons

| Option                  | Pros                                                    | Cons                                                                              |
| ----------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Layered monolith        | One program; easy to start                              | The code for one rule spreads across folders                                      |
| Modular monolith        | One program; code grouped by business area              | Module boundaries depend on discipline and tooling                                |
| Separate services       | Each part deploys and scales on its own                 | Network calls inside one booking; several programs for one person to run          |
| FastAPI                 | Built for APIs; validation and API docs from type hints | Database, migrations and sign-in must be chosen and integrated                    |
| Django with DRF         | ORM, migrations, sign-in and admin included             | API needs an extra toolkit; more coupled to the framework; admin is internal-only |
| Filter in the code      | Simple                                                  | One missing filter exposes another clinic's data                                  |
| Filter plus RLS         | The database blocks a missing filter                    | More setup; needs separate database roles                                         |
| Schema or database each | Strong separation                                       | Migrations run once per clinic; the data model would change                       |

## Decision outcome

Chosen options: **a modular monolith with FastAPI, SQLAlchemy and Alembic,
on PostgreSQL, with filters in the code plus row-level security**.

- Modules follow business areas: clinic, scheduling, registration,
  conversation and payments. A module uses another only through its public
  functions and never reads another module's tables. Import Linter checks
  these rules on every commit.
- Every table except `BUSINESS` has RLS enabled and forced. Each policy
  compares the row's `business_id` with a setting for the current clinic.
- Each request sets the current clinic at the start of its transaction, with
  `set_config(..., true)`, so the value ends with the transaction and never
  leaks to the next request on the same connection. If the setting is
  missing, the policy sees an empty value and returns no rows.
- The application connects with a role that does not own the tables, is not
  a superuser and does not have `BYPASSRLS`. Migrations run with a separate
  owner role.
- Background jobs, such as reminders and data deletion, process one clinic
  at a time with the same setting.

### Consequences

- Positive: a missing filter cannot expose another clinic's data; the code
  for each business area stays in one place; one program to deploy and
  monitor; a module can become a separate service later if there is a real
  need.
- Negative: more pieces to choose and integrate than with Django, including
  a sign-in library; RLS adds setup, two database roles and tests of its
  own; module boundaries need tooling to stay clean.

## Open points

- Which library handles sign-in for the clinic panel. This belongs to the
  security overview.
- How the WhatsApp webhook finds the clinic before the clinic setting exists.
  The lookup by receiving number is the only step without a clinic context.
- Library versions are pinned when the code starts.

## Revisit when

- A module needs to deploy or scale on its own.
- RLS causes a measured performance problem.
- More developers join and the module boundaries no longer hold.

## References

- FastAPI features: https://fastapi.tiangolo.com/features/
- Django overview: https://docs.djangoproject.com/en/stable/intro/overview/
- Django admin, intended use: https://docs.djangoproject.com/en/stable/ref/contrib/admin/
- Django authentication: https://docs.djangoproject.com/en/stable/topics/auth/
- Django REST framework: https://www.django-rest-framework.org/
- SQLAlchemy: https://docs.sqlalchemy.org/
- Alembic: https://alembic.sqlalchemy.org/
- PostgreSQL row security policies: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- PostgreSQL CREATE POLICY: https://www.postgresql.org/docs/current/sql-createpolicy.html
- PostgreSQL set_config and current_setting: https://www.postgresql.org/docs/current/functions-admin.html
- Import Linter: https://import-linter.readthedocs.io/en/stable/
