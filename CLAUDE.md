# CLAUDE.md — KOL Database (koldb)

## Project Overview

A Django 1.4 web application for managing Key Opinion Leaders (KOLs) in a pharmaceutical/healthcare context. Originally designed as a Heroku-deployable demo/internal tool. The project is a prototype-level codebase — not production-hardened.

---

## Repository Structure

```
koldb/
├── manage.py                        # Django management entry point
├── requirements.txt                 # Python dependencies
├── helloheroku/                     # Django project package
│   ├── settings.py                  # Project configuration (DB, apps, middleware)
│   ├── urls.py                      # Root URL routing
│   ├── views.py                     # Home/dashboard view
│   ├── wsgi.py                      # WSGI entry point (Heroku/Gunicorn)
│   └── fixtures/
│       └── initial_data.json        # Seed data with real KOL records
└── koldb/                           # Django app — core KOL functionality
    ├── models.py                    # Kol model (the only data model)
    ├── views.py                     # KOL list and detail views
    ├── admin.py                     # Django admin registration
    └── tests.py                     # Placeholder tests (not meaningful)
templates/                           # Django HTML templates
    ├── index.html                   # Dashboard (shows counts)
    ├── kols.html                    # KOL listing page
    └── detail.html                  # Individual KOL detail page
ui/                                  # Static frontend assets (not Django staticfiles)
    ├── css/                         # Bootstrap 2 + Adminia theme
    ├── js/                          # jQuery 1.7.2, Flot charts
    └── img/, font/                  # Images and fonts
```

---

## Technology Stack

| Layer        | Technology                    | Version  |
|--------------|-------------------------------|----------|
| Language     | Python                        | 2.x era  |
| Framework    | Django                        | 1.4      |
| Database     | PostgreSQL (via psycopg2)     | —        |
| DB URL parse | dj-database-url               | 0.2.1    |
| CSS          | Bootstrap 2 + Adminia theme   | —        |
| JS           | jQuery 1.7.2, Flot            | —        |
| Deploy       | Heroku (WSGI)                 | —        |

> **Note:** Django 1.4 is end-of-life (released ~2012). The current Django LTS is 4.2+. Any upgrade work should account for major API changes across many major versions.

---

## Data Model

### `Kol` (koldb/models.py)

Represents a Key Opinion Leader in a medical/pharmaceutical context.

| Field                  | Type        | Notes                                      |
|------------------------|-------------|--------------------------------------------|
| `first_name`           | CharField   | max 50                                     |
| `last_name`            | CharField   | max 50                                     |
| `organisation`         | CharField   | max 200                                    |
| `mobile_phone`         | CharField   | max 50                                     |
| `office_phone`         | CharField   | max 50                                     |
| `email`                | CharField   | max 200 (not EmailField)                   |
| `address1`             | CharField   | —                                          |
| `address2`             | CharField   | —                                          |
| `city`                 | CharField   | —                                          |
| `state`                | CharField   | —                                          |
| `postcode`             | CharField   | —                                          |
| `country`              | CharField   | —                                          |
| `communication_preference` | CharField | e.g. email, phone                      |
| `speciality1`          | CharField   | Choice from DISEASE_AREAS                  |
| `speciality2`          | CharField   | Choice from DISEASE_AREAS                  |
| `photo_url`            | CharField   | URL to profile photo, max 500              |
| `international`        | CharField   | `"Yes"` or `"No"`, nullable               |

**Disease Area choices** (DISEASE_AREAS):
MM, CLL, NHL, CLL/NHL, MDS, AML, MDS/AML, ST-Breast, ST-Lung, ST-Melanoma, ST-Pancreatic, ST-Melanoma/Pancreatic

---

## URL Routes

| URL Pattern                        | View                     | Purpose                   |
|------------------------------------|--------------------------|---------------------------|
| `/`                                | helloheroku.views.index  | Dashboard with KOL counts |
| `/kols/`                           | koldb.views.index        | Full KOL listing          |
| `/kols/<kol_id>/`                  | koldb.views.detail       | Individual KOL detail     |
| `/kols/<poll_id>/results/`         | koldb.views.results      | Stub — returns plain text |
| `/kols/<poll_id>/vote/`            | koldb.views.vote         | Stub — returns plain text |
| `/admin/`                          | Django admin             | Full admin interface      |

