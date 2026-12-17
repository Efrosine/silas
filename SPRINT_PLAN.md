# SILAS - Initial Sprint Plan

## 1. Sprint Overview

**Sprint objective:** Complete the SILAS village letter-request management application by building on the existing Laravel 13 / Filament 5 starter repository. Deliver a shared `PermohonanSurat` domain and MySQL persistence, a Filament administration interface, the REST API defined by `API_CONTRACT.md`, and automated GitHub Actions validation.

**Repository:** `Efrosine/silas`  
**Base branch at planning:** `main`  
**Planning reference commit:** `0f901533406a213a234ba2ff4c2593a750fcd179`  
**Sprint scope:** In-scope functionality defined by `PRD.md`, `ARCHITECTURE.md`, and `API_CONTRACT.md`.  
**Task count:** 4  
**Execution model:** Sequential, one task per dedicated branch, with developer-owned Pull Request creation and merge.

### Scope boundaries

Included:
- Existing Laravel application and Filament Admin Panel reuse.
- MySQL configuration and `PermohonanSurat` persistence.
- Filament CRUD for village staff.
- Static Bearer Token authenticated REST CRUD.
- Contract-compliant validation, HTTP status codes, and JSON responses.
- Automated tests and GitHub Actions validation.

Excluded:
- Public registration or citizen login.
- Multi-user API authentication, complex roles, or permissions.
- Document uploads, PDF generation, digital signatures.
- WhatsApp/email notifications.
- Multi-stage approval workflows.
- A separate citizen-facing frontend.
- Microservices, distributed infrastructure, or unnecessary service abstractions.

## 2. Repository Assessment

### 2.1 Repository snapshot

The plan is based on inspection of the public GitHub repository's `main` branch at commit `0f901533406a213a234ba2ff4c2593a750fcd179`.

- Default branch: `main`.
- Existing branches: `main` only.
- Pull requests: none found.
- GitHub Actions workflow files: none found.
- Repository contains a Laravel starter application; it is not an empty repository.
- No `SPRINT_PLAN.md` or `PROJECT_STATE.md` was present in the inspected repository tree at planning time.

### 2.2 Technology and dependencies

`composer.json` declares:
- PHP: `^8.3`
- Laravel Framework: `^13.17`
- Filament: `^5.0`
- Pest: `^5.4` and `pest-plugin-laravel: ^5.0`
- Laravel Pint: `^1.27`
- Laravel Boost, Pail, Pao, Faker, Mockery, and Collision as additional dependencies.

These are Composer constraints, not a claim that runtime package versions or a deployed environment were executed and verified. The repository has `composer.lock`, but no runtime installation was performed as part of planning.

Frontend configuration includes Vite and Tailwind CSS.

### 2.3 Existing application structure and reusable functionality

| Area | Observed state | Planning consequence |
|---|---|---|
| Laravel bootstrap | Laravel 13-style `bootstrap/app.php` configuration | Extend existing middleware and exception configuration using installed conventions |
| HTTP controllers | Only base `Controller.php` | Add focused API controller(s) for the resource |
| Models | `User` only | Add `PermohonanSurat` model |
| Providers | `AppServiceProvider` and Filament `AdminPanelProvider` | Reuse registered Filament panel |
| Filament | Admin panel at `/admin`, login enabled, resource discovery configured | Add resource under the existing discovery path |
| Routes | `routes/web.php` contains only the default `/` route; no `routes/api.php` exists | Register API routes using Laravel 13 routing configuration conventions |
| Migrations | Users/password reset/sessions, cache, and jobs only | Add the resource migration; preserve existing migrations |
| Seeders | Default test user seeder | Avoid unrelated seeder changes; add domain seed data only if required by implementation |
| Factories | `UserFactory` only | Add a resource factory if needed for automated tests |
| Authentication | Default Filament login middleware configured | Preserve admin authentication; implement separate API token middleware |
| Tests | Pest feature and unit example tests, `tests/Pest.php`, and base test case | Extend Pest; do not introduce another testing framework |
| Formatting | Laravel Pint declared in development dependencies | Use Pint in task validation |
| CI | No `.github/workflows` path found | Add a focused GitHub Actions workflow in SILAS-04 |

