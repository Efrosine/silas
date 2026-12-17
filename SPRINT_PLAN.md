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

## 4. Phase and Task Execution Order

Setiap phase dipecah menjadi task kecil yang berurutan dan dapat direview secara independen. Format tabel mengikuti acuan `Efrosine/software-factory/.software-factory/PHASE_1_SPRINT_PLAN.md`: **Task, Type, Objective / output, Dependencies, Acceptance criteria**. Task berikutnya baru dimulai setelah task sebelumnya di-merge ke `main` dan merge diverifikasi.

### Phase 0 — CI Foundation

**Objective:** Menyediakan satu quality gate otomatis sebelum implementasi aplikasi dimulai.

| Task | Type | Objective / output | Dependencies | Acceptance criteria |
|---|---|---|---|---|
| P0-T01 Establish GitHub Actions CI Workflow | Infrastructure / CI | Satu workflow GitHub Actions untuk validasi pull request ke `main` dan push ke `main`, menggunakan PHP, Composer lockfile, MySQL service, Pest, dan Pint. | None | Tepat satu workflow CI dibuat pada Phase 0; dependency di-install dari lockfile; MySQL tersedia untuk test; Pest dan Pint check dijalankan; kegagalan salah satu check menggagalkan workflow; permission minimal; run untuk commit task selesai dengan conclusion sukses. |

**Phase 0 exit:** P0-T01 merged ke `main` dan GitHub Actions run untuk commit tersebut telah diverifikasi sukses. Phase 1 tidak dimulai sebelumnya. Phase 0 hanya memiliki satu task CI, tidak ada subtask CI terpisah.

### Phase 1 — Domain and MySQL Persistence

**Objective:** Membangun schema dan domain `PermohonanSurat` bersama yang akan digunakan Filament dan REST API.

| Task | Type | Objective / output | Dependencies | Acceptance criteria |
|---|---|---|---|---|
| P1-T01 Create Permohonan Surat Database Schema | Implementation / migration | Migration untuk tabel `permohonan_surat` dengan seluruh kolom domain. | P0-T01 merged | Migration membuat primary key integer, `nama_pemohon`, `nik` string(16), `jenis_surat`, `keperluan` text, `status` default `menunggu`, dan timestamps; migration framework yang ada tetap utuh. |
| P1-T02 Implement Permohonan Surat Eloquent Model | Implementation / domain | Model Eloquent yang memetakan schema dan mendefinisikan atribut yang dapat diisi serta status domain. | P1-T01 merged | Model dapat create/retrieve/update record; NIK tetap string termasuk leading zero; status konsisten dengan `menunggu`, `diproses`, `selesai`, `ditolak`; default status `menunggu`. |
| P1-T03 Add Permohonan Surat Factory and Persistence Tests | Test / domain | Factory dan test otomatis untuk persistence serta aturan dasar domain. | P1-T02 merged | Factory menghasilkan data valid; test membuktikan persistence, tipe NIK string/leading zero, default status, dan schema; test deterministik lulus. |
| P1-T04 Align MySQL Environment Configuration and Verify Domain Persistence | Configuration / verification | Contoh konfigurasi environment selaras MySQL dan verifikasi migration/domain dengan konfigurasi test yang terdokumentasi. | P1-T01, P1-T02, P1-T03 merged | `.env.example` mendokumentasikan MySQL tanpa credential; test suite berjalan; hasil verifikasi menyebutkan database engine yang benar-benar dipakai; tidak mengklaim runtime MySQL bila tidak dijalankan pada MySQL. |

**Phase 1 exit:** Schema, model, status rules, persistence tests, dan konfigurasi contoh MySQL memenuhi kebutuhan domain. Framework tables dan authentication yang ada tetap berfungsi.

### Phase 2 — Filament Administration

**Objective:** Menghadirkan CRUD administrasi permohonan surat melalui Filament 5 yang sudah tersedia.