---

## Known Bugs

1. **`koldb/views.py:18`** — The `detail` view catches `Poll.DoesNotExist` but `Poll` is never imported or defined. Should be `Kol.DoesNotExist`. This will cause a `NameError` on any 404 scenario in the detail view.

2. **`helloheroku/settings.py:131`** — `TEMPLATE_DIRS` hardcodes the original developer's local path (`/Users/brianly/dev/github/koldb/templates/`). This only works by accident because `/app/templates/` (the Heroku path) is also listed.

3. **`koldb/models.py:44`** — `INT_VALS` uses a `set` literal (`{}`) instead of a `tuple`/`list`. This works incidentally in Python 2 but the ordering is not guaranteed.

4. **`koldb/tests.py`** — The only test is `assert 1 + 1 == 2`. There are no real application tests.

---

## Development Setup

### Prerequisites
- Python 2.x (matches Django 1.4 era; Python 2.7 recommended)
- PostgreSQL running locally
- `pip` for package installation

### Installation

```bash
pip install -r requirements.txt
```

### Database Setup

The app reads the database URL from the `DATABASE_URL` environment variable via `dj-database-url`. For local development:

```bash
# Create a local postgres DB
createdb koldb

# Set the DATABASE_URL
export DATABASE_URL=postgres://localhost/koldb

# Run migrations (Django 1.4 uses syncdb, not migrate)
python manage.py syncdb

# Load seed data
python manage.py loaddata initial_data
```

### Running the Dev Server

```bash
python manage.py runserver
```

App will be available at `http://localhost:8000`.

### Running Tests

```bash
python manage.py test koldb
```

> Tests are placeholder-only and will always pass trivially.

---

## Configuration Notes

- **`DEBUG = True`** is hardcoded in `settings.py` — must be changed for any production deployment.
- **`SECRET_KEY`** is committed to the repository. This is a demo project; treat accordingly — rotate before any real deployment.
- **`TEMPLATE_DIRS`** includes both a developer-local path and `/app/templates/` (Heroku). For other environments, add the correct absolute path or refactor to use `os.path.join`.
- **Database:** Configured via `DATABASE_URL` env var with `postgres://localhost` as the fallback default.

---

## Django Admin

The `Kol` model is registered with the Django admin using `admin.site.register(Kol)` in `koldb/admin.py`. Access at `/admin/` with a superuser account.

To create a superuser:
```bash
python manage.py createsuperuser
```

---

## Heroku Deployment

The project was originally designed for Heroku:
- `wsgi.py` provides the WSGI application (`helloheroku.wsgi.application`)
- `dj-database-url` reads `DATABASE_URL` from Heroku's environment
- `/app/templates/` is included in `TEMPLATE_DIRS` for the Heroku filesystem layout

A `Procfile` is not present in the repository but would typically be:
```
web: python manage.py runserver 0.0.0.0:$PORT
```
or with gunicorn:
```
web: gunicorn helloheroku.wsgi
```

---

## Conventions and Code Style

- **No linting configuration** is present (no flake8, pylint, or similar).
- Views use the older Django 1.4 style: `loader.get_template()` + `Context()` + `HttpResponse()`, or `render_to_response()`. The modern equivalent is `render()`.
- All model fields use `CharField` for most data types, including email and phone numbers (no field-level validation).
- Templates are global (in the top-level `templates/` directory), not app-local.
- Static assets in `ui/` are not wired to Django's staticfiles system — they appear to be served as-is or referenced directly.

---

## What to Know Before Making Changes

1. **This is Django 1.4** — APIs differ significantly from modern Django. `patterns()`, `url()`, `MIDDLEWARE_CLASSES`, `TEMPLATE_LOADERS`, `TEMPLATE_DIRS`, `render_to_response()`, and `Context()` are all old-style and removed in newer versions.
2. **No test coverage** — any changes should be manually verified.
3. **Single model** — the only meaningful data model is `Kol`. The commented-out `Poll`/`Choice` code at the top of `models.py` is leftover from Django's tutorial scaffolding.
4. **Fix the detail view bug** before relying on it — the `Poll.DoesNotExist` reference on `koldb/views.py:18` will raise a `NameError` in production.
5. **Seed data** lives in `helloheroku/fixtures/initial_data.json` and contains real-looking KOL names and contact info.
