# Fundamental Equity Research & Volatility-Regime Risk Framework

[![Portfolio Research CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Portfolio-Research-/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A buy-side research framework in Python combining fundamental multi-sector equity pitches and valuation models with volatility-regime and risk-monitoring workflows (`src/portfolio_optimizer.py`).

---

## Executive Overview

This repository organizes fundamental equity research theses, valuation models, event/M&A stress analyses, and volatility-regime risk diagnostics to support downside evaluation, cash-flow durability checks, and capital-allocation review.

---

## 1. Volatility-Regime & Risk Framework

* **Volatility-Regime Monitoring:** Tracks conditional variance dynamics, VIX/volatility regimes, and macro stress scenarios to evaluate downside risk across holdings.
* **Risk & Portfolio Analytics (`src/portfolio_optimizer.py`):** Combines GARCH(1,1) volatility modeling with sequence-based residual/regime modeling and portfolio risk diagnostics.
* **Automated Testing & Governance:** Includes `pytest` test coverage (`tests/test_portfolio_optimizer.py`) under GitHub Actions and static AST code auditing (`repo_auditor.py`).

---

## 2. Fundamental Equity Research & Valuation Models

* **Nasdaq, Inc. (NASDAQ: NDAQ):** Business model and secular growth review covering market technology, index licensing, and recurring software/data revenue (`Nasdaq_Stock_Pitch_Tshepo_Kotelo`).
* **Palantir Technologies (NYSE: PLTR):** Enterprise AI deployment momentum, commercial-to-government mix, and operating leverage (`PLTR_Stock_Pitch`, `Palantir_Long_Pitch_Model.csv`).
* **NVIDIA Corp. (NASDAQ: NVDA) & General Motors (NYSE: GM):** Semiconductor and data-center positioning alongside cyclical cash-flow, capital-allocation, and valuation modeling (`GM_Stock_Pitch.md`, `GM_Value_Pitch_Model.csv`, `NVIDIA_SellSide_Target_Model.csv`).
* **Event & M&A Stress Models:** Outage risk stress testing and pro-forma transaction modeling (`CrowdStrike-Risk-Model/`, `JPM-Adyen-Merger-Model/`).

---

## Mathematical Specifications

### 1. Conditional Variance & Hybrid Volatility Forecast

$$\sigma_t^2 = \omega + \alpha \varepsilon_{t-1}^2 + \beta \sigma_{t-1}^2$$

$$\hat{\sigma}_{t+1,\text{hybrid}} = \hat{\sigma}_{t+1,\text{GARCH}} + \hat{e}_{t+1,\text{seq}}$$

Where $\sigma_t^2$ is conditional variance, $\hat{\sigma}_{t+1,\text{GARCH}}$ is the GARCH(1,1) volatility forecast, and $\hat{e}_{t+1,\text{seq}}$ is the sequence-model residual adjustment for regime risk monitoring.

---

## Repository Structure

```text
Portfolio-Research-/
├── .devcontainer/                  # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                  # GitHub Actions automated test workflow
├── CrowdStrike-Risk-Model/         # Outage stress test & risk model
├── JPM-Adyen-Merger-Model/         # Pro-forma M&A modeling
├── src/
│   └── portfolio_optimizer.py      # Volatility & portfolio risk analytics
├── tests/
│   └── test_portfolio_optimizer.py # Automated pytest suite
├── GM_Stock_Pitch.md               # General Motors equity thesis
├── GM_Value_Pitch_Model.csv        # GM valuation model data
├── NVIDIA_SellSide_Target_Model.csv # NVDA valuation model data
├── Nasdaq_Stock_Pitch_Tshepo_Kotelo # NDAQ equity research pitch
├── PLTR_Stock_Pitch                # PLTR equity research thesis
├── Palantir_Long_Pitch_Model.csv   # PLTR valuation model data
├── README.md                       # Research framework documentation
└── repo_auditor.py                 # Static AST analysis governance tool
