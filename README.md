# Sustainable Robo-Advisor for Crypto Portfolios (Design Proposal)

**This is a design, not a built system.** No model has been trained and there are no performance results. Testing it on market data is the next step.

Solo project, MSc FinTech, National College of Ireland, April 2026.

## The idea

Most automated portfolio tools chase returns only. This proposal describes a reinforcement learning agent that would split a portfolio across Bitcoin, Ethereum and Litecoin while also weighing risk and sustainability.

The agent would use Proximal Policy Optimisation (PPO) and learn from this reward:

`0.6 x return - 0.3 x volatility + 0.1 x ESG score`

## How it would work

1. **Data:** daily prices from Yahoo Finance, with the last 20% held back for testing.
2. **Inputs:** moving averages, RSI, MACD, volatility and volume.
3. **Agent:** PPO chooses the weight for each coin.
4. **Sustainability:** ESG scores averaged across providers, because ratings often disagree.
5. **Evaluation:** compared with an equal-weight portfolio on return, Sharpe ratio, maximum drawdown and ESG score.
6. **Explanation:** SHAP to show what drove each allocation.

## Open problems

- ESG scores for cryptocurrencies are limited and inconsistent.
- The reward weights are a judgement and would need testing.
- Crypto prices change regime quickly, so past patterns may not hold.

## File

`RL_Robo_Advisor_Proposal.pdf`: the full proposal with references.
