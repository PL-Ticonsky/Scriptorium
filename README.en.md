# Scriptorium · Notes API

[Español](README.md) · **English** · [简体中文](README.zh-Hans.md)

A digital notebook inspired by medieval manuscripts. Write and edit on parchment, browse notes in a list or grid, and search by title or content. The Spanish-language frontend uses a FastAPI REST API backed by PostgreSQL.

## Architecture

A plain HTML, CSS, and JavaScript frontend calls FastAPI. SQLAlchemy and psycopg persist notes in PostgreSQL. The editor supports creating, updating, and deleting notes. The archive supports filtering recent notes and sorting by title or date.

## Run locally

Install Python 3.12+ and PostgreSQL 16+. Create `notes_db` and a database user with access to it. Apply `database/schema.sql`. Optionally load `database/seed.sql`. Copy the environment template and set `DATABASE_URL` before starting the API.

```sh
cp .env.example .env
python3 -m venv .venv
source .venv/bin/activate
pip install -r app/backend/requirements.txt
cd app/backend
uvicorn main:app --reload --port 8000
```

From the repository root in a second terminal, serve the frontend:

```sh
python3 -m http.server 5173 --bind 127.0.0.1 --directory app/frontend
```

Open [the notebook](http://127.0.0.1:5173/) or [Swagger UI](http://127.0.0.1:8000/docs). The API supports `GET` and `POST` on `/notes` and `GET`, `PUT`, and `DELETE` on `/notes/{id}`.

## Documentation and license

[API contract](Notes/api_contract.md) · [Data model](Notes/ERD.md) · [System overview](Notes/SYSTEM_OVERVIEW.md) · [GNU GPL v3](LICENSE)
