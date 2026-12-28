# Quantitative Finance Research Suite: Risk, Portfolio Optimization & Equity Ranking

A modular Python pipeline implementing three core quantitative finance workflows: **Monte Carlo Value-at-Risk (VaR)**, **Black-Litterman Portfolio Allocation**, and an **XGBoost Equity-Ranking Pipeline** across 1,000+ tickers.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Status](https://img.shields.io/badge/Status-Research%20Prototype-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## Scope & Project Status

* **Purpose:** Independent quantitative programming and research portfolio project designed for auditable methodology, out-of-sample benchmarking, and reproducible experimentation.
* **Status:** Research prototype (not intended for live trading, automated order routing, or production compliance workflows).
* **Ecosystem Gap Addressed:** Bridges the gap between simplified textbook implementations and reproducible, diagnostic-focused workflows by explicitly handling numerical stability, data leakage prevention, and failure-mode documentation.

---

## Core Modules

### 1. Monte Carlo Value-at-Risk (VaR)

Estimates tail risk across portfolio assets using stochastic simulation under historical and parameterized return distributions.

* **Key Features:** 95% (and configurable) VaR and Conditional VaR (CVaR/Expected Shortfall), variance/covariance modeling, and multi-horizon path generation.
* **Validation:** Compares simulated tail losses against realized historical drawdowns and analytical parametric baselines.

r baselines.

---

## Research Principles

* Prevent target and feature leakage through explicit event-time and point-in-time data handling.
* Document assumptions, numerical edge cases, and failure modes.
* Evaluate with out-of-sample, walk-forward, or otherwise defensible holdout procedures.
* Preserve reproducibility through fixed seeds, versioned dependencies, and auditable configuration.

## Disclaimer

This repository is for research and educational purposes only. It does not provide investment advice and is not designed for live trading or automated order execution.
