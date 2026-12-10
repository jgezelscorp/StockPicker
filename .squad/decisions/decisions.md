# APEX Team Decisions

## Architecture & Data Integration

### Alpha Vantage → Yahoo Finance Migration
**Date:** 2026-04-16  
**Contributors:** Muldoon  
**Status:** Approved

Extended fundamentals (PEG ratio, analyst target, EV multiples, margins) now sourced from Yahoo Finance quoteSummary instead of Alpha Vantage. Rationale: Yahoo Finance free tier is more stable and consistent than AV's 5-req/min and 25-req/day limits. AlphaVantage.ts retained for optional future use.

### Analysis Runs Observability
**Date:** 2026-04-16  
**Contributors:** Muldoon, Ellie  
**Status:** Approved

Added `analysis_runs` database table and `GET /api/analysis-runs` endpoint for pipeline visibility. Frontend displays recent runs in ActivityLog.tsx with duration, stock count, signal/trade/error metrics. Enables real-time monitoring of system throughput and error patterns.

### Fundamental Fields Expansion
**Date:** 2026-04-16  
**Contributors:** Muldoon  
**Status:** Approved

MarketData interface extended with 7 new fields for richer valuation context:
- `peg_ratio` — Growth-adjusted P/E for growth stock evaluation
- `analyst_target_price` — Consensus analyst price targets
- `book_value` — Per-share book value for P/B ratio context
- `ev_to_revenue` — Enterprise value multiple (cyclical stock indicator)
- `ev_to_ebitda` — EV multiple before D&A (asset-heavy company context)
- `earnings_quarterly_growth` — Quarter-over-quarter earnings momentum
- `operating_margin` — Operating efficiency metric

Malcolm's signal analyzers (Valuation 35% weight) now have richer fundamental inputs. No breaking changes; existing signals continue to work with partial data.

---

## Frontend Patterns & Components

### ActivityLog Real-Time Architecture
**Date:** 2026-04-16  
**Contributors:** Ellie  
**Status:** Approved

ActivityLog.tsx implements SSE streaming + REST initial fetch + deduplication pattern. Connected to `/api/logs/stream` for real-time tail. Supports verbosity (1-5) filtering, category/level filtering, pause/resume, and auto-scroll. "Recent Analysis Runs" collapsible panel added for pipeline observability.

### Stock Detail Modal Multi-Timeframe Charts
**Date:** 2026-04-15  
**Contributors:** Ellie  
**Status:** Approved

StockDetailModal.tsx renders 6 timeframes (1D/1W/1M/3M/1Y/3Y) with interactive multi-chart layout: price/volume, technical indicators (SMA/EMA/RSI/MACD/Bollinger), metrics grid. Recharts `syncId` syncs cursor across charts. Indicator series conditionally rendered per timeframe availability. Clickable symbols throughout Discovery, Portfolio, Dashboard now open modal.

---

## Trading Engine & Execution

### Trading Threshold Overhaul
**Date:** 2026-04-17  
**Contributors:** Malcolm (Data Engineer)  
**Status:** Implemented

After 10 analysis runs with zero trades, investigation revealed minTradeConfidence threshold (72%) was mathematically unreachable — signal capability maxed at ~55%. Solution: (1) Lower threshold to 0.55 (realistic), (2) Add LLM conviction boost (+15-25% when LLM agrees), (3) Implement tiered position sizing (40% at 55-65% confidence, up to 100% at 85%+), (4) Add soft-buy logic for near-boundary trades. Result: 3 trades executed (MSFT 24@$392, JNJ 40@$240, BAC 182@$53). Tiered sizing manages risk on marginal signals; learning engine ready for feedback-based tuning.

**Files Modified:** `server/src/types.ts`, `server/src/services/scheduler.ts`, `server/src/services/tradingEngine.ts`, `server/src/services/signals/index.ts`

### Event-Driven Stock Discovery
**Date:** 2026-04-17  
**Contributors:** Muldoon (Backend Dev)  
**Status:** Implemented

Added LLM-powered news analysis service to discover stocks aligned with macro events. Pipeline: Finnhub headlines → LLM analysis (geopolitical, policy, sector catalysts, commodity moves) → JSON response parsed for beneficiary stocks/ETFs. Runs every 4 hours integrated into analysis pipeline; adds stocks with discovery_reason, discovery_event, discovered_at metadata. Result: 31 new stocks discovered; 4 macro events identified (OPEC+ cuts → energy beneficiaries, AI chip shortage, interest rate volatility, tech regulation). Graceful fallback if Finnhub/LLM unavailable. Cost: ~0.5¢ per discovery run.

**Files Created:** `server/src/services/eventDrivenDiscovery.ts`  
**Files Modified:** `server/src/db/schema.ts`, `server/src/services/scheduler.ts`, `server/src/routes/api.ts`

### ETF Signal Tuning — Longer-Horizon Analysis
**Date:** 2026-04-17  
**Contributors:** Malcolm (Data Engineer)  
**Status:** Implemented

Retuned all 5 ETF signal analyzers for genuinely longer-term investment horizons per user directive: "ETFs require fundamentally different analysis strategy." Parameter changes across the suite:

