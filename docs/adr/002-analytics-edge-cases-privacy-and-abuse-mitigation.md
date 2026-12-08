# Architecture Decision Record (ADR): 002. Analytics Edge Cases, Privacy & Abuse Mitigation

## Status
Proposed

## Context
Implementing [ADR-001](./001-nat-immune-client-analytics-architecture.md) exposes a public Supabase `anon` RPC (`log_student_visit`) called directly from a static PWA running on diverse student devices, spotty campus Wi-Fi, and offline environments. Without defensive guards, client-side storage quirks, offline retries, bots, or malicious `curl` scripts could either break the UI, pollute metrics, or exhaust Supabase's `500 MB` free-tier database.

**Forces at play:**
- **Browser & Storage Fragility:** Private/Incognito tabs, strict Safari/Firefox tracking settings, and full `localStorage` quotas can throw exceptions.
- **Public `anon` Endpoint:** Anyone can inspect `script.min.js`, extract the Supabase URL + `anon` key, and call the RPC directly.
- **Privacy Expectations:** Students expect zero PII collection; only anonymous aggregate counts are needed.

## Decision
Enforce strict defensive boundaries across three layers — **Client Storage/Network**, **Server RPC/Security**, and **Privacy**:

### 1. Client-Side Edge Cases (`frontend/script.js`)
- **Safe Storage & Fallback:** Wrap all `localStorage` reads/writes in `try/catch` (matching existing `safeSetStorage` pattern). If `localStorage` is unavailable/blocked, skip the ping silently — never throw or block timetable rendering.
- **UUID Generation Fallback:** Use `crypto.randomUUID()` when available; fall back to `crypto.getRandomValues(new Uint8Array(16))` RFC 4122 v4 formatting for older Android WebViews or non-secure local contexts.
- **Bot & Crawler Filtering:** Skip pinging when `navigator.webdriver === true` or `/bot|crawl|spider|headless|lighthouse/i.test(navigator.userAgent)` matches, preventing synthetic crawlers from inflating DAU.
- **Timezone Consistency:** Compute the client deduplication key `tt_last_ping` in `Asia/Karachi` (`Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Karachi' }).format(new Date())`, with UTC+5 offset fallback) so local midnight matches the server's `Asia/Karachi` date.
- **Offline & Tab-Concurrency Guard:**
  - Use an in-memory `analyticsPingInFlight` boolean so multiple rapid re-renders don't fire duplicate requests.
  - Set `tt_last_ping` **only** when `fetch()` resolves with `res.ok`. If the student opens the PWA offline in a lab/basement, the ping stays pending and fires on the next online open.
  - Use `AbortController` with a `4000ms` timeout so hung campus connections clean up promptly.

### 2. Server-Side Security & Abuse Mitigation (Supabase RPC)
- **Zero Direct Table Access for `anon`:** Enable Row-Level Security (RLS) on `student_visitors` and `daily_visit_stats` with **no** `anon` policies. Grant `EXECUTE` **only** on `log_student_visit(uuid)`.
- **Zero Unbounded Inputs:** The RPC accepts **only** `p_visitor_id uuid` (no arbitrary `jsonb`, no `user_agent` text, no client-supplied `visit_date`). Server derives `v_today := (now() AT TIME ZONE 'Asia/Karachi')::date`.
- **Null & Version Validation:** Reject `NULL` UUIDs or nil UUID (`00000000-0000-0000-0000-000000000000`).
- **Daily Circuit Breaker (Anti-Flood Guard):** Inside `log_student_visit`, before inserting a *new* `visitor_id`, check `daily_visit_stats.unique_visitors` for `v_today`. If today's count exceeds a generous sanity ceiling (e.g., `25,000` new/active visitors in a single day for a single campus), return early as a no-op rather than allowing a flood script to fill the `500 MB` database.
- **Atomic Concurrency:** Perform `INSERT ... ON CONFLICT (visitor_id) DO UPDATE ... WHERE student_visitors.last_seen < v_today` and `INSERT INTO daily_visit_stats ... ON CONFLICT (visit_date) DO UPDATE SET unique_visitors = daily_visit_stats.unique_visitors + 1` inside the same transaction so concurrent pings at 8:55 AM (before first class) never double-count or race.

