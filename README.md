# RL-Driven Sustainable Crypto Robo-Advisor

**MSc FinTech — National College of Ireland**
Author: Fahad Abdul Latheef (24322865) | April 2026

---

## Overview

A sustainable robo-advisory framework using **Proximal Policy Optimization (PPO)** to dynamically allocate a cryptocurrency portfolio (BTC, ETH, LTC) while simultaneously optimising for financial returns, risk management, and ESG sustainability.

Reward function: 0.6 x (financial return) - 0.3 x (volatility) + 0.1 x (ESG score)

Sustainability is embedded directly into the learning objective — not applied as a post-hoc filter.

---

## System Components

1. **Data Collection** — Yahoo Finance OHLCV for BTC, ETH, LTC. Temporal 80/20 split.
2. **Feature Engineering** — Moving averages (7/14-day), RSI, MACD, rolling volatility, volume
3. **PPO Agent** — Learns portfolio weights across 3 assets via multi-objective reward
4. **ESG Integration** — Consensus scoring averaged across providers to reduce rating divergence
5. **Evaluation** — vs equal-weight benchmark: cumulative return, Sharpe ratio, max drawdown, ESG compliance ratio
6. **Explainability** — SHAP feature attribution per allocation decision

---

## Research Gaps Addressed

- Most RL portfolio models optimise returns only — this framework embeds ESG into the reward
- Existing robo-advisors target equity markets; this is crypto-specific
- Multi-objective reward jointly optimises returns, risk, and sustainability
- Consensus ESG scoring reduces dependence on any single unreliable provider (Berg et al., 2022)

---

## Tech Stack

Python | Stable-Baselines3 (PPO) | OpenAI Gym | yfinance | pandas | scikit-learn | SHAP | matplotlib

---

## Key References

- Jiang et al. (2017) — Deep RL Framework for Portfolio Management
- Pedersen, Fitzgibbons & Pomorski (2021) — Responsible Investing: The ESG-Efficient Frontier
- Berg, Kolbel & Rigobon (2022) — Aggregate Confusion: The Divergence of ESG Ratings
- Mnih et al. (2015) — Human-level Control through Deep Reinforcement Learning

---

Note: This is a conceptual framework and research proposal. Empirical backtesting with live market data is identified as future work.

Academic project — National College of Ireland, 2026.