| Task | Type | Objective / output | Dependencies | Acceptance criteria |
|---|---|---|---|---|
| P2-T01 Register Permohonan Surat Filament Resource and List Table | Implementation / UI | Resource Filament terdaftar pada panel yang ada beserta tabel daftar permohonan. | Phase 1 complete and merged | Resource ter-discover oleh panel; admin terautentikasi dapat membuka daftar record; kolom utama relevan ditampilkan; `/admin`, login, dan dashboard tetap berfungsi. |
| P2-T02 Implement Create Permohonan Surat Form | Implementation / UI | Form create dengan field dan validasi yang sesuai domain. | P2-T01 merged | Admin dapat membuat record dengan field wajib; NIK divalidasi 16 digit; status awal `menunggu`; record tersimpan pada tabel yang sama. |
| P2-T03 Implement View and Edit Permohonan Surat Pages | Implementation / UI | Halaman detail dan edit untuk record yang sudah ada. | P2-T02 merged | Admin dapat melihat detail dan mengubah field; status hanya menerima empat nilai yang diizinkan; perubahan persisten dan dapat dibaca melalui model yang sama. |
| P2-T04 Implement Delete Action and Filament CRUD Feature Coverage | Implementation / acceptance test | Aksi delete serta feature tests untuk alur CRUD Filament secara menyeluruh. | P2-T03 merged | Admin dapat menghapus record; tests mencakup list, create, view, edit/status change, delete, dan akses unauthenticated; seluruh perubahan menggunakan shared table. |

**Phase 2 exit:** Admin terautentikasi dapat list, view, create, edit, mengubah status, dan delete record. Semua perubahan tersimpan di tabel `permohonan_surat` yang sama.

### Phase 3 — Static-Token REST API

**Objective:** Mengimplementasikan endpoint REST sesuai kontrak dalam potongan kecil, dengan autentikasi, validasi, response behavior, dan persistence bersama.

| Task | Type | Objective / output | Dependencies | Acceptance criteria |
|---|---|---|---|---|
| P3-T01 Configure Static Bearer Token and Authentication Middleware | Implementation / security | Konfigurasi `API_STATIC_TOKEN` dan middleware Bearer Token untuk seluruh endpoint API. | Phase 1 complete and merged | Token hanya dibaca dari environment/config; token kosong, hilang, atau tidak valid menghasilkan HTTP 401 sesuai envelope kontrak; perbandingan aman; tidak ada token nyata di repository. |
| P3-T02 Implement List Permohonan Surat Endpoint | Implementation / API | `GET /api/permohonan-surat` untuk daftar record. | P3-T01 merged | Endpoint terproteksi mengembalikan HTTP 200 dan response list sesuai contoh kontrak, termasuk timestamps dan success envelope. |
| P3-T03 Implement Show Permohonan Surat Endpoint | Implementation / API | `GET /api/permohonan-surat/{id}` untuk detail satu record. | P3-T02 merged | Record ada menghasilkan HTTP 200 dengan representasi detail sesuai kontrak; ID tidak ditemukan menghasilkan HTTP 404 dan error envelope. |
| P3-T04 Implement Create Permohonan Surat Endpoint and Validation | Implementation / API | `POST /api/permohonan-surat` untuk membuat record baru dengan validasi request. | P3-T03 merged | Request valid membuat record dan HTTP 201; status selalu `menunggu`; client tidak dapat mengontrol ID/status; validasi gagal HTTP 422 dengan `errors`; response mengikuti contoh kontrak. |
| P3-T05 Implement Full Update Permohonan Surat Endpoint and Validation | Implementation / API | `PUT /api/permohonan-surat/{id}` untuk full update data record. | P3-T04 merged | Semua field wajib dikirim; status harus salah satu dari empat nilai; sukses HTTP 200; record hilang HTTP 404; validasi gagal HTTP 422; response mengikuti kontrak. |
| P3-T06 Implement Delete Permohonan Surat Endpoint | Implementation / API | `DELETE /api/permohonan-surat/{id}` untuk menghapus record. | P3-T05 merged | Penghapusan sukses HTTP 204 dengan body kosong; ID tidak ditemukan HTTP 404; endpoint tetap memerlukan Bearer Token. |
| P3-T07 Add API Contract Regression and Cross-Interface Tests | Acceptance test / integration | Regression tests untuk seluruh API contract dan konsistensi data API-Filament. | P3-T01 through P3-T06 merged; Phase 2 complete and merged | Tests mencakup lima endpoint, auth failure, 404, 422, response codes/envelopes, empty 204, persistence, dan akses data lintas interface; seluruh suite lulus. |

