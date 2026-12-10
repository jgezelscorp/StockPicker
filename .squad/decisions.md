# Squad Decisions

## Active Decisions

### GitHub-First Workflow Directive (2026-04-22)
**By:** Jan G. (via Copilot)
**Status:** Accepted — immediate effect

Every code change MUST go through proper GitHub workflow:
1. **Branch per feature/fix** — never commit directly to `master`
2. **Commit with clear messages** — conventional commits preferred
3. **Push to remote** and open a **Pull Request**
4. **Scribe always commits .squad/ state** after agent work
5. Agents with GitHub MCP access or git CLI handle all push/PR operations
6. **Pending:** Remote origin needs to be configured (`git remote add origin <url>`)



### Remove Trailing Slash from API_URL (2026-01-24)

**By:** Muldoon (Backend Dev)
**Status:** Implemented

#### Problem
The deployed application returned 404 errors for all API routes due to a trailing slash in the apiUrl parameter in infra/main.bicep line 78. The trailing / caused nginx's proxy_pass directive to strip the /api/ prefix from all backend requests.

#### Decision
Remove the trailing slash from API_URL in infra/main.bicep:
`icep
apiUrl: 'http://${containerAppApi.outputs.fqdn}'
`

#### Consequences
- All API routes now work correctly in production
- Nginx configuration remains simple without URI rewrites
- Key learning: omit trailing slashes in nginx proxy_pass unless explicitly manipulating paths

#### Implementation
- Fixed: infra/main.bicep line 78
- Committed: 0410b91
- Deployed: Pushed to main


### APEX System Architecture (2026-01-20)

**Author:** Grant (Lead / Architect)  
**Status:** Accepted  
**Requested by:** Jan G.

#### Decision 1: Monorepo Structure
```
apex/
├── client/    → React + Vite + TypeScript (dashboard UI)
├── server/    → Express + TypeScript (API + autonomous pipeline)
├── shared/    → Shared TypeScript types (API contracts)
└── package.json (npm workspaces)
```
**Why:** Single repo keeps types in sync, simplifies CI, appropriate for single-team project.

#### Decision 2: Database — SQLite via better-sqlite3
**Why:** Zero infrastructure, portable, fast synchronous reads (better-sqlite3), WAL mode for safe concurrent reads.

**Schema tables:**
- `stocks` — Tracked securities
- `signals` — Individual data captures
- `analysis_logs` — Composite scoring results per stock per run
- `trades` — Every buy/sell with rationale & signal snapshot
- `portfolio_positions` — Current open positions with live P&L
- `portfolio_snapshots` — Daily value tracking for performance charts
- `learning_outcomes` — Post-trade evaluations linking predictions to reality
- `system_state` — Key-value store for scheduler metadata, cash balance

#### Decision 3: Backend Architecture
Autonomous pipeline (node-cron, 4-hour market-aware cycle):
- Signal Collection → Composite Analysis → Trading Engine → Logging & Snapshot
- Weekly Learning Evaluation cycle

Service modules: SignalCollector, Analyser, TradingEngine, PortfolioManager, LearningEngine

#### Decision 4: API Design
All endpoints prefixed with `/api/`:
- `GET /health` — Service health check
- `GET /dashboard` — Aggregated dashboard data
- `GET /stocks?market=` — List tracked stocks
- `POST /stocks` — Add stock to watchlist
- `GET /trades?page=&pageSize=` — Paginated trade log
- `GET /portfolio/positions` — Current open positions
- `GET /portfolio/history?days=` — Historical portfolio value
- `GET /analysis?stockId=` — Analysis results
- `GET /performance` — Win rate, P&L, profit factor
- `GET /learning` — Learning outcomes

**Client-server:** REST over JSON. Vite dev server proxies `/api` to Express on port 3001. In production, Express serves built React bundle.

#### Decision 5: Signal Pipeline Design

**Signal Sources & Weights:**
| Source | Weight | Data |
|---|---|---|
| P/E Ratio | 20% | Valuation relative to sector/market average |
| Price Trend | 20% | Moving averages, momentum, RSI-style indicators |
| Macro Trends | 15% | Market indices, interest rates, sector rotation |
| Google Trends | 10% | Search interest as proxy for retail attention |
| Social Sentiment | 15% | Twitter/X volume & sentiment around ticker |
| News Sentiment | 20% | Financial news NLP sentiment & event detection |

Each signal produces normalised `direction` (bullish/bearish/neutral) and `strength` (0–1). Composite analyser combines using weighted averaging, maps to recommendation (strong_buy through strong_sell).

**Confidence Scoring:** Reflects agreement across sources. High confidence (>72%) only triggers trades.

#### Decision 6: Trading Engine Design
- **Entry threshold:** Composite confidence ≥ 72%
- **Exit triggers:** Confidence < 40% on held position OR stop-loss at –8%
- **Position sizing:** Max 15% of portfolio per position
- **Portfolio limits:** Max 20 simultaneous positions
- **Cash reserve:** ≥10% always maintained
- **Starting capital:** $100,000 virtual

Every trade records: influencing signals, composite score, confidence, human-readable rationale, full signal snapshot.

#### Decision 7: Learning System Design

Weekly evaluation cycle:
1. Find all closed positions not yet evaluated
2. Compare expected return (from buy-time confidence) vs actual return
3. Record: profitable? Signal accuracy?
4. Over time: adjust signal weights based on predictive accuracy

Initial version uses fixed weights with passive tracking. Phase 2 enhances with automatic weight adjustment feedback loop.

#### Decision 8: Deployment Target — Azure Web App
- Single Azure Web App running Express server
- SQLite database file on persistent storage
- Client built statically, served by Express
- Environment variables for API keys
- Node-cron handles scheduling

---

## Implementation Phase 1 Decisions

### Backend Service Architecture (2026-04-13)

**Author:** Muldoon (Backend Dev)  
**Status:** Implemented  
**Related:** APEX System Architecture Decision 3 & 4

#### Key Decisions

1. **Market Data via Yahoo Finance v8** — No API key required, covers US/EU/ASIA via index symbols. Quotes cached 5min, historical 60min in SQLite. Rate-limited to 200ms between requests. Falls back gracefully on 429s.

2. **Trading Engine uses signal agreement as confidence** — Confidence = 1 – stddev of directional signal values. This naturally penalises conflicting signals. Composite score is the weighted average of directional values (–1 to +1).

3. **Integrated with existing signal modules** — The scheduler feeds market data into the existing `analyzeStock()` pipeline rather than duplicating signal logic. Learning engine weight adjustments flow back into the next analysis run.

4. **REST API on separate router** — Moved all endpoints out of `index.ts` into `routes/api.ts`, mounted at `/api`. Cleaner separation. Old inline routes in index.ts removed.

5. **Position sizing scales with conviction** — `strong_buy` gets full 15% allocation, regular `buy` gets 70% of max. 10% cash reserve always maintained.

#### Consequences

- Yahoo Finance unofficial API may change without notice — should add Alpha Vantage as fallback
- Signal proxies for social/news/google are derived from price action until real APIs are integrated
- No WebSocket support yet — dashboard polls on interval

---

### Signal Pipeline Architecture (2026-04-13)

**Author:** Malcolm (Data Engineer)  
**Status:** Implemented  
**Related:** APEX System Architecture Decision 5

#### Key Decisions

1. Implemented the task spec's 4-signal model (vs Grant's ADR 6-source model):
   - **Valuation** (35%) — consolidated P/E, P/B, and dividend yield into one signal
   - **Trend** (25%) — MA crossovers + volume analysis
   - **Sentiment** (20%) — aggregates news + social into one pipeline
   - **Search Interest** (20%) — Google Trends proxy

2. **Signal-to-DB Mapping** — Each signal produces 0–100 score internally, mapped to -1..+1 for `analysis_logs.composite_score` column and to SignalDirection for `signals` table.

3. **Learning Engine Conservative Tuning** — Max ±2% per cycle, minimum 5 evaluated trades before adjustment, weights bounded 5%–50% per signal. Weights stored in `system_state` table as JSON under `signal_weights` key.

#### Consequences

- Macro trend signal is deferred — no data source yet
- News and social sentiment are aggregated as one signal (weighted 55/45 internally)
- Mock data is deterministic per symbol, ready for real API plug-in
- Learning engine is functional but needs real trade data to start adjusting

---

### Frontend Dashboard Architecture (2026-04-13)

**Author:** Ellie (Frontend Dev)  
**Status:** Implemented  
**Related:** APEX System Architecture Decision 1 & 4

#### Key Decisions

1. **CSS Variables over CSS-in-JS** — Using global `globals.css` with CSS custom properties for dark financial theme. Avoids styled-components/emotion dependency, keeps bundle lean, consistent `var(--profit)` / `var(--loss)` tokens.

2. **Layout via `<Outlet />`** — Layout.tsx component uses React Router's `<Outlet />` for nested routing. Sidebar and header stay mounted across page transitions. Header shows live portfolio value from dashboard API hook.

3. **Centralized API Hooks** — All data fetching lives in `hooks/useApi.ts`. Every hook wraps @tanstack/react-query with 30-second auto-refresh interval. Components never call `api.*` directly.

4. **Client-side Filtering (Trades)** — Trade filters (symbol, action, date range) run client-side on fetched page. Acceptable for 50-row page size. When Muldoon adds server-side params, hooks can forward them with zero component changes.

5. **Derived Analytics Charts** — Signal accuracy and decision-quality-over-time computed from `learning_outcomes` data using `useMemo`. No additional API endpoints needed.

#### Consequences

- New financial colors should be added as CSS variables in `globals.css`
- Pages depend on API response shape from Grant's architecture doc. If Muldoon changes formats, `useApi.ts` hooks are the single place to update.
- Recharts is the only charting dependency.

---

### Test Strategy — Schema-Driven with In-Memory SQLite (2026-04-13)

**Author:** Wu (Tester)  
**Status:** Implemented  
**Related:** APEX System Architecture Decisions 2 & 6

#### Key Decisions

1. **Tests written against DB schema and shared types** rather than importing service modules. Each test creates fresh in-memory SQLite DB via `new Database(':memory:')` + `initializeSchema()`. 

2. **Pure-logic helpers mirror service expectations** — Signal scoring, weight adjustment, trade execution tested as contracts. Tests validate the *contracts* and will catch regressions once real services are wired in.

3. **Schema first, implementation agnostic** — If schema changes, tests break immediately (good early warning). When services land, can add integration tests importing real modules.

#### Consequences

- Tests run in ~1 second with zero external dependencies
- No mocking of HTTP or service layers needed for core logic
- 82 tests across 5 suites, 100% passing
- All architectural constraints validated (confidence gating, position sizing, signal bounds)

---

## Phase 2 Decisions

### Activity Logging System (2026-04-14)

**Author:** Muldoon (Backend Dev)  
**Status:** Implemented  
**Requested by:** Jan G.

#### Summary

Added a persistent activity logging system so the UI can display a real-time log pane showing what the analysis pipeline is doing.

#### What Changed

1. **`activity_log` table** in SQLite schema — stores every pipeline event with level, category, optional symbol, message, and JSON details. Auto-pruned after 30 days.

2. **`activityLogger.ts` service** — centralised `logActivity()` function that writes to DB + emits via EventEmitter for SSE streaming. Also writes to console for terminal visibility.

3. **Scheduler instrumented** — 11 distinct log points across the pipeline: start, per-stock signals, signal results, LLM reasoning, buy/sell trades, skipped stocks, errors, completion, discovery, learning, and snapshots.

4. **Two new API endpoints:**
   - `GET /api/logs` — paginated, filterable log retrieval (limit, offset, category, level, since)
   - `GET /api/logs/stream` — Server-Sent Events for real-time streaming

#### API Contract

```
GET /api/logs?limit=100&offset=0&category=pipeline&level=info&since=2026-04-13T00:00:00Z
→ { success: true, data: { logs: ActivityLogEntry[], total: number } }

GET /api/logs/stream
→ SSE stream, each event: data: { id, level, category, symbol, message, details, created_at }
→ Initial event: data: { type: "connected" }
```

#### Consequences

- SSE endpoint keeps connections open — `emitter.setMaxListeners(50)` allows up to 50 concurrent viewers.
- All log keys are snake_case at the API boundary (consistent with existing convention).
- Frontend can filter by category (`pipeline`, `signal`, `trade`, `llm`, etc.) and level (`reasoning`, `trade`, `error`, etc.) to show different views.

---

### Activity Log UI Pattern (2026-04-15)

**Author:** Ellie (Frontend Dev)  
**Status:** Implemented

#### Decision

Activity Log uses a dual-data strategy: initial REST fetch (`GET /api/logs?limit=200`) merged with SSE stream (`/api/logs/stream`), deduplicated by `id`. This gives instant history on page load plus real-time updates.

#### Key Choices

1. **SSE over WebSocket** — Server-Sent Events is simpler, auto-reconnects natively, and fits our one-way log stream use case.

2. **500-entry client buffer** — SSE hook caps at 500 entries in memory to prevent unbounded growth during long sessions. Older entries remain available via REST pagination.

3. **10-second polling fallback** — `useActivityLogs` hook polls every 10s as fallback when SSE is unavailable or disconnected.

4. **Reasoning level highlighted purple** — LLM reasoning entries get `#a855f7` purple styling to stand out from operational logs.

#### Consequences

- Backend must return `id` field on every log entry for deduplication to work
- SSE endpoint must send JSON objects with at minimum: `id`, `level`, `category`, `message`, `created_at`
- The `details` field is optional; when present, clicking a row expands formatted JSON

---

### Discovery Page UI Conventions (2026-04-14)

**Author:** Ellie (Frontend Dev)  
**Status:** Implemented

#### Key Design Decisions

