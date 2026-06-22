# Phase 1 — Master Plan & Phase Map

The meta-phase. Phase 0 locked *what* we're building and *why*. This phase locks the **data
decision**, maps every remaining phase with a definition-of-done, and fits the whole thing into a
weekend. For theory see `../CONCEPTS.md`; for the original scope see `phase-0-planning.md`.

**Documentation convention:** every phase file carries a `## Defense` section — the interviewer
probes that phase invites, with the answers. Written *as we build*, so by the end this folder is a
cold-readable interview prep pack. The data defense below is the first entry.

---

## 1. The data — final decision

**Both universes use real market data.** Daily adjusted close (dividends + splits adjusted) →
log returns. No synthetic data; this is a hands-on project meant to read like real quant work.

### 1.1 Universe 1 — 11 multi-asset ETFs (the correctness harness)
`SPY, EFA, EEM` (equities) · `TLT, AGG, TIP, LQD, HYG` (bonds) · `VNQ, DBC, GLD` (real assets).

- **Source:** yfinance (Stooq fallback).
- **Window:** ~2007 → present. Start is bounded by the youngest constituent (HYG, inception
  Apr 2007) so all 11 coexist for the whole sample. Document this constraint.
- **Job:** prove the engine is *correct* in a benign, well-conditioned regime — not to prove the
  thesis. Low N (11) → Σ is well-conditioned → MVO should behave here. If HRP only ties MVO on
  this universe, that's an honest result, not a failure.

### 1.2 Universe 2 — ~100+ S&P 500 stocks, point-in-time (the thesis engine)
- **Source:** point-in-time membership reconstructed from the historical add/drop record; prices
  pulled **delisting-aware** (include names that later left the index).
- **Job:** prove the thesis. ~100 names on a 1–2yr trailing window pushes N toward T → sample Σ
  goes near-singular → condition number explodes → MVO weights detonate (giant long/short,
  flipping every rebalance) while HRP stays calm. **That contrast is the deliverable.**
- **Survivorship handling (the maturity signal):** we do *not* use today's S&P 500 list — that's
  pre-selected winners. We reconstruct who was in the index at each rebalance date, pull delisted
  tickers' prices where the source has them, and **measure + disclose the coverage gap** so the
  residual bias is bounded, not hidden. Verifying provider coverage is a Phase 2 build task.

### 1.3 Why two universes (the spine of the data choice)
They are not redundant — they test two different claims:

| | Universe 1 (11 ETFs) | Universe 2 (~100 stocks) |
|---|---|---|
| Regime | Benign, well-conditioned Σ | Ill-conditioned, near-singular Σ |
| Proves | The engine is correct | The thesis (MVO fails, HRP holds) |
| HRP has structure to find | Yes — distinct asset-class clusters | Yes — sector clusters |
| Risk it stresses | None (sanity) | Matrix inversion / estimation error |

### Defense — likely interviewer probes on the data
- **"Why these 11 ETFs?"** It's asset *allocation* — across asset classes, not stock-picking.
  These span distinct risk families (US/intl/EM equity, Treasuries/agg/TIPS/IG/HY credit, REITs,
  commodities, gold). HRP's job is to *discover* that structure, so the data must actually contain
  group structure — 11 multi-asset ETFs give a real dendrogram; 11 tech stocks (all ρ≈0.8) would
  give a meaningless one.
- **"Why also a 100-stock universe?"** To manufacture the ill-conditioned regime the thesis is
  about. You can't show MVO detonates without building the case where it should. Single asset
  class (equities) on purpose — highly cross-correlated → near-parallel rows in Σ → worst case
  for inversion.
- **"How did you avoid survivorship bias?"** Point-in-time membership, not today's list, plus
  delisting-aware prices, with the coverage gap quantified and disclosed.
- **"Why log returns?"** They add across time, which is what you want for covariance estimation;
  standard, and we stay consistent (never mix with arithmetic).
- **One-line summary:** *"Two universes test two things — the ETF basket proves the engine is
  correct in a benign regime; the stock basket manufactures the ill-conditioned regime where MVO
  is supposed to fail, so I can show it does and HRP doesn't."*

