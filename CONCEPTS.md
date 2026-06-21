# HRP Asset Allocation Engine — Conceptual Foundation

The complete conceptual grounding for the project. Read this before building.
Everything here is "understand the idea," not "memorize the code."

Project thesis (one sentence):
> MVO is optimal in theory but fragile in practice because it leans on two inputs
> you can't estimate reliably — return forecasts and an invertible covariance matrix —
> and HRP trades a little optimality to escape both.

---

## A. Returns & risk — the raw materials

### 1. Log vs. arithmetic returns
- **Arithmetic (simple):** `r = Pₜ/Pₜ₋₁ − 1`. What you actually earn over one period.
- **Log:** `r = ln(Pₜ/Pₜ₋₁)`. Preferred for the statistics because they **add up across time**
  (log returns of consecutive periods sum to the multi-period log return).
- **Rule:** be consistent. Use log returns to estimate covariance; that's standard. Don't mix.

### 2. Variance, covariance, correlation — the risk objects
- **Variance / volatility:** how much one asset wobbles. Volatility = √variance.
- **Covariance:** do two assets wobble *together*? (Sign + scale, scale is unintuitive.)
- **Correlation:** covariance normalized to [−1, +1]. `ρᵢⱼ = Covᵢⱼ / (σᵢ·σⱼ)`.
  Correlation is just covariance made comparable across assets.
- Covariance is **upstream** of correlation: estimate Σ well and the correlation matrix falls out.

### 3. The covariance matrix (Σ)
- **Diagonal = variances** (each asset's own wobble).
- **Off-diagonal = covariances** (co-movement between pairs).
- This single object is the heart of every method below. The whole project is, in a sense,
  about *how much to trust this matrix and how to use it without blowing up.*

---

## B. The classical approach — what HRP reacts against

### 4. MPT (Modern Portfolio Theory) & the efficient frontier
- Markowitz, 1952. Insight: combining assets that don't move identically reduces risk
  more than you'd expect → you can get more return for the same risk than any single asset.
- **Efficient frontier:** the boundary of best portfolios — for each risk level, the max return.
  Starts at the **global minimum-variance portfolio** (leftmost tip) and goes up.
  Anything below that tip, or inside the cloud, is *inefficient*.
- **Max-Sharpe (tangency) portfolio:** best return-per-unit-risk point on the frontier.

### 5. MVO (Mean-Variance Optimization)
- The method that computes the efficient frontier. Two inputs:
  1. **Expected returns** (μ) — your forecast of each asset's return.
  2. **Covariance matrix** (Σ).
- Classic solution form: `w ∝ Σ⁻¹μ` → it **inverts Σ** and **uses μ**.

### 6. Why MVO is fragile (THE crux of the project)
- **Estimation error:** μ and Σ are estimated from noisy history. MVO amplifies that noise.
- **Condition number / near-singular Σ:** highly correlated assets make Σ "nearly
  non-invertible" (like solving for where two nearly-parallel lines cross — a tiny nudge
  makes the answer leap). Inverting it amplifies microscopic input errors into huge,
  unstable weight swings (giant long/short positions that flip month to month).
- **"Error maximizer" (Michaud):** MVO over-weights assets whose favorable numbers are most
  likely to be estimation flukes.
- **Returns are the worst input:** Chopra & Ziemba (1993) — errors in *return* forecasts hurt
  roughly **10× more** than errors in variance estimates. Expected returns are near-impossible
  to forecast.
- **HRP's key move:** refuse to forecast returns at all, and never invert Σ.

---

## C. The HRP engine — three stages

