# Incline

**A mobile-first workout tracker for strength training.**

Incline makes it easy to record lifts during a workout and revisit past performance without maintaining a spreadsheet. It started as a local Python/SQLite tracker and evolved into a full-stack web application with account-scoped workout data.

[Web app (development deployment)](https://incline-web-dev.vercel.app) · [Current application source](https://github.com/ssaurav2/gym-tracker/tree/multi-user)

> This branch contains the current multi-user web application. The `main` branch preserves the original local prototype. The development web app requires an existing account; self-service registration is not implemented.

## What you can do

- Create and manage exercises.
- Record a set with weight, reps, and the workout date.
- See the last logged set for an exercise.
- Browse workout history by date and filter by exercise.
- Edit or delete a logged set.
- Use a rest timer between sets.

## Tech stack and architecture

| Layer | Technology |
| --- | --- |
| Frontend | React, JavaScript, CSS, Vite |
| API | Python, FastAPI, Pydantic |
| Data | Supabase PostgreSQL |
| Authentication | Supabase Auth; API validates access tokens |
| Hosting | Vercel |

```mermaid
flowchart LR
    A[React web app] -->|Sign in| B[Supabase Auth]
    A -->|Authenticated HTTP requests| C[FastAPI]
    C -->|Verify access token| B
    C -->|Account-scoped queries| D[(PostgreSQL)]
```

The API validates workout inputs, scopes exercise and set operations to the authenticated user, and prevents duplicate exercise names within an account. The original prototype used SQLite; the current web application uses PostgreSQL.

## Source code guide

These links point to the current implementation.

- [Frontend](https://github.com/ssaurav2/gym-tracker/tree/multi-user/frontend) — responsive workout logging, exercise management, and history.
- [API](https://github.com/ssaurav2/gym-tracker/blob/multi-user/api.py) — validation and workout endpoints.
- [Authentication](https://github.com/ssaurav2/gym-tracker/blob/multi-user/authentication.py) and [database access](https://github.com/ssaurav2/gym-tracker/blob/multi-user/database.py) — token validation and database connections.
- [Database schema and isolation tests](https://github.com/ssaurav2/gym-tracker/tree/multi-user/supabase) — migrations and account-isolation test SQL.
- [Backend tests](https://github.com/ssaurav2/gym-tracker/blob/multi-user/test_api.py) and [frontend tests](https://github.com/ssaurav2/gym-tracker/tree/multi-user/frontend/test).

## Development and testing

Clone the current application branch:

```sh
git clone --branch multi-user https://github.com/ssaurav2/gym-tracker.git
cd gym-tracker
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
npm --prefix frontend ci
```

Run the isolated tests and build without connecting to a live database:

```sh
INCLINE_RUN_DEV_TESTS=0 .venv/bin/python -m unittest discover -v
npm --prefix frontend test
npm --prefix frontend run build
```

For authenticated local development, use a separate development Supabase project. Follow the [backend setup](GATE_2_SETUP.md) and [frontend configuration](GATE_3_CHECKLIST.md) guides. Environment templates are included; never put backend secrets in frontend configuration. Keep credentials and personal workout data out of Git.

Start the configured API with `.venv/bin/python run_local.py` and the frontend in a second terminal with `npm --prefix frontend run dev`. The API documentation is available locally at `http://127.0.0.1:8000/docs`.

For deployment guidance, see [DEPLOY_CHECKLIST.md](DEPLOY_CHECKLIST.md). For the historical architecture and migration plan, see [MULTI_USER_PLAN.md](MULTI_USER_PLAN.md).

The original local prototype's [setup instructions](https://github.com/ssaurav2/gym-tracker/blob/c9334b5cbe88c3c9ca4ff62ac72ad48634c85844/README.md) remain available for historical reference.