---

## 2. Phase map (definition-of-done per phase)

Linear numbering. Phases 2–4 are plumbing; the research payoff is 5–6.

- **Phase 2 — Data layer.**
  *Done when:* both universes pull reproducibly to a clean, date-aligned log-returns panel;
  missing data handled and documented; Universe 2 coverage gap measured. No modelling yet.

- **Phase 3 — Engine + benchmarks.**
  *Done when:* HRP (distance → clustering → quasi-diagonalization → recursive bisection) and the
  5 contestants (1/N, inverse-vol, min-variance, risk parity, MVO) all live behind one
  `weights = method(returns_window)` interface, unit-checked (weights sum to 1, sane on toy data).
  **Covariance estimator must be pluggable** (sample / Ledoit-Wolf at minimum) so Phase 6's
  denoising comparison is a config swap, not a rewrite.

- **Phase 4 — Backtest harness.**
  *Done when:* rolling walk-forward runs any method over either universe — trailing-window
  estimate → hold → realized next-period return → roll — with transaction costs and **provably no
  lookahead**. Outputs a returns/weights time series per method.

- **Phase 5 — Evaluation.**
  *Done when:* a metrics table (Sharpe, max drawdown, Calmar, turnover, weight-stability,
  **deflated Sharpe**) + plots (equity curves, drawdowns, weight-stability) render for all methods
  on both universes, net of costs.

- **Phase 6 — Thesis experiments.**
  *Done when:* the stress universe shows MVO weights exploding while HRP stays calm (condition
  number + weight-norm plots); Monte-Carlo input perturbation quantifies weight instability; a
  covariance-denoising (shrinkage / RMT) comparison shows it helps MVO but HRP needs it less.

- **Phase 7 — Writeup / README.**
  *Done when:* the README tells the research story — the regime where MVO fails and HRP holds —
  with honest (deflated, net-of-cost) numbers, and a hiring manager reading it thinks *"this
  person understands the problem and won't fool themselves."*

---

## 3. Pre-build gate (do this before Saturday)

**Universe 2 data source — must be decided before Phase 2 begins.**
yfinance gives prices for active tickers but does not carry historical index membership or
delisting-aware prices reliably. Getting Universe 2 right requires a source that covers both.
Options, in order of preference:

| Source | Membership | Delisted prices | Cost |
|---|---|---|---|
| CRSP / Compustat | Full point-in-time | Yes | Paid (academic access often free) |
| Tiingo | Partial (via API) | Yes | Free tier available |
| Sharadar (via Nasdaq Data Link) | Yes | Yes | Low cost |
| Manual reconstruct (Wikipedia + yfinance) | Approximate | Partial | Free but slow |

**Decision required:** pick a source, verify it covers delisted tickers, confirm you can pull
~100+ names for the 2007→present window. One hour of research here saves three hours on
Saturday. Log the decision in Phase 2's file when made.

---

## 4. Weekend schedule (target)

- **Sat AM:** Phase 2 (data layer — Universe 1 first, Universe 2 after source is confirmed).
- **Sat PM:** Phase 3 (engine + benchmarks).
- **Sun AM:** Phase 4 (backtest) + Phase 5 (evaluation).
- **Sun PM:** Phase 6 (thesis experiments) + Phase 7 (writeup).
- **Note on section numbering:** the pre-build gate above shifted sections. Cross-phase guardrails
  are in §5 below.

If time slips: ship Phases 2–5 on Universe 1 first (a complete, honest study), then Universe 2 /
Phase 6 as the headline. A finished benign-regime study beats a half-finished stress test.

---

## 5. Cross-cutting guardrails (apply to every phase)

- **No lookahead** — estimate only on trailing data at each rebalance. The cardinal sin.
- **Net of costs** — always report after transaction costs; flag any gross-only number.
- **1/N humility** — if a method can't beat equal-weight net of costs, say so plainly.
- **Deflated Sharpe** — report it; don't cherry-pick the best config out of many trials.
- **Reproducible** — fixed seeds, pinned tickers/dates, data pulls re-runnable from scratch.