### 2.4 Database configuration

The checked-in `.env.example` configures `DB_CONNECTION=sqlite` and comments out MySQL connection values. The architecture specifies MySQL. The sprint must align the documented example configuration and migration/test strategy with MySQL without committing credentials or `.env` files.

The existing migrations create framework tables only. There is no `permohonan_surat` table.

### 2.5 Existing functionality to preserve

- Laravel application bootstrap and default web route.
- Existing `User` model, factory, migrations, and seeder.
- Existing Filament Admin Panel provider, `/admin` path, login, dashboard, middleware, and resource discovery.
- Existing Pest setup and example tests.
- Existing Composer/npm dependency setup and Vite configuration.

No existing SILAS domain or API behavior was found to reuse.

## 3. Gap Analysis

| Requirement | Source | Repository state | Required work |
|---|---|---|---|
| Laravel 13 / Filament 5 | PRD / Architecture | Composer constraints already declare both | Preserve installed stack |
| MySQL persistence | Architecture | SQLite default in `.env.example` | Align database example/configuration and verification |
| `PermohonanSurat` model and table | PRD / Architecture | Missing | Model, migration, casts/fillable rules as appropriate, factory if needed |
| NIK stored as string, exactly 16 numeric digits | API Contract | No domain implementation | Database string column and server-side validation |
| Four controlled statuses and default `menunggu` | API Contract | Missing | Consistent domain defaults and allowed values |
| Filament list/detail/create/update/delete | PRD | Panel exists; no domain resource | Add Filament resource and form/table configuration |
| Shared data for admin and API | Architecture | No shared domain resource yet | Both interfaces use the same Eloquent model/table |
| Five REST CRUD endpoints | API Contract | No API routes/controllers | Implement list, show, create, full update, delete |
| Static Bearer Token | API Contract | Missing | Environment configuration and middleware |
| Consistent JSON responses and status codes | API Contract | Missing | Explicit response handling and error shape |
| Request validation | API Contract | Missing | Enforce all specified field rules |
| API feature coverage | Development Rules | Only default example tests | Add success/failure/auth/persistence tests |
| Pint | Development Rules | Declared in Composer | Run formatter/check in relevant validation |
| GitHub Actions | Architecture / Workflow | No workflow found | Add automated CI workflow |
| API works independently of Filament | Architecture | Not implemented | Keep API route/controller/middleware independent of Filament |

### Contract-specific implementation notes

- Resource fields: `nama_pemohon`, `nik`, `jenis_surat`, `keperluan`, `status`, timestamps, and generated integer ID.
- Allowed statuses: `menunggu`, `diproses`, `selesai`, `ditolak`.
- Creation must set `status=menunggu`; client-supplied `id` and `status` must not control creation.
- Update is a full `PUT`: all required fields must be supplied, including an allowed status.
- NIK is a string containing exactly 16 numeric digits.
- API authentication applies to every resource endpoint and must return HTTP 401 for missing, invalid, or unavailable configured token.
- List: HTTP 200; create: 201; update/show: 200; delete: 204 with an empty body; missing resource: 404; validation failure: 422.
- Error bodies must use the contract's `success: false` and `message` shape; validation errors additionally include `errors`.
- The detail, create, and update examples in the contract show a smaller data representation than the list example. Implement the documented field set for each endpoint rather than silently changing the contract. If a single uniform representation is desired, obtain developer direction before changing the specification.
- API data and Filament data must come from the same database/model.
- API authentication must remain separate from Filament login.

## 4. Task Execution Order

