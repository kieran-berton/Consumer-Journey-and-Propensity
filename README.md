# Consumer Journey & Propensity Modeling

End-to-end marketing data science case study building a leakage-safe SQL customer feature pipeline and calibrated classification models (`scikit-learn`, `LightGBM`) to score conversion propensity and group audiences into actionable intent tiers.

## Status
Active portfolio build — repository structure and SQL/modeling plan initialized.

## Planned Pipeline
1. **SQL Feature Layer (`sql/`)**: Customer-level observation spine with strict lookback cutoffs, RFM metrics, multi-touch journey recency, and interaction features.
2. **Validation & Leakage Audit (`notebooks/01_eda_and_leakage_checks.ipynb`)**: Class balance, missingness, time-based train/validation splits, and post-event leakage checks.
3. **Modeling & Calibration (`notebooks/02_baseline_and_lightgbm.ipynb`, `notebooks/03_calibration_and_tiers.ipynb`)**: Logistic regression baseline vs. LightGBM, ROC-AUC/PR-AUC, decile lift tables, and probability calibration.
4. **Audience Activation (`src/scoring.py`)**: Translating calibrated probabilities into budget/suppression tiers with capacity guardrails.

## Key Caveats to Document
- Selection bias from historical targeting and feedback loops.
- Temporal drift between training windows and campaign execution.
- Trade-offs between ranking lift (top deciles) and calibrated conversion rates.