# Psychometric Credit Scoring — US Consumer Edition (5-Layer Orthogonal Architecture)

End-to-end credit risk scoring system designed exclusively for the **US Credit Invisibles / Thin-file market (~45M US adults)**, achieving **100% US Population Alignment (Zero Cross-Country Domain Shift)** across three independent US datasets:

1. **US IPIP Big Five + Millisecond Paradata** (`country == 'US'`, ~546,000 US respondents; OOT split `2016–2017 → 2018`): Layers 0–2 (**Model 1** — Psychometric validation & 3-layer behavioral Anti-Fraud).
2. **FINRA NFCS (2018 / 2021 → 2024 OOT & Rich-Wave 2024 + Out-of-Region West)** (`~25.5k–27.1k` US respondents per wave, 51 states): Layer 3 (**Model 2** — PD modeling, calibration, FICO-aligned PDO `300–850`, Core TreeSHAP, and **independent ECOA Fair Lending Audit**).
3. **CFPB NFWBS 2016** (`6,394` US respondents, `1,032` rejected/discouraged records): Layer 3 (**Reject Inference** — Parceling, Fuzzy Augmentation, IPW on Through-the-Door test).

Regulatory & MRM alignment: **ECOA / Regulation B**, **FCRA**, **CCPA / CPRA**, **GLBA**, **ADA WCAG 2.1 AA**, and **Fed SR 11-7**.

---

## Core Architectural Principles (Advisor-Approved)

1. **Mode A — 100% Independent Model Training & Evaluation:** Model 1 (US IPIP) and Model 2 (FINRA NFCS + CFPB) are trained and evaluated strictly on their own raw datasets without joining `user_id`. Fair Lending Audit (`Four-Fifths DIR ≥ 0.80` & `TPR/FPR` on 5 ECOA protected classes) is measured **independently on Model 2 (real NFCS 2024 data)** — never on synthetic Layer 4 integration data.
2. **Orthogonal Asymmetric Layer 4 Rule Engine (`Model 1 = +0 pts`):**
   - **Conflict Priority:** `Gate 0 (FALLBACK, paradata_loss_rate > 30%)` **>** `Gate 1 (FRAUD_BLOCK, fraud_flag == True)` **>** `Gate 2 (Credit Decision)`.
   - **Zero Score Distortion:** Model 1 only gates anti-fraud / network-lag fallback (no `Δ(F_CSN)` adjustment, no `F_CSN < -1.5` downgrade) and leaves `credit_score` and `pd_calibrated` untouched.
   - **Single Source of Truth Cut-offs (PDO Scale `300–850`, `Base=600 @ Odds 4:1, PDO=50`):**
     - `score ≥ score_high (650)` *(equivalent `PD ≤ pd_low ≈ 11.11%`)* → `AUTO_APPROVE` (`$2,500–$5,000`, `12.9%–18.9% APR`)
     - `score_low (550) ≤ score < score_high (650)` *(equivalent `11.11% < PD ≤ pd_high ≈ 33.33%`)* → `GRAY_ZONE` (`$750 Pilot` / Manual Review + Top-3 SHAP; or internal Model 2 blending disagreement)
     - `score < score_low (550)` *(equivalent `PD > pd_high ≈ 33.33%`)* → `AUTO_REJECT` (`$0` + Top-3 ECOA Reg B Reason Codes + 90–180d Retake Cooldown)
   - **ECOA / Reg B Transparency:** Separate designed Reason Codes for both Model 2 (`RC-01..RC-16` via TreeSHAP) and Model 1 (`FR-01..FR-04` for `FRAUD_BLOCK`, `FB-01` for `FALLBACK`).