1. **Market color scheme standardized:** US=blue (#58a6ff), EU=green (#3fb950), ASIA=orange (#f0883e). Used in badges and table rows.

2. **Dual-case field handling:** The new hooks accept both `snake_case` and `camelCase` response fields (e.g., `last_analysis_run` OR `lastAnalysisRun`).

3. **Mutation invalidation pattern:** Discovery/Analysis mutations invalidate `['watchlist']`, `['system-status']`, and `['analysis']` query caches.

4. **Watchlist refresh at 60s (not 30s):** Watchlist data changes less frequently than portfolio/trades, so it polls at 60s to reduce backend load.

5. **Action button color:** `#00d4aa` used for primary action buttons per task spec. Distinct from `var(--accent)` (#58a6ff) used for links/navigation.

#### Impact

- Nav now has 5 items — Layout.tsx NAV_ITEMS array is the source of truth
- 5 new API endpoints consumed — `/api/watchlist`, `/api/status`, `POST /api/discover`, `POST /api/analyze/run`, `DELETE /api/stocks/:id`

---

### Stock Detail Modal Architecture (2026-04-15)

**Author:** Ellie (Frontend Dev)  
**Status:** Implemented

#### Decision

Built a full-screen stock detail modal (`StockDetailModal.tsx`) as a shared component importable from any page. Clicking any stock symbol in the app opens it.

#### Key Choices

1. **Single shared component, per-page state** — Each page manages its own `selectedStock` state rather than a global context.

2. **API: `GET /api/stocks/:symbolOrId/detail`** — Single endpoint returns everything (stock info, charts per timeframe, indicator series, fundamentals, technicals, analysis, trades, position).

3. **Indicator data merged at render time** — Chart data and indicator series arrive as separate objects from the API. We merge them in a `useMemo` keyed to the active timeframe.

4. **RSI and MACD as conditional sub-charts** — Rather than overlaying on the price chart (different Y scales), RSI and MACD render as separate `<LineChart>` / `<ComposedChart>` components below volume, synced via Recharts `syncId`.

5. **60-second staleTime** — Stock detail data refreshes less aggressively than dashboard hooks (30s) since it's an on-demand drill-down.

#### Consequences

- The modal expects snake_case keys from the API (`indicator_series`, `latest_analysis`, `recent_trades`, etc.).
- No URL state for the modal. Could add later with a query param if needed.

---

### API responses use snake_case at the boundary (2026-04-13)

**Author:** Muldoon (Backend)  
**Status:** Implemented

#### Context

The React frontend expects snake_case property names (e.g. `total_value`, `cash_balance`), but the server's internal TypeScript services use camelCase (e.g. `totalValue`, `cashBalance`). The API was leaking camelCase to the client, causing `undefined.toFixed()` crashes.

#### Decision

- **Internal services stay camelCase** — standard TypeScript convention.
- **Route handlers convert to snake_case** at the API boundary before sending JSON responses.
- This conversion is explicit (manual mapping), not automatic (no middleware). This keeps it visible and predictable.

#### Affected Endpoints

- `GET /api/portfolio` — portfolio summary in snake_case
- `GET /api/portfolio/positions` — new endpoint, positions in snake_case
- `GET /api/dashboard` — portfolio block in snake_case
- `GET /api/status` — api keys: `yahoo_finance`, `google_trends`

#### Team Impact

- **Ellie (Frontend):** All API responses now match what the hooks expect.
- **Wu (QA):** API test assertions may need updating if they check for camelCase keys.

---

### Real API Integration Architecture (2026-04-13)

**Author:** Muldoon (Backend Dev)  
**Status:** Implemented

#### Context

APEX was running on mock/stub data for sentiment, news, search interest, and valuation fundamentals. Stocks had to be manually added. The agent needed to build its own stock universe and use real free API data.

#### Decision

Built a three-layer data fetching architecture with graceful degradation:

1. **Yahoo Finance v10 quoteSummary** — Real fundamentals (P/E, P/B, EPS, market cap, margins). No API key required. 4-hour cache.
2. **Finnhub** — Real company news with keyword-based sentiment scoring. Free tier (60 calls/min). 2-hour cache. Optional — works without API key.
3. **google-trends-api** — Real search interest data. No key needed. 6-hour cache. Flaky API — returns neutral on failure.

Stock discovery via Yahoo Finance screener endpoints, seeded with 60+ global stocks across 3 regions.

#### Key Principles

- **Never throw**: All API wrappers return empty/null on failure. The pipeline continues.
- **Cache aggressively**: Fundamentals (4h), news (2h), trends (6h) to respect rate limits.
- **Each API call is independent**: Wrapped in separate try/catch in the scheduler. One failing API doesn't block others.
- **Malcolm's signals are untouched**: Data layer provides enriched MarketData; signal analysis remains Malcolm's domain.

#### Trade-offs

- Yahoo Finance unofficial API could break — but it's the most complete free option.
- Keyword sentiment is basic compared to NLP — acceptable for v1, can be upgraded later.
- Google Trends is unreliable — 6-hour cache and neutral fallback mitigate this.

#### Impact

- Malcolm's signal analyzers now receive real PE ratios, news articles, and search trends.
- Stock universe auto-seeds on startup (60+ stocks) and discovers new ones weekly.
- System degrades gracefully — worst case falls back to price-only analysis.

---

### Stock Detail API Endpoint (2026-04-14)

**Author:** Muldoon (Backend Dev)  
**Status:** Implemented

#### What

New endpoint `GET /api/stocks/:symbolOrId/detail` that returns all data needed for a rich stock detail popup in a single request.

#### Key Design Choices

1. **Single-request aggregation** — Frontend makes one call, backend fans out to 8 parallel data fetches (quote + fundamentals + 6 chart timeframes).

2. **Technical indicators computed server-side** — Pure functions in `technicalIndicators.ts`. Both point-in-time values (latest SMA/EMA/RSI/MACD/Bollinger/ATR) and full series arrays for chart overlays.

3. **Chart interval caching** — Intraday data (5m, 60m) cached 2 minutes. Daily data cached 60 minutes. Weekly data cached 120 minutes.

4. **Extended fundamentals** — Adds beta, forward PE, price-to-sales, debt-to-equity, ROE, and FCF.

5. **Accepts ID or symbol** — Param is parsed as number first; falls back to symbol lookup.

#### Files Changed

- `server/src/services/technicalIndicators.ts` (new)
- `server/src/services/marketData.ts` (added `fetchChartData`, `fetchExtendedFundamentals`)
- `server/src/routes/api.ts` (added `/stocks/:symbolOrId/detail`)

#### For Ellie (Frontend)

The endpoint is ready to consume. Response shape matches the agreed spec exactly with all snake_case keys. Chart arrays contain `{ date, open, high, low, close, volume }` objects. Indicator series contain `{ date, value }` pairs aligned with the 3M chart data points.

---

### Signal Pipeline: Real Data Migration (2026-04-14)

**Author:** Malcolm (Data Engineer)  
**Status:** Implemented

#### Decision

Rewrote all 4 signal analyzers to consume real market data instead of mock/stub functions. Signals now depend entirely on the `MarketData` interface — no direct API imports.

#### Changes

**1. MarketData Interface Expanded**
Added 8 new optional fields: `eps`, `marketCap`, `week52High/Low`, `revenueGrowth`, `profitMargin`, `newsArticles[]`, `searchTrend`. All backward-compatible (optional).

**2. Valuation Signal — Multi-Factor Real Data**
- Real P/E, P/B, dividend yield from Yahoo Fundamentals
- Market cap tier adjustment: mega-caps tolerate higher P/E before being "overvalued"
- 52-week position scoring: stocks near 52w low with decent fundamentals = potential value
- Revenue growth and profit margin as quality signals
- Confidence tiered by data availability (3 core metrics = high, 0 = neutral fallback)

**3. Sentiment Signal — Real Finnhub News**
- All mock functions removed. Consumes `newsArticles` with pre-scored sentiment
- Recency-weighted averaging (24-hour half-life — yesterday's news counts half as much)
- Consensus measurement: 70%+ agreement amplifies signal, mixed sentiment → lower confidence

**4. Search Interest Signal — Real Google Trends**
- All mock functions removed. Consumes `searchTrend` from Google Trends API
- Contrarian element: very high interest (>80) dampens bullish score (everyone already in)
- High + falling = peak passed (extra bearish)

**5. Trend Signal — Minor Improvement**
- Partial data handling: SMA50 alone now contributes meaningful signal

#### Key Design Principle: Graceful Degradation

Every signal returns `{ score: 50, confidence: 0.1, direction: 'neutral' }` when data is unavailable.

#### Consequences

- Signals now depend on Muldoon's API wrappers to populate MarketData correctly
- Social sentiment is approximated from news data — real Reddit/StockTwits API would improve this
- Sector averages are static defaults; could be dynamically fetched in future
- Wu's existing tests may need updates to account for new breakdown fields

---

### Verbose Logging Levels (1-5) (2026-04-14)

**Author:** Muldoon (Backend Dev)  
**Status:** Implemented  
**Requested by:** Jan G.

#### Decision

Activity logging now supports verbosity levels 1-5:

| Level | Label | What's logged |
|-------|-------|---------------|
| 1 | Critical | Errors, executed trades |
| 2 | Important | Pipeline start/complete, discovery, snapshots, scheduler lifecycle |
| 3 | Normal | Signal summaries, trade decisions (default) |
| 4 | Detailed | Per-signal scores, LLM prompt/response summaries, composite breakdowns |
| 5 | Debug | Full LLM prompts/completions, API call timings, raw market data |

#### API Contract

- `GET /api/logs?max_verbosity=3` — returns logs where verbosity ≤ 3
- `GET /api/logs/stream?max_verbosity=3` — SSE stream filtered the same way
- Default `max_verbosity` is 5 (show everything)
- Each log entry now includes a `verbosity` integer field

#### Impact on Frontend

Ellie: The `/api/logs` and `/api/logs/stream` endpoints now return a `verbosity` field on each log entry. The Activity Log page needs a verbosity selector (1-5 slider or dropdown) that passes `max_verbosity` as a query param to both endpoints. Existing behaviour is unchanged at default (level 5 = show all).

#### DB Migration

Handled automatically — existing `activity_log` rows get `verbosity = 3` (the default). No manual migration needed.

---

### StockDetailModal API Field Mapping (2026-04-16)

**Author:** Ellie (Frontend Dev)  
**Status:** Applied

#### Context
StockDetailModal had three bugs where frontend field access didn't match the server response shape.

#### Decisions

1. **Chart timeframe keys are UPPERCASE** — The `Timeframe` type (`'1D' | '1W'` etc.) matches server keys directly. No mapping layer needed. Removed `TIMEFRAME_KEYS`.

2. **Live price data lives in `detail.quote`, not `detail.stock`** — The `stock` object has DB metadata only (symbol, name, market, sector). The `quote` object has live market data (price, change, change_pct, volume, market_cap, pe, exchange, currency, previous_close). All price displays must use `quote.*`.

3. **Indicator series is top-level, 3M only** — Server returns `detail.indicator_series` as a flat object of indicator arrays (not nested per-timeframe). These correspond to the 3M chart data. Indicator overlays should only merge when `timeframe === '3M'`.

4. **Trade confidence field is `confidence`, not `confidence_level`** — Server returns `confidence` on trade objects. Added fallback for both field names.

#### Impact
All team members writing UI that consumes `/api/stocks/:id/detail` should reference this mapping.

---

### Verbosity Selector UI (2026-04-15)

**Author:** Ellie (Frontend Dev)  
**Status:** Implemented

#### Decision

Added verbosity selector (1-5 segmented control) to ActivityLog page. Wired `max_verbosity` query parameter to API client and SSE stream hook.

#### Key Choices

1. **Segmented control** — 5 buttons (1–5) for quick verbosity selection, persisted to component state
2. **API integration** — `useLogStream.ts` hook passes `max_verbosity` to both REST (`GET /api/logs?max_verbosity=...`) and SSE (`/api/logs/stream?max_verbosity=...`) calls
3. **Default: 3 (Normal)** — Shows typical operational logs; users can increase to 4–5 for debugging or decrease to 1–2 for critical-only view

#### Files Updated

- `ActivityLog.tsx` — added segmented control UI
- `useLogStream.ts` — threaded `max_verbosity` parameter
- `client.ts` — API client forwards parameter
- `useApi.ts` — hook integration
- `reasoningEngine.ts` — added `max_verbosity` to reasoning log calls

---

### Alpha Vantage MCP Integration (Planned) (2026-04-15)

**Author:** Jan G. (via Coordinator)  
**Status:** Pending  
**Decision:** Planned Future Work

#### What
User suggested adding Alpha Vantage MCP server (https://mcp.alphavantage.co/) to enhance the reasoning engine's stock analysis. This provides real-time/historical stock data, technical indicators, and company fundamentals via MCP protocol.

#### Why
Would significantly improve signal quality for the stock-picking agent. Free API key available. Can be used as an additional data source alongside Yahoo Finance and Finnhub.

#### Status & Next Steps
Needs API key from user. Integration approach: add as MCP server config + wire into reasoning engine as an additional signal source.

---

## Governance

- All meaningful changes require team consensus
- Document architectural decisions here
- Keep history focused on work, decisions focused on direction

---

# Decision: Client-Side Countdown for Next Scheduled Run

**Author:** Ellie (Frontend Dev)
**Date:** 2026-04-16
**Status:** Implemented

## Context
The Discovery page needed a live countdown to the next analysis run. The backend does not expose a `next_scheduled_run` field.

## Decision
Calculate the next run time **client-side** as `last_analysis_run + 4 hours` (matching the `0 */4 * * *` cron). A `useCountdown` hook ticks every second and displays `HH:MM:SS`.

## Trade-offs
- **Pro:** No backend change required; works immediately.
- **Pro:** Self-corrects on every status refetch (30s interval updates `last_analysis_run`).
- **Con:** If the cron schedule changes server-side, the frontend hardcodes 4 hours. Muldoon could later add `next_scheduled_run` to the status endpoint to make this dynamic.
- **Con:** Slight drift possible if the analysis run doesn't start exactly on cron tick.

## Team Impact
- **Muldoon:** If you add `next_scheduled_run` to `/api/status`, ping me and I'll swap out the client-side calc for the server value.
- **Malcolm:** No impact on analysis logic.

---

# Decision: Alpha Vantage API Integration

**Author:** Muldoon (Backend Dev)
**Date:** 2025-07-17
**Status:** Implemented

## What
Added Alpha Vantage REST API as a supplementary data source for company fundamentals (OVERVIEW endpoint). Enriches MarketData with forward P/E, PEG ratio, analyst target price, beta, book value, EV multiples, and quarterly growth metrics.

## Key Design Choices

1. **Supplementary, never required** — If AV fails or is rate-limited, the pipeline continues with Yahoo-only data. No code path depends on AV being available.

2. **Aggressive caching (24h)** — Company fundamentals are slow-changing. Cached in existing `market_data_cache` table with `av:overview:` prefix. This keeps free-tier usage well within the 25 calls/day limit.

3. **In-memory rate limiter** — Tracks per-minute (5/min) and daily (25/day) usage. Logs warnings when approaching daily limit. Resets daily count at midnight.

4. **ENV var:** `ALPHA_VANTAGE_MCP_API_KEY` — same key name the user configured in `.env`.

## Files Changed
- **Created:** `server/src/services/alphaVantage.ts`
- **Modified:** `server/src/services/signals/index.ts` (MarketData interface)
- **Modified:** `server/src/services/scheduler.ts` (pipeline data-fetch)
- **Modified:** `server/src/services/llm/reasoningEngine.ts` (LLM prompt)
- **Modified:** `server/src/routes/api.ts` (status endpoint)

## Impact on Other Agents
- **Malcolm (Signals):** MarketData interface now has 10 new optional fields. Signal analyzers can optionally use them but don't need to — all are `?` optional.
- **Ellie (Frontend):** `/api/status` now includes `alpha_vantage` in the apis object. No UI changes required unless she wants to display it.
- **Wu (Tests):** New service has no tests yet. May want to add unit tests for the rate limiter and cache behavior.

---

# Decision: ETF-Specific Signal Analysis Architecture

**Author:** Malcolm (Data Engineer)  
**Date:** 2026-04-14  
**Status:** Implemented  
**Requested by:** Jan G.

## Context

The original signal pipeline was designed for individual stocks with weights optimized for company-level analysis:
- Valuation (P/E, P/B) 35%
- Price Trend 25%
- Sentiment 20%
- Search Interest 20%

This approach doesn't work well for ETFs because:
1. ETF P/E ratios are less meaningful than for individual companies
2. ETFs are driven by macro trends, not company-specific events
3. Sector composition and rotation matter more than individual fundamentals
4. Investment horizon is typically longer (weeks/months vs days)
5. Geopolitical and economic trends have outsized impact

## Decision

Created a separate ETF analysis pipeline with fundamentally different signal weights and logic:

---

## Decision: Dynamic Signal Weight Redistribution (2026-04-14)

**Date:** 2026-04-14  
**Author:** Malcolm (Data Engineer)  
**Status:** Implemented  
**Related Files:**
- `server/src/services/apis/googleTrends.ts`
- `server/src/services/signals/searchInterestSignal.ts`
- `server/src/services/signals/index.ts`

### Context: Google Trends Signal Reliability Issue

Google Trends signal was contributing meaningless neutral scores (50) to analysis when:
- API rate limits hit (very common after 7+ rapid requests)
- Insufficient data for a stock symbol
- Network/parse errors

This injected neutral 50s into composite scores even though the signal had effectively failed, diluting the value of working signals (valuation, trend, sentiment).

### Decision: Implement Dynamic Weight Redistribution for Failed Signals

**Changes Made:**

1. **Signals with confidence < 0.05 are now EXCLUDED** from composite score calculation
2. **Their weights are REDISTRIBUTED PROPORTIONALLY** to remaining valid signals
3. This applies to both stock and ETF analysis pipelines

### Example

Default stock weights:
- Valuation: 35%
- Trend: 25%
- Sentiment: 20%
- Google Trends: 20%

When Google Trends fails (confidence=0.0):
- Valuation: 35% / 0.80 = **43.75%**
- Trend: 25% / 0.80 = **31.25%**
- Sentiment: 20% / 0.80 = **25.0%**
- Google Trends: **excluded**

### Rationale

**Rejected alternatives:**
- Keep scoring failed signals as 50: Dilutes real data with noise
- Default confidence to 0.1 instead of 0.0: Still contributes to composite, just weakly
- Remove Google Trends entirely: Loses valuable signal when it DOES work (low search interest IS meaningful)

**Why this works:**
- Preserves signal value when data is available (low interest = bearish lean)
- Eliminates contamination when data fails
- Generalizes to any future signal source failures
- Learning engine can still adjust weights for present signals

### Impact

- Composite scores now based only on valid, confident signals
- When Google Trends works, low interest (0-20) scores appropriately
- When it fails, analysis doesn't suffer from injected neutrality
- Future signal additions benefit from same graceful degradation

### Team Notes

This pattern should be used for all future signal integrations. When adding a new signal source:
1. Return confidence=0.0 when data is unavailable/unreliable
2. The aggregator will automatically exclude and redistribute weights
3. Never inject neutral 50s as a "safe default" — exclusion is safer

---

## Decision: Reactive News Monitor Design (2026-04-14)

**Date:** 2026-04-14  
**Author:** Muldoon (Backend Dev)  
**Status:** Implemented  
**Related Files:**
- `server/src/services/reactiveNewsMonitor.ts` (new)
- `server/src/services/scheduler.ts`
- `server/src/services/llm/provider.ts`
- `server/src/services/tradingEngine.ts`
- `server/src/routes/api.ts`
- `server/src/db/schema.ts`

### Context: Event-Driven Trading Opportunity

User wanted the agent to react to breaking news IMMEDIATELY rather than waiting for the next 4-hour analysis cycle. Example: if there's a change in the Iran situation, the agent should instantly analyze and trade affected stocks (oil, defense, airlines, etc.). The existing event-driven discovery only DISCOVERED stocks — it didn't trigger immediate trades.

### Decision: Build Reactive News Monitoring System

Polls Finnhub general market news every 30 minutes, uses LLM to classify impact, and triggers targeted analysis + trading on CRITICAL/HIGH events.

### Key Design Decisions

#### 1. Polling Frequency: Every 30 Minutes
- **Rationale:** Balances timeliness with API rate limits. More frequent polling would hit Finnhub limits quickly.
- **Cron:** `*/30 9-21 * * 1-5` — every 30 minutes during market hours (9 AM - 9 PM UTC, weekdays).
- **Alternative Considered:** Real-time webhooks — not available on Finnhub free tier.

#### 2. LLM-Based Impact Classification
- **Why:** Keyword matching would miss nuanced events. LLM can understand context (e.g., "Iran tensions escalate" → oil price impact).
- **Impact Levels:** 
  - CRITICAL (war, sanctions, major policy) → immediate action
  - HIGH (earnings surprises, major deals) → quick analysis
  - MEDIUM/LOW → skip, let normal cycle handle
- **Output:** JSON with buy candidates, sell candidates, and portfolio risk assessment.

#### 3. Targeted Analysis (Not Full Universe)
- **Why:** Running full 100+ stock analysis every 30 minutes would be wasteful and expensive (LLM tokens, API calls).
- **Approach:** LLM identifies 5-10 specific stocks impacted by the event, then we analyze ONLY those stocks.
- **Example:** "Iran tensions" → analyze XOM, CVX, COP (beneficiaries), TSLA (at risk).

---

## 2026-04-14T2032: User Directive — ETF Analysis Strategy

**Author:** Jan G. (via Copilot)  
**Status:** Accepted  

### Decision: Differentiate ETF Analysis from Stock Analysis

ETFs require a fundamentally different analysis strategy than stocks. The agent must NOT treat them the same.

**Key Differences:**
- **Investment Horizon:** Longer-term (avoid day-trading volatility)
- **Analysis Weight:** Heavier emphasis on macro/geopolitics, sector composition, long-term trends
- **Data Sources:** 
  - Longer-term Google Trends (weeks/months, not days)
  - News impact on underlying holdings, not the ETF ticker itself
  - Sector composition changes and rebalancing events
- **Exit Strategy:** Lower sensitivity to short-term confidence drops; focus on macro thesis breaks

**Team Impact:**
- **Malcolm:** Update TradingEngine thresholds for ETF vs stock exit rules
- **Signal Collector:** Adjust macro trends and news interpretation for ETF holdings
- **Analysis:** Separate scoring models for stock vs ETF recommendations

---

## 2026-04-17: Portfolio Page Sell + Strategy UI

**Author:** Ellie (Frontend) + Muldoon (Backend)  
**Date:** 2026-04-17  
**Status:** Implemented  

### Context

Jan requested four Portfolio page improvements:
1. Fix stock name field (`stock_name` → `name`)
2. Add sell modal with manual trade capability
3. Display strategy and stop-loss status
4. Auto-refresh prices on page load

### Decisions

1. **Sell Modal Uses `POST /api/portfolio/sell`**
   - Body: `{ symbol, quantity, price }`
   - Implementation: Muldoon uses `executeTrade()` with confidence 1.0, signal snapshot `{ manual: true, user_initiated: true }`
   - Frontend invalidates: `positions`, `dashboard`, `portfolio-history`, `trades` queries

2. **Strategy Object on Each Position**
   - Fields: `asset_type`, `stop_loss_pct`, `stop_loss_price`, `min_holding_days`, strategy note
   - Ellie: Columns render nothing if `strategy` undefined (safe backward compat)
   - Muldoon: Stock vs ETF asset-specific data from tradingEngine

3. **Price Refresh Endpoint: `POST /api/portfolio/refresh-prices`**
   - Exposes existing `refreshPositionPrices()` via API
   - Fires once on Portfolio mount (silent failure, background enhancement)

4. **Stop-Loss Status Thresholds** (Frontend Display)
   - **Safe:** P&L > 0%
   - **Watch:** 0% to 50% of stop-loss price
   - **Danger:** 50% to stop-loss price
   - **TRIGGERED:** At or past stop-loss
   - Note: Actual sell trigger logic lives in Malcolm's strategy engine

### Implementation

**Backend (Muldoon):**
- `POST /api/portfolio/sell` in server/src/routes/api.ts
- `POST /api/portfolio/refresh-prices` in server/src/routes/api.ts
- Enhanced `GET /portfolio/positions` returns `strategy` object
- Exported `STOCK_THRESHOLDS`, `ETF_THRESHOLDS`, `getThresholds()`, `AssetThresholds` from tradingEngine.ts

**Frontend (Ellie):**
- Fixed `stock_name` → `name` mapping in client/src/pages/Portfolio.tsx and client/src/api/client.ts
- Sell modal with validation in client/src/pages/Portfolio.tsx and client/src/hooks/useApi.ts
- Strategy + stop-loss columns render thresholds and status
- Auto price refresh on Portfolio mount

### Team Impact
- **Muldoon:** Backend ready for frontend consumption
- **Ellie:** API contracts and endpoints ready to integrate
- **Wu:** New endpoints need test coverage
- **Malcolm:** No changes — thresholds are read-only exports
- **Jan:** Portfolio page now supports manual sells and strategy visibility

#### 4. Reuse Existing Pipeline (No Duplication)
- **Why:** The scheduled analysis pipeline is battle-tested (market data → signals → confidence → trading). Don't reinvent the wheel.
- **Implementation:** Reactive monitor is a thin orchestration layer that calls `analyzeStock()`, `shouldBuy()`, `shouldSell()`, and `executeTrade()` — the same functions used by the 4-hour cycle.

#### 5. Tagging with "REACTIVE:" Prefix
- **Why:** Clear attribution to news events vs. scheduled analysis. Enables learning engine to evaluate reactive trades separately.
- **Format:** `REACTIVE: Oil prices surge on Iran tensions. Valuation strong, momentum bullish.`

#### 6. Database Tracking (reactive_events Table)
- **Why:** Historical record of all events detected, even if no trades executed. Useful for tuning and debugging.
- **Schema:** impact level, event summary, news headlines (JSON), buy/sell candidates (JSON), trades executed, timestamps.

#### 7. Graceful Degradation
- **Why:** Reactive monitor is supplementary — scheduled analysis is the core pipeline. If reactive fails (no API key, LLM unavailable, rate limits), the agent continues functioning.
- **Implementation:** All errors logged as warnings, execution continues.

### Integration Points

- **Scheduler:** Added to `scheduler.ts` as 5th cron task alongside analysis, snapshots, learning, discovery.
- **API Endpoints:** `POST /api/reactive/trigger` (manual testing), `GET /api/reactive/history` (view past events).
- **Activity Logging:** All events logged at verbosity 2-3 for monitoring.

### Trade-Offs

- **Latency:** 30-minute polling means we're not INSTANT (could be 0-30 min delay after news breaks). Acceptable given API limits and focus on high-impact events.
- **LLM Cost:** Every 30-minute poll sends ~30 headlines to LLM (~500 tokens). At gpt-5.4-mini prices, this is negligible.
- **False Positives:** LLM might flag events that don't materialize. Confidence threshold (0.55) filters out weak signals.

### Future Improvements (Out of Scope)

- **Real-time webhooks:** If Finnhub offers webhooks, switch from polling to push notifications.
- **Sentiment threshold:** Only trigger if aggregate news sentiment crosses a threshold (e.g., 3+ negative articles on same topic).
- **Multi-source news:** Add Bloomberg, Reuters, Twitter sentiment for broader coverage.

### Team Impact

- **Malcolm (Signals):** No changes needed — reactive monitor reuses existing signal analyzers.
- **Ellie (Frontend):** Can add "Reactive Events" section to dashboard showing recent high-impact events and trades executed.
- **Wu (Testing):** May want to add unit tests for LLM prompt parsing and event detection logic.
- **Grant (Architecture):** Reactive monitor follows established patterns (graceful degradation, activity logging, snake_case API, etc.).

### ETF Signal Weights
| Signal | Weight | Focus |
|--------|--------|-------|
| Macro Trend | 30% | Interest rates, inflation, trade policy, geopolitical events |
| Sector Momentum | 25% | Price trend analysis, sector rotation detection |
| Market Sentiment | 20% | Broad market mood from news (vs company-specific) |
| Search Interest | 15% | Sustained interest patterns (vs daily spikes) |
| Valuation | 10% | Basic P/E and yield (lower weight) |

### Implementation Details

**1. Signal Modules (`server/src/services/signals/etfSignals.ts`)**
- **Macro Trend:** Keyword analysis on news for macro themes + Finnhub sentiment. 7-day half-life (vs 24hr for stocks).
- **Sector Momentum:** 20-day vs 60-day return comparison, momentum acceleration detection. Future: sector benchmark comparison.
- **Market Sentiment:** 3-day half-life news sentiment with consensus measurement. Broader focus than company-specific.
- **Search Interest:** Less contrarian penalty for high sustained interest (normal for popular ETFs).
- **Valuation:** P/E vs market average (20) and dividend yield. Confidence capped at 0.7 (vs 0.85 for stocks).

**2. Signal Routing (`server/src/services/signals/index.ts`)**
- Added `analyzeAsset(stock, marketData)` dispatcher
- Routes to `analyzeETF()` or `analyzeStock()` based on `stock.assetType`
- Both return same `AggregateSignalResult` interface for pipeline consistency

**3. LLM Reasoning (`server/src/services/llm/reasoningEngine.ts`)**
- Created `SYSTEM_PROMPT_ETF` emphasizing:
  - Macro-economic outlook and geopolitical context
  - Sector rotation and momentum
  - Longer investment horizon
  - ETF composition and concentration risk
- `analyzeWithReasoning()` now accepts `assetType` parameter
- Routes to ETF or stock prompt automatically

**4. Pipeline Integration (`server/src/services/scheduler.ts`)**
- Uses `analyzeAsset()` dispatcher — automatic routing based on `assetType`
- LLM reasoning receives correct asset type
- No code changes needed for future ETF additions

## Rationale

**Why separate pipelines instead of unified?**
- ETFs and stocks are fundamentally different asset types with different drivers
- Attempting to unify would dilute signal quality for both
- Separate pipelines allow each to evolve independently
- Learning engine can tune weights separately per asset type

**Why these specific weights?**
- Macro Trend (30%): ETFs are macro bets — interest rates, inflation, geopolitical events drive returns
- Sector Momentum (25%): Sector rotation is key — outperformance comes from being in the right sector at the right time
- Market Sentiment (20%): Broad market mood matters more than individual company news
- Search Interest (15%): Lower weight than stocks — sustained interest is normal for popular ETFs
- Valuation (10%): ETF P/E is aggregate of holdings, less actionable than stock P/E

**Why longer time horizons?**
- ETFs are typically held longer than individual stocks
- Macro trends play out over weeks/months, not days
- Reduces noise from daily volatility
- News sentiment uses 3-7 day half-life vs 24hr for stocks

## Consequences

**Benefits:**
- ETFs get analysis optimized for their characteristics
- Better signal quality for both stocks and ETFs
- Explicit separation makes code easier to understand and maintain
- Future: can add more asset types (crypto, commodities) with same pattern

**Trade-offs:**
- More code to maintain (2 pipelines vs 1)
- Learning engine needs to track weights separately per asset type
- Team needs to understand when to use each pipeline

**Migration:**
- Existing stocks unaffected — continue using stock pipeline
- New ETFs automatically routed to ETF pipeline via `assetType` field
- No database schema changes needed

## Validation

- Build succeeds with no TypeScript errors
- All 82 existing tests pass (signal aggregation, trading engine, API)
- Graceful degradation: missing data → neutral score, low confidence
- LLM prompting tested with both asset types

## Future Enhancements

1. **Sector Benchmark Comparison:** Compare ETF momentum vs sector index (e.g., XLF vs financials index)
2. **Correlation Analysis:** Measure ETF correlation with market indices (SPY, QQQ) for diversification scoring
3. **Holdings Analysis:** Parse ETF top holdings and weight signals by concentration
4. **Macro Indicator Integration:** Direct macro data feeds (Fed rate decisions, GDP, CPI) vs news proxy
5. **Geographic Risk Scoring:** For international ETFs, add country/region risk analysis

## Notes

- All signals use same 0-100 score range and SignalResult interface
- DB storage still uses -1..+1 compositeScore: `(score - 50) / 50`
- Custom weights from learning engine work for both stocks and ETFs
- Scheduler automatically routes based on `stock.assetType` field

---

# Decision: ETF-Specific Analysis Pipeline Backend Wiring

**Author:** Muldoon (Backend Dev)  
**Date:** 2026-04-16  
**Status:** Implemented  
**Requested by:** Jan G.

## Context
The analysis pipeline previously treated all assets (stocks and ETFs) the same way, using stock-specific signals. Malcolm is creating ETF-specific analysis logic in `etfSignals.ts` that handles ETF fundamentals differently. The backend needs to route assets to the appropriate analyzer based on `asset_type`.

## Changes

### 1. Scheduler Analysis Routing (`scheduler.ts`)
- **Added dynamic routing**: When analyzing an asset, check `stock.asset_type` (from DB column)
- **ETF path**: If `asset_type === 'etf'` AND `analyzeETF` is available, call the ETF analyzer
- **Stock path**: Otherwise, use the existing `analyzeStock()` analyzer
- **Graceful degradation**: If ETF signals aren't ready yet, fall back to stock analysis with a warning log
- **Logging**: Added verbose activity logging to show which pipeline was selected: `"[Scheduler] ${symbol}: Using ETF analysis pipeline"` vs stock pipeline

### 2. Reasoning Engine Integration (`reasoningEngine.ts`)
- **New parameter**: `analyzeWithReasoning()` now accepts `assetType: string = 'stock'` (6th parameter)
- **Prompt context**: LLM prompt now displays "ETF: SPY" vs "Stock: AAPL" based on asset type
- **ETF-aware prompts**: Malcolm is updating the LLM system prompt to handle ETF-specific reasoning

### 3. API Type Filtering (`api.ts`)
- **Watchlist filtering**: `GET /api/watchlist?type=stock` or `?type=etf` now supported
- **Query parameter**: Optional `type` param filters results by `asset_type` column
- **WHERE clause**: Added `AND s.asset_type = ?` when type is provided
- **Response**: Already includes `asset_type` column from DB (no schema changes needed)

### 4. ETF Signals Import (Stub)
- **Dynamic import**: Try-catch wrapper attempts to load `./signals/etfSignals.ts`
- **Fallback**: If Malcolm hasn't created the file yet, `analyzeETF` is `null` and scheduler falls back
- **Function signature**: Malcolm's `analyzeETF(marketData: MarketData): Promise<AggregateSignalResult>` matches `analyzeStock` interface

## Key Design Decisions

### Asset Type Propagation
- Asset type flows from DB → scheduler → analyzer → reasoning engine → logs
- No hardcoded assumptions — all asset-specific logic gates on runtime checks

### Backward Compatibility
- Stock analysis continues unchanged
- ETFs can use stock analysis until Malcolm's ETF signals are ready
- No breaking changes to existing API contracts or DB schema

### Logging Verbosity
- Asset type logged at verbosity level 3 (normal) for pipeline decision visibility
- ETF fallback warning at verbosity level 3 for operator awareness
- Full signal breakdown already at level 4/5 (unchanged)

## Files Modified
1. `server/src/services/scheduler.ts` — routing logic, ETF import stub, asset_type parameter flow
2. `server/src/services/llm/reasoningEngine.ts` — added assetType parameter, updated prompts
3. `server/src/routes/api.ts` — added type filtering to watchlist endpoint

## Testing Notes
- TypeScript compilation: ✅ Clean (`tsc --noEmit`)
- Backward compatibility: Stock analysis unchanged
- ETF routing: Will activate when Malcolm creates `etfSignals.ts`
- API filtering: Can test with `curl http://localhost:3001/api/watchlist?type=etf`

## Next Steps
1. Malcolm creates `server/src/services/signals/etfSignals.ts` with `analyzeETF()` function
2. Malcolm updates LLM system prompt in `reasoningEngine.ts` with ETF-specific guidance
3. Ellie can add "Stock" / "ETF" filter toggle to the Analysis page
4. Wu may want integration tests for ETF routing logic

## Team Impact
- **Malcolm**: Can now create ETF signals independently without touching scheduler
- **Ellie**: API supports type filtering for frontend asset type toggles
- **Grant**: Architecture supports multi-asset-type expansion (bonds, commodities, etc.)

---

# Decision: Discovery Page ETF/Stock Separation

**Date:** 2026-04-17  
**Author:** Ellie (Frontend Dev)  
**Status:** Implemented  
**Scope:** Discovery page UX/UI

## Context

The Discovery page was showing all assets (stocks + ETFs) in a single unified table. While functional, this made it difficult to distinguish ETFs from stocks at a glance, especially as the watchlist grows.

## Decision

Implemented a **tab-based layout** to separate stocks and ETFs into distinct views:

### What We Built

1. **Tab Switcher:**
   - Two tabs: "📈 Stocks (N)" and "📊 ETFs (N)" with live counts
   - Active tab gets cyan bottom border + tertiary background
   - Smooth hover transitions for inactive tabs
   - Tabs positioned at top of watchlist card, above the table

2. **Client-Side Filtering:**
   - Filter by `asset_type` field (already in DB, returned by `/api/watchlist`)
   - `stocks = watchlist.filter(s => s.asset_type !== 'etf')`
   - `etfs = watchlist.filter(s => s.asset_type === 'etf')`
   - No backend changes required

3. **ETF Table Enhancements:**
   - Added "Type" column showing orange "ETF" badge
   - Same columns as stock table (Price, P/E, P/B, 52w High/Low, etc.)
   - P/E and P/B less important for ETFs but kept for consistency

4. **Add Stock Form Integration:**
   - Asset type selector syncs with active tab via `useEffect`
   - On Stocks tab → defaults to "stock"
   - On ETFs tab → defaults to "etf"
   - User can manually override if needed

5. **Recently Discovered Section:**
   - Added "Type" badge column (cyan for stocks, orange for ETFs)
   - Shows all recent discoveries regardless of active tab

### Why This Approach

**Considered Alternatives:**

- **Option A: Two separate tables side-by-side**  
  ❌ Too cluttered on smaller screens, harder to scan

- **Option B: Toggle switch instead of tabs**  
  ❌ Less obvious, no counts visible, doesn't scale if we add more asset types later

- **✅ Option C: Tab-based (CHOSEN)**  
  - Clean separation, obvious navigation
  - Counts visible at all times (helps user understand portfolio composition)
  - Scales well if we add bonds, crypto, or other asset types later
  - Matches common UI patterns (users understand tabs)

**Why Client-Side Filtering:**

The backend already returns `asset_type` for every stock. Filtering client-side keeps the page snappy (no extra API calls), simplifies state management, and requires zero backend changes. If the watchlist grows to thousands of items, we can optimize later with backend pagination + filtering.

## Impact

### User Experience
- ✅ **Clarity:** ETFs are now visually distinct from stocks
- ✅ **Speed:** Instant tab switching (no API calls)
- ✅ **Context:** Live counts show portfolio composition at a glance
- ✅ **Convenience:** Add form defaults to the right asset type

### Technical
- ✅ **Zero backend changes** — uses existing `asset_type` field
- ✅ **No new dependencies** — pure React state + memo
- ✅ **TypeScript safe** — compiles clean with strict mode
- ✅ **Hot-reload friendly** — Vite dev server works perfectly

### Future-Proof
- Can easily add more tabs (Bonds, Crypto, Options, etc.) if needed
- Backend can paginate/filter by `asset_type` later for performance
- Tab counts provide analytics insight (e.g., "70% stocks, 30% ETFs")

## Implementation Details

**Files Modified:**
- `client/src/pages/Discovery.tsx` (~600 lines)

**Key State:**
```typescript
const [activeTab, setActiveTab] = useState<TabType>('stocks');

const stocks = useMemo(() => 
  allStocks.filter((s: any) => (s.asset_type ?? s.assetType) !== 'etf'),
  [allStocks]
);

const etfs = useMemo(() => 
  allStocks.filter((s: any) => (s.asset_type ?? s.assetType) === 'etf'),
  [allStocks]
);

const displayedItems = activeTab === 'stocks' ? stocks : etfs;
```

**Styling:**
- Active tab: `border-bottom: 2px solid #00d4ff` (cyan accent)
- ETF badge: `background: #f0883e15, color: #f0883e` (orange)
- Stock badge: `background: #00d4ff15, color: #00d4ff` (cyan)

**Compatibility:**
- Handles both `asset_type` (snake_case) and `assetType` (camelCase) from backend
- Graceful fallback to 'stock' if field is missing

## Team Coordination

**No blockers for:**
- Muldoon (Backend) — no API changes needed
- Malcolm (AI Logic) — no analysis changes needed
- Wu (Testing) — existing tests should pass, may want to add tab-switching test

**Notify:**
- Jan G. — new UX is ready for user testing
- Grant (Infra) — no deployment changes needed

## Rollback Plan

If tabs cause issues, revert to single table view:
1. Set `displayedItems = allStocks` (no filtering)
2. Remove tab switcher UI
3. Add "Type" column to main table instead

Code is clean and modular — rollback would be <10 lines.

---

**Confidence:** High — build passes, dev server runs, no TypeScript errors, follows existing patterns.

---

# Decision: Analysis Page API Contract Fix

**Author:** Malcolm (Data Engineer)
**Date:** 2026-04-16
**Status:** Implemented
**Requested by:** Jan G.

## Context
The Analysis & Learning page was showing no data. Root cause: frontend called `GET /analysis`, `GET /performance`, and `GET /learning` but the API router only had `/analysis/performance` and `/analysis/decisions`. Classic path mismatch between frontend and backend.

## Decision
Added the 3 missing endpoints (`/analysis`, `/performance`, `/learning`) plus `/health` to `server/src/routes/api.ts`.

## Team Note
When adding new frontend pages, verify the exact API paths in `client/src/api/client.ts` match routes in `server/src/routes/api.ts`. Consider a shared route constants file to prevent future mismatches.

---

# Decision: Learning Data Seeding Infrastructure

**Author:** Malcolm (Data Engineer) + Ellie (Frontend Dev)
**Date:** 2026-04-21
**Status:** Implemented
**Requested by:** Jan G.
**Topic:** Seeding learning data for Analysis page controls

## Context
The Analysis page needed a way for users to generate sample learning outcomes for testing and to trigger the learning evaluation engine. This required both backend endpoints and frontend UI controls.

## Changes

### Backend Endpoints (Malcolm)
1. **POST /api/learning/seed**
   - Inserts 18 realistic learning outcomes into `learning_outcomes` table
   - Each outcome links a past decision (prediction) to an actual result
   - Supports testing of the Analysis page learning section
   - Returns success/count response

2. **POST /api/learning/evaluate**
   - Calls internal `evaluatePastDecisions()` business logic
   - Triggers weekly learning evaluation cycle on-demand
   - Processes closed positions not yet evaluated
   - Returns updated metrics

### Frontend Toolbar (Ellie)
- Added conditional dev toolbar to Analysis.tsx (only shows when learning data is empty)
- **"Seed Sample Data"** button → calls `/api/learning/seed`
- **"Run Learning Evaluation"** button → calls `/api/learning/evaluate`
- Calls `learning.refetch()` after each action to refresh UI with new data

## Impact
- Both endpoints compile clean and integrate with existing learning engine
- Reduces manual testing time for learning workflows
- Toolbar provides clear UX for dev/demo scenarios

## Team Notes
- Remove toolbar before production if desired (it only renders in dev when data is empty)
- Can be extended to offer different seed datasets or evaluation options in future


---

## Phase 3 Decisions

### Hedging & Short Selling Strategy (2026-04-22)

**Author:** Grant (Lead / Architect)  
**Status:** Proposed  
**Date:** 2026-04-22  
**Requested by:** Jan G.

# ADR: Hedging & Short Selling Strategy for APEX

**Author:** Grant (Lead / Architect)  
**Status:** Proposed  
**Date:** 2025-07-18  
**Requested by:** Jan G.

---

## Context

APEX currently only takes **long positions** — buy low, sell when targets are met or conviction drops. Jan wants to maximize profits by adding **short selling** (profit from price declines) and **hedging** (protect portfolio during downturns). This requires changes across the full stack: types, schema, signals, trading engine, portfolio tracker, and UI.

### Current Architecture Summary

- **Signals** produce a score 0–100 (bullish high, bearish low) with a direction (`bullish`/`bearish`/`neutral`)
- **Trading Engine** maps composite score to recommendations: `strong_buy`, `buy`, `hold`, `sell`, `strong_sell`
- `sell` and `strong_sell` are currently **exit signals** only — they close existing long positions
- **Trades table** has `action IN ('buy', 'sell')` — no concept of position type
- **Portfolio positions** track `quantity > 0` — no notion of negative/short quantity
- **P&L** is calculated as `(currentPrice - averageCost) * quantity` — only correct for longs

---

## Decision

Add short selling and portfolio hedging as first-class position types, reusing the existing signal pipeline's bearish signals (which currently only trigger exits) to also open short positions.

---

## 1. Type Changes

### `shared/src/types.ts` — New & Modified Types

```typescript
// NEW: Position type discriminator
export type PositionType = 'long' | 'short';

// NEW: Hedge category for hedge positions  
export type HedgeType = 'none' | 'inverse_etf' | 'sector_hedge' | 'market_hedge' | 'pair_trade';

// MODIFIED: TradeAction — add short_open, short_close
export type TradeAction = 'buy' | 'sell' | 'short_open' | 'short_close';

// MODIFIED: Trade — add position_type and hedge metadata
export interface Trade {
  id: number;
  stockId: number;
  action: TradeAction;
  positionType: PositionType;      // NEW
  quantity: number;
  pricePerShare: number;
  totalValue: number;
  confidence: number;
  rationale: string;
  signalSnapshot: string;
  hedgeType: HedgeType;            // NEW — 'none' for normal trades
  hedgedPositionId: number | null;  // NEW — links hedge to the position it protects
  executedAt: string;
}

// MODIFIED: Position — add position_type and short-specific fields
export interface Position {
  id: number;
  stockId: number;
  positionType: PositionType;       // NEW
  quantity: number;
  averageCost: number;
  currentPrice: number;
  marketValue: number;
  unrealisedPnl: number;
  unrealisedPnlPct: number;
  hedgeType: HedgeType;             // NEW
  hedgedPositionId: number | null;   // NEW
  borrowCostAccrued: number;         // NEW — simulated borrow fee for shorts
  openedAt: string;
  updatedAt: string;
}

// MODIFIED: PortfolioSnapshot — add short/hedge exposure
export interface PortfolioSnapshot {
  id: number;
  totalValue: number;
  cashBalance: number;
  investedValue: number;
  longExposure: number;              // NEW
  shortExposure: number;             // NEW
  hedgeExposure: number;             // NEW
  netExposure: number;               // NEW (long - short - hedge)
  totalPnl: number;
  totalPnlPct: number;
  positionCount: number;
  snapshotAt: string;
}

// NEW: Portfolio-level risk metrics for hedge decisions
export interface PortfolioRiskMetrics {
  longExposure: number;
  shortExposure: number;
  hedgeExposure: number;
  netExposure: number;
  grossExposure: number;
  netExposurePct: number;          // net / totalValue — target: 40-80%
  hedgeRatio: number;              // hedgeExposure / longExposure
  sectorConcentration: Record<string, number>;  // sector → % of portfolio
  maxSectorPct: number;
  portfolioBeta: number;           // estimated from position betas
}

// NEW: Short/hedge recommendation from signal analysis
export interface DirectionalRecommendation {
  action: 'long_open' | 'short_open' | 'hedge_open' | 'hold' | 'close';
  conviction: number;              // 0–1
  reasoning: string;
  hedgeType?: HedgeType;
  targetSymbol?: string;           // for pair trades / inverse ETFs
}
```

### `server/src/types.ts` — New Config Fields

```typescript
export interface SchedulerConfig {
  // ... existing fields ...
  
  // Short selling config
  enableShorts: boolean;
  minShortConfidence: number;       // minimum bearish confidence to open short (default: 0.65)
  maxShortPositionPct: number;      // max % of portfolio in a single short (default: 0.10)
  maxTotalShortExposurePct: number; // max total short exposure as % of portfolio (default: 0.30)
  shortStopLossPct: number;         // stop-loss for shorts — price UP (default: 10%)
  simulatedBorrowRateAnnual: number; // annual borrow cost for short simulation (default: 0.02)
  
  // Hedging config
  enableHedging: boolean;
  targetNetExposurePct: number;     // target net exposure 40-80% (default: 0.60)
  maxHedgeExposurePct: number;      // max hedge size as % of portfolio (default: 0.25)
  hedgeTriggerBeta: number;         // trigger hedge when portfolio beta > this (default: 1.3)
  sectorConcentrationLimit: number; // trigger sector hedge when > this % (default: 0.30)
}

export const DEFAULT_SCHEDULER_CONFIG: SchedulerConfig = {
  // ... existing values ...
  
  enableShorts: true,
  minShortConfidence: 0.65,
  maxShortPositionPct: 0.10,
  maxTotalShortExposurePct: 0.30,
  shortStopLossPct: 10,
  simulatedBorrowRateAnnual: 0.02,
  
  enableHedging: true,
  targetNetExposurePct: 0.60,
  maxHedgeExposurePct: 0.25,
  hedgeTriggerBeta: 1.3,
  sectorConcentrationLimit: 0.30,
};
```

---

## 2. Database Schema Changes

### Migration SQL (Muldoon implements in `schema.ts` safe-migration pattern)

```sql
-- ─── trades table: add position_type, hedge columns ────────────
ALTER TABLE trades ADD COLUMN position_type TEXT NOT NULL DEFAULT 'long'
  CHECK (position_type IN ('long', 'short'));
ALTER TABLE trades ADD COLUMN hedge_type TEXT NOT NULL DEFAULT 'none'
  CHECK (hedge_type IN ('none', 'inverse_etf', 'sector_hedge', 'market_hedge', 'pair_trade'));
ALTER TABLE trades ADD COLUMN hedged_position_id INTEGER REFERENCES portfolio_positions(id);

-- Update action CHECK constraint (requires table rebuild in SQLite)
-- Muldoon: use the safe-migration pattern — add new columns, keep old check
-- The action column CHECK must be widened to include 'short_open' and 'short_close'.
-- Since SQLite doesn't support ALTER CHECK, handle this in application code validation.

-- ─── portfolio_positions: add position_type, hedge, borrow columns ──
ALTER TABLE portfolio_positions ADD COLUMN position_type TEXT NOT NULL DEFAULT 'long'
  CHECK (position_type IN ('long', 'short'));
ALTER TABLE portfolio_positions ADD COLUMN hedge_type TEXT NOT NULL DEFAULT 'none'
  CHECK (hedge_type IN ('none', 'inverse_etf', 'sector_hedge', 'market_hedge', 'pair_trade'));
ALTER TABLE portfolio_positions ADD COLUMN hedged_position_id INTEGER;
ALTER TABLE portfolio_positions ADD COLUMN borrow_cost_accrued REAL NOT NULL DEFAULT 0;

-- Drop the UNIQUE constraint on stock_id (need separate long & short positions per stock)
-- SQLite limitation: requires table rebuild. Muldoon should create new table and migrate data.
-- New unique constraint: UNIQUE(stock_id, position_type)

-- ─── portfolio_snapshots: add exposure columns ──────────────────
ALTER TABLE portfolio_snapshots ADD COLUMN long_exposure REAL NOT NULL DEFAULT 0;
ALTER TABLE portfolio_snapshots ADD COLUMN short_exposure REAL NOT NULL DEFAULT 0;
ALTER TABLE portfolio_snapshots ADD COLUMN hedge_exposure REAL NOT NULL DEFAULT 0;
ALTER TABLE portfolio_snapshots ADD COLUMN net_exposure REAL NOT NULL DEFAULT 0;

-- ─── New table: hedge_rules (portfolio-level hedge configuration) ──
CREATE TABLE IF NOT EXISTS hedge_rules (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  trigger_type    TEXT NOT NULL CHECK (trigger_type IN (
    'high_beta', 'sector_concentration', 'market_downturn', 'manual')),
  trigger_value   REAL NOT NULL,
  hedge_instrument TEXT NOT NULL,   -- e.g., 'SH' (inverse S&P500 ETF), sector ETF symbol
  hedge_type      TEXT NOT NULL CHECK (hedge_type IN (
    'inverse_etf', 'sector_hedge', 'market_hedge', 'pair_trade')),
  target_pct      REAL NOT NULL,   -- target size as % of triggering exposure
  is_active       INTEGER NOT NULL DEFAULT 1,
  created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

-- Seed default hedge rules
INSERT OR IGNORE INTO hedge_rules (id, trigger_type, trigger_value, hedge_instrument, hedge_type, target_pct)
VALUES
  (1, 'high_beta', 1.3, 'SH', 'inverse_etf', 0.15),
  (2, 'market_downturn', -0.3, 'SH', 'market_hedge', 0.20),
  (3, 'sector_concentration', 0.30, 'XLP', 'sector_hedge', 0.10);
```

### Portfolio Positions Table Rebuild (critical)

Because SQLite doesn't support dropping the UNIQUE constraint on `stock_id`, Muldoon must rebuild the table:

```sql
-- 1. Create new table with correct constraints
CREATE TABLE portfolio_positions_new (
  id                INTEGER PRIMARY KEY AUTOINCREMENT,
  stock_id          INTEGER NOT NULL REFERENCES stocks(id),
  position_type     TEXT    NOT NULL DEFAULT 'long' CHECK (position_type IN ('long', 'short')),
  quantity          REAL    NOT NULL CHECK (quantity >= 0),
  average_cost      REAL    NOT NULL,
  current_price     REAL    NOT NULL DEFAULT 0,
  market_value      REAL    NOT NULL DEFAULT 0,
  unrealised_pnl    REAL    NOT NULL DEFAULT 0,
  unrealised_pnl_pct REAL   NOT NULL DEFAULT 0,
  hedge_type        TEXT    NOT NULL DEFAULT 'none',
  hedged_position_id INTEGER,
  borrow_cost_accrued REAL  NOT NULL DEFAULT 0,
  opened_at         TEXT    NOT NULL DEFAULT (datetime('now')),
  updated_at        TEXT    NOT NULL DEFAULT (datetime('now')),
  UNIQUE(stock_id, position_type)
);

-- 2. Migrate existing data
INSERT INTO portfolio_positions_new 
  (id, stock_id, position_type, quantity, average_cost, current_price, 
   market_value, unrealised_pnl, unrealised_pnl_pct, opened_at, updated_at)
SELECT id, stock_id, 'long', quantity, average_cost, current_price,
       market_value, unrealised_pnl, unrealised_pnl_pct, opened_at, updated_at
FROM portfolio_positions;

-- 3. Drop old, rename new
DROP TABLE portfolio_positions;
ALTER TABLE portfolio_positions_new RENAME TO portfolio_positions;
CREATE INDEX IF NOT EXISTS idx_positions_stock ON portfolio_positions(stock_id);
CREATE INDEX IF NOT EXISTS idx_positions_type ON portfolio_positions(position_type);
```

---

## 3. Signal Pipeline Changes (Malcolm)

### 3a. Bearish Signal Scoring

The signal pipeline already produces bearish directions and low scores (0–30 range = bearish). Currently these only trigger sell/strong_sell exits. We now need to **also** produce short entry recommendations.

**Key change in `signals/index.ts`:** Add a `shortRecommendation` field to `AggregateSignalResult`:

```typescript
export interface AggregateSignalResult {
  // ... existing fields ...
  
  // NEW: Separate short recommendation derived from the same signals
  shortRecommendation: {
    shouldShort: boolean;
    conviction: number;        // 0–1, how confident we are in the bearish thesis
    reasoning: string;
    // Bearish score: 0 = no short case, 100 = max bearish conviction
    bearishScore: number;      // inverted from overallScore: 100 - overallScore
  };
}
```

**Logic:**
- `bearishScore = 100 - overallScore` (a stock scoring 15/100 bullish has 85/100 bearish conviction)
- `shouldShort = true` when:
  - `bearishScore >= 70` (equivalent to overallScore ≤ 30)
  - `overallConfidence >= 0.65` (signals agree it's bearish)
  - `recommendation` is `sell` or `strong_sell`
  - At least 3 out of 4 signals are bearish-leaning (score < 40)

**No changes to individual signal analyzers** — they already produce the full bullish/bearish spectrum. The change is in aggregation interpretation only.

### 3b. Hedge Trigger Signals

New function in signals pipeline (Malcolm creates `server/src/services/signals/hedgeSignal.ts`):

```typescript
export interface HedgeAssessment {
  shouldHedge: boolean;
  hedgeType: HedgeType;
  hedgeInstrument: string;    // e.g., 'SH', 'PSQ', sector inverse ETF
  hedgeSizePct: number;       // recommended hedge as % of portfolio
  triggers: string[];          // which conditions fired
  reasoning: string;
}

export function assessHedgeNeed(
  riskMetrics: PortfolioRiskMetrics,
  marketSignals: AggregateSignalResult,  // broad market signal (e.g., SPY analysis)
): HedgeAssessment;
```

**Hedge triggers (checked after every analysis cycle):**

| Trigger | Condition | Action |
|---|---|---|
| High portfolio beta | `portfolioBeta > 1.3` | Open inverse S&P ETF (SH) at 15% of long exposure |
| Market downturn signal | SPY/QQQ composite score < 30 AND confidence > 0.6 | Open market hedge (SH/PSQ) at 20% of long exposure |
| Sector concentration | Any sector > 30% of portfolio | Open inverse sector ETF at 10% of sector exposure |
| Net exposure too high | `netExposurePct > 0.80` | Open broad market hedge to bring net down to 60% |

### 3c. Market Sentiment Overlay

Malcolm adds a **broad market analysis** step to the pipeline that runs SPY/QQQ through the existing signal analyzers. This market-level signal:
- Provides the `marketSignals` input for hedge assessment
- Adds a market-regime context to individual stock analysis (risk-off = tighter buy thresholds, looser short thresholds)

---

## 4. Trading Engine Changes (Muldoon)

### 4a. New Function: `shouldShort()`

```typescript
export function shouldShort(
  symbol: string,
  evaluation: EvaluationResult,
  currentPrice: number,
  assetType: string = 'stock'
): TradeDecision {
  // Guard: shorts disabled
  if (!config.enableShorts) return noTrade('Shorts disabled');
  
  // Guard: no shorting ETFs (we use inverse ETFs for hedging instead)
  if (assetType === 'etf') return noTrade('ETFs not shortable — use inverse ETFs');
  
  // Guard: already short this stock
  if (existingShortPosition(symbol)) return noTrade('Already short');
  
  // Guard: already long this stock (can't be long and short same stock)
  if (existingLongPosition(symbol)) return noTrade('Already long — close long first');
  
  // Require bearish conviction
  if (evaluation.compositeScore > -0.3) return noTrade('Not bearish enough');
  if (evaluation.confidence < config.minShortConfidence) return noTrade('Confidence too low');
  if (evaluation.recommendation !== 'sell' && evaluation.recommendation !== 'strong_sell')
    return noTrade('Not a sell/strong_sell recommendation');
  
  // Check total short exposure limit
  const totalShortExposure = getTotalShortExposure();
  const portfolioValue = getPortfolioValue();
  if (totalShortExposure / portfolioValue >= config.maxTotalShortExposurePct)
    return noTrade('Max total short exposure reached');
  
  // Position sizing: smaller than longs, max 10% of portfolio
  const maxShortValue = portfolioValue * config.maxShortPositionPct;
  // Conviction tiers for shorts (more conservative)
  const convictionMultiplier = evaluation.confidence >= 0.85 ? 1.0
    : evaluation.confidence >= 0.75 ? 0.75
    : 0.50;
  
  const targetValue = Math.min(maxShortValue * convictionMultiplier, availableCash * 0.5);
  const quantity = Math.floor(targetValue / currentPrice);
  
  return { shouldTrade: true, action: 'short_open', quantity, reason: '...' };
}
```

### 4b. New Function: `shouldCoverShort()`

```typescript
export function shouldCoverShort(
  symbol: string,
  evaluation: EvaluationResult,
  currentPrice: number
): TradeDecision {
  const position = getShortPosition(symbol);
  if (!position) return noTrade('No short position');
  
  // P&L for shorts is INVERTED: profit when price drops
  const pnlPct = ((position.average_cost - currentPrice) / position.average_cost) * 100;
  
  // Stop-loss: price went UP too much (default: +10%)
  if (pnlPct <= -config.shortStopLossPct)
    return { shouldTrade: true, action: 'short_close', quantity: position.quantity,
             reason: 'SHORT STOP-LOSS: price up too much' };
  
  // Take profit: short thesis played out (price dropped 15%+)
  if (pnlPct >= 15)
    return { shouldTrade: true, action: 'short_close', quantity: position.quantity,
             reason: 'SHORT TAKE-PROFIT: target reached' };
  
  // Thesis invalidated: signals turned bullish
  if (evaluation.recommendation === 'buy' || evaluation.recommendation === 'strong_buy')
    return { shouldTrade: true, action: 'short_close', quantity: position.quantity,
             reason: 'Short thesis invalidated — signals now bullish' };
  
  return noTrade('Holding short');
}
```

### 4c. Modified: `executeTrade()` — Handle Short Actions

```typescript
export function executeTrade(order: TradeOrder): number {
  // order.action is now 'buy' | 'sell' | 'short_open' | 'short_close'
  
  if (order.action === 'short_open') {
    // 1. Insert trade record with position_type='short'
    // 2. Cash: +totalValue (receive sale proceeds — simulated margin)
    // 3. Create portfolio_position with position_type='short', quantity > 0
    // 4. P&L calculation: (averageCost - currentPrice) * quantity (inverted)
  }
  
  if (order.action === 'short_close') {
    // 1. Insert trade record with position_type='short', action='short_close'
    // 2. Cash: -totalValue (buy back shares to close)
    // 3. Add accrued borrow costs to P&L
    // 4. Close portfolio_position (set quantity = 0)
  }
  
  // Existing buy/sell logic unchanged for long positions
}
```

### 4d. New Function: `executeHedge()` — Portfolio-Level Hedging

```typescript
export function executeHedge(assessment: HedgeAssessment): number | null {
  if (!assessment.shouldHedge || !config.enableHedging) return null;
  
  const portfolioValue = getPortfolioValue();
  const hedgeValue = portfolioValue * assessment.hedgeSizePct;
  
  // Look up or create the hedge instrument (inverse ETF) in stocks table
  const hedgeStock = ensureStockExists(assessment.hedgeInstrument, 'etf');
  const hedgePrice = getCurrentPrice(assessment.hedgeInstrument);
  const quantity = Math.floor(hedgeValue / hedgePrice);
  
  if (quantity <= 0) return null;
  
  // Execute as a regular BUY of the inverse ETF, tagged as a hedge
  return executeTrade({
    stockId: hedgeStock.id,
    symbol: assessment.hedgeInstrument,
    action: 'buy',
    positionType: 'long',          // buying an inverse ETF is a long position
    quantity,
    pricePerShare: hedgePrice,
    confidence: 0.70,
    rationale: `HEDGE: ${assessment.reasoning}`,
    signalSnapshot: JSON.stringify({ triggers: assessment.triggers }),
    hedgeType: assessment.hedgeType,
    hedgedPositionId: null,        // portfolio-level hedge, not position-specific
  });
}
```

### 4e. Borrow Cost Simulation

```typescript
// Called daily by scheduler, accrues borrow cost on all short positions
export function accrueBorrowCosts(): void {
  const shorts = db.prepare(
    "SELECT * FROM portfolio_positions WHERE position_type = 'short' AND quantity > 0"
  ).all();
  
  const dailyRate = config.simulatedBorrowRateAnnual / 365;
  
  for (const pos of shorts) {
    const dailyCost = pos.market_value * dailyRate;
    db.prepare(`
      UPDATE portfolio_positions 
      SET borrow_cost_accrued = borrow_cost_accrued + ?,
          updated_at = datetime('now')
      WHERE id = ?
    `).run(dailyCost, pos.id);
  }
}
```

---

## 5. Portfolio Tracker Changes (Muldoon)

### Modified `getPortfolio()`

```typescript
// Query now returns both long and short positions
const positions = db.prepare(`
  SELECT pp.*, s.symbol, s.name, s.market, s.sector
  FROM portfolio_positions pp
  JOIN stocks s ON s.id = pp.stock_id
  WHERE pp.quantity > 0
  ORDER BY pp.position_type, pp.market_value DESC
`).all();

// P&L calculation differs by position type
for (const p of positions) {
  if (p.position_type === 'short') {
    p.unrealised_pnl = (p.average_cost - p.current_price) * p.quantity - p.borrow_cost_accrued;
    p.unrealised_pnl_pct = p.average_cost > 0 
      ? ((p.average_cost - p.current_price) / p.average_cost) * 100 : 0;
  }
  // Long P&L unchanged
}
```

### Modified `takeSnapshot()`

```typescript
// Calculate exposure breakdown
const longPositions = positions.filter(p => p.position_type === 'long' && p.hedge_type === 'none');
const shortPositions = positions.filter(p => p.position_type === 'short');
const hedgePositions = positions.filter(p => p.hedge_type !== 'none');

const longExposure = sum(longPositions, 'market_value');
const shortExposure = sum(shortPositions, 'market_value');
const hedgeExposure = sum(hedgePositions, 'market_value');
const netExposure = longExposure - shortExposure - hedgeExposure;

db.prepare(`
  INSERT INTO portfolio_snapshots
    (total_value, cash_balance, invested_value, total_pnl, total_pnl_pct,
     position_count, long_exposure, short_exposure, hedge_exposure, net_exposure)
  VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
`).run(...);
```

### New: `getPortfolioRiskMetrics()`

```typescript
export function getPortfolioRiskMetrics(): PortfolioRiskMetrics {
  // Aggregate long/short/hedge exposure
  // Calculate sector concentration from positions
  // Estimate portfolio beta from individual stock betas (stored in stocks table)
  // Return risk metrics for hedge assessment
}
```

---

## 6. Pipeline Integration (Muldoon)

### Modified Analysis Cycle in `scheduler.ts`

```typescript
async function runAnalysisCycle() {
  // 1. Existing: Analyze all tracked stocks (produces bullish/bearish signals)
  
  // 2. NEW: For each stock with strong bearish signals, evaluate short opportunity
  for (const result of analysisResults) {
    // Existing: Check shouldBuy() for long entry
    // Existing: Check shouldSell() for long exit
    
    // NEW: Check shouldShort() for short entry
    if (result.shortRecommendation.shouldShort) {
      const shortDecision = shouldShort(stock.symbol, evaluation, currentPrice, stock.assetType);
      if (shortDecision.shouldTrade) executeTrade(shortOrder);
    }
    
    // NEW: Check shouldCoverShort() for short exit
    const coverDecision = shouldCoverShort(stock.symbol, evaluation, currentPrice);
    if (coverDecision.shouldTrade) executeTrade(coverOrder);
  }
  
  // 3. NEW: Run broad market analysis (SPY/QQQ)
  const marketSignals = await analyzeAsset(spyStock, spyMarketData);
  
  // 4. NEW: Assess hedge need
  const riskMetrics = getPortfolioRiskMetrics();
  const hedgeAssessment = assessHedgeNeed(riskMetrics, marketSignals);
  if (hedgeAssessment.shouldHedge) executeHedge(hedgeAssessment);
  
  // 5. NEW: Accrue daily borrow costs on shorts
  accrueBorrowCosts();
}
```

---

## 7. UI Changes (Ellie)

### 7a. Portfolio Page

- **Position list**: Add `Position Type` column with pill badges: `LONG` (green), `SHORT` (red), `HEDGE` (blue)
- **P&L display**: Short P&L shows correctly (green when price dropped, red when price rose)
- **Exposure bar**: New horizontal stacked bar showing long / short / hedge / cash breakdown
- **Net exposure indicator**: Show net exposure % with color coding (green 40-60%, yellow 60-80%, red >80%)

### 7b. Dashboard

- **Summary cards**: Add "Short Positions" count and "Hedge Positions" count
- **Exposure breakdown**: New card showing Long / Short / Net exposure
- **Risk metrics**: Show portfolio beta, sector concentration warnings

### 7c. Trades Page

- **Trade action column**: Show `BUY`, `SELL`, `SHORT`, `COVER` with color-coded badges
- **Position type filter**: Add filter for Long/Short/Hedge trades
- **P&L column**: Handle inverted P&L display for short trades

### 7d. New: Risk Dashboard Panel

- Net exposure over time chart (from snapshot data)
- Sector concentration pie chart
- Active hedges list with trigger reason
- Short position summary with borrow costs accrued

---

## 8. Risk Management Rules

### Short Selling Guardrails
1. **Max single short**: 10% of portfolio (vs 15% for longs) — shorts have unlimited loss potential
2. **Max total short exposure**: 30% of portfolio — prevents overleverage
3. **Stop-loss**: +10% price increase triggers automatic cover (vs -8% for longs)
4. **No shorting ETFs**: Use inverse ETFs for broad/sector bets instead
5. **No simultaneous long+short**: Can't be long and short the same symbol
6. **Minimum confidence**: 65% bearish confidence required (higher than 55% for longs)
7. **Simulated borrow cost**: 2% annually deducted from short P&L (realism)

### Hedging Guardrails
1. **Max hedge exposure**: 25% of portfolio
2. **Target net exposure**: 60% (40% minimum, 80% maximum before auto-hedge triggers)
3. **Hedge instruments**: Only established inverse ETFs (SH, PSQ, SDS for 2x)
4. **Auto-unwind**: Hedges auto-close when trigger conditions clear (beta normalizes, market recovers)
5. **No hedge-on-hedge**: Don't hedge a hedge position

---

## 9. File Change Summary — Per Agent

### Malcolm (Data Engineer / Signal Pipeline)
| File | Change |
|---|---|
| `server/src/services/signals/index.ts` | Add `shortRecommendation` to `AggregateSignalResult`, compute bearish score |
| `server/src/services/signals/hedgeSignal.ts` | **NEW** — `assessHedgeNeed()` function |
| `server/src/services/signals/marketRegime.ts` | **NEW** — Broad market analysis (SPY/QQQ sentiment) |
| `shared/src/types.ts` | Add `PositionType`, `HedgeType`, `PortfolioRiskMetrics`, `DirectionalRecommendation` types |

### Muldoon (Backend Dev)
| File | Change |
|---|---|
| `server/src/db/schema.ts` | Schema migration: new columns on trades, portfolio_positions, portfolio_snapshots; new `hedge_rules` table; portfolio_positions table rebuild |
| `server/src/types.ts` | Add short/hedge config fields to `SchedulerConfig` |
| `server/src/services/tradingEngine.ts` | Add `shouldShort()`, `shouldCoverShort()`, `executeHedge()`, `accrueBorrowCosts()`; modify `executeTrade()` for short actions |
| `server/src/services/portfolioTracker.ts` | Modify P&L for shorts, add exposure breakdown to snapshots, add `getPortfolioRiskMetrics()` |
| `server/src/services/scheduler.ts` | Integrate short/hedge evaluation into analysis cycle |
| `server/src/index.ts` | Add API endpoints: `GET /api/portfolio/risk`, `GET /api/hedges` |
| `shared/src/types.ts` | Update `Trade`, `Position`, `PortfolioSnapshot`, `TradeAction` types |

### Ellie (Frontend Dev)
| File | Change |
|---|---|
| Portfolio page component | Position type badges, inverted P&L for shorts, exposure bar |
| Dashboard component | Short/hedge position counts, exposure breakdown card |
| Trades page component | Short/cover action badges, position type filter |
| Risk dashboard panel | **NEW** — Net exposure chart, sector concentration, active hedges |
| API client | Update types for new fields |

---

## 10. Implementation Order

1. **Phase 1 — Schema & Types** (Muldoon + Malcolm in parallel)
   - Muldoon: schema migration, type updates
   - Malcolm: shared type additions

2. **Phase 2 — Short Selling** (Muldoon, then Malcolm)
   - Muldoon: `shouldShort()`, `shouldCoverShort()`, modified `executeTrade()`
   - Malcolm: `shortRecommendation` in signal aggregation

3. **Phase 3 — Hedging** (Malcolm, then Muldoon)
   - Malcolm: `hedgeSignal.ts`, `marketRegime.ts`
   - Muldoon: `executeHedge()`, hedge integration in scheduler

4. **Phase 4 — Portfolio & Risk** (Muldoon)
   - Modified P&L, exposure tracking, `getPortfolioRiskMetrics()`

5. **Phase 5 — UI** (Ellie)
   - Position type display, exposure bar, risk dashboard

---

## Open Questions

1. **Margin simulation**: Do we simulate margin requirements for shorts, or just track them as virtual positions? **Recommendation: Virtual positions with borrow cost only** — keeps it simple while adding realism.

2. **Inverse ETF selection**: Should we hardcode SH/PSQ/SDS or allow user configuration? **Recommendation: Seed defaults in `hedge_rules` table, allow future UI configuration.**

3. **Learning engine**: How should the learning engine evaluate short trade accuracy? **Recommendation: Same framework — expected vs actual return, but with inverted P&L formula.**


---

### Multi-Strategy Trading Architecture (2026-04-22)

**Author:** Grant (Lead / Architect)
**Status:** Proposed
**Date:** 2026-04-22

# Multi-Strategy Trading Architecture

**Author:** Grant (Lead / Architect)  
**Date:** 2025-07-19  
**Status:** Proposed  
**Requested by:** Jan G.  
**Scope:** Complete redesign of APEX from single-pipeline to three independent strategy engines

---

## Executive Summary

APEX currently runs a single signal pipeline that treats all assets the same way, with asset-type branching (stock vs ETF) bolted on after the fact. The current system has several architectural weaknesses:

1. **One-size-fits-all scoring** — Momentum stocks and long-term ETFs use similar time horizons and confidence thresholds
2. **No strategy isolation** — A momentum play and a value pick compete for the same capital pool with the same risk rules
3. **Limited data sources** — Relies heavily on Finnhub news + Yahoo Finance; no macro data, no real social data, no FRED integration
4. **Single cadence** — Everything runs on the same 4-hour cron; breaking news needs minutes, macro rebalancing needs weeks

This document designs a three-strategy architecture where each strategy is an independent engine with its own signal pipeline, risk budget, execution cadence, and performance tracking.

---

## 1. Strategy Framework — Capital Allocation & Coexistence

### 1.1 Strategy Definitions

| Strategy | ID | Asset Types | Holding Period | Cadence | Capital Allocation |
|---|---|---|---|---|---|
| **Momentum/News Trader** | `momentum` | Stocks | Hours to days | Real-time (5-min poll) + reactive | 25% of portfolio |
| **Value/Contrarian** | `value` | Stocks | Weeks to months | Every 4 hours | 35% of portfolio |
| **Macro ETF Strategist** | `macro_etf` | ETFs | Months | Daily analysis, monthly rebalance | 40% of portfolio |

### 1.2 Capital Allocation Model

```typescript
export interface StrategyAllocation {
  strategyId: StrategyType;
  targetPct: number;        // target % of total portfolio
  minPct: number;           // floor — never go below this
  maxPct: number;           // ceiling — never exceed this
  currentPct: number;       // calculated from open positions
  cashReservePct: number;   // strategy-specific cash buffer
}

export type StrategyType = 'momentum' | 'value' | 'macro_etf';

export const DEFAULT_STRATEGY_ALLOCATIONS: Record<StrategyType, StrategyAllocation> = {
  momentum: {
    strategyId: 'momentum',
    targetPct: 0.25,
    minPct: 0.10,
    maxPct: 0.35,
    currentPct: 0,
    cashReservePct: 0.20,   // momentum needs dry powder for fast entries
  },
  value: {
    strategyId: 'value',
    targetPct: 0.35,
    minPct: 0.20,
    maxPct: 0.45,
    currentPct: 0,
    cashReservePct: 0.10,   // value is patient; less cash buffer needed
  },
  macro_etf: {
    strategyId: 'macro_etf',
    targetPct: 0.40,
    minPct: 0.25,
    maxPct: 0.50,
    currentPct: 0,
    cashReservePct: 0.05,   // ETFs are fully invested by design
  },
};
```

### 1.3 Cross-Strategy Guardrails

- **Total portfolio cash reserve:** Never below 10% (unchanged)
- **Strategy drift rebalance:** If any strategy drifts >5% from target allocation, soft-rebalance on next cycle by directing new capital to the underweight strategy
- **Hard rebalance:** If drift >10%, actively trim the overweight strategy
- **Correlation guard:** If momentum + value both hold the same sector >40% combined, flag for manual review
- **Drawdown circuit breaker:** If total portfolio drops >15% from peak, all strategies pause new entries for 24 hours

---

## 2. Signal Pipeline Redesign

### 2.1 Strategy 1: Momentum/News Trader

**Philosophy:** Capture short-term dislocations from breaking news, social buzz, and volume spikes. Speed matters more than precision.

```typescript
export const MOMENTUM_SIGNAL_PIPELINE: StrategySignalConfig[] = [
  { source: 'news_velocity',      weight: 0.30, analyzer: analyzeNewsVelocity },
  { source: 'social_buzz',        weight: 0.25, analyzer: analyzeSocialBuzz },
  { source: 'volume_spike',       weight: 0.20, analyzer: analyzeVolumeSpike },
  { source: 'price_momentum',     weight: 0.15, analyzer: analyzePriceMomentum },
  { source: 'search_acceleration', weight: 0.10, analyzer: analyzeSearchAcceleration },
];
```

**New signal modules to create:**

#### `newsVelocitySignal.ts`
```typescript
export interface NewsVelocityData {
  headlineCount1h: number;    // headlines in last hour
  headlineCount24h: number;   // headlines in last 24 hours
  velocityRatio: number;      // 1h_count / (24h_count / 24) — how much faster than normal
  avgSentiment1h: number;     // recent sentiment
  sentimentAcceleration: number; // sentiment change vs 24h avg
  hasEarningsKeyword: boolean;
  hasFdaKeyword: boolean;
  hasAcquisitionKeyword: boolean;
}

export async function analyzeNewsVelocity(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Score 0-100:
// - velocityRatio > 5x → 80+ (news explosion)
// - velocityRatio > 3x → 65-80 (elevated attention)
// - Earnings/FDA/acquisition keywords → +10 bonus
// - Sentiment alignment with velocity → confidence boost
// - Confidence based on: article count (need >3 in 1h for reliable signal)
```

#### `socialBuzzSignal.ts`
```typescript
// Phase 1: Reddit API (free tier: 100 requests/min)
// Subreddits: r/wallstreetbets, r/stocks, r/investing, r/options
// Phase 2: StockTwits API (free, no auth required for public feed)
export interface SocialBuzzData {
  mentionCount24h: number;
  mentionCountPrev24h: number;
  buzzAcceleration: number;     // mentionCount24h / mentionCountPrev24h
  sentimentRatio: number;       // positive / (positive + negative)
  topPosts: { title: string; score: number; subreddit: string }[];
}

export async function analyzeSocialBuzz(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Score 0-100:
// - buzzAcceleration > 3x → 75+ (viral attention)
// - High sentiment ratio + acceleration → 85+
// - Falling buzz → 30-40 (hype dying)
// - Confidence: min 5 mentions for any signal; 20+ for high confidence
```

#### `volumeSpikeSignal.ts`
```typescript
export async function analyzeVolumeSpike(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Uses existing volumeHistory from MarketData
// Score 0-100:
// - Volume > 3x 20-day avg + price up → 80+ (institutional buying)
// - Volume > 3x 20-day avg + price down → 20 (distribution)
// - Volume > 2x avg → moderate signal
// - Confidence: based on how many days of volume data available
```

#### `priceMomentumSignal.ts` (replaces generic trendSignal for momentum strategy)
```typescript
export async function analyzePriceMomentum(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Short-term focused (5-day, 10-day windows, NOT 50/200 SMA)
// Score 0-100:
// - 5-day return > +5% → 75+
// - RSI(14) > 70 → overbought warning (reduce score by 10)
// - RSI(14) < 30 → oversold bounce candidate (contrarian +15)
// - Price vs VWAP (if intraday data available)
// - Confidence: higher when price + volume + news align
```

### 2.2 Strategy 2: Value/Contrarian Investor

**Philosophy:** Find fundamentally undervalued stocks where the market overreacted. Patience and discipline.

```typescript
export const VALUE_SIGNAL_PIPELINE: StrategySignalConfig[] = [
  { source: 'fundamental_value',   weight: 0.35, analyzer: analyzeFundamentalValue },
  { source: 'contrarian_sentiment', weight: 0.20, analyzer: analyzeContrarianSentiment },
  { source: 'mean_reversion',      weight: 0.20, analyzer: analyzeMeanReversion },
  { source: 'insider_activity',    weight: 0.15, analyzer: analyzeInsiderActivity },
  { source: 'quality_score',       weight: 0.10, analyzer: analyzeQualityScore },
];
```

#### `fundamentalValueSignal.ts` (enhanced valuationSignal)
```typescript
export async function analyzeFundamentalValue(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Extends existing valuationSignal with:
// - Forward P/E vs trailing P/E (earnings growth implied)
// - PEG ratio scoring (PEG < 1 = growth at reasonable price)
// - EV/EBITDA vs sector peers
// - Free cash flow yield (FCF / market cap)
// - Price vs analyst consensus target
// - Dividend yield vs 5-year avg (if data available)
// Weights: P/E 20%, PEG 20%, EV/EBITDA 15%, FCF Yield 15%, P/B 10%, Analyst Target 10%, Dividend 10%
```

#### `contrarianSentimentSignal.ts`
```typescript
export async function analyzeContrarianSentiment(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// INVERTED sentiment logic — buy when everyone is selling
// Score 0-100:
// - Extremely negative news sentiment + solid fundamentals → 80+ (contrarian buy)
// - Extremely positive sentiment + rich valuation → 20 (contrarian sell)
// - Use news + social + search interest as inputs
// - Only high-confidence when fundamentals DISAGREE with sentiment
// - Must pair with fundamental_value > 55 to fire (hardcoded cross-signal check)
```

#### `meanReversionSignal.ts`
```typescript
export async function analyzeMeanReversion(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Score 0-100:
// - Price > 2 std deviations below 200-day mean → 85 (strong reversion candidate)
// - Price > 1 std deviation below → 70
// - At or above mean → 50 (neutral)
// - Price > 2 std deviations above → 20 (stretched, avoid)
// - 52-week position: bottom 20% = bullish, top 20% = bearish
// - Bollinger Band width → confidence (narrow bands = imminent breakout)
```

#### `insiderActivitySignal.ts`
```typescript
// Data source: SEC EDGAR Form 4 filings (free, public)
// Endpoint: https://efts.sec.gov/LATEST/search-index?q=<CIK>&dateRange=custom&startdt=...
export async function analyzeInsiderActivity(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Score 0-100:
// - Multiple insider buys in 30 days → 80+ (insiders know something)
// - Single large insider buy → 70
// - Insider selling (routine) → 50 (neutral; scheduled sales are noise)
// - Cluster insider selling → 25 (bearish)
// - Confidence: higher with more filing data points
```

#### `qualityScoreSignal.ts`
```typescript
export async function analyzeQualityScore(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Composite quality metric:
// - Return on equity > 15% → +20
// - Debt-to-equity < 0.5 → +20
// - Profit margin > sector avg → +20
// - Revenue growth > 0 → +20
// - Positive free cash flow → +20
// Base score = 0, add points for each quality flag
// Confidence: based on data availability (all 5 metrics = 0.85)
```

### 2.3 Strategy 3: Macro ETF Strategist

**Philosophy:** Top-down allocation based on economic regime. Rotate sectors based on business cycle. Monthly rebalancing.

```typescript
export const MACRO_ETF_SIGNAL_PIPELINE: StrategySignalConfig[] = [
  { source: 'macro_regime',        weight: 0.30, analyzer: analyzeMacroRegime },
  { source: 'yield_curve',         weight: 0.20, analyzer: analyzeYieldCurve },
  { source: 'sector_rotation',     weight: 0.20, analyzer: analyzeSectorRotation },
  { source: 'political_risk',      weight: 0.15, analyzer: analyzePoliticalRisk },
  { source: 'etf_relative_value',  weight: 0.15, analyzer: analyzeETFRelativeValue },
];
```

#### `macroRegimeSignal.ts`
```typescript
// Data source: FRED API (free, 120 requests/min with API key)
// Key series: GDP, CPI, unemployment, Fed funds rate, PMI
export type MacroRegime = 'expansion' | 'slowdown' | 'recession' | 'recovery';

export interface MacroIndicators {
  cpiYoY: number | null;          // FRED series: CPIAUCSL
  unemploymentRate: number | null; // FRED series: UNRATE
  fedFundsRate: number | null;     // FRED series: FEDFUNDS
  pmiManufacturing: number | null; // ISM PMI
  gdpGrowthQoQ: number | null;    // FRED series: A191RL1Q225SBEA
  retailSalesYoY: number | null;   // FRED series: RSAFS
  consumerSentiment: number | null; // FRED series: UMCSENT
}

export async function analyzeMacroRegime(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Regime classification:
// - PMI > 50 + falling unemployment + rising CPI → Expansion
// - PMI > 50 + rising unemployment + falling CPI → Slowdown
// - PMI < 50 + rising unemployment → Recession
// - PMI > 50 (from below) + falling unemployment → Recovery
//
// ETF scoring by regime:
// - Expansion: score growth ETFs high (QQQ, XLK), commodities moderate
// - Slowdown: score defensive ETFs high (XLU, XLP, GLD)
// - Recession: score bonds high (TLT, BND), cash-like ETFs, inverse ETFs
// - Recovery: score cyclicals high (XLF, XLI, XLE), small-caps
```

#### `yieldCurveSignal.ts`
```typescript
// Data: FRED API — 2Y/10Y Treasury spread (T10Y2Y series)
export async function analyzeYieldCurve(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Score 0-100:
// - Normal curve (10Y-2Y > 0.5%) → 65 (economy healthy)
// - Flat curve (spread 0-0.5%) → 45 (caution)
// - Inverted curve (spread < 0) → 25 (recession signal)
// - Steepening from inversion → 75 (recovery underway)
// - Apply to ETFs: inverted → favor TLT, BND; normal → favor SPY, QQQ
```

#### `sectorRotationSignal.ts`
```typescript
// Compare relative performance of sector ETFs over 1m, 3m, 6m
// Sectors: XLK, XLF, XLE, XLV, XLI, XLP, XLU, XLY, XLC, XLRE, XLB
export async function analyzeSectorRotation(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Score 0-100 per ETF:
// - Sector outperforming SPY over 3m → 70+
// - Sector momentum accelerating (1m > 3m return) → +10
// - Sector momentum decelerating → -10
// - Cross-reference with macro regime: favor cyclicals in expansion, defensives in slowdown
```

#### `politicalRiskSignal.ts`
```typescript
// Data: GDELT Project API (free) + curated political RSS feeds
// Fallback: Finnhub general news filtered for political keywords
export async function analyzePoliticalRisk(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Keywords: election, regulation, tariff, sanction, trade deal, fiscal, budget, tax
// Score 0-100:
// - Pro-business policy news → 65+ for affected sectors
// - Regulatory crackdown → 30 for affected sectors
// - Political stability → 55 (slight positive)
// - Election uncertainty → 40 (risk-off)
```

#### `etfRelativeValueSignal.ts`
```typescript
export async function analyzeETFRelativeValue(
  stock: Stock,
  marketData: MarketData,
): Promise<SignalResult>
// Adapted from existing etfSignals.ts valuationETF
// Added: expense ratio awareness, tracking error, AUM size
// Score favors: low expense ratio, tight tracking, high AUM (liquidity)
```

---

## 3. Data Source Recommendations

### 3.1 Primary Sources (Free Tier)

| Source | API | What It Provides | Rate Limit | Strategy Use |
|---|---|---|---|---|
| **Yahoo Finance** | Unofficial v8/v10 | Quotes, OHLCV, fundamentals, extended stats | ~5 req/s (throttled) | All strategies |
| **Finnhub** | REST + WebSocket | Company news, general news, sentiment | 60 req/min (free) | Momentum, Value |
| **FRED** | REST | Macro indicators (CPI, GDP, rates, PMI, yield curve) | 120 req/min (free key) | Macro ETF |
| **Google Trends** | Unofficial | Search interest, trending topics | Rate-limited | Momentum, Value |
| **Reddit API** | OAuth2 REST | r/wallstreetbets, r/stocks mentions & sentiment | 100 req/min (free) | Momentum |
| **SEC EDGAR** | REST | Form 4 insider filings, 13F institutional holdings | 10 req/s | Value |
| **GDELT** | REST | Global political/geopolitical event tracking | Unlimited | Macro ETF |

### 3.2 Secondary Sources (Affordable Paid Tiers)

| Source | Cost | Value Add |
|---|---|---|
| **Alpha Vantage** | Free (25 req/day) → $50/mo | Backup for Yahoo fundamentals, intraday data |
| **StockTwits** | Free | Real-time trader sentiment, trending tickers |
| **NewsAPI** | Free (100 req/day) → $50/mo | Broader news coverage, better search |
| **Twelve Data** | Free (800 req/day) | Backup market data, better intraday |

### 3.3 Fallback Strategy

Every data source has a fallback. If primary fails, degrade gracefully:

```typescript
export interface DataSourceConfig {
  primary: string;
  fallback: string | null;
  cacheTtlMinutes: number;
  maxRetries: number;
  confidencePenaltyOnFallback: number; // reduce confidence when using fallback
}

export const DATA_SOURCE_CONFIGS: Record<string, DataSourceConfig> = {
  quotes:       { primary: 'yahoo',    fallback: 'alpha_vantage', cacheTtlMinutes: 5,    maxRetries: 2, confidencePenaltyOnFallback: 0.05 },
  historical:   { primary: 'yahoo',    fallback: 'twelve_data',   cacheTtlMinutes: 60,   maxRetries: 2, confidencePenaltyOnFallback: 0.05 },
  fundamentals: { primary: 'yahoo_v10', fallback: 'alpha_vantage', cacheTtlMinutes: 240,  maxRetries: 2, confidencePenaltyOnFallback: 0.10 },
  news:         { primary: 'finnhub',  fallback: 'newsapi',       cacheTtlMinutes: 15,   maxRetries: 1, confidencePenaltyOnFallback: 0.10 },
  macro:        { primary: 'fred',     fallback: null,            cacheTtlMinutes: 1440, maxRetries: 3, confidencePenaltyOnFallback: 0 },
  social:       { primary: 'reddit',   fallback: 'stocktwits',    cacheTtlMinutes: 30,   maxRetries: 1, confidencePenaltyOnFallback: 0.15 },
  insider:      { primary: 'sec_edgar', fallback: null,            cacheTtlMinutes: 1440, maxRetries: 2, confidencePenaltyOnFallback: 0 },
  political:    { primary: 'gdelt',    fallback: 'finnhub_filtered', cacheTtlMinutes: 60, maxRetries: 1, confidencePenaltyOnFallback: 0.10 },
  search:       { primary: 'google_trends', fallback: null,        cacheTtlMinutes: 360,  maxRetries: 1, confidencePenaltyOnFallback: 0 },
};
```

### 3.4 New API Modules to Create

```
server/src/services/apis/
├── finnhub.ts           ← EXISTS (news, sentiment)
├── googleTrends.ts      ← EXISTS (search interest)
├── yahooFundamentals.ts ← EXISTS (fundamentals)
├── fred.ts              ← NEW: Federal Reserve Economic Data
├── reddit.ts            ← NEW: Reddit API (social buzz)
├── stocktwits.ts        ← NEW: StockTwits sentiment feed
├── secEdgar.ts          ← NEW: SEC EDGAR Form 4 filings
├── gdelt.ts             ← NEW: GDELT political event API
├── newsapi.ts           ← NEW: NewsAPI fallback
└── alphaVantage.ts      ← NEW: Alpha Vantage fallback
```

---

## 4. Risk Management

### 4.1 Per-Strategy Risk Limits

```typescript
export interface StrategyRiskConfig {
  strategyId: StrategyType;
  maxPositions: number;
  maxPositionPct: number;       // max % of STRATEGY capital per position
  maxSectorConcentration: number; // max % in any single sector
  stopLossPct: number;          // per-position stop loss
  trailingStopPct: number | null; // trailing stop (null = disabled)
  minConfidence: number;        // minimum confidence to enter
  maxDailyTrades: number;       // prevent overtrading

---

## Fix Deployment Secrets Alignment and Health Probe Path (2026-04-22)

**Author:** Muldoon (Backend Dev)  
**Date:** 2026-04-22  
**Status:** Implemented  

### Context
The project uses Azure OpenAI (not plain OpenAI). The `.env` file has `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT`, and `AZURE_OPENAI_API_VERSION`. However, the deployment pipeline and Bicep infra only passed `OPENAI_API_KEY`, which would fail at runtime. Additionally, `ALPHA_VANTAGE_MCP_API_KEY` was missing from deployment entirely, and health probes pointed to a non-existent `/api/status` path.

### Decision
1. Replace `OPENAI_API_KEY` with the full Azure OpenAI config (key, endpoint, deployment, API version) across the CI/CD workflow, main Bicep template, and container app module.
2. Add `ALPHA_VANTAGE_MCP_API_KEY` to the deployment pipeline.
3. Treat API keys and endpoint URL as Container Apps secrets (via `@secure()` Bicep params and `secretRef`). Deployment name and API version are non-sensitive config passed as plain env vars.
4. Fix health probe paths to `/api/health` to match the actual Express route.

### Required GitHub Secrets
The following secrets must be configured in the repo's GitHub Actions settings:
- `FINNHUB_API_KEY`
- `ALPHA_VANTAGE_MCP_API_KEY`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_DEPLOYMENT`
- `AZURE_OPENAI_API_VERSION`

### Impact
- All team members: no code changes needed, only GitHub repo secrets must be set before deploying.
- Ellie: no frontend impact.
- Malcolm: signal services that call Azure OpenAI will now receive correct credentials in production.
  cooldownMinutes: number;      // min time between trades on same symbol
}

export const STRATEGY_RISK_CONFIGS: Record<StrategyType, StrategyRiskConfig> = {
  momentum: {
    strategyId: 'momentum',
    maxPositions: 8,
    maxPositionPct: 0.15,         // 15% of momentum capital per position
    maxSectorConcentration: 0.40,
    stopLossPct: -5,              // tight stops for momentum
    trailingStopPct: -3,          // 3% trailing stop to lock in gains
    minConfidence: 0.50,          // lower bar — speed matters
    maxDailyTrades: 10,
    cooldownMinutes: 30,          // 30 min between same-symbol trades
  },
  value: {
    strategyId: 'value',
    maxPositions: 12,
    maxPositionPct: 0.12,
    maxSectorConcentration: 0.35,
    stopLossPct: -12,             // wider stops for value (temporary dips expected)
    trailingStopPct: null,        // no trailing stop — value holds through dips
    minConfidence: 0.60,
    maxDailyTrades: 3,
    cooldownMinutes: 240,         // 4 hours minimum between same-symbol actions
  },
  macro_etf: {
    strategyId: 'macro_etf',
    maxPositions: 10,
    maxPositionPct: 0.20,         // ETFs are diversified; larger positions OK
    maxSectorConcentration: 0.50, // sector ETFs naturally concentrate
    stopLossPct: -15,
    trailingStopPct: null,
    minConfidence: 0.55,
    maxDailyTrades: 2,
    cooldownMinutes: 1440,        // 24h between same-ETF trades
  },
};
```

### 4.2 Portfolio-Level Guards

```typescript
export interface PortfolioGuards {
  maxTotalDrawdownPct: number;     // pause ALL strategies if exceeded
  maxDailyLossPct: number;         // halt trading for the day
  maxCorrelation: number;          // warn if cross-strategy correlation > this
  maxTotalPositions: number;       // hard cap across all strategies
  maxSingleStockExposure: number;  // across ALL strategies combined
  emergencyLiquidatePct: number;   // force-sell everything if exceeded
}

export const PORTFOLIO_GUARDS: PortfolioGuards = {
  maxTotalDrawdownPct: -15,        // 15% from peak → pause new entries 24h
  maxDailyLossPct: -5,             // 5% daily loss → halt for the day
  maxCorrelation: 0.80,            // warn if strategies are >80% correlated
  maxTotalPositions: 25,           // hard cap across all strategies
  maxSingleStockExposure: 0.12,    // no stock > 12% of TOTAL portfolio (even across strategies)
  emergencyLiquidatePct: -25,      // 25% drawdown → liquidate to cash, require manual restart
};
```

### 4.3 Correlation Management

```typescript
// Run weekly: measure cross-strategy return correlation
export async function measureStrategyCorrelation(): Promise<{
  momentumVsValue: number;
  momentumVsMacro: number;
  valueVsMacro: number;
  alert: boolean;
}>
// If correlations are high, strategies are not diversifying.
// Response: reduce overlapping sector exposure in the higher-frequency strategy.
```

---

## 5. Schema Changes

### 5.1 New Columns on Existing Tables

```sql
-- stocks table: add strategy affinity
ALTER TABLE stocks ADD COLUMN strategy_type TEXT CHECK (strategy_type IN ('momentum','value','macro_etf'));
ALTER TABLE stocks ADD COLUMN strategy_priority INTEGER DEFAULT 0; -- higher = evaluate first

-- trades table: track which strategy made the trade
ALTER TABLE trades ADD COLUMN strategy_type TEXT CHECK (strategy_type IN ('momentum','value','macro_etf'));
ALTER TABLE trades ADD COLUMN position_type TEXT DEFAULT 'long' CHECK (position_type IN ('long','short'));

-- portfolio_positions: strategy ownership
ALTER TABLE portfolio_positions ADD COLUMN strategy_type TEXT CHECK (strategy_type IN ('momentum','value','macro_etf'));
ALTER TABLE portfolio_positions ADD COLUMN trailing_stop_price REAL;
ALTER TABLE portfolio_positions ADD COLUMN stop_loss_price REAL;

-- analysis_logs: strategy context
ALTER TABLE analysis_logs ADD COLUMN strategy_type TEXT CHECK (strategy_type IN ('momentum','value','macro_etf'));
ALTER TABLE analysis_logs ADD COLUMN signal_version INTEGER DEFAULT 1;

-- signals: strategy context
ALTER TABLE signals ADD COLUMN strategy_type TEXT CHECK (strategy_type IN ('momentum','value','macro_etf'));
```

### 5.2 New Tables

```sql
-- ─── Strategy State ────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS strategy_state (
  strategy_type   TEXT PRIMARY KEY CHECK (strategy_type IN ('momentum','value','macro_etf')),
  allocated_cash  REAL NOT NULL DEFAULT 0,
  invested_value  REAL NOT NULL DEFAULT 0,
  total_value     REAL NOT NULL DEFAULT 0,
  target_pct      REAL NOT NULL,
  current_pct     REAL NOT NULL DEFAULT 0,
  positions_count INTEGER NOT NULL DEFAULT 0,
  is_paused       INTEGER NOT NULL DEFAULT 0,
  pause_reason    TEXT,
  pause_until     TEXT,
  last_run_at     TEXT,
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

-- ─── Macro Indicators Cache ─────────────────────────────────────
CREATE TABLE IF NOT EXISTS macro_indicators (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  indicator_name  TEXT NOT NULL,        -- e.g., 'CPI_YOY', 'UNRATE', 'FED_FUNDS'
  value           REAL NOT NULL,
  period          TEXT NOT NULL,        -- e.g., '2025-06', '2025-Q2'
  source          TEXT NOT NULL,        -- 'fred', 'calculated'
  fetched_at      TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX IF NOT EXISTS idx_macro_name ON macro_indicators(indicator_name);
CREATE INDEX IF NOT EXISTS idx_macro_period ON macro_indicators(period);
CREATE UNIQUE INDEX IF NOT EXISTS idx_macro_unique ON macro_indicators(indicator_name, period);

-- ─── Social Mentions ────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS social_mentions (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  symbol          TEXT NOT NULL,
  platform        TEXT NOT NULL CHECK (platform IN ('reddit','stocktwits','twitter')),
  mention_count   INTEGER NOT NULL DEFAULT 0,
  sentiment_avg   REAL,                -- -1 to +1
  sample_posts    TEXT,                -- JSON array of top posts
  period_start    TEXT NOT NULL,
  period_end      TEXT NOT NULL,
  fetched_at      TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX IF NOT EXISTS idx_social_symbol ON social_mentions(symbol);

-- ─── Insider Transactions ───────────────────────────────────────
CREATE TABLE IF NOT EXISTS insider_transactions (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  symbol          TEXT NOT NULL,
  insider_name    TEXT NOT NULL,
  title           TEXT,                -- CEO, CFO, Director, etc.
  transaction_type TEXT NOT NULL CHECK (transaction_type IN ('buy','sell','option_exercise')),
  shares          REAL NOT NULL,
  price_per_share REAL,
  total_value     REAL,
  filed_at        TEXT NOT NULL,
  fetched_at      TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX IF NOT EXISTS idx_insider_symbol ON insider_transactions(symbol);
CREATE INDEX IF NOT EXISTS idx_insider_date ON insider_transactions(filed_at);

-- ─── Strategy Performance Tracking ──────────────────────────────
CREATE TABLE IF NOT EXISTS strategy_performance (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  strategy_type   TEXT NOT NULL CHECK (strategy_type IN ('momentum','value','macro_etf')),
  period_start    TEXT NOT NULL,
  period_end      TEXT NOT NULL,
  total_return    REAL NOT NULL,
  sharpe_ratio    REAL,
  max_drawdown    REAL,
  win_rate        REAL,
  trades_count    INTEGER NOT NULL DEFAULT 0,
  avg_holding_days REAL,
  calculated_at   TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX IF NOT EXISTS idx_strat_perf ON strategy_performance(strategy_type, period_start);
```

---

## 6. Scheduler Redesign

### 6.1 Per-Strategy Cadences

```typescript
export interface StrategySchedule {
  strategyId: StrategyType;
  analysisCron: string;
  description: string;
  marketHoursOnly: boolean;
}

export const STRATEGY_SCHEDULES: StrategySchedule[] = [
  // Momentum: every 5 minutes during market hours + reactive events
  {
    strategyId: 'momentum',
    analysisCron: '*/5 9-16 * * 1-5',     // every 5 min, Mon-Fri 9AM-4PM
    description: 'Momentum scanner (5-min intervals, market hours)',
    marketHoursOnly: true,
  },
  // Value: every 4 hours (existing cadence, refined)
  {
    strategyId: 'value',
    analysisCron: '0 */4 * * 1-5',         // every 4 hours, weekdays
    description: 'Value analysis (4-hour intervals)',
    marketHoursOnly: false,                 // can analyze after hours
  },
  // Macro ETF: daily analysis, monthly rebalance
  {
    strategyId: 'macro_etf',
    analysisCron: '0 7 * * 1-5',           // daily at 7 AM (pre-market)
    description: 'Macro ETF analysis (daily pre-market)',
    marketHoursOnly: false,
  },
];

// Additional scheduled jobs
export const SYSTEM_SCHEDULES = {
  // Reactive news monitor — every 10 minutes during market hours
  reactiveNews: '*/10 9-16 * * 1-5',
  // Macro data refresh — weekly on Sunday
  macroDataRefresh: '0 8 * * 0',
  // Social data collection — every 30 min during market hours
  socialDataCollection: '*/30 8-18 * * 1-5',
  // Insider filing check — daily at 6 PM (after market close)
  insiderFilingCheck: '0 18 * * 1-5',
  // Strategy correlation check — weekly on Friday after close
  correlationCheck: '0 19 * * 5',
  // Strategy performance snapshot — daily after market close
  performanceSnapshot: '0 17 * * 1-5',
  // Portfolio rebalance check — monthly on 1st, 7 AM
  monthlyRebalance: '0 7 1 * *',
  // Cache cleanup — daily at midnight
  cacheCleanup: '0 0 * * *',
};
```

### 6.2 Updated Scheduler Architecture

```typescript
// server/src/services/scheduler.ts — redesigned entry point

export function startScheduler(): void {
  // 1. Strategy-specific analysis loops
  for (const schedule of STRATEGY_SCHEDULES) {
    cron.schedule(schedule.analysisCron, () => runStrategyPipeline(schedule.strategyId));
  }

  // 2. System maintenance jobs
  cron.schedule(SYSTEM_SCHEDULES.reactiveNews, () => monitorNewsAndReact());
  cron.schedule(SYSTEM_SCHEDULES.macroDataRefresh, () => refreshMacroIndicators());
  cron.schedule(SYSTEM_SCHEDULES.socialDataCollection, () => collectSocialData());
  cron.schedule(SYSTEM_SCHEDULES.insiderFilingCheck, () => checkInsiderFilings());
  cron.schedule(SYSTEM_SCHEDULES.correlationCheck, () => measureStrategyCorrelation());
  cron.schedule(SYSTEM_SCHEDULES.performanceSnapshot, () => snapshotStrategyPerformance());
  cron.schedule(SYSTEM_SCHEDULES.monthlyRebalance, () => runMonthlyRebalance());
  cron.schedule(SYSTEM_SCHEDULES.cacheCleanup, () => purgeExpiredCache());

  // 3. Existing jobs (unchanged)
  cron.schedule(DEFAULT_SCHEDULER_CONFIG.snapshotCron, () => takePortfolioSnapshot());
  cron.schedule(DEFAULT_SCHEDULER_CONFIG.learningCron, () => runLearningCycle());
}

async function runStrategyPipeline(strategyId: StrategyType): Promise<PipelineRunResult> {
  // 1. Check if strategy is paused (circuit breaker, drawdown, etc.)
  // 2. Get strategy's stock universe (filtered by strategy_type)
  // 3. Collect market data for each stock
  // 4. Run strategy-specific signal pipeline
  // 5. Apply strategy-specific risk limits
  // 6. Execute trades within strategy capital allocation
  // 7. Record results
}
```

---

## 7. Implementation Plan

### Phase 1: Foundation (Priority: Critical) — Week 1-2
**Assigned to: Malcolm (data/signals)**

1. **Create FRED API module** (`server/src/services/apis/fred.ts`)
   - Fetch CPI, GDP, unemployment, Fed funds rate, yield curve spread, PMI
   - Cache in `macro_indicators` table
   - FRED API key required (free, instant registration)

2. **Create Reddit API module** (`server/src/services/apis/reddit.ts`)
   - OAuth2 app registration (free)
   - Fetch mentions from r/wallstreetbets, r/stocks, r/investing
   - Store in `social_mentions` table

3. **Create SEC EDGAR module** (`server/src/services/apis/secEdgar.ts`)
   - Fetch Form 4 filings for watched symbols
   - Store in `insider_transactions` table

4. **Create GDELT API module** (`server/src/services/apis/gdelt.ts`)
   - Political event tracking
   - Filter for financial-relevant geopolitical events

**Assigned to: Muldoon (trading engine)**

5. **Refactor trading engine for multi-strategy** (`server/src/services/tradingEngine.ts`)
   - Add `StrategyType` parameter to `shouldBuy()`, `shouldSell()`, `executeTrade()`
   - Strategy-specific thresholds (replace current stock/ETF binary split)
   - Capital allocation enforcement per strategy
   - Trailing stop implementation

6. **Create strategy state manager** (`server/src/services/strategyManager.ts`)
   - Track per-strategy capital, positions, performance
   - Implement circuit breakers and pause logic
   - Cross-strategy portfolio guards

**Assigned to: Ellie (UI)**

7. **Strategy selector UI** — Dashboard tabs or views per strategy
8. **Strategy performance cards** — Show each strategy's P&L, win rate, Sharpe
9. **Capital allocation visualization** — Pie/donut chart of strategy allocations

### Phase 2: Signal Modules (Priority: High) — Week 2-3
**Assigned to: Malcolm**

10. Create `server/src/services/signals/strategies/momentum/` directory:
    - `newsVelocitySignal.ts`
    - `socialBuzzSignal.ts`
    - `volumeSpikeSignal.ts`
    - `priceMomentumSignal.ts`
    - `searchAccelerationSignal.ts`
    - `index.ts` (momentum pipeline config)

11. Create `server/src/services/signals/strategies/value/` directory:
    - `fundamentalValueSignal.ts`
    - `contrarianSentimentSignal.ts`
    - `meanReversionSignal.ts`
    - `insiderActivitySignal.ts`
    - `qualityScoreSignal.ts`
    - `index.ts` (value pipeline config)

12. Create `server/src/services/signals/strategies/macro/` directory:
    - `macroRegimeSignal.ts`
    - `yieldCurveSignal.ts`
    - `sectorRotationSignal.ts`
    - `politicalRiskSignal.ts`
    - `etfRelativeValueSignal.ts`
    - `index.ts` (macro pipeline config)

### Phase 3: Integration (Priority: High) — Week 3-4
**Assigned to: Muldoon**

13. **Redesign scheduler** (`server/src/services/scheduler.ts`)
    - Per-strategy cron schedules
    - Strategy-aware pipeline runner
    - System maintenance jobs

14. **Schema migration** (`server/src/db/migrations/multi-strategy.ts`)
    - All ALTER TABLE statements from Section 5
    - New table creation
    - Data migration: classify existing positions/trades as `value` strategy

**Assigned to: Ellie**

15. **Activity feed per strategy** — Filter activity log by strategy
16. **Trade attribution** — Show which strategy triggered each trade
17. **Risk dashboard** — Drawdown charts, correlation matrix

### Phase 4: Polish & Learning (Priority: Medium) — Week 4-5

18. **Strategy-aware learning engine** — Evaluate signal accuracy per strategy
19. **Cross-strategy correlation monitoring**
20. **Monthly rebalance automation**
21. **Backtest framework** — Simulate strategies against historical data

### File Creation/Modification Summary

**New files (19):**
```
server/src/services/apis/fred.ts
server/src/services/apis/reddit.ts
server/src/services/apis/secEdgar.ts
server/src/services/apis/gdelt.ts
server/src/services/apis/stocktwits.ts
server/src/services/apis/newsapi.ts
server/src/services/apis/alphaVantage.ts
server/src/services/signals/strategies/momentum/index.ts
server/src/services/signals/strategies/momentum/newsVelocitySignal.ts
server/src/services/signals/strategies/momentum/socialBuzzSignal.ts
server/src/services/signals/strategies/momentum/volumeSpikeSignal.ts
server/src/services/signals/strategies/momentum/priceMomentumSignal.ts
server/src/services/signals/strategies/value/index.ts
server/src/services/signals/strategies/value/fundamentalValueSignal.ts
server/src/services/signals/strategies/value/contrarianSentimentSignal.ts
server/src/services/signals/strategies/value/meanReversionSignal.ts
server/src/services/signals/strategies/value/insiderActivitySignal.ts
server/src/services/signals/strategies/macro/index.ts
server/src/services/signals/strategies/macro/macroRegimeSignal.ts
server/src/services/signals/strategies/macro/yieldCurveSignal.ts
server/src/services/signals/strategies/macro/sectorRotationSignal.ts
server/src/services/strategyManager.ts
server/src/db/migrations/multi-strategy.ts
```

**Modified files (8):**
```
server/src/types.ts                    — Add StrategyType, strategy configs
server/src/services/tradingEngine.ts   — Strategy-aware trading
server/src/services/scheduler.ts       — Multi-cadence scheduling
server/src/services/signals/index.ts   — Route to strategy-specific pipelines
server/src/db/schema.ts                — Add new tables + columns
shared/src/types.ts                    — Add StrategyType to shared types
client/src/App.tsx                     — Strategy navigation
client/src/api/client.ts              — Strategy-filtered API calls
```

---

## 8. Type Definitions (shared)

Add to `shared/src/types.ts`:

```typescript
export type StrategyType = 'momentum' | 'value' | 'macro_etf';

export type SignalSource =
  // Existing
  | 'pe_ratio' | 'price_trend' | 'macro_trend'
  | 'google_trends' | 'social_sentiment' | 'news_sentiment'
  // Momentum signals
  | 'news_velocity' | 'social_buzz' | 'volume_spike'
  | 'price_momentum' | 'search_acceleration'
  // Value signals
  | 'fundamental_value' | 'contrarian_sentiment' | 'mean_reversion'
  | 'insider_activity' | 'quality_score'
  // Macro ETF signals
  | 'macro_regime' | 'yield_curve' | 'sector_rotation'
  | 'political_risk' | 'etf_relative_value';

export interface StrategyPerformance {
  strategyType: StrategyType;
  totalReturn: number;
  sharpeRatio: number | null;
  maxDrawdown: number;
  winRate: number;
  tradesCount: number;
  avgHoldingDays: number;
  periodStart: string;
  periodEnd: string;
}
```

---

## 9. Migration Path

The existing single-pipeline system continues to work during migration. The migration is additive:

1. **Day 1:** Run schema migration (new tables + columns). All existing trades/positions get `strategy_type = 'value'` as default.
2. **Week 1:** FRED + Reddit APIs operational. Macro data flowing.
3. **Week 2:** Strategy-specific signal modules complete. Can be tested independently via `/api/debug/strategy/:type/analyze/:symbol`.
4. **Week 3:** Trading engine refactored. Strategy manager live. Old single-pipeline scheduler replaced with multi-cadence scheduler.
5. **Week 4:** UI updated. All three strategies running in production. Learning engine evaluating per-strategy.

**Backward compatibility:** The old `analyzeStock()` and `analyzeETF()` functions remain as wrappers that route to the appropriate strategy pipeline based on asset type and context. Existing API endpoints continue to work; new `/api/strategies` endpoints are added alongside.

---

## 10. Success Metrics

After 30 days of operation, evaluate:

| Metric | Target |
|---|---|
| Momentum strategy trades per week | 10-30 |
| Value strategy trades per month | 5-15 |
| Macro ETF rebalances per month | 1-3 |
| Cross-strategy correlation | < 0.5 |
| Portfolio Sharpe ratio (combined) | > 0.5 |
| Max drawdown (any strategy) | < 15% |
| Signal data availability | > 90% of signals produce non-fallback data |
| API rate limit violations | < 1% of requests |

---

*This architecture transforms APEX from a single evaluation engine into a proper multi-strategy autonomous trading system. Each strategy has a clear purpose, independent capital, distinct signals, and appropriate time horizons. The risk management layer prevents any single strategy from dominating or endangering the portfolio.*


---

### Signal Engine Audit & Upgrade (2026-04-22)

**Author:** Malcolm (Data Engineer)
**Status:** Implemented
**Date:** 2026-04-22

# Signal Engine Audit & Upgrade Report

**Author:** Malcolm (Data Engineer)  
**Date:** 2025-07-18  
**Status:** Implemented — awaiting production validation

---

## Executive Summary

Audited all 13 signal/service files in the APEX signal engine. Found three critical gaps: (1) ETF macro signal (35% weight) relied on keyword-matching Finnhub news headlines instead of real economic data, (2) "social sentiment" was a news-volume proxy with no actual social data, and (3) news sentiment lacked velocity/urgency detection. Implemented fixes for all three by adding FRED economic data integration, Reddit buzz tracking, and news velocity/urgency scoring.

---

## Phase 1: Audit Findings

### What Works Well
- **Valuation signal** — Real Yahoo Finance fundamentals (P/E, P/B, div yield, 52-week range). Market-cap-tier adjustments. Solid.
- **Trend signal** — SMA crossover logic with volume confirmation. Handles partial data (50-199 days). Sound methodology.
- **Signal aggregation** — Dynamic weight redistribution when a signal reports confidence < 0.05. Prevents low-quality signals from diluting the composite.
- **Graceful degradation** — All signals return neutral (score=50, confidence=0.1) on failure. Never throw.
- **ETF vs stock dispatch** — Separate pipelines with appropriate weight profiles.
- **LLM conviction boost** — Qualitative overlay that rewards strong signal+reasoning alignment.

### Critical Gaps (Now Fixed)

#### 1. Macro Signal: Keyword Matching → FRED Economic Data (HIGHEST IMPACT)
- **Before:** `analyzeMacroTrend()` in `etfSignals.ts` scanned Finnhub news headlines for words like "inflation", "rate hike", "recession". This carried 35% weight in the ETF pipeline — the single largest signal was based on keyword counting.
- **After:** New `analyzeMacroRegime()` pulls 7 FRED series (CPI, unemployment, GDP growth, PMI, fed funds rate, yield curve spread, initial jobless claims). Classifies macro regime as growth/slowdown/recession/recovery/stagflation. Applies sector-specific adjustments (e.g., utilities outperform in recession, tech in growth).
- **Files:** `server/src/services/data/fredClient.ts`, `server/src/services/signals/macroRegimeSignal.ts`

#### 2. Social Sentiment: News Proxy → Reddit Integration
- **Before:** `deriveSocialProxy()` estimated social buzz from news article count and intensity. No real social data.
- **After:** `getSocialBuzz()` queries Reddit (r/wallstreetbets, r/stocks, r/investing) for real mention counts, engagement-weighted sentiment, and buzz velocity. Falls back to news proxy if Reddit unavailable.
- **Files:** `server/src/services/data/redditClient.ts`, `server/src/services/signals/sentimentSignal.ts`

#### 3. News Sentiment: Static → Velocity/Urgency-Aware
- **Before:** Simple recency-weighted average of keyword-matched sentiment. All sources treated equally. No concept of "breaking news" vs stale coverage.
- **After:** Added news velocity detection (articles-per-hour acceleration), urgency keyword scanning (FDA approval, SEC investigation, bankruptcy, etc.), and source quality weighting (Reuters/Bloomberg 1.4x, CNBC 1.3x, blog 0.6x). New composite: news 60%, social 25%, velocity/urgency 15%.
- **Files:** `server/src/services/signals/sentimentSignal.ts`

### Known Limitations (Not Fixed)

| Issue | Impact | Why Deferred |
|-------|--------|--------------|
| Finnhub sentiment uses keyword matching, not NLP | Moderate — misses sarcasm, context | Would need a paid NLP API; keyword matching is adequate for headline analysis |
| Google Trends CAPTCHA failures | Low — dynamic weight redistribution already excludes it when confidence < 0.05 | Google's anti-bot detection; no reliable fix without proxy rotation |
| Learning engine has no evaluated trades yet | Low for now — will matter at scale | System too new; needs 5+ trades with outcomes to start calibrating |
| No earnings calendar signal | Moderate — could improve pre-earnings positioning | Needs Finnhub premium or alternative data source |

---

## Phase 2: New Data Sources

### FRED API Client (`fredClient.ts`)
- **Series tracked:** CPIAUCSL (CPI), UNRATE (unemployment), A191RL1Q225SBEA (GDP growth), ISM_PMI (PMI), FEDFUNDS (fed funds rate), T10Y2Y (yield curve spread), ICSA (initial claims)
- **Cache:** SQLite, 6-hour TTL (economic data updates slowly)
- **Regime classification:** Maps indicators to 5 regimes: growth, slowdown, recession, recovery, stagflation
- **API key:** Requires `FRED_API_KEY` env var (free at fred.stlouisfed.org)
- **Fallback:** Returns `unknown` regime with confidence 0.15 if API unavailable

### Reddit Buzz Client (`redditClient.ts`)
- **Subreddits:** r/wallstreetbets, r/stocks, r/investing
- **Metrics:** Mention count, engagement-weighted sentiment (upvotes × 1 + comments × 3), buzz velocity (24h vs prior 24h), buzz level classification
- **Cache:** SQLite, 30-minute TTL (social data moves fast)
- **No API key needed** — uses public `.json` endpoints
- **Fallback:** Returns null if Reddit unavailable; sentiment signal falls back to news proxy

---

## Phase 3: Signal Weight Architecture

### Stock Pipeline (unchanged)
| Signal | Weight | Source |
|--------|--------|--------|
| Valuation | 35% | Yahoo Finance fundamentals |
| Trend | 25% | Price/volume history |
| Sentiment | 20% | Finnhub news + Reddit buzz (upgraded) |
| Search Interest | 20% | Google Trends |

### ETF Pipeline (macro signal upgraded)
| Signal | Weight | Source |
|--------|--------|--------|
| Macro Trend | 35% | **FRED economic data (upgraded from keyword matching)** |
| Sector Momentum | 25% | Price trend analysis |
| Market Sentiment | 20% | Finnhub news + Reddit buzz (upgraded) |
| Search Interest | 10% | Google Trends |
| Valuation | 10% | Yahoo Finance fundamentals |

---

## Recommendations for Other Agents

### Muldoon (Trading Engine)
- No trading engine changes needed — signal interface (`SignalResult`) unchanged.
- Consider adding a **regime-aware position sizing modifier**: reduce max position size during `recession` or `stagflation` regimes, increase during `growth`.
- The macro regime data is available via `classifyMacroRegime()` if the trading engine wants to consume it directly.

### Ellie (Frontend)
- New signal sources should be visible in the analysis detail view. The `SignalResultDTO` structure is unchanged, but the `source` field will now include richer metadata.
- Consider adding a **macro regime indicator** to the dashboard (growth/slowdown/recession/recovery/stagflation with color coding).
- Reddit buzz data could power a "Social Sentiment" card showing mention velocity and subreddit breakdown.

### Wu (Testing)
- Existing 19 signal tests should still pass (interfaces unchanged).
- New test coverage needed for: FRED client caching/fallback, Reddit client parsing, macro regime classification logic, sentiment velocity scoring.
- Mock FRED/Reddit API responses for deterministic tests.

---

## Verification

- **TypeScript build:** `npx tsc --noEmit` passes with zero errors.
- **Interface compatibility:** All new signals return standard `SignalResult` (score 0-100, confidence 0-1, direction bullish/bearish/neutral). No type changes needed.
- **Backward compatibility:** Existing stock pipeline unmodified. ETF pipeline swapped one analyzer function with identical interface.
- **Graceful degradation:** FRED unavailable → neutral macro signal (confidence 0.15). Reddit unavailable → falls back to news proxy. No crashes.

---

## Environment Setup

Add to `.env`:
```
FRED_API_KEY=your_fred_api_key_here
```
Get a free key at https://fred.stlouisfed.org/docs/api/api_key.html

No other environment changes needed. Reddit uses public endpoints (no key).

---

## Azure Container Apps Deployment Architecture

**Date:** 2025-07-25  
**Author:** Muldoon (Backend Dev)  
**Status:** Implemented  

### Context
APEX needs a cloud deployment pipeline. The monorepo (client/server/shared) must be containerized and deployed to Azure.

### Decision
- **Two-container architecture** on Azure Container Apps: `apex-client` (Nginx + React build, external ingress) and `apex-api` (Node.js, internal ingress only).
- **Nginx reverse proxy** on the client container forwards `/api/*` to the API container's internal FQDN — no CORS needed, single public endpoint.
- **SQLite persistence** uses an EmptyDir volume at `/data/apex.db`. This is ephemeral — data survives container restarts but not re-provisioning. For production durability, migrate to Azure File Share or Azure SQL.
- **Managed identity** for ACR pull — no admin credentials stored anywhere.
- **OIDC** for GitHub Actions → Azure authentication (federated credentials, no secrets rotation needed).
- **Single-replica API** (`maxReplicas: 1`) because SQLite doesn't support concurrent writers. Client scales to 3 replicas.
- **Health probes** on both containers: API uses `/api/status`, client uses `/`.

### Alternatives Considered
- Azure App Service: Simpler but less control over multi-container networking.
- Azure Kubernetes Service: Overkill for two containers.
- Postgres instead of SQLite: Better for production but adds complexity and cost. Deferred.

### Impact
- CI/CD deploys on every push to `main` via GitHub Actions.
- Six GitHub secrets required: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_RG`, `FINNHUB_API_KEY`, `OPENAI_API_KEY`.
- Bicep infra is idempotent — safe to re-run.

---

## Branch Protection for `master` and `main` — BLOCKED on Permissions

**Author:** Muldoon (Backend Dev)  
**Date:** 2025-07-25 (re-confirmed 2025-07-25)  
**Status:** Blocked — requires admin action by Jan G.

### Context
Jan G. requested branch protection on `master` and `main` in `jgezelscorp/Apex`:
- Require 1 PR approval before merge
- Dismiss stale approvals on new commits
- Admin-only bypass

### Outcome
**Could not apply.** The authenticated GitHub account (`jangezels_microsoft`) has only `pull` (read) access. Both the rulesets API and classic branch protection API require **admin** permissions and return 404 without them. Confirmed remote branches: `main`, `master`, `dependabot/npm_and_yarn/basic-ftp-5.2.2`.

### Action Required
Jan G. needs to choose one option:

#### Option A: Grant admin access to `jangezels_microsoft`
Go to https://github.com/jgezelscorp/Apex/settings/access → invite `jangezels_microsoft` as Admin → re-run this task.

#### Option B: Configure via GitHub UI
1. Go to https://github.com/jgezelscorp/Apex/settings/branches
2. Add branch protection rule for `master`:
   - ✅ Require pull request before merging (1 approval)
   - ✅ Dismiss stale approvals on new commits
   - Leave "Do not allow bypassing" unchecked (admin can bypass)
3. Repeat for `main`

#### Option C: Use gh CLI as repo owner
```bash
gh auth login   # authenticate as the repo owner account
gh api repos/jgezelscorp/Apex/branches/master/protection --method PUT --input - <<< '{"required_pull_request_reviews":{"required_approving_review_count":1,"dismiss_stale_reviews":true},"enforce_admins":false,"required_status_checks":null,"restrictions":null}'
# Repeat replacing master with main
```

### JSON payload ready to apply once permissions are resolved:
```json
{
  "required_status_checks": null,
  "enforce_admins": false,
  "required_pull_request_reviews": {
    "dismiss_stale_reviews": true,
    "require_code_owner_reviews": false,
    "required_approving_review_count": 1
  },
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false
}
```


---

## ACR Admin Credentials for Container App Deployments (2026-04-22)

**By:** Muldoon (Backend Dev)  
**Status:** Implemented — Live in Production  
**Date:** 2026-04-22

### Context

APEX deployment to Azure Container Apps required pulling container images from Azure Container Registry (ACR). Initial design used managed identity + AcrPull role assignment, but the GitHub Actions OIDC service principal has **Contributor** role only—insufficient to create Microsoft.Authorization/roleAssignments resources.

### Decision

Switched from managed identity + role assignment to **ACR admin credentials** for Container App registry authentication. This avoids the roleAssignment permission requirement entirely and works with Contributor-only SP permissions.

### Trade-offs

**Advantages:**
- ✅ Works with Contributor-only service principal permissions
- ✅ Simpler Bicep (no managed identity resource or role assignment logic)
- ✅ Enabled successful deployment (9 runs, 4 fixes, then live)

**Disadvantages:**
- ⚠️ Admin credentials are less secure than managed identity (shared secret vs RBAC)
- ⚠️ Credentials stored as Container App secrets (must rotate periodically)

### Future Improvement

When Jan G. grants the service principal **Owner** or **User Access Administrator** role on the resource group, revert to managed identity + AcrPull role assignment for improved security posture and reduced credential rotation overhead.

### Affected Files

- infra/acr.bicep — ACR creation with admin credentials export
- infra/main.bicep — Secret binding to Container Apps
- infra/container-app-api.bicep — API registry config
- infra/container-app-client.bicep — Client registry config
- infra/foundation.bicep (new) — Foundation deployment phase

### Deployment Result

- **Date:** 2026-04-22, 13:07 UTC
- **Pipeline runs:** 9 (4 fixes applied iteratively)
- **Client URL:** https://apex-client.jollyflower-67b1d43f.swedencentral.azurecontainerapps.io
- **API FQDN:** apex-api.internal.jollyflower-67b1d43f.swedencentral.azurecontainerapps.io
- **Status:** ✅ LIVE

---

## Upgrade Node.js Runtime to 26.14.0 Active LTS & better-sqlite3 v13 (2026-12-04)

**By:** Muldoon (Backend Dev)  
**Status:** Implemented (branch `chore/upgrade-node-26-lts`, awaiting merge)  
**Date:** 2026-12-04

### Context

The API container (`Dockerfile.api`) was still on unpinned `node:20-alpine` and the client build stages (`Dockerfile.client`) were on `node:22.23.5-alpine`. The user requested upgrading to the latest Node.js LTS release with all security patches applied and verifying end-to-end functionality.

### Decision

1. **Pin Node.js 26.14.0 LTS (`Lithium`) by digest** across all Node stages in `Dockerfile.api` and `Dockerfile.client`:
   `node:26.14.0-alpine@sha256:0b8e30cad39525bc7475b098af04fae90f37a981945a51bc129288087ec9129f`
   (Includes all patches from the Nov 11, 2026 Node.js security release `v26.13.1`.)
2. **Preserve `nginx:1.30.7-alpine`** digest-pinned runtime stage in `Dockerfile.client`.
3. **Upgrade `better-sqlite3` from `^11.7.0` to `^13.2.0`** in `server/package.json` (and `package-lock.json`):
   - `better-sqlite3@11.10.0` fails native compilation against Node 26 due to removed V8 APIs.
   - `better-sqlite3@13.2.0` uses N-API (`node-addon-api@^8.0.0`), requires Node >= 22, and compiles/runs cleanly on Node 26.
4. **Use `npm ci --ignore-scripts` in `Dockerfile.api` Stage 1 (`deps`)** so TypeScript builds do not require Python/C++ toolchains in the deps stage; native compilation remains in Stage 3 (`production`) with `python3 make g++`.
5. **Enforce `node -v == v26.14.0` in `.github/workflows/deploy.yml`** before pushing `apex-api`, mirroring the `nginx -v` check on `apex-client`.

### Impact

- **Local dev / CI:** Requires Node >= 22 (`better-sqlite3@^13.2.0` engine constraint); Node 26.14.0 LTS recommended.
- **No public API or schema changes.** All 82 server unit tests, full workspace build, and end-to-end Docker container health checks pass.

