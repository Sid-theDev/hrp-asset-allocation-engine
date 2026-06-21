# Phase 0 — Planning

The execution plan for the HRP asset allocation engine. This is the "what we're building,
what we decided, and what's still open" document. For the *theory* behind any concept here,
see `../CONCEPTS.md` (kept separate on purpose).

---

## 1. What this project is

An **HRP (Hierarchical Risk Parity) asset allocation engine**, built as the first of three
portfolio projects to transition from AI/ML engineering into finance. **Purpose of THIS
project: prove quant skill** — specifically quant *judgment*, not just implementation.

**Thesis (the spine — do not lose it):**
> MVO is optimal in theory but fragile in practice because it leans on two inputs you can't
> estimate reliably — return forecasts and an invertible covariance matrix — and HRP trades a
> little optimality to escape both.

**Diagnosis, not horse race.** The deliverable must explain *when and why* HRP beats MVO (the
regime: high-dimensional, ill-conditioned Σ; the mechanism: return-forecast dependence +
matrix inversion). A leaderboard that just ranks methods is the shallow version and will not
impress a quant interviewer. Keep the diagnostic spine.

---

## 2. Decisions locked

| Decision | Choice | Why |
|---|---|---|
| Version | **Heavier** ("prove the failure") | Demonstrates research judgment, not just coding |
| Universe | **Dual, phased** | Finishable core + dramatic thesis |
| Primary universe | 11 multi-asset ETFs | Distinct risk families for HRP to discover; matches "asset allocation" name |
| Stress universe | ~100+ S&P 500 stocks, point-in-time | High-dimensional, ill-conditioned Σ → MVO detonates |
| Backtest | Walk-forward, no lookahead, with costs | The actual quant signal |
| Returns | Log returns | Aggregate cleanly; standard for covariance |

**Primary universe tickers:** SPY, EFA, EEM (equities) · TLT, AGG, TIP, LQD, HYG (bonds) ·
VNQ, DBC, GLD (real assets). Window ~2007→present.

**Methods to implement (the contestants):**
1. Equal-weight (1/N) — the humbling benchmark (often beats optimization OOS)
2. Inverse-volatility
3. Minimum-variance
4. Risk parity (equal risk contribution — accounts for correlation)
5. MVO (the headline rival)
6. **HRP (the protagonist)**

**Evaluation metrics:** Sharpe, max drawdown, Calmar, turnover, weight stability,
**deflated Sharpe** (the overfitting-honesty signal).

---

## 3. Open decisions (resolve before they touch code)

### 3.1 "ML-Weighted" method — UNRESOLVED
Floated as a possible extra contestant ("Shootout — HRP vs MVO vs ML-Weighted"). Not yet
defined. Must be pinned down before inclusion, because the versions differ wildly:
- **Version A — ML forecasts returns → MVO.** Reintroduces the exact input the thesis indicts.
  Only defensible if framed as a *deliberate test*: "Can modern ML rescue MVO's worst input?
  Spoiler: out-of-sample, mostly not." Plays to AI background. Big scope add.
- **Version B — ML for covariance** (learned shrinkage/denoising). Thesis-coherent, less flashy.
- **Version C — ML outputs weights directly.** Vague, overfit-prone, easy to shred. Avoid.

**Status:** decide A / B / cut. Default if unsure: **cut for v1**, keep the project focused;
add as a Phase-7 extension only if the core lands cleanly. A half-defined ML method bolted on
reads as a gimmick, not a strength.

---

## 4. Build roadmap

Phase 0 = this planning doc. The build phases that follow (these mirror CONCEPTS.md):

- **Data layer** — pull prices, compute log returns, handle missing data, clean structure.
- **Engine + benchmarks** — HRP (distance → clustering → quasi-diagonalization → recursive
  bisection) + all 6 contestants behind a common interface.
- **Backtest harness** — rolling-window walk-forward, rebalance, transaction costs, no lookahead.
- **Evaluation & plots** — metrics table + equity curves, drawdowns, weight-stability, deflated Sharpe.
- **Thesis experiments (heavier)** — equity-basket stress test + Monte-Carlo input perturbation
  showing MVO weights explode while HRP's stay calm; covariance denoising comparison.
- **Writeup / README** — the research story. This is what the hiring manager reads first.

Each build phase gets its own file in `phases/` as it begins (e.g. `phase-1-data.md`).

---

## 5. Landmines to pre-empt (interviewers probe these)

- **Survivorship bias** — use point-in-time S&P 500 membership, not today's list.
- **Lookahead bias** — estimate only on trailing data at each rebalance.
- **Backtest overfitting** — report the deflated Sharpe; don't cherry-pick the best config.
- **Turnover/costs** — a strategy great gross can be bad net of costs. Always report net.
- **1/N humility** — if you can't beat equal-weight net of costs, say so plainly.
- **Gimmick risk** — any ML add must earn its place by testing something specific.

---

## 6. What "success" looks like

Not "HRP won." Success = a clean, lookahead-free study that **explains** the regime where MVO
fails and HRP holds, reports honest (deflated, net-of-cost) metrics, and reads like research.
The README should make a quant hiring manager think: *"This person understands the problem
HRP solves and how to evaluate a strategy without fooling themselves."*
