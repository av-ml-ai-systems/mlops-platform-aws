# Phase 03 — Data Preparation and Feature Engineering Design (M2)

## 1. Dataset Baseline & Split Strategy (M2 Tasks 1–3)

- **Source Dataset:** `data/processed/loan_risk_dataset/loan_risk_dataset.csv` (`32,581` rows, `14` columns).
- **Target Variable:** `loan_outcome` (`0` = Non-Default: `25,473` / `78.18%`; `1` = Default: `7,108` / `21.82%`).
- **Identifiers & Leakage Controls:**
  - Exclude `application_id` (`32,581` unique) and `customer_id` (`32,581` unique) from model features.
  - Verify prediction-time availability and absence of post-outcome target leakage for `risk_grade`, `loan_interest_rate`, and `default_history`.
- **Duplicate Handling:**
  - `0` exact full-row duplicates.
  - `165` duplicate non-ID feature groups (`330` rows total) with `0` label conflicts (`11.52%` default rate in duplicate rows vs. `21.92%` in non-duplicate rows).
  - Deduplicate non-ID feature rows prior to splitting (implemented in deterministic M3 processing code, not in exploratory notebooks).
- **Split & Isolation:**
  - Stratified `70%` train / `15%` validation / `15%` test split on `loan_outcome` using a fixed random seed.
  - Keep the test set isolated from exploratory tuning, feature selection, threshold adjustment, and hyperparameter optimization.

---

## 2. Data Quality Findings & Preprocessing Rules (M2 Task 4)

### Missing Values
- **`loan_interest_rate` (`3,116` missing / `9.56%`):** Impute using group-aware median (e.g., by `risk_grade` or `loan_purpose`) fitted strictly on `train`, with a `train` global median fallback.
- **`employment_length` (`897` missing / `2.75%`):** Higher missingness in defaults (`3.98%`) than non-defaults (`2.41%`). Impute using `train` median and evaluate a binary missingness flag (`employment_length_is_missing`).

### Outliers & Domain Consistency
- **`age` (`20` to `144`, median `26`, p99 `50`):** Treat `age > 100` (`5` rows: `123` and `144`) as data-quality anomalies; cap/winsorize upper extreme ages using a `train`-derived rule.
- **`income` (`4,000` to `6,000,000`, median `55,000`, p99 `225,200`):** Apply log transformation (`log1p` for non-negative values) and/or percentile clipping fitted on `train` for models sensitive to extreme skew.
- **Domain Checks:** `employment_length > (age - 18)` occurs in `7,834` rows and `loan_income_ratio == 0` in `9` rows. Avoid arbitrary row drops without explicit justification; verify ratio definitions and bounds in M3.

### Encoding, Scaling & Anti-Leakage Rule
- **Categorical Encoding:** Encode `loan_purpose`, `risk_grade`, `home_ownership`, and `default_history` with unseen-category safety (`handle_unknown="ignore"` where one-hot encoded), matching model-family requirements.
- **Feature Scaling:** Apply scaling (`StandardScaler` or `RobustScaler`) for linear/margin/distance models; tree-based models do not require scaling.
- **Strict Train-Only Fitting:** Fit all imputers, scalers, encoders, and clipping bounds exclusively on the `train` split (or within training folds), then transform `validation` and `test`.

---

## 3. Feature Engineering & Selection (M2 Task 5)

### Existing Module Alignment
- Review `customer_features.py`, `financial_features.py`, and `loan_features.py` during M3 to reuse pure, schema-compatible helpers and refactor or retire any logic tied to missing columns or legacy assumptions.
- Always exclude `application_id` and `customer_id` from model feature sets.

### Candidate Engineered Features (Built from Curated Columns)
1. **`estimated_interest_burden`:** `loan_amount * (loan_interest_rate / 100)` (guarded for missing values) to capture interest cost pressure alongside principal and `loan_income_ratio`.
2. **`employment_to_credit_ratio`:** `employment_length / (credit_history_length + 1)` to compare job tenure against credit history length without division-by-zero errors.
3. **`compound_risk_flag`:** Binary indicator capturing stacked risk (such as `default_history == "Y"` with higher-risk `risk_grade` tiers or elevated `loan_income_ratio`), evaluated against raw inputs on validation data.
4. **Missingness Indicators:** Retain `employment_length_is_missing` (from Task 4) where missingness itself may carry risk signal.

### Model-Family Selection & Pruning Rules
- **Linear / Margin Models:** Apply `log1p` and scaling from Task 4; prune collinear or redundant features so coefficients remain stable and interpretable.
- **Tree / Boosting Models:** Skip scaling; select features empirically on `train`/`validation` using importance and validation metrics, keeping only features that improve or maintain performance without added complexity.

---

## 4. Preliminary Evaluation Strategy (M2 Task 6)

- **Class Imbalance (`21.82%` Defaults):** Avoid synthetic oversampling (e.g., SMOTE) by default. Train the baseline tree/boosting model first, then compare native class weighting (e.g., `scale_pos_weight` / `class_weight`) on validation data.
- **Error Cost Trade-Offs:** False negatives (missed defaults) carry higher credit-loss risk than false positives (extra review or foregone loan volume). Tune decision thresholds on `validation` rather than defaulting blindly to `0.5`.
- **Metrics & Selection:** Track **PR-AUC** (primary for class imbalance) and **ROC-AUC**, plus **Recall**, **Precision**, **F1-score**, and **confusion matrices** at validation thresholds. Do not use accuracy alone as the selection criterion.
- **Test-Set Discipline:** Compare baseline vs. stronger boosting models strictly on `train` and `validation`; evaluate the isolated `test` set once at the end for final verification.