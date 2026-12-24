# Team project

Movie and Book ratings

## What this is

this is where you can write down the movie or book you've seen/read and rate them for other people's referral.

## How to run it

### With Docker Compose

You need Docker Desktop (or Docker Engine with the Compose plugin).

On the first run, create your environment file from the example. `.env` holds the database settings and is never committed:

```bash
cp .env.example .env
```

Start the stack (the app and the Postgres database):

```bash
docker compose up -d
```

Then open http://localhost:8080 in your browser. `docker compose ps` shows both services; `app` starts after `db` is healthy.

The application image is `ssedaat/team-17:stage-2`. If you changed the code and want to rebuild it, add `--build`:

```bash
docker compose up -d --build
```

The entries are stored in Postgres in the named volume `db-data`, so they survive `docker compose down` and `docker compose up -d`.

To stop the stack and keep the data:

```bash
docker compose down
```

`docker compose down -v` also deletes the volume, and with it all entries.

### Without Docker

This way needs a running Postgres database and the environment variable `DATABASE_URL`. You also need Python 3.10 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DATABASE_URL=postgresql://things:change-me@localhost:5432/things
uvicorn app.main:app --reload
```

Replace the user, password and database name in `DATABASE_URL` with the ones of your own Postgres. Then open http://127.0.0.1:8000 in your browser. Stop it with `Ctrl+C`.

## Team

<!-- One row per person: GitHub username and what you mainly take care of.
No real names: this repository is public. -->

| GitHub | Role |
|---|---|
| Ssedaat | reviews and fixes |
| kadirefeekinci | coding |
| jonnyt296-cmd | Coding and testing |

## How we work


- Every piece of work starts as an issue. Our issues belong to three epics (Recommendations, Sorting and search, Docs) and are tracked on the project board with the columns Todo, In Progress and Done.
- We never commit directly to `main`, because it is protected. Each issue gets its own branch, named after the work, for example `rename-to-rating` or `add-delete-button`.
- Every pull request says what changed and why, and closes its issue with `closes #n`.
- Every pull request needs one approval from the other team member. The reviewer runs the app locally, comments on specific lines, and uses "Request changes" when something has to be fixed. The author fixes it on the same branch, and the reviewer approves again.
- The author merges only after the approval is shown on the pull request.
- If a branch conflicts with `main`, we merge `main` into the branch, solve the conflict on our laptops, and push again.
- Commit messages say what changed, and we keep commits small.
- Every pull request adds one line to `CHANGELOG.md`.

## Sources

2026-12-03 Assignment sheet "Team Project and Assessment 1" used for Requirements and checklist.
2026-12-16 Docker documentation from session 07 material provided with storage.py

## Use of AI


2026-11-25: Claude, used for adding features, checked by running the application.
2026-11-25: Claude, guidance for git terminal codes, checked by reviewing the github repositories
2026-12-11: ssedaat, LLM(Claude), used for troubleshooting docker commands, checked by running docker containers locally.
2026-12-16: kadirefeekinci, Claude, for overviewing files and fixing a coding mistake
2026-12-09: jonnyt296-cmd, ChatGPT, used for understanding Dockerfile instructions, image caching and drafting container documentation, checked by building and running the application.
2026-12-15: jonnyt296-cmd, ChatGPT, used for guidance on Docker Compose dependencies and restart policies, checked by validating the configuration and running the containers.
2026-12-16: jonnyt296-cmd, ChatGPT, used for troubleshooting container restarts and drafting operations documentation, architecture documentation and README instructions, checked against the Compose configuration and local container tests.
2026-12-16: jonnyt296-cmd, ChatGPT, used for implementing database-aware healthchecks and Git workflow guidance, checked by testing normal operation, database failure and recovery, and verifying GitHub pull requests.