### 7. Correlation → distance (the clustering gate)
- Clustering needs a *distance*, but correlation is a similarity, not a distance.
- Convert: `d = √(½(1 − ρ))`. ρ=+1 → d=0 (identical), ρ=−1 → d=1 (opposite).
- (LdP detail: he then takes the Euclidean distance *between columns of that distance matrix*
  to get the final linkage distance. Know it exists; don't sweat it.)

### 8. Hierarchical clustering & linkage
- Builds a **tree (dendrogram)**, not a flat set of groups (unlike k-means/DBSCAN).
  Merges the two nearest items, then the next nearest group, until all join into one tree.
- **Linkage** = how you measure distance between *groups*:
  - *Single:* nearest pair between groups (LdP's original choice; can "chain").
  - *Complete:* farthest pair.
  - *Average:* mean pairwise distance.
  - *Ward:* merge that least increases within-cluster variance (often most stable).
- This is a **knob to test** in your project.

### 9. Quasi-diagonalization
- Reorder the rows/columns of Σ using the clustering order so that **similar assets sit next
  to each other** and large covariances cluster near the diagonal.
- Purpose: makes the next step (splitting the ordered list in halves) meaningful — adjacent
  items are genuinely related.

### 10. Recursive bisection + inverse-variance allocation
- Start with 100% at the top. At each split, divide the budget between the two sub-groups
  by **inverse-variance**: the riskier side gets less. Recurse until each leaf is one asset.
- **Inverse-variance:** weight ∝ 1/variance. Calmer asset gets more, so each contributes
  comparable risk. (Cluster "variance" = variance of an inverse-variance-weighted sub-portfolio.)
- Each asset's final weight = **product of every split along its path** down the tree.

### 11. Why HRP doesn't blow up
- Never inverts Σ. Uses only (a) cluster *structure* (robust to small correlation noise) and
  (b) *variances* (the stable part of Σ). Stable inputs in → stable weights out.
- Trade-off: gives up MVO's theoretical optimality (won't sit exactly on the frontier) in
  exchange for not detonating on noise.

---

## D. The inputs battle — covariance estimation (the "heavier" edge)

### 12. The problem
- The **sample** covariance matrix is noisy, especially when #assets is large vs. #observations.
  This noise is what wrecks MVO. Better estimators = better everything.

### 13. Shrinkage (Ledoit-Wolf)
- **Regularization for matrices.** Blend the noisy sample Σ toward a structured target
  (e.g., constant-correlation or scaled identity): `Σ̂ = (1−δ)·Σ_sample + δ·Target`.
- δ (shrinkage intensity) is chosen analytically. Exactly like ridge regression pulling
  weights toward zero — it trades a little bias for a lot less variance.

### 14. Denoising / Random Matrix Theory (RMT)
- **Marchenko-Pastur:** if a correlation matrix were pure noise, its eigenvalues would fall
  inside a known band [λ₋, λ₊] (depends on T/N ratio).
- Eigenvalues **above λ₊** = real signal; eigenvalues **inside the band** = noise.
- **Denoise:** clip/average the in-band (noise) eigenvalues, rebuild the matrix. Like PCA
  denoising. This is LdP's other big contribution and a strong signal to demonstrate.

---

## E. Benchmarks — what you compare HRP against

You can't claim HRP is good in a vacuum. Same data, same backtest, for each:

### 15. Equal-weight (1/N)
- Just `1/N` in everything. **Deceptively strong** — DeMiguel, Garlappi & Uppal (2009),
  "Optimal Versus Naive Diversification," showed 1/N often *beats* optimized portfolios
  out-of-sample. If you can't beat 1/N net of costs, say so honestly. This is the bar.

### 16. Inverse-volatility
- Weight ∝ 1/volatility. A simplified risk parity that **ignores correlations**.

### 17. Minimum-variance
- The leftmost point of the efficient frontier. Uses Σ (and its inverse) but **not μ** —
  so it isolates "is the instability from returns or from the matrix?"

### 18. Risk parity (equal risk contribution)
- Weights chosen so **each asset contributes equal risk** to the portfolio.
  Marginal risk contribution accounts for correlations (unlike inverse-vol, which doesn't).
  Generally no closed form — solved iteratively. HRP is a cousin of this idea.

### 19. MVO
- The headline rival. Uses μ and Σ⁻¹. Expected to look great in-sample and fall apart
  out-of-sample, especially in the high-dimensional stress universe.

---

## F. Evaluation & methodology — the real quant signal

### 20. Backtesting & walk-forward (no lookahead)
- A backtest is an **honesty test**, not a prediction. "If I ran this exact rule through
  history, using only data I'd have had at each moment, what track record results?"
- **Walk-forward:** at date t, estimate Σ on a *trailing window only*, build weights, **hold**
  them forward, record the *realized* next-period return (data the model never saw), roll on.
- **Lookahead bias** = letting the model peek at future data. The cardinal sin. Avoid it and
  your results are trustworthy; commit it and they're worthless.

### 21. Transaction costs & turnover
- **Turnover:** how much the portfolio changes each rebalance (Σ|Δweights|). HRP recomputes
  the whole tree each period, so turnover can be real.
- **Transaction costs:** every trade costs money. A strategy that looks great gross can be
  bad net of costs. Measuring and controlling this is a maturity signal.

### 22. Performance metrics
- **Sharpe ratio:** (return − risk-free) / volatility, annualized. Return per unit risk.
- **Max drawdown:** worst peak-to-trough loss. Tail-pain measure.
- **Calmar:** return / max drawdown.
- **Volatility / weight-stability:** how much weights jump period to period (HRP should be
  calmer than MVO — that's a thesis result to plot).

### 23. Deflated Sharpe Ratio (backtest overfitting)
- Bailey & López de Prado. If you try many strategies, the best one looks good *by luck*.
- The deflated Sharpe **discounts** your Sharpe for: number of trials, sample length, and
  non-normality (skew/kurtosis) — and gives the probability your true Sharpe > 0.
- ML analogy: don't report the best test accuracy out of 100 configs as if it's real.
- **Reporting this is the single loudest "I understand overfitting" signal you can send.**

---

## What's in CFA L1 vs. not (set expectations)
- **In CFA L1:** returns, variance/covariance/correlation, MPT, efficient frontier, Sharpe, MVO.
- **NOT in CFA (your CS/ML background carries these):** clustering/HRP, shrinkage, RMT denoising,
  walk-forward backtesting, deflated Sharpe.
- CFA = credibility/fluency signal. This project = capability signal. Complementary, ~⅓ overlap.

---

## The build (next thread)
- Phase 0 — Data layer (prices → log returns)            … concepts 1–3
- Phase 1 — HRP engine + benchmarks                       … concepts 7–11, 15–19
- Phase 2 — Walk-forward backtest harness                 … concepts 20–21
- Phase 3 — Evaluation & plots                            … concepts 22–23
- Phase 4 — Thesis experiments (MVO failure, denoising)   … concepts 6, 12–14
- Phase 5 — Writeup / README (the research story)

Universe: Phase 1 = ~11 multi-asset ETFs
(SPY, EFA, EEM, TLT, AGG, TIP, LQD, HYG, VNQ, DBC, GLD).
Stress test = ~100+ S&P 500 stocks, point-in-time membership (avoid survivorship bias).
