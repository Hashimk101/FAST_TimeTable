# Constraints & Tradeoffs: FAST_TimeTable

> **Purpose:** Explains the real-world constraints behind architectural decisions in `TimeTable_Maker`—why the codebase looks the way it does, what alternatives were rejected, and when each decision should be revisited.

---

## Constraint 1: Target Audience Network & Device Conditions

### Context
FAST NUCES Islamabad students primarily access the timetable on mobile devices over campus Wi-Fi or congested cellular connections:
- 2–5 Mbps effective bandwidth (3G/4G with congestion)
- 200–400ms latency to nearest CDN edge (Singapore/Mumbai)
- Limited mobile data plans
- Mid-range Android devices with 3–4 GB RAM

### Evidence
- `frontend/sw.js`: `1500ms`–`3000ms` network timeouts (`fetchWithTimeout`) with offline cache fallback, plus precaching of core shell assets (`fast-timetable-v9`).
- `vercel.json`: `stale-while-revalidate=86400` for `.bin` datasets and `s-maxage=31536000` for versioned static assets.
- Bundle size: `frontend/script.min.js` is **56 KB** and `frontend/style.min.css` is **43 KB** (no framework runtime, zero hydration cost).

### Alternatives Considered
| Approach | Rejected Because |
|---|---|
| Next.js + SSR | 150 KB+ hydration bundle, extra round trips on high-latency mobile links, serverless function overhead |
| React + code splitting | Waterfall loading hurts performance on 200–400ms RTT connections |
| Traditional multi-page app | Full page reloads on every filter/day switch degrade timetable UX |
| Vue / Svelte | Adds framework runtime overhead and build-chain complexity for a solo maintainer |

### Tradeoff
- **Sacrificed:**
  - Developer ergonomics (no HMR, manual minification to `.min.js` / `.min.css`)
  - Static typing & linting (no TypeScript or ESLint pipeline)
  - Modular ES imports (`frontend/script.js` is a single 2,468-line file)
- **Gained:**
  - Sub-second first paint on slow 3G/4G
  - Zero backend compute cost
  - Full offline usability via Service Worker

### Revisit When
- Average user bandwidth exceeds 10 Mbps sustained
- Vercel Hobby bandwidth limits (`100 GB/month`) become binding
- Maintainer count grows beyond 1

---

## Constraint 2: Zero-Budget Infrastructure

### Context
The project is operated with **$0/month** infrastructure spend, requiring every component to fit comfortably within free tiers:
- **Vercel Hobby:** Static CDN hosting (`100 GB` bandwidth/month), no paid serverless scaling
- **GitHub Actions:** `2,000` minutes/month on public repos
- **Supabase Free Tier:** `500 MB` PostgreSQL, `2 GB` storage
- **Google Sheets API:** `300` requests/minute quota

### Evidence
- No production backend server for students: `app.py` exists for legacy/local Flask usage, while production serves static `.bin` files from `frontend/data/`.
- `vercel.json`: Configures `"outputDirectory": "frontend"` with zero serverless functions.
- `.github/workflows/sync.yml`: Event-driven `repository_dispatch` triggers rather than continuous CI polling.
- SQLite (`uni_timetable.db`, `uni_timetable_lab.db`, `subjects.db`): Used as intermediate build artifacts in CI rather than a hosted database for student reads.

### Alternatives Considered
| Approach | Cost | Rejected Because |
|---|---|---|
| VPS (DigitalOcean / Linode) | $5–10/mo | Unnecessary recurring cost for read-heavy, infrequently updated schedule data |
| Managed PostgreSQL for student reads | $5–7/mo | Overkill when all student queries can be pre-computed into static files |
| Firebase Realtime DB | $0 (limited) | Vendor lock-in, security-rule complexity, higher latency from PK |
| **Static generation + Edge CDN** | **$0** | **Selected: optimal for read-heavy, write-rarely timetable data** |

### Tradeoff
- **Sacrificed:**
  - Instantaneous real-time edits (updates require a Google Sheet poll/webhook + GitHub Actions rebuild)
  - Ad-hoc server-side queries (all student views must be pre-computed into `.bin` files)
  - Built-in student accounts/cloud sync (personalization lives in `localStorage`)
- **Gained:**
  - $0 operational cost
  - Edge-cached global delivery (`<50ms` at edge)
  - High concurrency resilience (CDN absorbs traffic spikes at semester start)
  - Minimal DevOps burden

### Revisit When
- Sponsorship or institutional hosting becomes available
- Real-time student-to-student collaboration features are required
- Schedule update frequency exceeds what CI rebuilds can handle cleanly

---

## Constraint 3: Public Repository & Competitor Cloning of `.bin` Artifacts

### Context
The `.bin` files in `frontend/data/` are committed build artifacts so Vercel can deploy them directly from GitHub:
1. Timetable data is inherently public university information.
2. Free-tier workflows and open portfolio visibility keep the repository public.
3. Anyone can clone the repo and copy `frontend/data/*.bin` without running the Python pipeline.