**Phase 3 exit:** Lima endpoint memenuhi `API_CONTRACT.md`; authentication dan validation failure menghasilkan response yang ditentukan; API dan Filament memakai data yang sama; regression suite lulus.

### Global execution rule

Task dikerjakan strikt berurutan meskipun dependensi teknis memungkinkan paralel. Setelah branch task di-push, berhenti untuk review developer dan merge PR. Task selanjutnya harus dimulai dari `main` terbaru setelah merge task sebelumnya diverifikasi. Jangan mengerjakan task berikutnya lebih awal pada branch task sebelumnya.

## 5. Task Dependencies

```text
P0-T01
  |
  v
P1-T01 -> P1-T02 -> P1-T03 -> P1-T04
  |
  v
P2-T01 -> P2-T02 -> P2-T03 -> P2-T04
  |
  v
P3-T01 -> P3-T02 -> P3-T03 -> P3-T04 -> P3-T05 -> P3-T06 -> P3-T07
```

Dependency edges are logical prerequisites. The workflow imposes a strict sequential merge gate: every task starts from the latest `main` only after its predecessor has been merged and verified. P3-T07 additionally verifies cross-interface behavior and therefore requires Phase 2 to be complete.

## 6. Sprint-wide Validation Strategy

### 6.1 Automated tests

Use the existing Pest installation and Laravel testing integration. Add tests alongside the behavior introduced by each task rather than postponing all tests until the end.

Coverage must include:
- Domain schema, model persistence, and NIK string preservation.
- Filament authentication and CRUD behavior.
- API authentication, endpoint success/failure behavior, validation, response format, status codes, and persistence.
- Cross-interface data consistency through the shared database/model.

### 6.2 Code quality

- Run Laravel Pint on changed PHP files during each task.
- Use Pint check mode in CI.
- Do not introduce static analysis or new dependencies unless separately justified and approved.
- Follow the installed Laravel 13 and Filament 5 conventions.

### 6.3 Database

- MySQL is the target database.
- Preserve existing framework tables and data.
- Use migrations for schema changes.
- Automated tests should use an isolated CI database service configured for MySQL.
- Never claim MySQL validation unless the tests actually used MySQL.

### 6.4 API verification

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

### 6.5 GitHub Actions

- GitHub Actions is the primary automated validation source.
- Identify the workflow run for the exact pushed commit SHA.
- Wait for completion and inspect the conclusion.
- Inspect failure logs and correct only issues within the assigned task.
- If a workflow cannot be found or verified, record CI as unverified.

## 7. Completion Criteria

The sprint is complete only when all of the following are true:

1. All 16 tasks across Phases 0–3 satisfy their acceptance criteria.
2. Phase 0 CI is operational and all task commits have their GitHub Actions result inspected.
3. `PermohonanSurat` persists in MySQL using the defined fields and status rules.
4. Village staff can perform CRUD through Filament.
5. All five REST endpoints conform to the API contract.
6. Static Bearer Token authentication and 401 behavior are verified.
7. Validation and 404/422/204 response behavior are covered by tests.
8. Filament and API use the same data source and cross-interface consistency is verified.
9. Pest tests and Pint checks pass.
10. GitHub Actions validation passes for the final task commit.
11. Each task has been reviewed and merged by the developer.
12. Every merge has been verified on GitHub `main`.
13. `PROJECT_STATE.md` accurately records the final task, commit, CI, PR, and merge results.

## 8. Plan Governance

- This file becomes immutable after developer approval.
- Never update task statuses, rewrite acceptance criteria, reorder, or remove tasks during execution.
- Record all execution progress in `PROJECT_STATE.md`.
- If repository facts, implementation constraints, or project specifications reveal a scope/architecture conflict, stop and report it. Wait for explicit developer direction before changing this plan.
- Do not implement future tasks early.
- Do not add out-of-scope features or unnecessary dependencies.
