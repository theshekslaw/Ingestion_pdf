# Ingestion PDF Microservice

This repository contains the ingestion microservice responsible solely for the PDF ingestion flow.

- Integration branch: `develop` (feature branches should be created from `develop`)
- Packaging: Poetry
- Environment: Miniconda (Conda)

## Branching workflow

Use `develop` as the integration branch and open PRs from short‑lived feature branches.

```bash
# Make sure you have the latest refs
git fetch --all --prune

# Start from develop (create it locally if it doesn’t exist yet)
# If origin/develop exists:
#   git checkout -b feature/<name> origin/develop
# If only main exists locally, create develop from main once:
#   git checkout -b develop main
# Then create your feature branch from develop:
git checkout develop
git pull

git checkout -b feature/<name>
```

## Environment setup (Miniconda)

Create and activate a Conda environment. Pick a Python version appropriate for the project (e.g., 3.10/3.11).

```bash
conda create -n ingestion-pdf python=<PYTHON_VERSION>
conda activate ingestion-pdf
```

## Dependency management (Poetry)

Prefer using the Conda environment as the interpreter and letting Poetry install dependencies into it.

```bash
# Install Poetry if not already installed
pip install --upgrade pip
pip install poetry

# Tell Poetry to use the active Conda env instead of creating a separate venv
poetry config virtualenvs.create false

# Install project dependencies
poetry install
```

## Running and development

Depending on your entrypoint, you can typically run commands via Poetry, for example:

```bash
poetry run python -m <your_package_or_module>
```

Adjust the command to match the package/module layout once the code is in place.

## Notes

- Keep `poetry.lock` under version control for reproducible builds.
- This service is intentionally scoped to PDF ingestion only; any non‑ingestion responsibilities should live in other services.
