# System Architecture — FAST Timetable Generator

This document describes the end-to-end technical architecture of **FAST Timetable Generator** (`TimeTable_Maker`), covering the control plane, data ingestion pipelines, static binary generation, CI/CD governance, and the offline-first PWA frontend.

> For architectural tradeoffs and why specific technologies were chosen or rejected, see [CONSTRAINTS.md](./CONSTRAINTS.md).

---

## 1. High-Level System Overview

The system separates **heavy data normalization and governance** (which runs asynchronously in GitHub Actions) from **student timetable delivery** (which runs as a zero-backend static PWA on Vercel's Global CDN).

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                     Control Plane (Supabase PostgreSQL)                  │
│  • public.semesters (active semester, google_sheet_id, sync_policy,      │
│    state_version)                                                        │
│  • Faculty schedules, semester_snapshots, ingestion_jobs                 │
└────────────────┬─────────────────────────────────────────▲───────────────┘
                 │                                         │
   [Polls sync_target & sheet]                    [Upserts & HMAC-SHA256
    standalone_apps_script.js                      signed callbacks]
                 │                                         │
                 ▼                                         │
┌────────────────────────────────┐        ┌────────────────┴───────────────┐
│  Data Sources                  │        │ GitHub Actions (sync.yml)      │
│  • Master Google Sheet         ├───────▶│ • sheet_updated                │
│  • Course Allocation (.xlsx)   │        │ • publish_student_semester     │
└────────────────────────────────┘        │ • ingest_draft_job / refresh   │
                                          │ • reconcile_faculty_from_db    │
                                          └────────────────┬───────────────┘
                                                           │
          ┌────────────────────────────────────────────────┴────────────────────┐
          │ 1. config.py → resolve active semester & google_sheet_id            │
          │ 2. rebuild_db.py → uni_timetable.db & uni_timetable_lab.db          │
          │ 3. rebuild_subjects.py → subjects.db                                │
          │ 4. generate_static_json.py → frontend/data/*.bin + version.json     │
          │ 5. TOCTOU state_version check → git push to main                    │
          │ 6. sync_faculty_to_supabase.py → Supabase faculty schedule upsert   │
          └────────────────────────────────────────────────┬────────────────────┘
                                                           │
                                                           ▼
                                          ┌────────────────────────────────┐
                                          │ Vercel Static CDN (frontend/)  │
                                          │ • Zero serverless functions    │
                                          │ • Granular Cache-Control       │
                                          │ • Service Worker (sw.js v9)    │
                                          │ • Client-side decode & render  │
                                          └────────────────────────────────┘
```

---

## 2. Control Plane & Configuration Resolution (`config.py`)

Active semester and Google Spreadsheet resolution is centralized in `config.py` (`get_active_semester_config()`):

1. **Explicit Override:** Optional `override_id` validated against `^[a-zA-Z0-9_-]{20,128}$`.
2. **Authoritative Supabase Query:** Queries `public.semesters` via `DATABASE_URL` (`psycopg2`) to retrieve `semester_id`, `google_sheet_id`, `academic_year`, `season`, `sync_policy`, and `state_version`.
3. **Local Offline Fallback:** Reads `SPREADSHEET_ID` from `.env` **only** when `CI != "true"` and `DATABASE_URL` is absent. In CI (`CI=true`), missing or unreachable configuration fails closed (`ConfigError`).

---

## 3. Data Extraction & Static Binary Pipeline

### 3.1 Google Sheets → SQLite (`rebuild_db.py`, `rebuild_subjects.py`)
- **`rebuild_db.py`:** Authenticates with the Google Sheets API (`credentials.json` / `token.json`), discovers visible day sheets (Monday–Saturday, skipping hidden sheets), parses classroom theory schedules and lab schedules (`databaseHandler.py`, `sheets_to_df.py`), applies typo corrections, and atomically writes `uni_timetable.db` and `uni_timetable_lab.db` via staged temporary files so failed runs never corrupt existing databases.
- **`rebuild_subjects.py`:** Extracts and normalizes batch, discipline, section, and subject metadata into `subjects.db` (`sheets_subject_extractor.py`, `names_dict.py`).

### 3.2 SQLite → Static Binary Artifacts (`generate_static_json.py`)
- Reads `subjects.db`, `uni_timetable.db`, and `uni_timetable_lab.db` to pre-compute all frontend datasets.
- **Encoding:** Serializes JSON compactly (`separators=(',', ':')`), reverses the string, and Base64-encodes it into `.bin` files (`encode_data()`). This keeps payloads compact and deters casual scraping while remaining fast (`<1ms`) to decode client-side.
- **Generated Artifacts in `frontend/data/`:**
  - `batches.bin` — All BS, MS, and PhD batches with theme color metadata.
  - `subjects.bin` — Subject catalog mapped by batch/discipline.
  - `schedules/*.bin` — Pre-computed per-section weekly schedules (125 files).
  - `rooms.bin` — Room occupancy and free-slot index across campus blocks (`A`–`D` and named labs).
  - `announcements.bin` — Active classes indexed by block, floor, day, and time slot.
  - `faculty.bin` — Faculty directory (names, emails, departments, offices).
  - `repeats.bin` & `electives.bin` — Repeat course and elective lookup datasets.
  - `version.json` — Build timestamp and integer version used by the frontend and Service Worker for cache invalidation.

---

## 4. Faculty Ingestion & Reconciliation (`sync_faculty_to_supabase.py`)

A 3,562-line ETL pipeline that synchronizes faculty teaching schedules with Supabase PostgreSQL:

- **Excel Parsing:** Reads `Course Allocation - Fall-2026, School of Computing.xlsx` across four sheets (`Computing-Theory`, `Computing-Labs`, `S&H`, `MG`) with ZIP-bomb / size guards (`MAX_XLSX_DOWNLOAD_BYTES`, `MAX_ZIP_ENTRIES`, `MAX_ZIP_UNCOMPRESSED_BYTES`).
- **Normalization & Mapping:** Forward-fills merged cells (course codes, titles, credit hours, coordinators), translates section codes to batch years, and maps course titles to canonical subjects in SQLite.
- **Entity Resolution:** Strips honorifics and resolves instructor names against `frontend/data/faculty.bin` emails using strict token-set equality, explicit institutional aliases (`KNOWN_FACULTY_ALIASES`), and normalized Levenshtein similarity (`>= 0.92`).
- **Schedule Compilation & Sync Modes:** Joins theory slots (`uni_timetable.db`) and lab slots (`uni_timetable_lab.db`) into Monday–Saturday weekly schedules and supports `--mode draft`, `--mode refresh-draft`, `--mode reconcile-snapshot`, and `--mode sync`, sending HMAC-SHA256 signed callbacks (`X-Timestamp`, `X-Signature`) to the faculty portal on completion or failure.

---

## 5. Event-Driven CI/CD & Auto-Sync

### 5.1 Change Watcher (`standalone_apps_script.js` & `google_apps_script.js`)
- `standalone_apps_script.js` runs on Google Apps Script, polls the portal's `/api/semesters?action=sync_target` endpoint (authenticated with `SYNC_WATCHER_SECRET`), verifies `sync_policy === "AUTO_ENABLED"`, hashes the active Google Sheet's values and cell background colors, and dispatches a `sheet_updated` `repository_dispatch` event to GitHub when changes are detected.

### 5.2 GitHub Actions Workflow (`.github/workflows/sync.yml`)
Four concurrency-grouped jobs handle all automated operations:
- **`ingest-draft`** (`ingest_draft_job` / `refresh_draft_sheet`): Runs isolated draft ingestion via `sync_faculty_to_supabase.py` and marks `ingestion_jobs` as `FAILED` on runner crash.
- **`reconcile-faculty`** (`reconcile_faculty_from_db`): Reconciles a `semester_snapshots` record against the live Google Sheet and posts signed `faculty_sync_callback` status.
- **`publish-student-semester`** (`publish_student_semester`): Rebuilds SQLite DBs and `.bin` files, performs a pre-push **TOCTOU check** on `semester_id` and `state_version` in `public.semesters`, pushes to `main` (triggering Vercel deployment), and sends `student_sync_callback`.
- **`sheet-updated`** (`sheet_updated` / manual `workflow_dispatch`): Checks `sync_policy == "AUTO_ENABLED"`, rebuilds DBs and `.bin` files, performs a pre-push TOCTOU check on `semester_id`, `state_version`, and `sync_policy`, pushes to `main`, and runs `sync_faculty_to_supabase.py --mode sync`.

---

## 6. Static Edge Delivery & Offline-First PWA (`frontend/`)

- **Zero-Backend Hosting (`vercel.json`):** Deploys `frontend/` directly to Vercel's Static CDN with `cleanUrls: true` and tiered `Cache-Control` headers:
  - `/sw.js`: `no-cache, no-store, must-revalidate`
  - `/data/version.json`: `public, max-age=0, s-maxage=60, must-revalidate`
  - `/data/schedules/(.*)` & minified assets (`script.min.js`, `style.min.css`): `max-age=86400, s-maxage=31536000, stale-while-revalidate`
  - `/data/*.bin`: `max-age=3600, s-maxage=86400, stale-while-revalidate=86400`
- **Service Worker (`frontend/sw.js`, `CACHE_NAME = 'fast-timetable-v9'`):**
  - **Bypass:** External origins and `/_vercel` analytics requests are never intercepted.
  - **`version.json`:** Network-First (`1500ms` timeout) with cache fallback.
  - **`.bin` data files:** Network-First (`3000ms` timeout) with cache fallback so schedule updates apply immediately while remaining available offline.
  - **Navigation & static assets:** Stale-While-Revalidate (`2500ms`–`3000ms` timeout) for instant loads on spotty campus Wi-Fi.
- **Client Runtime (`frontend/script.js` → `script.min.js`, 56 KB; `style.css` → `style.min.css`, 43 KB):**
  - Decodes `.bin` files in-memory, builds personalized weekly grids (desktop) and swipeable daily agendas (mobile), and persists user selections and theme preferences in `localStorage`.
  - Provides **Find Free Rooms**, **Announcement Mode**, **Faculty Directory** (`/` shortcut), **PNG Timetable Export**, **10-minute Class Alerts** (Browser Notifications / Web Push-ready SW), and **Vercel Web Analytics** (`/_vercel/insights/script.js`).

---

## 7. Verification & Test Suite (`tests/`)

The repository includes a `pytest` suite totaling 2,198 lines across 70 test functions:
- `tests/test_master_verification.py` (12 tests)
- `tests/test_reconciliation_auditor_edge_cases.py` (11 tests)
- `tests/test_sync_integrity_and_regression.py` (8 tests)
- `tests/test_v2_3_upgrades.py` (39 tests)
