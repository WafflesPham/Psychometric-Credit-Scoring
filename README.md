<div align="center">

# Psychometric Credit Scoring — US Consumer Edition

**5-Layer Orthogonal Architecture • Zero Cross-Country Domain Shift • ECOA / Reg B, CCPA / GLBA & Fed SR 11-7**

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>&nbsp;
  <a href="./README.md"><strong>🇬🇧 English (Current)</strong></a> &nbsp;|&nbsp;
  <a href="./README.vi.md">🇻🇳 Tiếng Việt</a>
</p>

</div>

---

## Overview

An end-to-end credit risk scoring system built exclusively for the **US Credit Invisibles / Thin-file consumer segment (~45M US adults)**, achieving **100% US Population Alignment (Zero Cross-Country Domain Shift)** across three independent US datasets (no linked `user_id`):

| US Dataset | Scale & Role | Core Features & Target | Validation Strategy (Mode A) |
|---|---|---|---|
| **1. US IPIP Big Five + Paradata** (`country == 'US'`) | ~546,000 US rows<br/>(Layers 0–2, **Model 1**) | 50 Big Five items (`6 - x`), 50 millisecond paradata columns (`*_E`), `testelapse`, `screenw/h`, `IPC`. No default label or demographics. | Temporal OOT (`dateload`): **US 2016–2017 (Train/Val) → US 2018 (OOT Test)** |
| **2. FINRA NFCS** (`2018 / 2021 / 2024`, 51 US states) | ~25.5k–27.1k / wave<br/>(Layer 3, **Model 2**) | Target `G38 == 1` (~20%), 7 US Numeracy items, financial attitudes `J1..J43`, Alt-Fin/App blending (`B31, B42, B43`). 5 ECOA protected attributes separated. | **2018/2021 → 2024 OOT & Rich-Wave 2024** + Out-of-Region West (`CENSUSREG == 4`) + **Independent ECOA Fairness Audit** |
| **3. CFPB NFWBS 2016** (Federal Survey) | 6,394 US rows<br/>(**Reject Inference**) | Target `COLLECT == 1` (13.7%), `REJECTED_1\|2 == 1` (1,032 rejected/discouraged records), `PROPPLAN`, `DISCOUNT`. | Stratified 75/25 Through-the-Door (TTD) Test evaluating Parceling, Fuzzy Augmentation & IPW (`finalwt`) |

Regulatory & MRM alignment: **ECOA / Regulation B**, **FCRA**, **CCPA / CPRA**, **GLBA**, **ADA WCAG 2.1 AA**, and **Fed SR 11-7**.

---

## System Architecture Diagrams

### 1. 5-Layer Orthogonal Architecture (`Model 1 = +0 pts`)
[![5-Layer US Orthogonal Architecture](./docs/architecture/diagram_1_us_5layer_workflow.png)](./docs/architecture/diagram_1_us_5layer_workflow.png)
> Editable vector & source: [SVG](./docs/architecture/diagram_1_us_5layer_workflow.svg) · [Mermaid `.mmd`](./docs/architecture/diagram_1_us_5layer_workflow.mmd)

### 2. Mode A (Independent Evaluation) → Mode B (Option B Layer 4 Integration QA)
[![Mode A Independent to Mode B Option B QA](./docs/architecture/diagram_2_us_split_and_test_merge.png)](./docs/architecture/diagram_2_us_split_and_test_merge.png)
> Editable vector & source: [SVG](./docs/architecture/diagram_2_us_split_and_test_merge.svg) · [Mermaid `.mmd`](./docs/architecture/diagram_2_us_split_and_test_merge.mmd)

---

## Core Architectural Principles (Advisor-Approved)

