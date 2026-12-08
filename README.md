# FAST Timetable Generator

A fast, offline-first, edge-cached timetable application and automated schedule pipeline for **FAST NUCES Islamabad** students and faculty.

## Documentation

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — Detailed technical architecture (control plane, ETL pipelines, static `.bin` generation, CI/CD governance, and PWA caching).
- **[CONSTRAINTS.md](./CONSTRAINTS.md)** — Engineering constraints, rejected alternatives, tradeoffs, and revisit conditions.
- **[UI_DOCUMENTATION.md](./UI_DOCUMENTATION.md)** — Frontend UI design and component documentation.
- **Architecture Decision Records (ADRs):**
  - [ADR-001: NAT-Immune Client-Side Analytics Architecture](./docs/adr/001-nat-immune-client-analytics-architecture.md)
  - [ADR-002: Analytics Edge Cases, Privacy & Abuse Mitigation](./docs/adr/002-analytics-edge-cases-privacy-and-abuse-mitigation.md)

---

## What It Does

- **For Students:** Serves pre-compiled, edge-cached timetable data from Vercel's Global CDN with an offline-first Service Worker (`frontend/sw.js`). Filtering, weekly grid / mobile agenda rendering, **Find Free Rooms**, **Announcement Mode**, **Faculty Directory**, **PNG Export**, and **Class Alerts** all run 100% client-side with zero backend compute.
- **Privacy-First Analytics:** Uses a minimal, NAT-immune daily ping (`tt_uid` UUID in `localStorage`) via a same-origin `/pulse` proxy without loading third-party SDK bundles (`0 KB` extra JS SDK) and without collecting screen size, timezone, language, cookies, or personal/course data.
- **For Administrators & Faculty:** Automatically syncs the university's master Google Sheet and Course Allocation `.xlsx` workbook via GitHub Actions (`.github/workflows/sync.yml`), normalizes theory/lab schedules into SQLite, regenerates `frontend/data/*.bin`, and reconciles faculty schedules in Supabase PostgreSQL (`sync_faculty_to_supabase.py`).

---

## High-Level Flow

```text
Google Sheets / Course Allocation (.xlsx)
   │
   ▼  (Apps Script watcher / Portal dispatch → GitHub Actions)
Python ETL Pipeline (rebuild_db.py → rebuild_subjects.py → generate_static_json.py)
   │
   ├──▶ frontend/data/*.bin + version.json ──▶ Vercel Static CDN (Student PWA)
   └──▶ sync_faculty_to_supabase.py        ──▶ Supabase PostgreSQL (Faculty Portal)
```

---

## Quick Start (Local Development)

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **(Optional) Rebuild local SQLite databases and static `.bin` files:**
   ```bash
   python rebuild_db.py --skip-static-gen
   python rebuild_subjects.py
   python generate_static_json.py
   ```
   *(Requires Google OAuth `credentials.json` / `token.json` and optionally `.env` from `.env.example`.)*
3. **Serve the static frontend locally:**
   ```bash
   python -m http.server 8080 --directory frontend
   ```
4. **Run the test suite:**
   ```bash
   pytest
   ```

---

## Troubleshooting

- **GitHub Action OAuth errors:** If `GOOGLE_TOKEN` expires (~6 months, password change, or revoked access), run `python rebuild_subjects.py` locally to re-authenticate and update the `GOOGLE_TOKEN` GitHub secret.
- **Static data not updating:** Check the **Actions** tab (`Auto Sync & Governance Pipeline`), verify `sync_policy = AUTO_ENABLED` in Supabase `public.semesters`, and confirm the Google Apps Script trigger (`standalone_apps_script.js`) is active.
