# AGENTS.md

AutoTrade Pro is a white-label car trade-in valuation web app for dealerships: customers get an offer and book an appointment at `/d/<dealer-slug>`, staff manage leads, branding, incentives, market data and inventory at `/admin`. See README.md for the user-facing feature list and data-source notes.

## Stack

- Python 3.12 (`.python-version`, `runtime.txt`, CI and Dockerfile; `pyproject.toml` allows >=3.11).
- Flask 2.3 + Werkzeug 2.3, Jinja templates, served by Gunicorn in Docker.
- Postgres via psycopg 3 in Docker/Railway; SQLite only as a local/test fallback.
- requests for outside APIs; BeautifulSoup (always with the stdlib `html.parser`) and Playwright (Chromium) for dealer inventory scraping. `lxml` is pinned in `requirements.txt` and `pyproject.toml`, but no code imports it.
- pytest 9 for tests. No linter or formatter is configured.
- Runtime pins live in both `requirements.txt` (used by the Dockerfile) and `pyproject.toml` (used by `pip install -e .`). Change both together.

## Where it runs

- Railway, built from the `Dockerfile` (`railway.toml`: Dockerfile builder, healthcheck `/healthz`, restart on failure). The image runs `gunicorn wsgi:app` on `$PORT` with `WEB_CONCURRENCY` workers (default 2).
- From the repo, the image gets only `pyproject.toml`, `README.md`, `requirements.txt`, `server.py`, `wsgi.py` and `src/` (the Dockerfile `COPY` lines; `.dockerignore` also drops `tests` and `data`). `scripts/` is not in it, so the scripts cannot run inside the deployed container, and a new top-level file the app needs must get its own `COPY` line.
- Which branch auto-deploys is set in Railway, not in the repo. Treat `main` as production.
- On Railway the app refuses SQLite: any `RAILWAY_SERVICE_ID`, `RAILWAY_DEPLOYMENT_ID` or `RAILWAY_PROJECT_ID` makes a Postgres URL mandatory.
- GitHub Actions (`.github/workflows/ci.yml`) runs `pytest -q` on Python 3.12 for every push and pull request.
- `Procfile` (`gunicorn wsgi:app`) is kept for Procfile-based hosts; Railway uses the Dockerfile command.

## Repo map