| Order | Task ID | Title | Depends on | Branch convention |
|---:|---|---|---|---|
| 1 | SILAS-01 | Establish Permohonan Surat Domain and MySQL Persistence | None | `feat/permohonan-surat-domain` |
| 2 | SILAS-02 | Implement Filament Permohonan Surat Administration | SILAS-01 merged | `feat/filament-permohonan-surat` |
| 3 | SILAS-03 | Implement Static-Token REST API for Permohonan Surat | SILAS-01 merged; SILAS-02 merged by sequential workflow | `feat/permohonan-surat-api` |
| 4 | SILAS-04 | Add GitHub Actions CI Validation | SILAS-01 through SILAS-03 merged | `chore/github-actions-ci` |

Tasks are intentionally sequential to match the mandatory workflow. SILAS-03 technically depends on the shared domain delivered by SILAS-01; SILAS-02 is nevertheless completed and merged before SILAS-03 because the project workflow prohibits starting the next task before the previous task is merged.

## 5. Detailed Task Definitions

## SILAS-01 - Establish Permohonan Surat Domain and MySQL Persistence

**Objective:** Create the shared Eloquent domain model and database schema required by both the Filament Admin Interface and REST API.

**Context:** The repository currently has only the default Laravel user/framework schema. The PRD and architecture define one primary resource, `PermohonanSurat`, and require MySQL as the database.

**Scope:**
- Add a migration for `permohonan_surat`.
- Add the `PermohonanSurat` Eloquent model.
- Define the resource fields and appropriate mass-assignment behavior.
- Store NIK as a string with a 16-character capacity; do not cast it to an integer.
- Ensure status defaults to `menunggu`.
- Keep status values aligned with the four contract values.
- Add a factory if it materially supports tests or local setup.
- Align `.env.example` database settings with the required MySQL configuration while retaining safe placeholders and no credentials.
- Preserve existing framework migrations, user model, and authentication.

**Expected implementation areas:**
- `app/Models/PermohonanSurat.php`
- `database/migrations/*create_permohonan_surat_table.php`
- `database/factories/PermohonanSuratFactory.php` (if needed)
- `.env.example`
- Relevant model/database tests under `tests/`

**Dependencies:** None.

**Acceptance criteria:**
1. A migration creates `permohonan_surat` with generated primary key, `nama_pemohon`, `nik`, `jenis_surat`, `keperluan`, `status`, and timestamps.
2. `nik` is stored in a string column with a maximum length of 16; it is not an integer column.
3. `keperluan` supports text content.
4. New records default to `status=menunggu` without requiring a client-supplied value.
5. The model can persist and retrieve all resource fields.
6. The four allowed status values are represented consistently for use by subsequent tasks.
7. Existing user/framework migrations and authentication-related tables remain intact.
8. `.env.example` documents MySQL connection variables without containing credentials or a real secret.

**Validation requirements:**
- Run the relevant migration tests against the configured test database.
- Verify schema column types and default status.
- Test model persistence and NIK string preservation, including a value with a leading zero.
- Run the existing Pest suite.
- Run Laravel Pint on changed PHP files.
- Do not claim MySQL runtime validation unless a MySQL service was actually available and used.

**Expected deliverables:**
- Resource migration and Eloquent model.
- Necessary factory/test support.
- MySQL-oriented example configuration.
- Automated tests for schema and persistence.
- `PROJECT_STATE.md` update in the task branch.

## SILAS-02 - Implement Filament Permohonan Surat Administration

**Objective:** Provide village staff with complete CRUD management of `PermohonanSurat` through the existing Filament Admin Panel.

**Context:** Filament 5 is already installed and the existing Admin Panel provider enables login and discovers resources under `app/Filament/Resources`. SILAS-01 supplies the shared model and table.

**Scope:**
- Add a Filament Resource using the repository's installed Filament 5 conventions.
- Provide list/table and record detail access.
- Provide create, edit, and delete operations.
- Include the required resource fields.
- Constrain status input to the four allowed values.
- Apply the default `menunggu` status on creation.
- Reuse the existing panel, authentication, and shared Eloquent model.
- Do not introduce complex roles, permissions, custom pages, or unrelated dashboard changes.