### Evidence
- `.bin` encoding in `generate_static_json.py` (`encode_data`) and `frontend/script.js` (`decodeData`): reversed JSON + Base64 (lightweight obfuscation, not cryptographic encryption).
- Real intellectual property resides in the extraction, normalization, and reconciliation pipeline (`rebuild_db.py`, `databaseHandler.py`, `sync_faculty_to_supabase.py`).

### Alternatives Considered
| Approach | Rejected Because |
|---|---|
| Private repo + Vercel Pro | $20/mo for public timetable data |
| Authenticated API-only access | Adds latency, backend cost, and friction for anonymous students |
| Legal takedown (DMCA) | Underlying university schedule data is public |
| **Accept `.bin` cloning; protect the pipeline moat** | **Selected: clones only get stale snapshots unless they maintain an ETL pipeline** |

### Tradeoff
- **Sacrificed:** Strict control over redistribution of generated `.bin` snapshots.
- **Gained:** Zero-friction access for students, $0 hosting, and a simple Git-backed deployment flow.

### Revisit When
- Cloned/stale mirrors begin confusing students with outdated room/class data
- University requests formal access controls

---

## Constraint 4: Solo Maintainer & Semester-Driven Development

### Context
Built and iterated around full-time university coursework (Fall 2025 onward) by a single maintainer, prioritizing shipping reliable student-facing features and data integrity over frontend build tooling.

### Evidence
- Strong investment in data-pipeline correctness (`sync_faculty_to_supabase.py` at 3,562 lines; `tests/` at 2,198 lines across 70 `pytest` test functions).
- Vanilla JS/CSS frontend (`frontend/script.js` at 2,468 lines, `frontend/style.css` at 2,093 lines) without TypeScript, Playwright E2E, or a bundler.

### Alternatives Considered
| Approach | Rejected Because |
|---|---|
| Full TypeScript + Playwright + bundler upfront | Would have delayed initial semester launch significantly |
| No automated tests | Unacceptable risk of silent schedule corruption during live semester updates |
| **Pragmatic shipping + heavy ETL/sync testing** | **Selected: protects data integrity while keeping frontend simple** |

### Tradeoff
- **Sacrificed:** Compile-time type checking on the frontend, automated browser E2E/visual regression tests.
- **Gained:** Rapid iteration during semester peaks and high confidence in ETL/reconciliation correctness.

### Revisit When
- Traffic exceeds 10,000 monthly active users or additional contributors join the project.

---

## Constraint 5: Unstructured & Volatile University Data Sources

### Context
The upstream data sources (master Google Sheet and Course Allocation `.xlsx`) are maintained manually by university staff and are not schema-enforced:
- Merged cells, missing headers, and embedded time slots inside subject strings
- Shorthand inconsistencies, typos, and short-acronym collisions (e.g., `LA` vs `Data St Lab`)
- Decoy/pointer room strings, slashed/combined sections, and cancelled-class color coding that diverges between student and faculty views

### Evidence
- `COMPREHENSIVE_SYSTEM_ISSUES_SPECIFICATION.md`: Documents 10 distinct ingestion/reconciliation edge cases (identity collisions, senior electives, tutorial stripping, decoy rooms, slashed sections).
- `sync_faculty_to_supabase.py`: Uses strict token-set matching, `KNOWN_FACULTY_ALIASES`, and normalized Levenshtein similarity (`>= 0.92`) rather than naive substring matching.
- `tests/`: 70 `pytest` functions specifically guarding against format regressions and entity-resolution collisions.

### Alternatives Considered
| Approach | Rejected Because |
|---|---|
| Ask university staff to adopt a strict CSV/JSON schema | No institutional control over upstream spreadsheet formatting |
| Simple regex + substring matching | Causes silent misassignments (e.g., wrong instructor or dropped electives) |
| **Defensive ETL + regression test suite** | **Selected: absorbs upstream formatting chaos without breaking students or faculty** |

### Tradeoff
- **Sacrificed:** Simplicity of the ingestion scripts (`sync_faculty_to_supabase.py` is 3,562 lines) and ongoing maintenance whenever a new spreadsheet quirk appears.
- **Gained:** High data accuracy across both student `.bin` files and faculty Supabase records despite messy upstream sheets.

### Revisit When
- The university provides a structured, machine-readable API or standardized export format.

---

## Constraint 6: Campus NAT & Analytics Observability

### Context
A large share of students access the site from campus Wi-Fi behind university NAT routers, where hundreds of devices share a small pool of public IP addresses:
- Cookie-free analytics that hash IP + headers (like Vercel Web Analytics) collapse multiple distinct students behind the same NAT gateway into fewer "unique visitors."
- Adding a dedicated analytics backend violates Constraint 2 (Zero-Budget Infrastructure).

