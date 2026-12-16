# AquaLab — laboratory management

A Django application for the complete workflow of a water-analysis laboratory:
clients, sampling origins, samples, studies, measurements, validation and reports.
This is a portfolio snapshot of the collaborative FIUBA project. The canonical
upstream repository is https://github.com/juampajuan/AquaLab.

## Problem and main features

Laboratory work requires traceability from sample registration to the final
validated result. AquaLab connects the operational steps in a shared application:

1. Register clients and sampling origins, then receive and identify samples.
2. Create studies using the test catalog and applicable discharge limits.
3. Record measurements and results; identify deviations and validate results.
4. Produce PDF reports with a conclusion and support delivery by email.
5. Consult historical results and laboratory/quality dashboards.

Role-based access controls registration, approval and everyday actions. The
optional AI assistant supports domain queries and study creation; report
conclusion assistance is also available. These functions need a locally supplied
API key. Tests simulate the external provider.

## Architecture and technical decisions

A Django app per domain module keeps business rules close to their forms,
views and templates. PostgreSQL stores operational data, Django migrations
version the schema, Tailwind provides the shared UI, and WeasyPrint renders PDF
reports. Docker packages the web application and database. Django's custom user
model uses email as the login identifier.

## Stack and structure

Python 3.12, Django 5.2 LTS, PostgreSQL 16, Docker Compose, Tailwind CSS 4,
WeasyPrint, pytest-django, ruff and GitHub Actions.

```text
usuarios/     accounts, roles, approval and notifications
clientes/     clients, origins and history
muestras/     sample registration and tracking
pruebas/      test catalog, limits and calibration curves
estudios/     studies, measurements, results, validation and deviations
informes/     conclusions, PDF reports, email and dashboards
asistente/    optional AI-assisted queries and study creation
config/       settings, URLs and shared UI behavior
templates/    server-rendered screens and shared UI components
static/       compiled/source CSS, JavaScript, fonts and branding
specs/        academic specifications and design documentation
docs/         supporting documentation and complete Spanish operating guide
```

## Installation and execution

After cloning, create a local configuration from `.env.example`. Replace the
placeholder `SECRET_KEY` with a random value before running the app. The included
database credentials are development examples for the local Compose database.

```bash
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(50))"
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

Open http://localhost:8000. The administrator approves new accounts. PostgreSQL
data uses a Docker volume. Stop the services with `docker compose down`.

`cargar_demo` adds synthetic demonstration data only in development. Its published
demo logins are fixtures, not real accounts. Do not load demo credentials into a
production database. Optional AI/email settings, report generation, CSS rebuilds
and deployment instructions are in [the operating guide](docs/USAGE.es.md).

## Testing

```bash
docker compose exec web pytest
docker compose exec web ruff check .
docker compose exec web ruff format --check .
```

The upstream CI validates tests against PostgreSQL, migrations and compiled CSS.
External AI calls are mocked. Run the database-backed suite in the documented
Docker/PostgreSQL environment; a limited local check is not a replacement for it.

## Academic context and team contributions

Group 7, Gestión del Desarrollo de Sistemas Informáticos, FIUBA (Universidad de
Buenos Aires). Collaborative design and implementation; individual changes are
attributed by the canonical upstream history. It records Juan Pablo/juampajuan,
Delfina Paniccia, Juan José Torga, Manuelklly, Martino De Ninis and fedenemi,
including alternate author names. No component is attributed exclusively by this
fresh snapshot. Upstream specifications and documentation remain included.
