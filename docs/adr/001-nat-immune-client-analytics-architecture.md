# Architecture Decision Record (ADR): 001. NAT-Immune Client-Side Analytics Architecture

## Status
Proposed

## Context
FAST NUCES Islamabad students frequently access the timetable web app from campus Wi-Fi behind university NAT (Network Address Translation) routers. Multiple distinct students share a small pool of public IP addresses.

Currently, [frontend/index.html](../../frontend/index.html) loads Vercel Web Analytics (`/_vercel/insights/script.js`), which is strictly cookie-free and identifies unique visitors via a 24-hour rotating hash of incoming request data (including IP and headers). Behind university NAT, distinct students with similar devices/browsers collapse into the same hash, significantly undercounting actual campus traffic.

**Forces at play:**
- **Zero-Backend Student Hosting:** The student frontend on Vercel Hobby (`vercel.json`) is 100% static (`outputDirectory: "frontend"`). Adding Vercel Serverless Functions would introduce cold starts, function invocation usage, and latency.
- **Free-Tier Quotas:** Must stay well within Vercel Hobby (`100 GB` bandwidth, `1M` function invocations) and Supabase Free Tier (`500 MB` DB, `5 GB` egress, `500K` Edge Function invocations).
- **Ad-Blocker Resilience:** A large portion of CS/SE/AI/CY students use ad-blockers that block third-party analytics domains (`google-analytics.com`, `googletagmanager.com`, `posthog.com`).
- **Offline-First PWA:** [frontend/sw.js](../../frontend/sw.js) serves cached assets offline; analytics must never block rendering or break offline launches.

## Decision
Keep the Vercel deployment **100% static** and implement a **zero-cookie, `localStorage` UUID + daily-deduplicated Supabase RPC** analytics pipeline:

1. **Client-Side Anonymous ID (`localStorage`):**
   - On first load, generate a random UUID v4 (`tt_uid`) and persist it in `localStorage`.
   - Maintain `tt_last_ping` (`YYYY-MM-DD` in `Asia/Karachi` time) in `localStorage`.
2. **Daily Deduplicated Ping:**
   - Only when `tt_last_ping !== todayKarachi()` (and `navigator.onLine !== false`), send a single non-blocking `fetch(..., { keepalive: true })` call directly from the browser to a Supabase PostgreSQL RPC endpoint (`POST /rest/v1/rpc/log_student_visit`).
   - Update `tt_last_ping` **only after** the request succeeds (`res.ok`), so offline launches retry automatically once connectivity returns.
3. **Compact Two-Table Supabase Schema (No Daily Row Bloat):**
   - `public.student_visitors (visitor_id uuid PRIMARY KEY, first_seen date NOT NULL, last_seen date NOT NULL, total_days int NOT NULL DEFAULT 1)`
   - `public.daily_visit_stats (visit_date date PRIMARY KEY, unique_visitors int NOT NULL DEFAULT 0)`
   - Inside `log_student_visit(p_visitor_id uuid)` (`SECURITY DEFINER`):
     - Compute `v_today := (now() AT TIME ZONE 'Asia/Karachi')::date` on the server (never trust client dates).
     - Upsert `student_visitors`: if new, insert and increment `daily_visit_stats.unique_visitors` for `v_today`; if existing and `last_seen < v_today`, update `last_seen = v_today`, `total_days = total_days + 1`, and increment `daily_visit_stats.unique_visitors`. If `last_seen = v_today`, do nothing (idempotent).
4. **Keep Vercel Web Analytics as Secondary Signal:**
   - Retain `/_vercel/insights/script.js` for page-view/device-type/country trends and to measure the exact campus NAT compression ratio (`Supabase DAU / Vercel Unique Visitors`).

## Alternatives Considered

### Alternative 1: Google Analytics 4 (GA4)
- **Description:** Drop-in `<script>` tag setting first-party `_ga` cookies per browser.
- **Pros:** Zero backend setup, industry-standard dashboards, NAT-immune.
- **Cons:** ~45 KB+ script, blocked by ~15–30% of student ad-blockers, requires cookie/privacy disclosures.
- **Why Rejected:** Ad-blocker blind spots among CS students skew numbers, and we already have Supabase in the ecosystem.

