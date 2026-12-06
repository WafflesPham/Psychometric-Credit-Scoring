# Psychometric Credit Scoring (5-Layer Architecture)

End-to-end credit risk scoring proof-of-concept combining **behavioral psychometrics & paradata** (Layers 0–2) with **credit default modeling, calibration, decisioning & governance** (Layers 3–4).

---

## Project Structure

```text
psychometrics/
├── data/
│   ├── raw/                                # Git-ignored datasets (shared externally)
│   │   ├── layer_1_2_paradata/
│   │   │   └── ipip_big_five_paradata.csv  # IPIP-FFM Big Five (1,015,341 rows, tab-separated)
│   │   └── layer_3_4_credit_risk/
│   │       ├── nfcs_2018_state_data.csv    # FINRA NFCS 2018 (27,091 rows, Train)
│   │       ├── nfcs_2021_state_data.csv    # FINRA NFCS 2021 (27,118 rows, Train/Val)
│   │       ├── nfcs_2024_state_data.csv    # FINRA NFCS 2024 (25,539 rows, OOT Test)
│   │       └── cfpb_2016_financial_wellbeing.csv  # CFPB NFWBS 2016 (6,394 rows)
│   └── processed/                          # Intermediate cleaned datasets & feature tables
├── docs/
│   ├── architecture/
│   │   ├── psychometric_credit_scoring_5_layers_en.pdf
│   │   ├── psychometric_credit_scoring_5_layers_vi.pdf
│   │   └── psychometric_2model_workflow.png
│   ├── action_plans/
│   │   ├── layer_0_action_plan.pdf
│   │   ├── layer_0_tasks.pdf
│   │   ├── layer_1_action_plan.pdf
│   │   ├── layer_2_action_plan.pdf
│   │   ├── layer_3_action_plan.pdf
│   │   └── layer_4_action_plan.pdf
│   └── codebooks/
│       ├── ipip_big_five_codebook.txt
│       ├── nfcs_2018_{file_info,methodology,questionnaire}.pdf
│       ├── nfcs_2021_{file_info,methodology,questionnaire}.pdf
│       └── nfcs_2024_{file_info,methodology,questionnaire}.pdf
├── notebooks/
│   └── 01_layers_0_2_paradata_psychometrics.ipynb
├── src/                                    # Reusable Python modules
├── models/                                 # Serialized trained models (.pkl / .joblib)
└── outputs/                                # Evaluation plots, SHAP reports, PSI tables
```

---

## Data Loading Notes

Raw CSV files are excluded from Git (see `.gitignore`) and must be placed inside `data/raw/` locally:

* **IPIP Big Five (`data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv`):**
  Tab-separated file — load with `pd.read_csv(..., sep="\t")`. Split OOT using `dateload` (2016–2017 In-Time → 2018 OOT).
* **FINRA NFCS (`nfcs_{2018,2021,2024}_state_data.csv`):**
  UTF-8 with BOM — load with `pd.read_csv(..., encoding="utf-8-sig")`. Harmonize demographic column names across waves (`A8` in 2018 → `A8_2021` in 2021/2024; `A3` in 2018 → `A50A` in 2021/2024). Recommended split: Train on 2018 (+2021), OOT Test on 2024.
* **CFPB (`cfpb_2016_financial_wellbeing.csv`):**
  Standard comma-separated CSV (`encoding="utf-8"`).

---

## 3-Member Team Division

1. **Member 1 (Layers 0–2 — Psychometrics & Paradata):**
   Clean millisecond paradata (`ipip_big_five_paradata.csv`), filter speeding/straight-lining, extract psychometric factors (Factor Analysis / IRT), and generate behavioral fraud flags (`IPC`, `testelapse`).
2. **Member 2 (Layer 3 — PD Modeling & Scorecard):**
   Build default targets & financial literacy/behavior features on NFCS (2018/2021 → 2024 OOT) & CFPB, compare Logistic Regression (WoE/IV), LightGBM, and XGBoost, apply Reject Inference, Probability Calibration, and PDO scaling (300–850).
3. **Member 3 (Layer 4 & Governance — Decisioning & Integration):**
   Combine Model 1 fraud flags & Model 2 credit scores inside a 2-gate Rule Engine (Cut-off 550/650), run 5-Persona integration tests, SHAP Reason Codes, PSI/CSI drift monitoring, and Fairness Audits.

---

## Git Workflow

```bash
# 1. Sync latest main branch
git pull origin main

# 2. Create a feature branch
git checkout -b feature/<short-description>

# 3. Commit & push changes
git add .
git commit -m "feat: concise description of change"
git push -u origin feature/<short-description>
```

Open a **Pull Request (PR)** on GitHub for review before merging into `main`.
