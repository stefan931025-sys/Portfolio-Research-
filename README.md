# Quantitative Risk & Multi-Sector Equity Research Portfolio

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg)

Central repository for quantitative and fundamental equity research. Features a hybrid GARCH-LSTM volatility engine for time-series forecasting alongside institutional-grade equity research memos, valuation models, and scenario stress tests.

---

## Executive Overview

This repository serves as a centralized investment research showcase designed for buy-side recruitment. It combines quantitative risk and volatility engineering with structured fundamental long/short equity theses across multiple sectors, evaluating downside risk, software and hardware moats, cash flow conversion, and capital allocation.

---

## 1. Quantitative Modeling & Volatility Infrastructure

* **Core Framework:** Macro scenario stress testing and implied volatility forecasting architecture.
* **Objective:** Dynamic systematic evaluation of portfolio downside under high-VIX regimes, macro shocks, and structural shifts in variance.
* **Core Methodologies:** Hybrid GARCH(1,1) / LSTM volatility modeling, portfolio optimization (`src/portfolio_optimizer.py`), and automated unit testing (`tests/test_portfolio_optimizer.py`).

---

## 2. Investment Research & Active Asset Pitches

* **Nasdaq, Inc. (NASDAQ: NDAQ):** Secular growth and structural pivot toward software solutions, index licensing, and market technology recurring revenue.
* **Palantir Technologies (NYSE: PLTR):** Enterprise AI platform deployment velocity, commercial-to-government mix, and operating leverage (`PLTR_Stock_Pitch`, `Palantir_Long_Pitch_Model.csv`).
* **NVIDIA Corp. (NASDAQ: NVDA) & General Motors (NYSE: GM):** Accelerated computing and semiconductor pricing power alongside cyclical capital allocation and valuation modeling (`GM_Stock_Pitch.md`, `GM_Value_Pitch_Model.csv`, `NVIDIA_SellSide_Target_Model.csv`).
* **Additional Event & M&A Models:** Stress testing and deal modeling in `CrowdStrike-Risk-Model/` and `JPM-Adyen-Merger-Model/`.

---

## Repository Structure

```text
Portfolio-Research-/
├── .devcontainer/                    # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions automated test workflow
├── CrowdStrike-Risk-Model/           # Outage stress test & risk modeling
├── JPM-Adyen-Merger-Model/           # Pro-forma M&A modeling
├── src/
│   └── portfolio_optimizer.py        # Portfolio optimization & risk engine
├── tests/
│   └── test_portfolio_optimizer.py   # Automated pytest suite
├── GM_Stock_Pitch.md                 # General Motors equity thesis
├── GM_Value_Pitch_Model.csv          # GM valuation model data
├── NVIDIA_SellSide_Target_Model.csv  # NVDA valuation model data
├── Nasdaq_Stock_Pitch_Tshepo_Kotelo  # NDAQ equity research pitch
├── PLTR_Stock_Pitch                  # PLTR equity research thesis
├── Palantir_Long_Pitch_Model.csv     # PLTR valuation model data
├── README.md                         # Portfolio documentation
└── repo_auditor.py                   # Static AST analysis governance tool
