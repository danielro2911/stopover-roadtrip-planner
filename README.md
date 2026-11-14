# StopOver – interest-based road trip planner for groups

Django 5 · PostgreSQL · Bootstrap 5 · HTMX · Python 3.12

A group (2–6 people) plans a multi-day road trip together: the app suggests stops that match everybody's
interests, the group votes, and a **time budget** (travel + breaks + visits + buffer) tells you whether the plan
really fits into your time window. Members join with a link or code – no account needed.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt

# Option A – try it right away (SQLite, no database server needed)
python manage.py migrate
python manage.py load_pois
python manage.py runserver                                # http://127.0.0.1:8000

# Option B – PostgreSQL (the intended setup)
cp .env.example .env                                      # adjust if needed
docker compose up -d db
python manage.py migrate
python manage.py load_pois
python manage.py createsuperuser                          # optional, for /admin
python manage.py runserver
```

Without `POSTGRES_DB` in the environment/.env the app uses SQLite. Run the tests with `pytest`.

## Changing the POIs (the curated database)

There are three ways. Pick whatever you like – they all work on the same database.

### 1. Edit the CSV files (recommended)
`data/pois.csv` contains the sample POIs (59 entries around the Rhine, Eifel and Moselle). Open it in Excel, LibreOffice
or any text editor, change/add/remove rows, then run:

```bash
python manage.py load_pois                        # create new POIs and update existing ones (matched by "slug")
python manage.py load_pois --dry-run              # only check the file, save nothing
python manage.py load_pois --deactivate-missing   # POIs that are no longer in the file become inactive
```

| Column | Meaning |
|---|---|
| `slug` | Short unique id, e.g. `cologne-cathedral`. **Do not change it** for an existing POI (it is the key). Leave empty for new rows to generate it from the name. |
| `name` | Display name |
| `categories` | One or more category slugs separated by `\|`, e.g. `history\|photo` |
| `latitude`, `longitude` | Decimal degrees (e.g. `50.9413`, `6.9583`). Right-click a place in OpenStreetMap/Google Maps to copy them. |
| `dwell_minutes` | Typical visit length in minutes (5–600) |
| `description` | One or two sentences shown on the voting card |
| `active` | `1`/`0` (or `yes`/`no`, `ja`/`nein`); inactive POIs are never suggested |

* The import is **all-or-nothing**: if any row has a problem (unknown category, wrong coordinates, ...), nothing is
  imported and you get a list with the line numbers.
* German Excel saves CSV with `;` and decimal commas (`50,9413`) – both are understood automatically.
* Lines starting with `#` in the first column are ignored (use them as comments).
* **Categories** live in `data/categories.csv` (`slug,name,icon,sort_order`). Add a line to create a new interest category;
  it appears automatically on the interests page. Use its slug in the `categories` column of the POI file.
* **Places for the start/destination fields** (work offline) are in `data/places.csv`. Any other town is looked up online
  via OpenStreetMap (set `ONLINE_GEOCODING=0` to disable that).

> The coordinates in the sample file were entered by hand and are approximate (within a few hundred metres up to about 1 km).
> Please check the ones you rely on.

### 2. Django admin
Create a user with `python manage.py createsuperuser`, open `/admin/` → *POIs*. You can search, filter, edit the dwell time and
the active flag directly in the list, and use the bulk actions "Activate/Deactivate selected POIs".
To write the admin changes back into the CSV: `python manage.py export_pois` (add `--semicolon` for German Excel).

### 3. Another region
Replace the rows in `data/pois.csv` (and the towns in `data/places.csv`) and run
`python manage.py load_pois --deactivate-missing`. The corridor around the route in which POIs are suggested depends on the
transport mode (car 25 km, bike 8 km, hiking 3 km; see `CORRIDOR_KM` in `config/settings.py`), so you need enough POIs along the
routes you want to plan.

## Documentation, tests and submission
* `docs/` – project management, requirements, architecture (with diagrams), code documentation, `TECHNICAL_DEBT.md`, `GIT_WORKFLOW.md`
* `pytest` – unit, integration and flow tests (47); `pytest -m e2e` – browser test with Playwright
  (`pip install -r requirements-e2e.txt && playwright install chromium`)