1. **Mode A — 100% Independent Model Training & Evaluation:**
   - Model 1 (US IPIP) and Model 2 (FINRA NFCS + CFPB) are trained and evaluated strictly on their own raw datasets without joining `user_id`.
   - **Independent Fair Lending Audit:** `Four-Fifths Rule (DIR ≥ 0.80)` & `Equal Opportunity (TPR/FPR)` on 5 ECOA protected classes (`A3Ar_w`, `A50A`, `A4A_new_w`, `A5_2015`, `A8_2021`) are measured **exclusively on Model 2 (real NFCS 2024 data)** — never on synthetic Layer 4 data.

2. **Orthogonal Asymmetric Layer 4 Rule Engine (`Model 1 = +0 pts`):**
   - **Conflict Priority:** `Gate 0 (FALLBACK, paradata_loss_rate > 30%)` **>** `Gate 1 (FRAUD_BLOCK, fraud_flag == True)` **>** `Gate 2 (Credit Decision)`.
   - **Zero Score Distortion:** Model 1 only gates anti-fraud / network-lag fallback (no `Δ(F_CSN)` score adjustment, no `F_CSN < -1.5` downgrade) and leaves `credit_score` and `pd_calibrated` untouched.
   - **Autoencoder Missing-Value Handling:** Local missing `*_E` (`≤ 30%`) is imputed with Train medians stored in `models/baseline_stats.json` + missingness flag; loss `> 30%` routes directly to Gate 0 `FALLBACK`.
   - **Single Source of Truth Cut-offs (PDO Scale `300–850`, `Base=600 @ Odds 4:1 [PD=20%], PDO=50`):**
     - `score ≥ score_high (650)` *(equivalent `PD ≤ pd_low ≈ 11.11%`)* → `AUTO_APPROVE` (`Prime $5,000 @ 12.9% APR` · `Near-Prime $2,500 @ 18.9% APR`)
     - `score_low (550) ≤ score < score_high (650)` *(equivalent `11.11% < PD ≤ pd_high ≈ 33.33%`)* → `GRAY_ZONE` (`$750 Pilot` / Manual Review + Top-3 SHAP; or internal Model 2 blending disagreement)
     - `score < score_low (550)` *(equivalent `PD > pd_high ≈ 33.33%`)* → `AUTO_REJECT` (`$0` + Top-3 ECOA Reg B Reason Codes + 90–180d Retake Cooldown)
   - **ECOA / Reg B Transparency for Both Models:** Designed Reason Codes for Model 2 (`RC-01..RC-16` via TreeSHAP) and Model 1 (`FR-01..FR-04` for `FRAUD_BLOCK`, `FB-01` for `FALLBACK`).

3. **Mode B — Option B Layer 4 Software Integration QA (Separate Notebook, `is_synthetic = 1`):**
   - Strictly for software integration verification — **never** used to report Gini/KS, Profit Lift, system-wide Fairness, or "system approval rate".
   - Combines **6 Personas (including False-Positive Guard for shared Wi-Fi `IPC > 1`) + 15–30 boundary Decision Table** with **1,000–2,000 stratified random pairs** (`Model 1 state × PD zone`, independence assumption, no fake quantile/caliper correlation; `90% Clean + 10% Adversarial` mixing simulated Lag `10–100% *_E` masking and natural + synthetic Fraud).
   - Answers 3 core validation questions:
     1. **Branch & boundary correctness:** 100% pass on 6 Personas + 15–30 boundary cases + Branch Coverage table (`count > 0` for every branch/rule).
     2. **Orthogonality invariance (Metamorphic / Property-based Testing):** `0 violations / N records` when toggling Model 1 state while holding Model 2 inputs fixed.
     3. **Latency SLA & bottleneck breakdown:** `Warm-up` + separate `Cold Start` report, 5-component breakdown (`Model 1`, `Model 2`, `TreeSHAP`, `Rule Engine`, `I/O + Log`), `≥ 10,000` runs across multiple rounds (P50/P95/P99 variance), hardware specs, sequential/concurrent modes, and `100%` Audit Log field completeness.

