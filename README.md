# credit-risk-lab

An end-to-end credit risk framework on one mortgage portfolio (Freddie Mac). Each module builds on the previous one:

**PD → validation → calibration → LGD/EAD → capital → IFRS 9 → macro scenarios → stress test → climate risk**

## Structure

```
credit-risk-lab/
├── data/                  # Download scripts only (raw data not redistributed)
├── src/credit_risk_lab/   # Shared code
├── 01-pd-scorecard/ … 12-climate-stress/
└── tests/
```

Each module has a README (question → method → result → limitations), a notebook, code in `src/` and tests.

## Data

| Dataset | Use |
| --- | --- |
| [Freddie Mac Single-Family Loan-Level](https://freddiemac.com/research/datasets/sf-loanlevel-dataset) | Main portfolio: PD, LGD, EAD (free registration) |
| [Home Credit Default Risk](https://www.kaggle.com/c/home-credit-default-risk) | Optional ML challenger |
| FRED · ECB · Bundesbank | Macro variables (US and euro area) |
| [NGFS scenarios](https://www.ngfs.net/en/ngfs-climate-scenarios-phase-v-2024) | Climate stress test |

## Modules

| # | Module | Method | FRM |
| --- | --- | --- | --- |
| **Phase 1 — Foundations** | | | |
| 01 | PD scorecard | WoE/IV, logistic regression, out-of-time test | P1 Quant, P2 Credit |
| 02 | Model validation | Gini, binomial/Jeffreys tests, PSI, backtest | P1 Quant, P2 Model risk |
| 03 | ML challenger | XGBoost/LightGBM + SHAP vs. scorecard | — |
| 04 | Rating scale & calibration | Master scale, TTC vs. PIT | P2 Credit |
| **Phase 2 — Bank framework** | | | |
| 05 | LGD & EAD | Fractional logit / beta regression, downturn LGD | P2 Credit |
| 06 | IRB capital | Basel ASRF (Vasicek), R = 0.15, vs. standardised | P1 VRM, P2 Credit |
| 07 | IFRS 9 ECL | Staging (SICR), lifetime PD, 12m & lifetime ECL | P2 Credit |
| **Phase 3 — Macro & stress** | | | |
| 08 | Macro satellite model | ARDL/VAR on default rates (Python or tidyMacro) | P2 Credit |
| 09 | Forward-looking ECL | Probability-weighted scenarios, overlays | P2 Credit |
| 10 | Stress test | EBA-style 3-year adverse, CET1 impact, reverse stress | P2 ICAAP |
| 11 | Economic capital | Gaussian copula Monte Carlo, Credit VaR, ES | P2 Credit |
| 12 | Climate stress test | NGFS transition paths + FEMA physical risk | — |