* `python tools/gen_code_docs.py` – regenerate `docs/implementation/Module-Reference.md`; `python tools/test_report.py` – regenerate the test report
* `python tools/make_submission.py --name Nachname-Vorname --matr 1234567 --course KURS` – build the submission ZIP
  (folders 01-Project-management … 04-Implementation + code)

## Routing (travel times)
By default travel times are **estimated** from the straight-line distance (car 75 km/h, bike 15 km/h, hiking 4 km/h, plus a
circuity factor). For real routes create a free key at <https://openrouteservice.org> and put it into `.env`:
`ORS_API_KEY=...`. If the service fails, the app falls back to the estimate and shows a notice. Results are cached.
The adapter is `trips/services/routing.py`; replace `_ors()` to use another provider.

## Planning rules (all in `config/settings.py` → `STOPOVER`)
* planned time = travel + breaks (15 min per 2 h of continuous car/bike travel) + visit time of **confirmed** stops
* confirmed stop = more 👍 than 👎 (`ACCEPT_MIN_NET_VOTES`)
* every day has the chosen number of active hours; 10 % of it is kept free as buffer; day 1 starts at the trip start time,
  later days at 09:00; travel can continue on the next day, a visit cannot be split
* utilisation = planned × 1.10 / available time → ≤ 90 % *fits*, ≤ 100 % *tight* (warning), above *too much*
* if it is too much, the app proposes to drop the stop with the fewest votes first (ties: most time-consuming) until it fits

## Project structure
```
config/            settings, urls
pois/              Category + POI models, admin, CSV import/export (load_pois, export_pois)
trips/             Trip, Member, Leg, Stop, Vote; views, forms, templates
trips/services/    geo.py, geocoding.py, routing.py, suggestions.py, voting.py, budget.py  (business logic)
templates/         base layout     ·     static/vendor/  Bootstrap + HTMX (bundled, works offline)
data/              pois.csv, categories.csv, places.csv
tests/             pytest-django tests (unit, integration, end-to-end flow with the Django test client)
```

## How it maps to the requirements
| Requirement | Where |
|---|---|
| FR-01 create trip | `trip_create`, `TripForm` |
| FR-02/03 invitation link/code, join without account, max. 6 members | `join`, `join_code`, `rejoin`, `access.py` |
| FR-04 interests | `interests` view, `Category` |
| FR-05/06 legs and transport mode per leg | `legs`, `leg_mode`, `leg_split`, `leg_merge` |
| FR-07 stop suggestions | `services/suggestions.py` |
| FR-08 voting | `services/voting.py`, `vote` view |
| FR-09/10/11 time budget, warning, shortening | `services/budget.py` |
| FR-12 final plan + read-only link | `plan`, `plan_public` |
| FR-13 add/remove stops manually | `stop_add`, `stop_remove` |
| FR-16 partial updates with HTMX | `_stop_card.html`, `_budget.html`, polling every 10–15 s; works without JavaScript too |
| NFR-04 random codes, rate limit | `models.make_code` (72 bit), `access.rate_limited` |
| NFR-05 data minimisation | no real names needed, trips expire after 90 days (`purge_expired_trips`), organiser can delete a trip |
| NFR-06 routing fallback | `services/routing.py` |

Not included (out of scope for the 8-week MVP): map view (FR-14), PDF export (FR-15; use the *Print* button on the plan page),
real-time sync (polling is used instead).

## Production notes
* Set `DJANGO_DEBUG=0`, a long random `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS` (and `DJANGO_CSRF_TRUSTED_ORIGINS` behind HTTPS).
* `python manage.py collectstatic`, then run with gunicorn (see `Dockerfile` / `docker-compose.yml`; the Docker files were not
  run in the environment where this project was written).
* Run `python manage.py purge_expired_trips` daily (cron) to delete expired trips.
* The cache is per process (LocMemCache). With several gunicorn workers the rate limit and route cache are per worker; switch
  `CACHES` to Redis or the database cache if you need shared limits.
* Set a real contact address in `STOPOVER["USER_AGENT"]` (required by the OpenStreetMap Nominatim usage policy).