### Evidence
- `frontend/index.html`: Loads `/_vercel/insights/script.js` (cookie-free, 24h rotating hash).
- `frontend/sw.js`: Explicitly bypasses `/_vercel` and external origins (`url.origin !== location.origin`).

### Alternatives Considered
| Approach | Rejected Because |
|---|---|
| Vercel Web Analytics alone | Undercounts students sharing university NAT IPs; no cookie/UUID override |
| Self-hosted Umami/Plausible on a VPS | Requires paid server/DB maintenance |
| **Client-side `localStorage` UUID + Supabase RPC (or GA4 / PostHog)** | **Selected candidate: NAT-immune per-browser counting on existing free tiers** |

### Tradeoff
- **Sacrificed:** Purely passive zero-code analytics (requires either a third-party script like GA4/PostHog or a lightweight Supabase table/RPC call).
- **Gained:** Accurate unique-student and daily-active-user counts even when the entire campus shares a handful of NAT IPs.

### Revisit When
- Monthly analytics events approach free-tier ceilings (Vercel `50K` Web Analytics events or Supabase `500 MB` DB / `500K` Edge Function invocations).

---

## Constraint 7: Stale Client Caches vs. Offline Reliability

### Context
Students check schedules on spotty campus Wi-Fi or offline in basements/labs, but room and time changes happen mid-semester. Pure cache-first PWAs serve stale schedules; pure network-first apps hang on slow connections.

### Evidence
- `MIGRATION_AUTO_SYNC_POSTMORTEM.md`: Documents historical client-cache stalls, race conditions, and empty-state cascades.
- `frontend/sw.js` (`fast-timetable-v9`): Uses **Network-First with short timeouts** (`1500ms` for `version.json`, `3000ms` for `.bin` files) with automatic cache fallback, and **Stale-While-Revalidate** for navigation/static assets.

### Alternatives Considered
| Approach | Rejected Because |
|---|---|
| Cache-First for `.bin` data | Students miss same-day room/schedule updates |
| Network-Only (no Service Worker) | App breaks in dead-zone classrooms and feels slow on 3G |
| **Timed Network-First for data + SWR for shell** | **Selected: fresh data when online, instant fallback when offline** |

### Tradeoff
- **Sacrificed:** Up to `1.5s–3s` wait on flaky connections before falling back to cached `.bin` data, plus careful Service Worker cache-version management.
- **Gained:** Zero stale-schedule lock-in when online and full offline availability.

### Revisit When
- Campus Wi-Fi reliability improves uniformly or Web Push / Background Sync is enabled for proactive cache warming.

---

## What This Codebase Demonstrates

| Skill | Evidence in Repo |
|---|---|
| Data Pipeline & ETL Engineering | 3,562-line `sync_faculty_to_supabase.py` with merged-cell forward-fill, Levenshtein (`>= 0.92`) + token-set entity resolution, and atomic SQLite rebuilds |
| Testing & Data Integrity | 2,198 lines of `pytest` tests across 70 test functions covering sync integrity, reconciliation edge cases, and upgrades |
| Event-Driven CI/CD & Concurrency | `.github/workflows/sync.yml` with `repository_dispatch`, per-job concurrency groups, TOCTOU `state_version` guards, and HMAC-SHA256 signed callbacks |
| Edge Performance & Offline PWA | Service Worker (`frontend/sw.js`), tiered `vercel.json` caching, 56 KB minified JS bundle |

---

## Future Improvements (With More Time / Budget)

1. **NAT-Immune Analytics:** Replace or supplement Vercel Web Analytics with an anonymous `localStorage` UUID + Supabase ping (or PostHog/GA4) so students behind university NAT routers are counted individually.
2. **Frontend Modularization & TypeScript:** Split `frontend/script.js` into typed modules with an automated build/minify step.
3. **Playwright E2E Suite:** Add automated browser tests for timetable rendering, electives/repeats filtering, and PNG export.
4. **Sync Failure Alerting:** Add automated notifications (Discord/Telegram/email) when a GitHub Actions sync or Google OAuth token check fails.

---

## Production Readiness Snapshot

| Category | Score | Gap to 10/10 |
|---|---|---|
| Data Pipeline & Governance | 9/10 | Automated alerting on sync/OAuth failures |
| Frontend Architecture | 6/10 | TypeScript migration, modular files, automated minification |
| Security & Integrity | 8/10 | Automated secret rotation reminders, SRI hashes |
| Performance & Offline UX | 9/10 | WebP assets, HTTP/3 tuning |
| Maintainability | 6/10 | Split `script.js`, add Playwright E2E coverage |
| Documentation | 8/10 | `README.md`, `ARCHITECTURE.md`, `CONSTRAINTS.md`, `UI_DOCUMENTATION.md` |

---

*Last updated: 2026-12-08 | Next review: When monthly active users exceed 10,000 or contributors > 1*