**Expected implementation areas:**
- `app/Filament/Resources/PermohonanSuratResource.php` and associated resource pages/schemas/tables as required by Filament 5.
- Relevant Filament feature tests under `tests/Feature/`

**Dependencies:** SILAS-01 merged into `main`.

**Acceptance criteria:**
1. The resource is discoverable by the existing Admin Panel provider.
2. An authenticated admin can view a list of persisted requests.
3. An authenticated admin can open a request record.
4. An authenticated admin can create a request with all required fields.
5. A newly created request receives `menunggu` as its initial status.
6. An authenticated admin can edit request data and select only the four allowed statuses.
7. An authenticated admin can delete a request.
8. Changes made through Filament persist to the same `permohonan_surat` table used by the Eloquent model.
9. The existing `/admin` login and default dashboard remain functional.

**Validation requirements:**
- Add Filament feature tests for list, create, edit/status change, and delete.
- Verify unauthenticated access follows the existing Filament authentication behavior.
- Verify persisted changes through Eloquent/database assertions.
- Run the full Pest suite and Laravel Pint.
- Use Filament 5 APIs supported by the installed dependency; do not copy examples for another major version.

**Expected deliverables:**
- Filament resource and only the supporting resource classes required.
- Automated Filament feature tests.
- `PROJECT_STATE.md` update in the task branch.

## SILAS-03 - Implement Static-Token REST API for Permohonan Surat

**Objective:** Implement all five contract-defined REST endpoints, static Bearer Token authentication, validation, and consistent JSON responses using the shared `PermohonanSurat` model.

**Context:** The repository currently has no API route file, API controller, API middleware, or resource-specific API tests. The API is the primary project focus. Its behavior must be independent of Filament.

**Scope:**
- Register `/api/permohonan-surat` routes using the Laravel 13 routing bootstrap conventions.
- Implement list, show, create, full update, and delete endpoints.
- Add environment-backed `API_STATIC_TOKEN` configuration.
- Add middleware that rejects missing, invalid, or unconfigured tokens with HTTP 401.
- Ensure token comparison does not expose the configured token.
- Validate request data according to `API_CONTRACT.md`.
- Use consistent JSON response structures and the specified status codes.
- Prevent client control of ID and initial status during creation.
- Use the shared model/database; do not add a separate API data store.
- Add focused API feature tests.

**Expected implementation areas:**
- `bootstrap/app.php` and/or API route registration as required by Laravel 13
- `routes/api.php`
- `config/services.php` or a focused configuration entry for the static token
- `app/Http/Middleware/*` for Bearer Token authentication
- `app/Http/Controllers/Api/*`
- `app/Http/Requests/*` where appropriate
- `app/Http/Resources/*` where appropriate
- `tests/Feature/Api/*`
- `.env.example`

**Dependencies:** SILAS-01 merged into `main`; SILAS-02 must also be merged before starting due to the sprint's sequential review workflow.

**Acceptance criteria:**
1. `GET /api/permohonan-surat` returns HTTP 200 and the contract's success envelope with a data array.
2. `GET /api/permohonan-surat/{id}` returns HTTP 200 for an existing record and the documented 404 envelope for a missing record.
3. `POST /api/permohonan-surat` creates a record and returns HTTP 201 with the documented success envelope.
4. POST always assigns `menunggu`; a submitted `status` or `id` cannot override generated values.
5. `PUT /api/permohonan-surat/{id}` requires all required fields, accepts only an allowed status, updates the existing record, and returns HTTP 200.
6. PUT for a missing record returns HTTP 404 with the documented error envelope.
7. `DELETE /api/permohonan-surat/{id}` deletes an existing record and returns HTTP 204 with an empty response body.
8. DELETE for a missing record returns HTTP 404 with the documented error envelope.
9. All five endpoints reject a missing token, an invalid token, and an unavailable configured token with HTTP 401 and the contract's authentication error envelope.
10. Validation rejects missing required fields, non-string/overlong values where specified, NIK values that are not exactly 16 numeric digits, and invalid status values on update with HTTP 422 and an `errors` object.
11. Request/response data uses JSON as specified; API errors do not expose stack traces or internal implementation details.
12. Data created or updated through the API is visible through the same Eloquent model and Filament resource; Filament-created data is retrievable through the API.
13. API operation does not require or invoke Filament authentication.