### Alternative 2: PostHog Cloud (Free Tier: 1M events/month)
- **Description:** Drop-in JS SDK storing `distinct_id` in `localStorage` + cookie.
- **Pros:** Rich funnels, retention, and event analytics with zero backend.
- **Cons:** Blocked by default ad-blockers unless proxied through Vercel rewrites; heavier client payload.
- **Why Rejected:** Overkill for DAU/MAU counting and introduces an external vendor dependency.

### Alternative 3: Cloudflare Web Analytics / GoatCounter / Umami Cloud
- **Description:** Privacy-first, cookie-free analytics scripts.
- **Pros:** Lightweight, no cookie banners, zero backend.
- **Cons:** Still rely on daily IP + User-Agent hashes rather than persistent per-browser IDs, so heavy campus NAT with homogeneous browsers still undercounts.
- **Why Rejected:** Does not fundamentally solve the university NAT collision problem.

### Alternative 4: Vercel Serverless `/api/ping` Proxy
- **Description:** Route analytics through a Vercel Function before writing to Supabase.
- **Pros:** Can attach server-side rate limiting.
- **Cons:** Consumes Vercel Function Invocations and Fluid CPU on Hobby tier, adds cold-start latency.
- **Why Rejected:** Unnecessary when Supabase PostgREST RPC + `SECURITY DEFINER` can be called directly from the static client with zero Vercel compute.

## Consequences

### Positive
- **NAT-Immune Accuracy:** Every student browser has a distinct `tt_uid` regardless of shared campus NAT IPs.
- **Zero Vercel Compute Cost:** `0` additional Vercel Function invocations, `0` Fluid CPU, and `~500 bytes` added to `script.min.js`.
- **Minimal Supabase Footprint:** `1` row per unique student in `student_visitors` (`~100 B/row` → `5,000` students ≈ `500 KB`) plus `1` row per day in `daily_visit_stats` (`~365` rows/year). Direct PostgREST RPC uses `0` Edge Function invocations.
- **Ad-Blocker & SW Safe:** Requests target your own Supabase project and automatically bypass [frontend/sw.js](../../frontend/sw.js) (`url.origin !== location.origin`).

### Negative
- **Public `anon` RPC Exposure:** Because the Supabase `anon` key is public in client JS, the RPC endpoint must be hardened against spam/abuse (addressed in [ADR-002](./002-analytics-edge-cases-privacy-and-abuse-mitigation.md)).
- **No Cross-Device Identity:** A student using both a phone and a laptop counts as two unique browsers (same limitation as cookies).

### Neutralized
- **Offline Failure Risk:** By updating `tt_last_ping` only on `res.ok` and wrapping storage/network calls in `try/catch`, offline launches never crash and automatically report once back online.

## Implementation

### Phase 1: Supabase Schema & Hardened RPC
- [ ] Create `public.student_visitors` and `public.daily_visit_stats` with RLS enabled and **no** `SELECT`/`INSERT`/`UPDATE`/`DELETE` policies for `anon`.
- [ ] Create `public.log_student_visit(p_visitor_id uuid)` as `SECURITY DEFINER` with `SET search_path = public, pg_temp` and `GRANT EXECUTE ON FUNCTION public.log_student_visit(uuid) TO anon`.
- [ ] Add abuse/circuit-breaker guards per [ADR-002](./002-analytics-edge-cases-privacy-and-abuse-mitigation.md).

### Phase 2: Frontend Integration
- [ ] Add `initAnalyticsPing()` in `frontend/script.js` (and rebuild `frontend/script.min.js`) using `safeSetStorage` / `localStorage` + `crypto.randomUUID()` fallback.
- [ ] Run asynchronously after initial timetable render (`requestIdleCallback` or `setTimeout(..., 1500)`) so first paint is never delayed.

### Phase 3: Verification
- [ ] Verify `anon` cannot `SELECT` from `student_visitors` or `daily_visit_stats` via REST.
- [ ] Compare Supabase `daily_visit_stats` against Vercel Web Analytics for 14 days to quantify the campus NAT undercount.

## References
- [ADR-002: Analytics Edge Cases, Privacy & Abuse Mitigation](./002-analytics-edge-cases-privacy-and-abuse-mitigation.md)
- [CONSTRAINTS.md — Constraint 6: Campus NAT & Analytics Observability](../../CONSTRAINTS.md)
- [ARCHITECTURE.md](../../ARCHITECTURE.md)
