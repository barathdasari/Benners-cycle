# Research Methodology and Validation Standard

**Status:** Proposed mandatory standard for Cycle Intelligence.

## 1. Hypothesis registration

Before examining test-period results, record:
- hypothesis, rationale and expected mechanism;
- assets, universe, sample period and frequency;
- signal definition and decision timestamp;
- entry, exit, sizing and rebalance rules;
- benchmark and cash proxy;
- costs, slippage, taxes and FX assumptions;
- primary metric, secondary metrics and rejection criteria.

Changes after seeing results create a new experiment version.

## 2. Data integrity

- Preserve raw vendor data separately from normalized data.
- Store source, retrieval timestamp, observation timestamp and publication timestamp.
- Adjust equity prices for splits and dividends; distinguish price return from total return.
- Handle delisted securities and historical index constituents where the universe requires them.
- For futures, document contract selection, expiry, roll dates and roll-yield treatment.
- Convert currencies using a documented timestamp and FX source.
- Never forward-fill a value across a period where it was not yet published.
- Flag missing, stale, duplicated, outlier and revised observations.

## 3. Backtest controls

- Signals are computed using information available at the decision time.
- Trades occur no earlier than the next realistically executable price.
- Include commissions, spread, slippage, market impact assumptions and relevant taxes.
- Include cash yield and financing costs where applicable.
- Avoid survivorship and look-ahead bias.
- Separate development, validation and untouched test periods.
- Prefer rolling or expanding walk-forward evaluation over a single lucky split.
- Compare with buy-and-hold, cash and a simple baseline strategy.

## 4. Metrics

Report CAGR, annualized volatility, Sharpe, Sortino, maximum drawdown, drawdown duration, Calmar, turnover, exposure, hit rate, average win/loss, tail loss and benchmark-relative return. State the return frequency, annualization factor, risk-free proxy and treatment of cash.

A metric is not meaningful without sample size, period, benchmark and implementation assumptions.

## 5. Statistical inference

- Use confidence intervals for key performance estimates.
- Use block bootstrap or other dependence-aware resampling for serially correlated returns.
- Use permutation tests with a null that preserves relevant structure where possible.
- Correct for multiple comparisons when many cycles, parameters, assets or date shifts are explored (e.g. Holm or false-discovery-rate controls).
- Report effect size and uncertainty, not only p-values.
- Check sensitivity to start/end dates, rebalance timing, costs and parameter perturbations.
- Treat data-mined discoveries as exploratory until independently tested.

## 6. Cycle-specific safeguards

- Encode Benner's original dates and phase meanings as a versioned hypothesis, not as verified market turning points.
- Define event windows and tolerance bands before scoring.
- Score peaks, troughs and directional regimes separately.
- Compare against random dates, shifted dates and simple periodic baselines.
- Avoid retroactively widening windows to turn misses into hits.
- Test each asset class independently; do not assume an equity-cycle rule transfers to gold or futures.
- Distinguish cycle alignment from causal explanation.

## 7. Output language

Permitted: observed, estimated, historically associated, in-sample, out-of-sample, uncertain, not statistically distinguishable.

Avoid: guaranteed, certain, will crash, risk-free, proven predictor.

Every chart and research card should expose data coverage, as-of date, source, methodology version and important caveats.