### 3. Privacy Guarantees
- **No Cookies, No IP Storage, No PII:** Never read or store IP addresses, student IDs, names, emails, or selected courses/sections in the analytics tables.
- **Optional Retention Hygiene:** `student_visitors` stores 1 row per unique browser (`~100 B`). Periodically (or via a scheduled SQL job) prune `WHERE last_seen < CURRENT_DATE - INTERVAL '180 days'` to keep total table size permanently under `1 MB`.

## Alternatives Considered

### Alternative 1: Cloudflare Turnstile / CAPTCHA on Analytics Ping
- **Description:** Require a bot-challenge token before logging a visit.
- **Pros:** Blocks scripted `curl` floods.
- **Cons:** Adds third-party script weight, latency, and complexity for a silent background metric.
- **Why Rejected:** A server-side daily circuit breaker (`25,000`/day cap) + strict `uuid`-only signature protects the `500 MB` free-tier DB with zero UX or bundle cost.

### Alternative 2: Store Raw Event Log Rows (`(visitor_id, timestamp, page, batch)`)
- **Description:** Append a new row for every page view or action.
- **Pros:** Enables detailed event-level slicing.
- **Cons:** Grows linearly with traffic (`N` events/day) and risks hitting `500 MB` or requiring cleanup jobs.
- **Why Rejected:** Aggregating into `student_visitors` + `daily_visit_stats` bounds storage to `O(unique_browsers + days)`.

## Consequences

### Positive
- **Fail-Safe UX:** Storage errors, offline mode, and timeouts never affect timetable rendering.
- **Bounded Storage:** Even under a deliberate `curl` flood, the daily circuit breaker caps worst-case DB growth to `< 2.5 MB/day`.
- **Clean Data:** Bots, crawlers, and duplicate same-day tab opens are filtered out.

### Negative
- **Incognito Inflation:** Users who exclusively use Incognito/Private mode generate a fresh `tt_uid` each session, slightly overcounting unique visitors (inherent to any client-storage or cookie approach).
- **Hard Daily Cap:** If a viral spike ever legitimately exceeded `25,000` distinct browsers in one day, the circuit breaker would cap that day's count until raised.

### Neutralized
- **Data Leak Risk:** `anon` has zero `SELECT` access; even with the public API key, an attacker cannot read visitor counts or UUIDs.
- **Race Conditions at Peak Hours:** Atomic `ON CONFLICT` upserts prevent lost or double increments during 8:30 AM class-rush spikes.

## Implementation

### Phase 1: Database Hardening
- [ ] Implement `log_student_visit(p_visitor_id uuid)` with nil-UUID guard, `Asia/Karachi` server date, atomic `ON CONFLICT` upserts, and daily circuit breaker (`25,000`).
- [ ] Test concurrent calls and verify `anon` `SELECT` returns `401`/`403` (permission denied).

### Phase 2: Client Edge-Case Handling
- [ ] Implement `getOrCreateVisitorId()` with `crypto.randomUUID()` + `getRandomValues` fallback and `try/catch` storage guard.
- [ ] Implement `getKarachiDateString()` and `sendAnalyticsPing()` with bot filter, `4000ms` `AbortController`, and `res.ok`-gated `tt_last_ping` update.

## Validation
- **Unit/Manual Tests:**
  - Disable `localStorage` (private mode / blocked storage) → app renders normally with zero uncaught errors.
  - Go offline in DevTools → open app → go online → reload → verify ping fires once and `tt_last_ping` updates.
  - Replay the same `visitor_id` 10 times on the same day → `daily_visit_stats.unique_visitors` increments only by `1`.
  - Attempt `GET /rest/v1/student_visitors` with `anon` key → verify access is denied.

## References
- [ADR-001: NAT-Immune Client-Side Analytics Architecture](./001-nat-immune-client-analytics-architecture.md)
- [CONSTRAINTS.md](../../CONSTRAINTS.md)
- [MIGRATION_AUTO_SYNC_POSTMORTEM.md](../../MIGRATION_AUTO_SYNC_POSTMORTEM.md)