| Parameter | Before | After | Rationale |
|-----------|--------|-------|-----------|
| Macro half-life | 7d | 18d | Slower signal decay for 6-12mo horizons |
| Macro keywords | 26 | 54 | Expanded geopolitical/policy coverage |
| Sector lookback | 20/60d | 40/120/200d | Cascading windows: tactical/medium/structural |
| Sentiment half-life | 3d | 7d | Dampen daily noise, preserve consensus |
| Volatility penalty | 10× | 6× | Patient with normal sector dips |
| Pipeline: Macro weight | 30% | 35% | Dominates ETF decision-making |
| Pipeline: Search weight | 15% | 10% | Reduced short-term noise |
| Valuation metrics | P/E, Yield | P/E, P/B, Yield | Added book-value context |
| Consensus amplification | N/A | +5% boost when 3+ sources align | Amplify institutional signals |

Impact: ETF analysis no longer penalizes for daily volatility; macro signals dominate; sector rotations captured at multiple time horizons.

**Files Modified:** `server/src/services/signals/etfSignals.ts`

### ETF-Specific Trading Rules & Thresholds
**Date:** 2026-04-17  
**Contributors:** Muldoon (Backend Dev)  
**Status:** Implemented

Introduced separate trading thresholds for ETFs vs stocks in trading engine. Both `shouldBuy()` and `shouldSell()` now accept `assetType` parameter and apply different confidence, stop-loss, and holding constraints:

| Parameter | Stock | ETF | Rationale |
|-----------|-------|-----|-----------|
| Stop-loss | -8% | -15% | Diversified instruments absorb volatility better |
| Buy confidence | 55% | 60% | Higher bar to enter larger positions |
| Sell confidence | 40% | 50% | Need stronger conviction to exit long-horizon vehicles |
| Protective sell trigger | -0.1 | -0.25 | Mild bearish signals are noise for ETFs |
| Max position % | 15% | 20% | Lower beta justifies larger allocation |
| Min holding period | 0d | 14d | Prevent premature exits on short-term noise |
| Emergency override | -16% (2× stop) | -30% (2× stop) | Force-exit if catastrophic loss despite hold period |

Impact: ETFs no longer sold on same short-term triggers as individual stocks; 14-day minimum hold prevents whipsaws while emergency override prevents holding through true crashes. Trade rationale annotated with `[ETF]` or `[Stock]` tags for audit trail.

**Files Modified:** `server/src/services/tradingEngine.ts`, `server/src/services/scheduler.ts`

---

## Deployment & Infrastructure

### Nginx Proxy Host Header Fix for Azure Container Apps
**Date:** 2025-01-30  
**Contributors:** Muldoon (Backend Dev)  
**Status:** Implemented

The deployed APEX app was returning Azure's "Error 404 - This Container App is stopped or does not exist" when the client nginx proxied API requests to the internal API container. Root cause: `nginx.conf.template` used `proxy_set_header Host $host`, setting the Host header to the client's public hostname rather than the API's internal hostname. Azure Container Apps uses the Host header for internal routing via Envoy proxy; receiving a mismatched header resulted in 404.

Solution: Changed proxy configuration to `proxy_set_header Host $proxy_host`, which uses nginx's variable containing the hostname from the `proxy_pass` directive. This tells Azure Container Apps to route the request to the correct internal container.

**Files Changed:** `nginx/nginx.conf.template` (line 16)  
**Commit:** `b1871e9` - fix: use $proxy_host for nginx API proxy Host header

### Security Dependency Patching & GitHub Actions Node 24 Upgrade
**Date:** 2026-12-04  
**Contributors:** Muldoon (Backend Dev)  
**Status:** Approved

Resolved all 90 open GitHub Dependabot vulnerability alerts (5 critical, 32 high, 47 medium, 6 low) across 317 locked packages without requiring `package.json` overrides or breaking changes. Upgraded GitHub Actions workflow steps to Node 24 runners.

**Key Technical Choices:**
1. **Express 4.22.3:** Patches proxy-addr (critical), body-parser (high), qs (medium) without Express 5 breaking changes.
2. **node-cron 4.6.0:** Eliminates uuid@8.3.2 dependency; `scheduler.ts` updated to import ScheduledTask type directly.
3. **vitest 4.1.12 + vite 6.4.6:** Aligns versions, eliminates nested vite@5.4.21/esbuild@0.21.5 stack; all 82 tests pass.
4. **axios 1.21.1, react-router-dom 7.18.7, tsx 4.23.15:** Patches transitive vulnerabilities.
5. **Lockfile hygiene:** Normalized all 323 tarball URLs in `package-lock.json` to `https://registry.npmjs.org/` (compliance).
6. **GitHub Actions:** Upgraded `.github/workflows/deploy.yml` to `actions/checkout@v7` and `azure/login@v3` (Node 24 compatible).

**Verification:**
- OSV/GHSA audit across 317 locked packages: **0 vulnerabilities**
- TypeScript typechecks, full build, 82/82 server tests: all pass
- Docker builds (api + client) and end-to-end smoke tests: verified

**Impact:**
- All Dependabot critical/high severity vulnerabilities eliminated
- Zero breaking changes; existing signals and analytics continue unchanged
- GitHub Actions workflows now Node 24 compatible