4. **Explicit Limitations:**
   - Because there is no linked `user_id` across US IPIP and FINRA NFCS, the project evaluates model accuracy and fairness **independently per model** and does **not** measure end-to-end accuracy or fairness of the combined system (e.g., `FRAUD_BLOCK` rate by protected class cannot be measured because IPIP lacks demographic variables).

---

## Project Structure (US-Only Flattened Layout)

```text
psychometrics/
├── data/
│   ├── raw/                                               # Raw US datasets (git-ignored)
│   │   ├── layer_1_2_paradata/
│   │   │   └── ipip_big_five_paradata.csv                 # IPIP-FFM Big Five (TSV; country=='US' ~546k)
│   │   └── layer_3_4_credit_risk/
│   │       ├── nfcs_2018_state_data.csv                   # FINRA NFCS 2018 (27,091 rows)
│   │       ├── nfcs_2021_state_data.csv                   # FINRA NFCS 2021 (27,118 rows)
│   │       ├── nfcs_2024_state_data.csv                   # FINRA NFCS 2024 (25,539 rows, 51 US states)
│   │       └── cfpb_2016_financial_wellbeing.csv          # CFPB NFWBS 2016 (6,394 rows, Reject Inference)
│   └── processed/                                         # Processed US artifacts & synthetic_l4_test.parquet
├── docs/
│   ├── codebooks/                                         # Official IPIP & FINRA NFCS 2018/2021/2024 codebooks
│   ├── architecture/                                      # US Architecture PDF & Diagrams (PNG/SVG/MMD)
│   │   ├── psychometric_credit_scoring_5_layers_us.pdf
│   │   ├── diagram_1_us_5layer_workflow.{png,svg,mmd}
│   │   └── diagram_2_us_split_and_test_merge.{png,svg,mmd}
│   ├── action_plans/                                      # Layer 0–4 US Action Plans (PDF)
│   │   └── layer_{0..4}_action_plan_us.pdf
│   ├── reports/                                           # 8-Page US Technical Report (PDF)
│   │   └── bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf
│   ├── team_assignment.md                                 # Detailed 3-Member Team Division (English)
│   └── team_assignment.vi.md                              # Detailed 3-Member Team Division (Vietnamese)
├── models/                                                # Serialized US models & baseline_stats.json
├── notebooks/                                             # US-only notebooks (flattened paths)
│   ├── 00_us_end_to_end_layers_0_4_baseline.ipynb         # Legacy baseline (pending Layer 4 Option B refactor)
│   └── 00b_us_end_to_end_layers_0_4_with_4_merge_rules.ipynb # Legacy 4-rule Mode B (pending Layer 4 Option B refactor)
├── outputs/                                               # Evaluation plots, SHAP, PSI/CSI, Fairness Audit
├── src/                                                   # Reusable Python modules
├── .gitignore
├── README.md                                              # English documentation (Default)
└── README.vi.md                                           # Vietnamese documentation
```

### Documentation & Team Quick Links
- **System Architecture (4 pages):** [psychometric_credit_scoring_5_layers_us.pdf](./docs/architecture/psychometric_credit_scoring_5_layers_us.pdf)
- **Full Technical Report (8 pages):** [bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf](./docs/reports/bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf)
- **Layer Action Plans:** [Layer 0](./docs/action_plans/layer_0_action_plan_us.pdf) · [Layer 1](./docs/action_plans/layer_1_action_plan_us.pdf) · [Layer 2](./docs/action_plans/layer_2_action_plan_us.pdf) · [Layer 3](./docs/action_plans/layer_3_action_plan_us.pdf) · [Layer 4](./docs/action_plans/layer_4_action_plan_us.pdf)
- **Detailed 3-Member Assignment (Deliverables, Contracts & Checklists):** [team_assignment.md](./docs/team_assignment.md) · [Tiếng Việt](./docs/team_assignment.vi.md)

---