**Validation requirements:**
- Feature-test all five endpoints.
- Test success and not-found behavior.
- Test missing, invalid, and unset token behavior.
- Test POST default status and rejection/ignoring of client-controlled ID/status according to contract.
- Test NIK length/digits, required fields, max lengths, and update status validation.
- Test persistence and shared data access.
- Assert exact HTTP codes and response envelope/body behavior, including empty 204 body.
- Run the full Pest suite and Laravel Pint.
- Perform the documented Postman demonstration when a developer environment and token are available; record manual testing only if actually performed.

**Expected deliverables:**
- API routes, controller(s), middleware, validation/request classes, and response resource(s) as justified by the existing codebase.
- `API_STATIC_TOKEN` environment configuration documentation in `.env.example` only; never commit an actual token.
- Automated API feature tests.
- `PROJECT_STATE.md` update in the task branch.

## SILAS-04 - Add GitHub Actions CI Validation

**Objective:** Add a repository workflow that automatically validates task changes using the testing and formatting tools already declared by the project.

**Context:** The architecture requires GitHub Actions and the workflow document makes it the primary source of automated validation. No workflow files currently exist in the repository. Pest and Pint are already declared dependencies, so no new testing or formatting package is required.

**Scope:**
- Add a focused GitHub Actions workflow for pull requests targeting `main` and pushes to `main`.
- Set up a supported PHP runtime and install Composer dependencies from the lock file.
- Configure an ephemeral database suitable for the automated test suite; prefer MySQL service validation to match the required database engine.
- Run Laravel/Pest tests.
- Run Laravel Pint in check mode.
- Keep workflow permissions minimal.
- Do not add deployment, release, secret-management, or unrelated automation.

**Expected implementation areas:**
- `.github/workflows/ci.yml` (or a single clearly named equivalent)
- Any minimal test configuration changes required for deterministic CI execution
- `PROJECT_STATE.md`

**Dependencies:** SILAS-01, SILAS-02, and SILAS-03 merged into `main`.

**Acceptance criteria:**
1. A GitHub Actions workflow exists in `.github/workflows/`.
2. The workflow runs for pull requests targeting `main` and pushes to `main`.
3. The workflow installs dependencies using `composer install` with the committed lock file.
4. The workflow provisions/configures the database required by the test suite, aligned with MySQL requirements.
5. The workflow runs the Pest/Laravel test suite and fails when tests fail.
6. The workflow runs Pint in test/check mode and fails when formatting checks fail.
7. The workflow does not require a committed `.env`, database password, or API static token.
8. A workflow run associated with the task commit completes successfully before the task is reported as CI-passed.

**Validation requirements:**
- Inspect the workflow YAML and confirm trigger, PHP setup, dependency installation, database service/configuration, test command, and Pint command.
- Push the task branch and inspect the GitHub Actions run for its commit SHA.
- Verify the workflow conclusion and inspect logs if it fails.
- Do not report CI as passed until the actual run has completed successfully.

**Expected deliverables:**
- One focused GitHub Actions workflow.
- Any strictly necessary deterministic test configuration.
- Verified workflow run and `PROJECT_STATE.md` update.

## 6. Task Dependencies

### 6.1 Dependency graph

