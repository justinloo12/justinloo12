# Justin Loo

**Data & sports analytics** — I build reproducible pipelines that turn raw pitch-level and market data into decisions: predictions, valuations, and priced bets.

📍 New York · 🎓 NYU · 📫 rjl10012@nyu.edu

---

## What I do

- **Predictive modeling** — calibrated ML models scored against real betting markets, not just holdout sets
- **Statistical inference** — hypothesis tests, uncertainty quantification, and honest caveats over headline numbers
- **Asset valuation** — pricing players, draft picks, and trades in dollars with transparent, auditable assumptions
- **Shipping** — automated daily pipelines (GitHub Actions), live dashboards, and a deployed web game

## Featured work

| Project | What it is | What it demonstrates |
|---|---|---|
| [beat-the-books-public](https://github.com/justinloo12/beat-the-books-public) | MLB game simulation & betting-edge model with automated daily picks | Monte Carlo simulation, no-vig market pricing, Kelly sizing, closed-loop CLV grading, CI/CD |
| [weight-room-hero-sim](https://github.com/justinloo12/weight-room-hero-sim) | Home run prediction from ~85 engineered Statcast features | Gradient boosting, probability calibration, edge detection vs. book odds, live alerting |
| [jaylen-brown-fit-check](https://github.com/justinloo12/jaylen-brown-fit-check) | NBA trade audit: shot quality, lineup fit, and contract value | Cross-validated modeling, exact combinatorial lottery math, cost-per-win benchmarking, unit-tested pipeline |
| [jarren-duran-outlier-analysis](https://github.com/justinloo12/jarren-duran-outlier-analysis) | Was a breakout season skill or luck? | Two-proportion z-tests, empirical aging curves, surplus-value trade modeling |
| [devers-trade-ledger](https://github.com/justinloo12/devers-trade-ledger) | Dollar-valued P&L ledger across a 4-trade chain | WAR-based asset valuation, salary obligation modeling, executive-ready memo + auto-generated deck |
| [do-you-know-ball](https://github.com/justinloo12/do-you-know-ball) | NFL college-guessing game, live on Render | Zero-dependency Python backend, SQLite, fuzzy matching, 60+ unit tests, deployed product |

Also: [marcelo-mayer-evaluation](https://github.com/justinloo12/marcelo-mayer-evaluation) (availability vs. talent risk, Beta-distribution modeling) · [brayan-bello-analysis](https://github.com/justinloo12/brayan-bello-analysis) (pitch-level mechanical diagnosis)

## How I work

- **One command reproduces everything** — every analysis runs end-to-end from `run_all.py` with cached, auditable intermediate data
- **Assumptions in config, not code** — every valuation constant, threshold, and weight lives in a documented config file
- **Uncertainty is part of the answer** — verdicts ship with probability ranges, sample-size warnings, and named confounds
- **Models get graded** — predictions are tracked against real closing lines and outcomes, not just backtest metrics

## Toolbox

`Python` `pandas` `NumPy` `scikit-learn` `FastAPI` `SQL/SQLite` `matplotlib` `plotly` `GitHub Actions` `Monte Carlo methods` `probability calibration` `hypothesis testing` `Kelly/bankroll math`