3. **Mode B — Option B Layer 4 Software Integration QA (Separate Notebook, `is_synthetic = 1`):**
   - Strictly for software integration verification (never for reporting Gini/KS, Profit Lift, system-wide Fairness, or "system approval rate").
   - Combines **6 Personas (including False-Positive Guard for shared Wi-Fi `IPC > 1`) + 15–30 boundary Decision Table** with **1,000–2,000 stratified random pairs** (`Model 1 state × PD zone`, independence assumption, no fake quantile/caliper correlation; `90% Clean + 10% Adversarial` mixing simulated Lag `10–100% *_E` masking and natural + synthetic Fraud).
   - Answers 3 core validation questions: (1) Branch & boundary logic correctness + Branch Coverage (`count > 0`), (2) Metamorphic/property-based orthogonality invariance (`0 violations / N records`), and (3) Latency SLA protocol (`Cold Start` + `Warm-up`, 5-component breakdown, `≥10,000` runs across rounds, machine specs, sequential/concurrent modes, 100% Audit Log completeness).
4. **Explicit Limitations:** Because there is no linked `user_id` across US IPIP and FINRA NFCS, the project evaluates model accuracy and fairness **independently per model** and does **not** measure end-to-end accuracy or fairness of the combined system (e.g., `FRAUD_BLOCK` rate by protected class cannot be measured because IPIP lacks demographics).

---

## Project Structure (US-Only Flattened Layout)

```text
psychometrics/
├── data/
│   ├── raw/                                               # Shared raw US datasets (git-ignored)
│   │   ├── layer_1_2_paradata/
│   │   │   └── ipip_big_five_paradata.csv                 # IPIP-FFM Big Five (TSV; filtered country=='US' ~546k)
│   │   └── layer_3_4_credit_risk/
│   │       ├── nfcs_2018_state_data.csv                   # FINRA NFCS 2018 (27,091 rows)
│   │       ├── nfcs_2021_state_data.csv                   # FINRA NFCS 2021 (27,118 rows)
│   │       ├── nfcs_2024_state_data.csv                   # FINRA NFCS 2024 (25,539 rows, 51 US states)
│   │       └── cfpb_2016_financial_wellbeing.csv          # CFPB NFWBS 2016 (6,394 rows, Reject Inference)
│   └── processed/                                         # Processed US artifacts & synthetic_l4_test.parquet
├── docs/
│   ├── codebooks/                                         # Official IPIP & FINRA NFCS 2018/2021/2024 codebooks
│   │   ├── ipip_big_five_codebook.txt
│   │   └── nfcs_{2018,2021,2024}_{file_info,methodology,questionnaire}.pdf
│   ├── architecture/                                      # Updated US-only architecture PDF & Diagrams
│   │   ├── psychometric_credit_scoring_5_layers_us.pdf
│   │   ├── diagram_1_us_5layer_workflow.{png,svg,mmd}     # 5-Layer Orthogonal Architecture (3160x2160 PNG + SVG + MMD)
│   │   └── diagram_2_us_split_and_test_merge.{png,svg,mmd}# Mode A Independent -> Mode B Option B QA
│   ├── action_plans/                                      # Updated Layer 0–4 US Action Plans
│   │   └── layer_{0..4}_action_plan_us.pdf
│   └── reports/                                           # Updated 8-page US Technical Report
│       └── bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf
├── models/                                                # Serialized US models & baseline_stats.json
├── notebooks/                                             # US-only notebooks (flattened paths)
│   ├── 00_us_end_to_end_layers_0_4_baseline.ipynb         # Legacy baseline (pending Layer 4 Option B refactor)
│   └── 00b_us_end_to_end_layers_0_4_with_4_merge_rules.ipynb # Legacy 4-rule Mode B (pending Layer 4 Option B refactor)
├── outputs/                                               # US evaluation plots, SHAP, PSI/CSI, Fairness Audit
├── src/                                                   # Reusable Python modules
├── .gitignore
└── README.md
```

---

## Cleanup & Synchronization Log