```text
SILAS-01: Domain model + database
    |
    v
SILAS-02: Filament administration
    |
    v
SILAS-03: REST API + Bearer Token
    |
    v
SILAS-04: GitHub Actions CI
```

### 6.2 Merge gate

For every task:
1. Inspect the latest GitHub `main` state.
2. Confirm the previous task's PR has been merged and verify the merge on GitHub.
3. Create a dedicated branch from the latest `main`.
4. Implement only the assigned task.
5. Update `PROJECT_STATE.md` in that task branch.
6. Run relevant local checks when available.
7. Commit and push the task branch.
8. Inspect GitHub Actions for the pushed commit when a workflow exists.
9. Report the task as awaiting developer review.
10. Wait for the developer to open, review, and merge the PR.
11. Verify the merge on `main` before starting the next task.

Branch names are specified in the task order table. Never commit directly to `main`, create or merge a PR on behalf of the developer, or base a later task on an unmerged branch.

## 7. Sprint-wide Validation Strategy

### 7.1 Automated tests

Use the existing Pest installation and Laravel testing integration. Add tests alongside the behavior introduced by each task rather than postponing all tests until the end.

Coverage must include:
- Domain schema, model persistence, and NIK string preservation.
- Filament authentication and CRUD behavior.
- API authentication, endpoint success/failure behavior, validation, response format, status codes, and persistence.
- Cross-interface data consistency through the shared database/model.

### 7.2 Code quality

- Run Laravel Pint on changed PHP files during each task.
- Use Pint check mode in CI.
- Do not introduce static analysis or new dependencies unless separately justified and approved.
- Follow the installed Laravel 13 and Filament 5 conventions.

### 7.3 Database

- MySQL is the target database.
- Preserve existing framework tables and data.
- Use migrations for schema changes.
- Automated tests may use an isolated CI database service; CI should exercise MySQL where feasible and consistent with the target stack.
- Never claim MySQL validation unless the tests actually used MySQL.

### 7.4 API verification

Verify the complete Postman demonstration from `API_CONTRACT.md`:
1. GET all requests.
2. POST a new request.
3. GET to verify persistence.
4. PUT to update.
5. DELETE the request.
6. GET a missing resource for 404.
7. POST invalid data for 422.
8. Request without a token for 401.
9. Request with an invalid token for 401.

Also verify that a token is not configured produces 401, and that data is shared with Filament in both directions. Record manual Postman testing only if performed.

### 7.5 GitHub Actions

- GitHub Actions is the primary automated validation source.
- Identify the workflow run for the exact pushed commit SHA.
- Wait for completion and inspect the conclusion.
- Inspect failure logs and correct only issues within the assigned task.
- If a workflow cannot be found or verified, record CI as unverified.

## 8. Completion Criteria

The sprint is complete only when all of the following are true:

1. All four tasks satisfy their acceptance criteria.
2. `PermohonanSurat` persists in MySQL using the defined fields and status rules.
3. Village staff can perform CRUD through Filament.
4. All five REST endpoints conform to the API contract.
5. Static Bearer Token authentication and 401 behavior are verified.
6. Validation and 404/422/204 response behavior are covered by tests.
7. Filament and API use the same data source and cross-interface consistency is verified.
8. Pest tests and Pint checks pass.
9. GitHub Actions validation passes for the final task commit.
10. Each task has been reviewed and merged by the developer.
11. Every merge has been verified on GitHub `main`.
12. `PROJECT_STATE.md` accurately records the final task, commit, CI, PR, and merge results.

## 9. Plan Governance

- This file becomes immutable after developer approval.
- Never update task statuses, rewrite acceptance criteria, reorder, or remove tasks during execution.
- Record all execution progress in `PROJECT_STATE.md`.
- If repository facts, implementation constraints, or project specifications reveal a scope/architecture conflict, stop and report it. Wait for explicit developer direction before changing this plan.
- Do not implement future tasks early.
- Do not add out-of-scope features or unnecessary dependencies.