## Datasets & Download Links

Raw CSV files are excluded from Git (see `.gitignore`). Download each dataset below and place the extracted CSV files into `data/raw/` locally:

| Dataset | Official Portal | Direct Download / Mirror | Local Target Path |
|---|---|---|---|
| **1. US IPIP Big Five + Paradata** | [OpenPsychometrics Raw Data](https://openpsychometrics.org/_rawdata/) · [IPIP Item Key](https://ipip.ori.org/newBigFive5broadKey.htm) | [Direct ZIP (`IPIP-FFM-data-8Nov2018.zip`)](https://openpsychometrics.org/_rawdata/IPIP-FFM-data-8Nov2018.zip) *(extract `data-final.csv`)*<br/>Mirror: [Kaggle (`tunguz/big-five-personality-test`)](https://www.kaggle.com/datasets/tunguz/big-five-personality-test) | `data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv` |
| **2a. FINRA NFCS 2018** *(State-by-State)* | [FINRA NFCS Data & Downloads](https://finrafoundation.org/nfcs-data-and-downloads) | [Direct ZIP (`2018-SxS-Data-and-Data-Info.zip`)](https://finrafoundation.org/sites/finrafoundation/files/2018-SxS-Data-and-Data-Info.zip) *(extract CSV)* | `data/raw/layer_3_4_credit_risk/nfcs_2018_state_data.csv` |
| **2b. FINRA NFCS 2021** *(State-by-State)* | [FINRA NFCS Data & Downloads](https://finrafoundation.org/nfcs-data-and-downloads) | [Direct ZIP (`2021-SxS-Data-and-Data-Info.zip`)](https://finrafoundation.org/sites/finrafoundation/files/2021-SxS-Data-and-Data-Info.zip) *(extract CSV)* | `data/raw/layer_3_4_credit_risk/nfcs_2021_state_data.csv` |
| **2c. FINRA NFCS 2024** *(State-by-State)* | [FINRA NFCS Data & Downloads](https://finrafoundation.org/nfcs-data-and-downloads) | [Direct ZIP (`2024-SxS-Data-and-Data-Info.zip`)](https://finrafoundation.org/sites/finrafoundation/files/2025-07/2024-SxS-Data-and-Data-Info.zip) *(extract CSV)* | `data/raw/layer_3_4_credit_risk/nfcs_2024_state_data.csv` |
| **3. CFPB NFWBS 2016** *(Reject Inference)* | [CFPB Financial Well-Being Survey Data](https://www.consumerfinance.gov/data-research/financial-well-being-survey-data/) | Mirror: [Kaggle (`cfpb/financial-well-being-survey`)](https://www.kaggle.com/datasets/cfpb/financial-well-being-survey)<br/>Fallback Direct CSV: [Wayback Archive (`NFWBS_PUF_2016_data.csv`)](https://web.archive.org/web/20240122081115if_/https://files.consumerfinance.gov/f/documents/NFWBS_PUF_2016_data.csv) *(use if CFPB CDN returns 404)* | `data/raw/layer_3_4_credit_risk/cfpb_2016_financial_wellbeing.csv` |

### Data Loading Notes

- **US IPIP Big Five (`data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv`):** Tab-separated — load with `pd.read_csv(..., sep="\t")`, filter `country == 'US'` (~546k rows) at Layer 0, and split OOT by `dateload` (`2016–2017 Train/Val → 2018 OOT`).
- **FINRA NFCS (`nfcs_{2018,2021,2024}_state_data.csv`):** UTF-8 with BOM — load with `pd.read_csv(..., encoding="utf-8-sig")`. Target `G38 == 1`, OOT `2018/2021 → 2024` & Out-of-Region `CENSUSREG == 4` (West).
- **CFPB (`cfpb_2016_financial_wellbeing.csv`):** Standard CSV (`encoding="utf-8"`). Target `COLLECT == 1` with `REJECTED_1 | REJECTED_2 == 1` for Reject Inference.

---

## 3-Member Team Division & Next Step

| Member | Role & Ownership Scope | Core Datasets & Inputs | Key Tasks & Artifacts |
|---|---|---|---|
| **Huy Hoàng** | **Member 1 — Layers 0–2 (Model 1: Psychometrics, SDK & Anti-Fraud)** | US IPIP Big Five + Paradata (`country == 'US'`, ~546k; OOT `2016–17 → 2018`) | 12-item `en-US` Mini-Test (`US_MINI_V1.0_2026Q1`, ADA WCAG 2.1 AA, ECOA DIF); Cronbach's Alpha/KMO/EFA/IRT–CAT; `PIIVaultTokenizer` & `SDKEventIngestor` (5 lag-protection guards); `ParadataFeaturePipeline` (`baseline_stats.json`, Parity `< 10^-5`, local `≤ 30% *_E` imputation for AE); 3-layer Anti-Fraud (Rules + FP Guard `IPC > 1`, IsoForest, Tabular AE); Temporal PSI (`< 0.10`); `Layer1_2_Output` + codes `FB-01`, `FR-01..FR-04` (`Model 1 = +0 pts`). |
| **Minh Thiện** *(Team Lead)* | **Member 2 — Layer 3 (Model 2: PD Modeling, Scorecard & Independent Fairness) + Project Lead** | FINRA NFCS (`2018/2021 → 2024` & OOR West) + CFPB 2016 (6,394 rows) | Interface contracts & Git coordination; Anti-Leakage & separation of 5 ECOA classes; WoE/IV, `VIF < 5`, Regional `CSI < 0.10`; 4 PD models (LR WoE, Monotonic LGBM/XGB, PyTorch Tabular MLP, `Gap < 0.03`); Reject Inference (Parceling/Fuzzy/IPW on TTD `finalwt`); internal M2 Blending (Platt + Positive Meta-LR `w ≥ 0` + GeoMean + Disagreement `> 0.30`); Prior Odds + Calibration (`ECE < 0.02`), FICO-aligned PDO `300–850`, Core TreeSHAP (7-field `Layer3_Output`), and **independent ECOA Fair Lending Audit (`DIR ≥ 0.80`, `TPR/FPR`) on real NFCS 2024**. |
| **Đức Anh** | **Member 3 — Layer 4 & Integration QA (Mode B — Option B)** | Consumes `Layer1_2_Output` (Huy Hoàng) + `Layer3_Output` (Minh Thiện) | Expected Loss (USD) optimization & 4-tier Pricing; Orthogonal Rule Engine (`Gate 0 > Gate 1 > Gate 2`, `Model 1 = +0 pts`, PDO `550/650`); 100% ECOA Reg B Reason Codes (`RC-01..RC-16`, `FR-01..FR-04`, `FB-01`) + Retake Cooldown; separate QA notebook `notebooks/01_us_layer4_integration_qa.ipynb` & `synthetic_l4_test.parquet` (`is_synthetic = 1`): 6 Personas (incl. FP Guard) + 15–30 boundary cases, 1,000–2,000 stratified independent pairs, Branch Coverage, Metamorphic (`0 violations / N`), `≥ 10,000`-run Latency (Cold Start + 5 components) & 100% Audit Trail. |

> **Full breakdown by layer, handoff contracts, 4-phase parallel roadmap & acceptance checklists:** See [docs/team_assignment.md](./docs/team_assignment.md).
>
> **Engineering Roadmap:** Next step is refactoring `notebooks/` into a clean Mode A training notebook (Huy Hoàng's Layers 0–2 + Minh Thiện's Layer 3 & independent Fairness) and a separate Mode B Layer 4 QA notebook (`notebooks/01_us_layer4_integration_qa.ipynb`, owned by Đức Anh) implementing the full advisor-approved Option B protocol.
