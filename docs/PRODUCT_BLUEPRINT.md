# Cycle Intelligence — Product Blueprint

**Status:** Phase 0 / foundation  
**Product:** Commercial quantitative market research and portfolio intelligence  
**Initial markets:** India, United States, Gold, Commodities  
**Design direction:** Institutional research terminal

## Product thesis

Cycle Intelligence is a research platform for investigating market cycles, testing investment hypotheses and understanding portfolio risk. It must distinguish observed data, derived statistics, model estimates and hypotheses. It is not a signal-selling service and must never imply certainty about future prices.

## Product principles

1. Reproducibility: every result is tied to data versions, code versions, parameters and timestamps.
2. Point-in-time correctness: only information available at the simulated decision time may be used.
3. Benchmark fairness: strategies are compared with appropriate total-return benchmarks, cash returns, costs and exposure.
4. Uncertainty first: show sample size, confidence intervals, sensitivity and limitations.
5. No fabricated live data: unavailable feeds are clearly marked unavailable.
6. User privacy: portfolio holdings are private, tenant-scoped and never exposed across accounts.
7. Commercial readiness: auditability, accessibility, security and clear product disclosures.

## Personas

- Research analyst: explores cycle hypotheses and validates them statistically.
- Portfolio manager / serious investor: evaluates exposures, drawdowns and scenarios.
- Subscriber: consumes research briefs and saved dashboards.
- Administrator: manages data vendors, entitlements, users and audit records.

## Product modules

### 1. Market Observatory
Market universe, instrument search, price/total-return series, corporate actions, currency conversion, macro indicators, source and freshness metadata.

### 2. Cycle Studio
Benner's A/B/C dates as one hypothesis among others; user-defined cycle definitions; spectral and autocorrelation diagnostics; regime overlays; event annotations.

### 3. Research Lab
Reproducible backtests, benchmark comparisons, transaction costs, slippage, cash yield, rebalance rules, walk-forward splits, parameter sensitivity and experiment registry.

### 4. Macro Monitor
Inflation, policy rates, bond yields, yield curves, credit conditions, liquidity proxies and commodity-specific supply/demand indicators where licensed data permits.

### 5. Scenario Studio
Scenario assumptions, historical analogues, Monte Carlo or bootstrap distributions, confidence bands and explicit model limitations. No deterministic price targets presented as facts.

### 6. Portfolio Intelligence
Private holdings, asset allocation, concentration, currency and sector exposure, drawdown analysis, benchmark comparison and scenario stress tests.

### 7. Research Library
Versioned research notes, source citations, charts, downloadable reports and saved experiments.

## Target architecture

The current repository is a static GitHub Pages site. The first release remains deployable as a static site while the platform is separated into independently testable services.

- Web: Next.js + TypeScript + accessible component system.
- Analytics: Python + FastAPI, pandas, NumPy, SciPy, statsmodels.
- Persistence: PostgreSQL; Supabase is a candidate managed service, subject to security and tenancy review.
- Jobs: scheduled ingestion and asynchronous research jobs.
- Data: vendor adapters behind a normalized market-data interface.
- Deployment: Vercel or equivalent for web/API; managed PostgreSQL; CI checks.
- Observability: structured logs, job status, data freshness and error monitoring.

## Data model (initial entities)

- instruments, exchanges, asset_classes, currencies
- price_bars, corporate_actions, total_return_series
- macro_series, macro_observations, source_catalog
- cycle_definitions, cycle_events, hypotheses
- research_experiments, experiment_runs, run_metrics
- portfolios, portfolio_positions, portfolio_snapshots
- users, organizations, memberships, entitlements
- audit_events

Every time series must include source, observation date, publication/availability timestamp where relevant, ingestion timestamp, currency, unit, adjustment basis and quality status.

## Delivery sequence

### Phase 0 — Foundation
Repository audit, product blueprint, research protocol, institutional prototype. **In progress.**

### Phase 1 — Data integrity
Instrument master, source registry, ingestion contracts, adjusted prices, validation tests, freshness monitoring.

### Phase 2 — Research engine
Return calculations, benchmark engine, transaction costs, risk metrics, walk-forward testing, bootstrap and permutation tests.

### Phase 3 — Cycle research
Benner hypothesis encoding, alternative cycle models, cycle detection, regime analysis and sensitivity tests.

### Phase 4 — Macro and commodities
Macro series, commodity benchmarks, roll methodology for futures, FX normalization and cross-asset analysis.

### Phase 5 — Portfolio intelligence
Secure portfolio accounts, holdings import, exposure and risk analytics, stress testing.

### Phase 6 — Commercial release
Authentication, tenant isolation, billing/entitlements, research library, report exports, security review and operational monitoring.

## Release gates

No strategy can be labelled validated until it has:
- a documented hypothesis and fixed evaluation protocol;
- point-in-time or otherwise defensible data;
- an explicit benchmark and investable implementation assumptions;
- costs, cash returns and corporate actions handled;
- train/validation/test separation or walk-forward evaluation;
- uncertainty estimates and multiple-testing controls;
- a reproducible run record and independent review.

## Non-goals for the first release

- Brokerage execution or order routing.
- Guaranteed forecasts or automatic buy/sell instructions.
- Unlicensed redistribution of exchange/vendor data.
- AI-generated market claims without traceable evidence.