- **Removed Vietnam Edition completely:** Deleted `docs/vn_edition/`, `notebooks/vn_edition/`, `data/processed/vn_edition/`, `models/vn_edition/`, `outputs/vn_edition/`, and the stale VN-era `psychometric_2model_workflow.png`.
- **Flattened US-only structure:** Promoted all US docs, notebooks, processed data, models, and outputs directly into top-level folders (`docs/`, `notebooks/`, `data/processed/`, `models/`, `outputs/`).
- **Fixed XML validity of `.svg` diagrams:** Closed unclosed `<br>` tags inside Mermaid `<foreignObject>` elements so all `.svg` files pass strict XML parsing and open directly in browsers, Inkscape, VS Code, and Office tools.
- **Rebuilt all 7 US PDFs & 2 Diagram sets:** Synchronized every architecture PDF, Layer 0–4 Action Plan, 8-page report, PNG (`3160×2160`), SVG, and `.mmd` source to the orthogonal `Model 1 = +0 pts` design and advisor-approved Option B Layer 4 QA protocol.
- **Next engineering step (Notebooks):** Refactor Layer 4 in `notebooks/` to remove `delta_csn` / `F_CSN < -1.5` and split Mode B Option B (`is_synthetic = 1`, 15–30 boundary Decision Table, Metamorphic `0 violations/N`, Latency `≥10,000` runs) into a dedicated integration-test notebook (`notebooks/01_us_layer4_integration_qa.ipynb`).

---

## Data Loading Notes

Raw CSV files are excluded from Git (see `.gitignore`) and must be placed inside `data/raw/` locally:

- **US IPIP Big Five (`data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv`):** Tab-separated — load with `pd.read_csv(..., sep="\t")`, filter `country == 'US'` (~546k rows) at Layer 0, and split OOT by `dateload` (`2016–2017 Train/Val → 2018 OOT`).
- **FINRA NFCS (`nfcs_{2018,2021,2024}_state_data.csv`):** UTF-8 with BOM — load with `pd.read_csv(..., encoding="utf-8-sig")`. Target `G38 == 1`, OOT `2018/2021 → 2024` & Out-of-Region `CENSUSREG == 4` (West).
- **CFPB (`cfpb_2016_financial_wellbeing.csv`):** Standard CSV (`encoding="utf-8"`). Target `COLLECT == 1` with `REJECTED_1 | REJECTED_2 == 1` for Reject Inference.

---

## 3-Member Team Division

1. **Member 1 (Layers 0–2 — Psychometrics & Paradata):** US Mini-Test validation (`country == 'US'`), Cronbach's Alpha/KMO/EFA/IRT–CAT, lag-resistant SDK (`SDKEventIngestor`), local missing-value imputation for Autoencoder, 3-layer Anti-Fraud + False-Positive Guard, Temporal PSI, and Model 1 Reason Codes (`FR-*` / `FB-*`).
2. **Member 2 (Layer 3 — PD Modeling, Scorecard & Independent Fairness):** Leakage-free PD models on FINRA NFCS (`2018/2021 → 2024`) & CFPB 2016 (LR WoE, Monotonic LGBM/XGB, PyTorch Tabular MLP), Reject Inference (Parceling/Fuzzy/IPW), internal Blending, Prior Odds + Calibration (`ECE < 0.02`), FICO-aligned PDO (`300–850`), Core TreeSHAP, and **independent ECOA Fair Lending Audit (`DIR ≥ 0.80`, `TPR/FPR`)**.
3. **Member 3 (Layer 4 & Integration QA — Option B):** Expected Loss (USD) optimization, Orthogonal Rule Engine (`Gate 0 > Gate 1 > Gate 2`, `Model 1 = +0 pts`), ECOA Reg B Reason Codes (`M1 & M2`), separate Option B integration-test notebook (`is_synthetic = 1`, 6 Personas + 15–30 boundary Decision Table, 1,000–2,000 stratified random pairs, Branch Coverage, Metamorphic `0 violations/N`, `≥10,000`-run Latency breakdown & 100% Audit Trail).
