# CLAUDE.md — project context for any session (local or cloud)

## What this is
An **HRP (Hierarchical Risk Parity) asset allocation engine** — project 1 of 3 in a portfolio
built to transition from AI/ML engineering into quantitative finance. This project proves quant
*judgment*, not just implementation.

**Thesis (the spine — never lose it):**
> MVO is optimal in theory but fragile in practice — it needs return forecasts and an
> invertible covariance matrix, both unreliable. HRP drops both and stays stable. The project
> must *diagnose* when/why HRP beats MVO, not just run a horse race.

## Read these first (in this order)
1. `phases/phase-0-planning.md` — execution plan: locked decisions, scope, universe, the 6
   contestant methods, build roadmap, landmines, open questions. **Source of truth for what to do.**
2. `CONCEPTS.md` — the theory reference (the "why" behind every concept). Frozen.

## Current status
Conceptual + planning phases are **complete**. Next up: **build, starting at the data layer**
(pull the 11 ETF prices → log returns → clean structure). Build phases are listed in both docs.

## Open decision (do not silently resolve)
Whether to add an "ML-Weighted" method — see `phases/phase-0-planning.md` §3.1. Default: cut
for v1 unless it tests something specific. Surface it; don't just pick.

## How the user works
- AI/ML engineer, strong Python; reasons by ML analogy (regularization, train/test, overfitting).
  CFA L1 in progress — finance fundamentals are emerging, not complete.
- During **design/conceptual** work: be a thinking partner — challenge loose reasoning, push back
  when something is wrong, surface tradeoffs, one sharp question at a time. Don't dump plans.
- During **build/execution** work (now): be decisive. He'll say "just give the answer" when he
  wants output, not Socratic back-and-forth. Read which mode he's in.

## Conventions
- Python. Log returns. Walk-forward backtest, no lookahead, costs included.
- Keep theory in `CONCEPTS.md`, plans in `phases/`. New build phase → new file in `phases/`.
