# HRP Asset Allocation Engine

> **Status: 🚧 in progress** — conceptual + planning phases complete; build starting.

A portfolio construction engine that allocates across assets using **Hierarchical Risk
Parity (HRP)** instead of classical mean-variance optimization (MVO), and rigorously tests
*when and why* it wins.

## The thesis

> MVO is optimal in theory but fragile in practice — it leans on two inputs you can't
> estimate reliably (return forecasts and an invertible covariance matrix). HRP trades a
> little optimality to escape both.

This project doesn't just *implement* HRP — it **diagnoses** the regime where MVO breaks
(high-dimensional, ill-conditioned covariance) and HRP holds, using a lookahead-free,
cost-aware backtest and honest (deflated) performance metrics.

## Methods compared

Equal-weight (1/N) · Inverse-volatility · Minimum-variance · Risk parity · MVO · **HRP**

## Repository

| Path | What it is |
|---|---|
| [`CONCEPTS.md`](CONCEPTS.md) | The conceptual foundation — theory reference. |
| [`phases/`](phases/) | The execution plan, decisions, and build roadmap. |
| `phases/phase-0-planning.md` | Scope, locked decisions, open questions, success criteria. |

## Context

Project 1 of 3 in a portfolio built to transition from AI/ML engineering into quantitative
finance. This one demonstrates quant *judgment* — risk-aware allocation and evaluation rigor.