- `src/autotrade_pro/__init__.py`: `create_app()`. Runs `init_db` and `seed_demo_data` on every start, registers the blueprint, optionally starts the market worker.
- `src/autotrade_pro/routes.py`: every HTTP route in one blueprint built by `create_blueprint(config)`; admin views use the `_require_admin` decorator (session flag set by `/admin/login`).
- `src/autotrade_pro/database.py`: connection layer (SQLite or Postgres wrapper), schema, startup column migrations, demo seed data and most queries. The market CSV import's `DELETE`/`INSERT` on `market_snapshots` lives in `market_data.py`; `scripts/init_db.py` and `scripts/import_market_data.py` run their own summary `SELECT`s.
- `src/autotrade_pro/config.py`: `AppConfig` dataclass; every setting reads an env var with a default.
- `src/autotrade_pro/valuation.py`: deterministic offer calculation, condition scoring, retail cap (`max_retail_percent`, default 0.95).
- `src/autotrade_pro/market_data.py`: licensed feed clients (Manheim, J.D. Power, Black Book, KBB), local snapshot lookup, CSV import.
- `src/autotrade_pro/ai_valuation.py`: optional OpenAI Responses API pricing review and photo digest, capped by the dealer's adjustment limit.
- `src/autotrade_pro/inventory_scraper.py`: scrapes dealer websites (Typesense/search APIs, JSON-LD and embedded JSON, XML/JSON feeds, HTML card patterns, a Playwright pass, a plain HTTP fallback, and an OpenAI HTML-parsing fallback that uses the dealer's key).
- `src/autotrade_pro/vin.py`, `vehicle_options.py`: NHTSA vPIC VIN decode and year/make/model pickers, with local fallbacks.
- `src/autotrade_pro/trends.py`: trade-value trend curve for a valuation.
- `src/autotrade_pro/crm.py`, `notifications.py`: CRM webhook, SMTP email and SMS webhook delivery.
- `src/autotrade_pro/workers.py`: CSV market refresh, once or as a background thread.
- `src/autotrade_pro/cli.py`, `__main__.py`: `python -m autotrade_pro` and the `autotrade-pro` console script.
- `src/autotrade_pro/templates/`: `public.html` (whole customer flow, inline JS), `admin*.html`, `not_found.html`.
- `server.py`: local entry that also loads a repo-root `.env`; used by `docker-compose.dev.yml`.
- `wsgi.py`: Gunicorn entry (`wsgi:app`).
- `scripts/`: `init_db.py` (schema + seed, prints counts), `import_market_data.py` (bulk CSV import), `refresh_market_data.py` (env-driven CSV refresh), `build_real_trade_in_fixture.py` (rebuilds the EPA test fixture).
- `tests/`: `test_app_flow.py` (routes via Flask test client), `test_valuation.py` (5,000-vehicle matrix from `tests/fixtures/real_trade_in_vehicles.json`), `test_inventory_scraper.py`, `test_init_db_script.py`.

## Commands

Run from the repo root.

- Set up: `python -m venv .venv`, activate it, then `pip install -e ".[dev]"`. Verified (Windows, Python 3.12.10, venv kept outside the repo).
- Browser for rendered scraping: `python -m playwright install chromium` (the Dockerfile runs it with `--with-deps`). Not run: `pip install -e .` installs the Playwright package but no browser, and without one the scraper skips the Playwright pass and uses plain HTTP.
- Run locally: `python -m autotrade_pro` (or `autotrade-pro`, flags `--host --port --debug`). Uses SQLite at `data/autotrade.db` when no Postgres variables are set. Verified: `/healthz` 200, `/` redirects to `/d/south-florida-demo` 200, `/admin/login` 200.
- Run with `.env` loading: `python server.py`. It binds `0.0.0.0` on `PORT` (default 5000) and ignores `HOST`. Verified without a `.env`: `/healthz` 200, `/` 302 to the demo dealer, `/admin/login` 200.
- Only `server.py` reads the repo-root `.env`: plain `KEY=value` lines (quotes and trailing comments stay in the value, and a leading `export` stays part of the key) that never override variables already set. `python -m autotrade_pro`, `make run`, `wsgi.py` and the scripts read only the real environment (Flask's `app.run()` would also load `.env` if python-dotenv were installed; it is not a dependency). Check which database `.env` points at before running `server.py`.
- Test: `pytest -q`. Verified: 5042 passed, in 8 s to 70 s across runs here. A run with DNS and all non-local connections blocked passed the same way, so the suite needs no network and no proxy.
- Build the deploy image: `docker build .`. Verified on a checkout with a single `README.md` (the Dockerfile copies `README.md`).
- Full stack with Postgres 16: `docker-compose up --build`. Live reload: `docker-compose -f docker-compose.yml -f docker-compose.dev.yml up --build` (the dev file alone has no Postgres service and no ports). Not run: the app container cannot start on Postgres until the known issue under Gotchas is fixed.
- Make targets (`make setup|run|test|init-db|refresh-market|import-market CSV=...|real-trade-fixture|zip`) assume POSIX `.venv/bin`. Not run (Windows).
- Initialise a database without the server: `python scripts/init_db.py [--json] [--refresh-market]`. Covered on SQLite by `tests/test_init_db_script.py`. Verified against a throwaway Postgres 16 container (`DATABASE_URL` pointed at it): it currently fails with the known issue under Gotchas.
- Bulk market import: `python scripts/import_market_data.py <csv> [--source <name>] [--region <region>] [--replace-source] [--json]`. Not run: writes to whatever database is configured.
- Rebuild the EPA fixture: `python scripts/build_real_trade_in_fixture.py` (or `make real-trade-fixture`). Not run: downloads the EPA dataset and rewrites a 3 MB checked-in file.

## Configuration

Names only. App settings and their defaults are in `config.py`; database selection, `PG*`, `RAILWAY_*` and connect retries are read in `database.py`; `HOST`, `PORT` and `FLASK_DEBUG` in `cli.py` (`server.py` reads only `PORT` and `FLASK_DEBUG`); `PORT` and `WEB_CONCURRENCY` in the `Dockerfile` command. `.env.example` lists the common ones.

- `AUTOTRADE_DATABASE_URL`, `DATABASE_URL`, `DATABASE_PRIVATE_URL`, `DATABASE_PUBLIC_URL`, `POSTGRES_URL`: the first non-empty one, in this order, is used if it starts with `postgres://` or `postgresql://`; otherwise the rest are skipped and the `PG*` variables are tried.
- `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`: build the URL when `PGHOST`, `PGUSER` and `PGDATABASE` are all set.
- `AUTOTRADE_REQUIRE_DATABASE_URL`: `1` forbids the SQLite fallback.
- `AUTOTRADE_DB_CONNECT_RETRIES`, `AUTOTRADE_DB_CONNECT_RETRY_SECONDS`: Postgres connect attempts and the delay between them. They apply to every new connection (each database call opens one), not only at startup.
- `AUTOTRADE_DATA_DIR`, `AUTOTRADE_DB_FILE`, `AUTOTRADE_UPLOAD_DIR`: SQLite file and photo upload locations.
- `AUTOTRADE_SECRET_KEY`: Flask session key. `AUTOTRADE_ADMIN_PASSWORD`: the single admin password. Set both in every deployed environment.
- `AUTOTRADE_DEFAULT_DEALER`, `AUTOTRADE_MARKET_REGION`: default dealer slug and valuation region.
- `AUTOTRADE_NHTSA_API_BASE`, `AUTOTRADE_NHTSA_TIMEOUT_SECONDS`: VIN and vehicle-option lookups.
- `AUTOTRADE_MANHEIM_API_BASE`, `AUTOTRADE_MANHEIM_API_KEY`, `AUTOTRADE_JD_POWER_API_BASE`, `AUTOTRADE_JD_POWER_API_KEY`, `AUTOTRADE_BLACK_BOOK_API_BASE`, `AUTOTRADE_BLACK_BOOK_API_KEY`, `AUTOTRADE_KBB_API_BASE`, `AUTOTRADE_KBB_API_KEY`: optional licensed valuation feeds. A feed is called only when its base and key are both set and the dealer's toggle is on.
- `AUTOTRADE_MARKET_FEED_CSV`, `AUTOTRADE_ENABLE_WORKER`, `AUTOTRADE_WORKER_INTERVAL_SECONDS`: CSV market refresh.
- `AUTOTRADE_CRM_WEBHOOK_URL`, `AUTOTRADE_SMTP_HOST`, `AUTOTRADE_SMTP_PORT`, `AUTOTRADE_SMTP_USERNAME`, `AUTOTRADE_SMTP_PASSWORD`, `AUTOTRADE_SMS_WEBHOOK_URL`: lead delivery.
- `PORT`, `HOST`, `FLASK_DEBUG`, `WEB_CONCURRENCY`: server binding, debug mode, Gunicorn workers.
- OpenAI keys, models and per-source on/off switches are per dealer, stored in the `dealers` table and edited in the admin UI, not env vars.

## Conventions

- New routes go inside `create_blueprint` in `routes.py` with `@bp.get`/`@bp.post`; JSON APIs live under `/api/...`, admin pages under `/admin/...`, with `@_require_admin` on the line below the `@bp.get`/`@bp.post` decorator, as every protected admin route does (not `/admin/login` or `/admin/logout`).
- SQL is hand-written with `?` placeholders (`database.py`, `market_data.py`, the scripts) and always runs through `database.connect()`. `_PostgresConnection` rewrites every `?` to `%s` for psycopg, so the same SQL must run on SQLite and Postgres. Where the dialects differ, the code branches on `_is_postgres_connection(conn)` (see `_insert_returning_id`, `_seed_dealer`, `_ensure_columns`).
- Schema changes: there are no migration files. Tables are `CREATE TABLE IF NOT EXISTS` in `_schema_sql`; a new column goes there (new databases) and in an `_ensure_columns(conn, "<table>", {...})` call in `init_db` (existing databases; only `dealers` has one today). Postgres gets `_schema_sql` by plain string replacement (`id INTEGER PRIMARY KEY AUTOINCREMENT` to `id SERIAL PRIMARY KEY`, `REAL` to `DOUBLE PRECISION`, the `PRAGMA` line dropped), split on `;`, so keep to those spellings and keep `;` out of defaults. Bootstrap takes a Postgres advisory lock so Gunicorn workers do not race.
- A new admin-editable dealer setting goes in three places or it never saves: the `allowed` set in `update_dealer` (`database.py`), the `fields` dict in `admin_update_dealer` (`routes.py`) and the form in `templates/admin.html`.
- Same-named private helpers are copied per module: `_int_or_none` (six modules), `_round_to_50` (four) and `_json` (three, identical). The `_int_or_none` copies accept different input (only some parse "2024.0", "1,200" or "$1,200"), and only `valuation.py`'s `_round_to_50` maps NaN/inf to 0. Use the module's own copy, and check every caller before merging them.
- Tests build an app with `AppConfig(data_dir=tmp_path, admin_password="test-pass")` and the Flask test client. Network calls a test depends on are monkeypatched (`autotrade_pro.routes.scrape_inventory`, `autotrade_pro.ai_valuation.requests.post`, `autotrade_pro.market_data.requests.get`). The one NHTSA test sets `nhtsa_api_base` to `http://127.0.0.1:9/api` to exercise the local fallback; no test reaches a real outside host. Scraper tests call parser helpers on canned payloads.

## Gotchas

- Every process start runs `init_db` and `seed_demo_data` against the configured database. Seeding deletes old demo inventory for the default dealer (`demo://` and `inventory://` sources, stock numbers ATP1001 to ATP1008) and re-adds the default inventory source URLs from `DEFAULT_INVENTORY_SOURCES`.
- Literal `%` in SQL breaks on Postgres: `_PostgresConnection.execute` always passes a params tuple, so psycopg rejects any bare `%`. Pass LIKE patterns as parameters, as `_inventory_image_order_params` does. The test suite exercises only SQLite, so check database changes by pointing `DATABASE_URL` at a throwaway Postgres 16 container and running `python scripts/init_db.py --json`, which runs `init_db` and `seed_demo_data` (`docker-compose up` also works but builds the full Chromium image).
- Known issue as of commit 7b57ca5 (delete this bullet once fixed): `_remove_internal_inventory` has four bare-`%` LIKE patterns (`'demo://%'`, `'inventory://%'`, `'demo-%'`, `'inventory-%'`), so `create_app()` raises `ProgrammingError` on Postgres and the image cannot start against Postgres (Railway or `docker-compose up`). Reproduced against a local Postgres 16; SQLite is unaffected.
- Live scraping: `POST /api/dealers/<slug>/inventory/refresh` (every configured source), `POST /admin/inventory/sources/<id>/sync` and `POST /admin/inventory/sources/<id>/scrape-preview` (one source) run `scrape_inventory` against real dealer websites, using headless Chromium when installed and OpenAI extraction with the dealer's key when parsing finds nothing. `GET /api/dealers/<slug>/inventory` does so only right after it deletes legacy demo vehicles. `public.html` POSTs to the refresh route from the browser when a visitor opens the inventory section or reaches the deal or final steps, so clicking through a local run scrapes the seeded dealer's live website. In tests, monkeypatch `autotrade_pro.routes.scrape_inventory`.
- Only `tests/test_app_flow.py` strips database variables (autouse fixture `_allow_sqlite_for_tests`; there is no `conftest.py`). `tests/test_init_db_script.py` runs `scripts/init_db.py` with your full shell environment and overrides only `AUTOTRADE_DATA_DIR` and `AUTOTRADE_DB_FILE`. Before running pytest, unset `AUTOTRADE_DATABASE_URL`, `DATABASE_URL`, `DATABASE_PRIVATE_URL`, `DATABASE_PUBLIC_URL`, `POSTGRES_URL`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`, `AUTOTRADE_REQUIRE_DATABASE_URL` and `RAILWAY_*`, or that test initialises and seeds whatever database they point at (or fails). A new test module that builds an app needs the same fixture.
- Admin pages, `/admin/export.csv` and the `dealers` table hold customer leads and dealer settings. Never print, log, export or commit their contents.
- Offer rules: `calculate_valuation` sets `trade_offer = max(500, min(offer, cap_value))`, where `cap_value` is retail x the dealer's `max_retail_percent` (default 0.95) rounded to $50; the 5,000-case matrix in `tests/test_valuation.py` checks `500 <= trade_offer <= cap_value`. `apply_ai_trade_review` acts only when the model asks for an adjustment with confidence >= 0.55, moves the offer by at most max($500, offer x min(dealer limit, 0.15)) and never above `cap_value`; one test covers it (`test_ai_review_can_adjust_price_and_digest_photos` in `tests/test_app_flow.py`). Run the full suite after touching `valuation.py`, `market_data.py` or `ai_valuation.py`.
- Market data: `--replace-source` (CLI flag and the admin import form option) first deletes the existing `market_snapshots` rows for each imported source and region. Without it every import appends, and `refresh_market_data_once` (the `AUTOTRADE_ENABLE_WORKER` thread, `scripts/refresh_market_data.py`, `scripts/init_db.py --refresh-market`, `POST /admin/market-refresh`) appends the whole `AUTOTRADE_MARKET_FEED_CSV` again on every run. The worker thread starts once per Gunicorn worker.
- Admin inventory edits set `manually_edited = 1`, and `upsert_inventory_vehicles` never overwrites those rows on re-sync. Keep that guard when changing sync code.
- The Docker image installs Chromium for Playwright (`playwright install --with-deps chromium`), so builds are slow and large.
- Uploaded photos are saved under `AUTOTRADE_DATA_DIR`/`AUTOTRADE_UPLOAD_DIR` (default `data/vehicle_uploads/<public_id>/`) and admin market CSV uploads under `AUTOTRADE_DATA_DIR/imports/`. On Railway both need a mounted volume to survive deploys. `.gitignore` does not cover `data/imports/`, so never commit it.
- This repo is public: never commit `.env`, data dumps, customer data or keys.
