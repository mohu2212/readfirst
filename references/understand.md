# Workflow: Understand a project

Goal: a correct mental model of the codebase, built from evidence, before anyone changes it.

## Steps
1. **Inventory** — read the README, manifest files (`package.json`, `pubspec.yaml`, `pyproject.toml`, `go.mod`, `pom.xml`, `composer.json`, `Cargo.toml`…), lock files, CI config, Dockerfiles, `.env.example`. Note languages, frameworks, versions, scripts.
2. **Entry points** — find where execution starts (`main`, app bootstrap, server start, CLI entry, route registration, job workers).
3. **Structure** — map top-level folders to responsibilities. Identify the architecture actually used (layered, feature-first, MVC, clean architecture, monolith/services…), not the one the README claims.
4. **Data flow** — trace one real request or user action end to end: UI/route → handler → domain/service → data/persistence → back.
5. **Cross-cutting concerns** — auth, config/env, error handling, logging, DI, state management, i18n, networking.
6. **Tests and tooling** — how tests are organised, how to run them, lint/format rules, build commands. Run the test suite if it's cheap and safe.
7. **Risk map** — areas with no tests, very large files, circular dependencies, TODO/FIXME clusters, duplicated logic, outdated dependencies.

## Output
- One-paragraph summary of what the system does.
- Stack and versions.
- Architecture map (folder → responsibility) and the main data flow.
- How to run, test and build (mark which commands you actually ran).
- Conventions a contributor must follow.
- Risks and unknowns, labelled Verified / Inferred / Not verified.

Keep it proportional: a 5-file script needs five lines, not a report.
