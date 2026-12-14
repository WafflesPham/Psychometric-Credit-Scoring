<div align="center">

# 3-Member Team Division & Handoff Plan (By Layer & Interface Contract)

**Project:** Psychometric Credit Scoring — US Consumer Edition  
**Team Members:** **Huy Hoàng** · **Minh Thiện (Team Lead)** · **Đức Anh**

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>&nbsp;
  <a href="./team_assignment.md"><strong>🇬🇧 English (Current)</strong></a> &nbsp;|&nbsp;
  <a href="./team_assignment.vi.md">🇻🇳 Tiếng Việt</a> &nbsp;|&nbsp;
  <a href="../README.md">⬅️ Back to README.md</a>
</p>

</div>

---

## 1. 3-Member Ownership Overview

The 5-Layer Orthogonal Architecture strictly separates **Mode A** (100% independent model training & evaluation without joining `user_id`) and **Mode B — Option B** (Layer 4 software integration QA in a separate notebook, `is_synthetic = 1`), enabling all three members to work in parallel with clean interface contracts:

| Member | Primary Role | Layer & Mode Scope | Core Datasets | Key Artifacts & Deliverables |
|---|---|---|---|---|
| **Huy Hoàng** | Member 1 — Psychometrics, SDK & Model 1 | **Layers 0, 1 & 2** (Mode A — Independent) | **US IPIP Big Five + Paradata** (`country == 'US'`, ~546k rows; OOT `2016–2017 → 2018`) | `layer0_item_bank_us.json`, `baseline_stats.json`, `anti_fraud_isoforest.joblib`, `anti_fraud_autoencoder.pt`, `ipip_oot_scored.parquet`, `Layer1_2_Output` contract + codes `FB-01`, `FR-01..FR-04` |
| **Minh Thiện** *(Team Lead)* | Member 2 — Model 2 PD, Independent Fairness & Coordination | **Layer 3** (Mode A — Independent) + Contract & Git Lead | **FINRA NFCS** (`2018/2021 → 2024` & Rich-Wave 2024, OOR West) + **CFPB NFWBS 2016** (6,394 rows) | `pd_champion.joblib`, `mlp_challenger.pt`, `calibrator.joblib`, `nfcs_scored_shap.parquet`, `layer3_fairness_audit_dir.png`, 7-field `Layer3_Output` contract & independent Fair Lending report |
| **Đức Anh** | Member 3 — Rule Engine, Expected Loss & Integration QA | **Layer 4 & Option B Integration QA** (Separate Mode B) | Consumes `Layer1_2_Output` (Huy Hoàng) + `Layer3_Output` (Minh Thiện) | `notebooks/01_us_layer4_integration_qa.ipynb`, `synthetic_l4_test.parquet` (`is_synthetic = 1`), Rule Engine (`Gate 0 > 1 > 2`, `M1 = +0 pts`), Decision Table, Metamorphic Test (`0 violations`), `≥10,000`-run Latency & Audit Trail |

> **Reference Technical Docs:** [5-Layer Architecture PDF](./architecture/psychometric_credit_scoring_5_layers_us.pdf) · [8-Page Technical Report](./reports/bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf) · Action Plans: [Layer 0](./action_plans/layer_0_action_plan_us.pdf) · [Layer 1](./action_plans/layer_1_action_plan_us.pdf) · [Layer 2](./action_plans/layer_2_action_plan_us.pdf) · [Layer 3](./action_plans/layer_3_action_plan_us.pdf) · [Layer 4](./action_plans/layer_4_action_plan_us.pdf)

---

## 2. Detailed Breakdown by Component

### 2.1. Huy Hoàng — Layers 0, 1 & 2 (Model 1: Psychometrics, SDK & Anti-Fraud)

**Core Objective:** Deliver the entire **Model 1** track on the US population (`country == 'US'`), guaranteeing psychometric validity, lag-resistant SDK ingestion, `Online = Offline` Feature Parity, and a 3-layer Anti-Fraud gatekeeper (**`Model 1 = +0 pts`**, zero distortion of Model 2 scores).

#### Tasks by Layer
- **Layer 0 — US Native Mini-Test (`en-US`), Psychometric Validation & ECOA DIF:**
  - Finalize the 12-item US Mini-Test (`US_MINI_V1.0_2026Q1`) spanning 5 constructs: *Conscientiousness* (3 items), *Emotional Stability* (2 items), *Honesty / Lie Scale* (`Q03` & `Q11` pair), *US Numeracy* (3 MCQ items aligned with NFCS `M6, M7, M31`), and *Discounting & Locus* (2 items aligned with CFPB `DISCOUNT, CHANGEABLE`); structured in 3 gamified stages (10–15 min), compliant with **ADA / WCAG 2.1 AA** and **CCPA/GLBA** Informed Consent.
  - Preprocess `data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv` (`sep="\t"`, filter `country == 'US'` ~546k rows) avoiding 2 critical pitfalls:
    1. Compute `raw_straight_line_rate` and `raw_zigzag_rate` on raw answers **before** reverse-keying.
    2. Replace `≤ 0` values with `NaN` before applying `6 - x` across the 24 reverse-keyed items (`EXT2,4,6,8,10`; `EST1,3,5,6,7,8,9,10`; `AGR1,3,5,7`; `CSN2,4,6,8`; `OPN2,4,6`).
  - Split temporally by `dateload`: **US 2016–2017 (Train/Val) → US 2018 (OOT Test)**, fitting all psychometric checks strictly on Train: **Cronbach's Alpha (`≥ 0.70`, Item-Rest Corr > 0)**, **KMO (`> 0.60`) & Bartlett's Test (`p < 0.001`)**, **5-Factor EFA with Varimax (`Loading ≥ 0.40`)**, **IRT (GRM/2PL) + Test Information Curve** for CAT, and **ECOA DIF Audit**.
- **Layer 1 — SDK Telemetry, PII Vault (CCPA/GLBA) & 5 Lag-Protection Guards:**
  - Implement `PIIVaultTokenizer`: isolate SSN & US Phone in a PII Vault (ML store retains only one-way SHA-256 `session_token` + HMAC signature + monotonic clock) and `delete_user_pii()` enforcing CCPA 45-day Right to Delete.
  - Implement & unit-test `SDKEventIngestor` with **5 lag-protection guards**: (1) Offline-first Resume Session, (2) `event_id` Idempotency, (3) Rage-click debounce (`render_complete=True`), (4) Completed-session `IPC` & subtracting `render_time_ms` from `dwell_ms`, (5) `> 30%` paradata loss triggering Gate 0 `FALLBACK`.
  - Verify 3 simulated SDK unit-test scenarios (Normal: 12→12 clean events; Lag reload: 32 raw events → 1 answer change, `IPC=1`, `paradata_loss_rate=41.7%` → `FALLBACK`; Bot speeding: 300ms/item → `FRAUD_BLOCK`) and run Paradata EDA on US IPIP Train (~380k+ rows across 4 screen buckets and `IPC == 1` vs `IPC > 1`).
- **Layer 2 (Model 1) — Feature Parity, Autoencoder Missing Imputation & 3-Layer Anti-Fraud:**
  - Build `ParadataFeaturePipeline` fitted strictly on US IPIP Train 2016–2017: filter `*_E ≤ 0` & `screenw == 0`; Winsorize `1%–99%`; normalize across 4 screen-size groups (`Small_Mobile`, `Large_Mobile`, `Tablet`, `Desktop`) for `device_norm_log_rt`; compute Within-user Z-score on `EST` items; persist all training stats in `models/baseline_stats.json` (Online = Offline Parity unit test `< 10^-5`).
  - Implement local `*_E` missing-value handling for Autoencoder: when `paradata_loss_rate ≤ 30%`, impute missing features using Train medians from `models/baseline_stats.json` + `has_missing_paradata` flag before `RobustScaler` & Autoencoder; when `> 30%`, route directly to Gate 0 `FALLBACK`.
  - Build **3-Layer Anti-Fraud + False-Positive Guard**:
    - *Layer 1 (Multi-condition Rules):* Speeding (`< 1.5s/item` or `< P2`), Straight-lining (`≥ 80%`), Zigzag, Multi-profile (`IPC ≥ 5` or `IPC > 1` with abnormal rhythm). **False-Positive Guard:** NEVER block standalone `IPC > 1` (shared Wi-Fi/CGNAT) and NEVER block on a single soft signal.
    - *Layer 2 (ML):* Isolation Forest (`n_estimators=200, contamination=0.05`) on 6 scaled Paradata features (`RobustScaler`), thresholded at Train P95.
    - *Layer 3 (Light-DL):* PyTorch Tabular Autoencoder (`10→16→6→16→10`, ~650 params, 30 epochs) trained strictly on clean US sessions (`IPC == 1`, non-speeding); MSE cut at P95. Without a hard rule hit, require **`IsoF ∩ AE` consensus** to raise `fraud_flag`.
  - Measure **Temporal PSI** (`US 2016–2017 → US 2018 OOT`, target `< 0.10`), provide Model 1 Reason Codes (`FB-01`, `FR-01..FR-04`), package `Layer1_2_Output` (`Model 1 = +0 pts`), and document the limitation that US IPIP lacks demographic variables (no protected-class Fairness audit on Model 1).

#### Owned Deliverables & Modules (Huy Hoàng)
- **Code modules (`src/`):** `src/layer0_psychometrics.py`, `src/layer1_sdk_ingestor.py`, `src/layer2_model1_antifraud.py` + Layers 0–2 section of the Mode A notebook.
- **Artifacts:**
  - `data/processed/layer0_item_bank_us.json`
  - `data/processed/ipip_oot_scored.parquet`
  - `models/baseline_stats.json`
  - `models/anti_fraud_isoforest.joblib`
  - `models/anti_fraud_autoencoder.pt`
- **Validation plots (`outputs/`):**
  - `outputs/layer0_psychometric_validation.png`
  - `outputs/layer1_paradata_eda.png`
  - `outputs/layer2_antifraud_3layers.png`
  - `outputs/layer2_temporal_psi.png`

#### Acceptance Checklist (Huy Hoàng)
- [ ] 12-item `en-US` bank covers all 5 constructs + `Q03/Q11` Lie Scale + ADA WCAG 2.1 AA + CCPA Consent.
- [ ] Filtered `country == 'US'`, computed straight-lining/zigzag *before* `6 - x` reverse-keying, leakage-free OOT split `2016–2017 → 2018`.
- [ ] Cronbach's Alpha `≥ 0.70`, KMO `> 0.60`, EFA Loading `≥ 0.40`, IRT TIC & ECOA DIF complete.
- [ ] `SDKEventIngestor` passes all 3 scenarios (32 lag events → 1 answer change, `IPC=1`, `paradata_loss_rate=41.7%` → `FALLBACK`) & `delete_user_pii()` confirms 0 PII leaks.
- [ ] Corrupted sessions `< 5%`, Online = Offline Parity error `< 10^-5`, AE runs cleanly with `10–30% *_E` masked.
- [ ] Passes False-Positive Guard (clean shared-Wi-Fi `IPC > 1` not blocked), Temporal PSI `< 0.10`, emits `FB-01` & `FR-01..FR-04` in `Layer1_2_Output`.

---

### 2.2. Minh Thiện *(Team Lead)* — Layer 3 (Model 2: PD Modeling, Reject Inference, PDO/SHAP & Independent Fairness) + Project Coordination

**Core Objective:** Deliver the complete **Model 2** track (Mode A — 100% independent on FINRA NFCS & CFPB 2016), conduct the **Independent ECOA Fair Lending Audit** on real NFCS 2024 data, and coordinate interface contracts, Git integration, and final deliverables across the 3-member team.

#### Tasks by Step (Layer 3 & Coordination)
- **Team Coordination (Team Lead):**
  - Lock schemas for `Layer1_2_Output`, `Layer3_Output`, and `Layer4_Decision` in Phase 1 so all three tracks progress concurrently.
  - Manage Git branches and cross-PR reviews enforcing Mode A independence (Zero Data Leakage, no IPIP–NFCS join) and Mode B Option B compliance.
  - Assemble the unified Mode A notebook (Huy Hoàng's Layers 0–2 + Minh Thiện's Layer 3) and consolidate final report & presentation materials.
- **Step 3.1 — FINRA NFCS Normalization, Anti-Leakage, 5 ECOA Protected Classes & Feature Governance:**
  - Load `nfcs_{2018,2021,2024}_state_data.csv` (`encoding="utf-8-sig"`, target `G38 == 1` ~20%, drop codes `98, 99`); configure **OOT `2018/2021 → 2024`**, **Rich-Wave 2024**, and **Out-of-Region West (`CENSUSREG == 4`)**.
  - Exclude all leakage variables (`J32, F2_4, E15_2015, G35, G20`) and isolate the 5 ECOA protected classes (`A3Ar_w` Age, `A50A` Gender, `A5_2015` Education, `A8_2021` Income, `A4A_new_w` Race/Ethnicity) → `0` protected or leakage columns in PD training.
  - Score 7 US Numeracy items (`M6..M10, M31, M50`), reverse `J3, J20`; fit Optimal Monotonic WoE/IV strictly on Train (`IV ≥ 0.02` single / `≥ 0.10` composite), prune `VIF ≥ 5` before Logistic Regression, verify Regional `CSI < 0.10` on OOR West.
- **Step 3.2 — Fair Benchmark of 4 PD Models (SR 11-7 Champion–Challenger + Light-DL):**
  - Train & benchmark: (1) **Logistic Regression + WoE/IV** (SR 11-7 Baseline, `VIF < 5`), (2) **Monotonic LightGBM** (`max_depth=4, num_leaves=15, lr=0.03, monotone_constraints`), (3) **Monotonic XGBoost** (`max_depth=4, min_child_weight=25, lr=0.03, monotone_constraints`), (4) **PyTorch Tabular MLP** (`In→64→BN→ReLU→Drop(0.25)→32→BN→ReLU→Drop(0.2)→1`, ~3.5k params, `BCEWithLogitsLoss(pos_weight)`, `< 60s` CPU).
  - Report `AUC / Gini / KS / PR-AUC / Brier / ECE` on OOT 2024 & OOR West (with and without `wgt_n2`), enforcing overfitting `Gap < 0.03`.
- **Step 3.3 — Reject Inference on CFPB NFWBS 2016:**
  - Load `cfpb_2016_financial_wellbeing.csv` (6,394 rows, target `COLLECT == 1` ~13.7%, 1,032 records with `REJECTED_1 | REJECTED_2 == 1`), stratified 75/25 Through-the-Door (TTD) Test by `(COLLECT, is_rejected)`.
  - Benchmark KGB-only against **Parceling** (`uplift = 1.25`), **Fuzzy Augmentation**, and **Inverse Propensity Weighting (IPW)** on weighted TTD Test (`finalwt`).
- **Step 3.4 — Internal Model 2 Blending (Thin-file Anti-Domination Fusion):**
  - Fuse Psychometric + US Alt-Fin/App branch (`F1, F2_*, G25_*, G60, B4, B31, B42, B43, B41_2`) using 4 safeguards: independent Platt Scaling on Val + Positive Meta-LR (`w ≥ 0`, L-BFGS-B clipped `[0.02, 0.98]`) + Geometric Mean + Disagreement Zone (`|pA - pB| > 0.30` → `disagreement_flag = True`). Verify Gini/KS lift and anti-domination behavior.
- **Step 3.5 — Prior Odds Correction, Calibration, FICO-Aligned PDO & Core TreeSHAP:**
  - Apply Prior Odds Correction (for `pos_weight` MLP) + Platt/Isotonic calibration on Validation achieving **`ECE < 0.02`**.
  - Convert to FICO-Aligned PDO (`300–850`, `+` sign): pass standard banking unit test (`Base=600 @ Odds=50:1, PDO=20` → `50→600`, `100→620`, `25→580`) and deploy US NFCS parameters (`Base=600 @ Odds=4:1 [PD=20%], PDO=50`: `score_high = 650 ↔ pd_low ≈ 11.11%`, `score_low = 550 ↔ pd_high ≈ 33.33%`).
  - Wrap Core TreeSHAP in `predict_and_explain()` outputting the 7-field `Layer3_Output` contract (`applicant_id`, `model_version`, `segment`, `pd_raw`, `pd_calibrated`, `credit_score`, `shap_top_drivers` Top-5, `disagreement_flag`).
- **Step 3.6 — Independent ECOA Fair Lending Audit (Model 2 Only, Real NFCS 2024):**
  - Execute strictly on the real FINRA NFCS 2024 Test set (never on Layer 4 synthetic data): measure **Four-Fifths Rule (`DIR ≥ 0.80`)**, **Equal Opportunity (`TPR/FPR`)**, and **Subgroup Gini** across all 5 ECOA protected classes; report standalone 3-tier Model 2 approval rates separately from Model 1 gates.

#### Owned Deliverables & Modules (Minh Thiện)
- **Code modules (`src/`):** `src/layer3_feature_governance.py`, `src/layer3_model2_pd.py`, `src/layer3_reject_inference.py`, `src/layer3_blending_calibration.py`, `src/layer3_fairness_audit.py` + unified Mode A notebook (`notebooks/`).
- **Artifacts:**
  - `models/pd_champion.joblib`
  - `models/mlp_challenger.pt`
  - `models/calibrator.joblib`
  - `data/processed/nfcs_scored_shap.parquet`
- **Validation outputs (`outputs/`):**
  - `outputs/layer3_fairness_audit_dir.png`
  - Model benchmark plots (ROC/KS/Reliability), Reject Inference Lift, Blending Anti-Domination & Global/Local SHAP.

#### Acceptance Checklist (Minh Thiện)
- [ ] `0` leakage variables and `0` ECOA protected variables in PD training; all Imputers/Scalers/WoE/Calibrators fitted strictly on Train/Val.
- [ ] All 4 PD models benchmarked (LR WoE `VIF < 5`, Monotonic LGBM/XGB, Tabular MLP `< 60s` CPU) on OOT 2024 & OOR West (with/without `wgt_n2`), `Gap < 0.03`.
- [ ] All 3 Reject Inference methods evaluated on CFPB TTD Test (`finalwt`).
- [ ] Blending lift & anti-domination verified; `ECE < 0.02`; PDO unit test & Core TreeSHAP pass, emitting complete 7-field `Layer3_Output`.
- [ ] Independent Fair Lending Audit completed on real NFCS 2024 (`DIR ≥ 0.80`, `TPR/FPR`, Subgroup Gini across 5 ECOA classes), explicitly scoped to Model 2.

---

### 2.3. Đức Anh — Layer 4 & Software Integration QA (Mode B — Option B)

**Core Objective:** Implement the **Orthogonal Asymmetric Rule Engine** (`Model 1 = +0 pts`, conflict priority `Gate 0 > Gate 1 > Gate 2`), US Expected Loss (USD) optimization & 4-tier pricing, 100% ECOA Reg B Reason Codes for both models, and the separate **Option B Integration QA Notebook** answering all 3 advisor/committee questions.

#### Tasks by Component (Layer 4 & Option B QA)
- **Part 4.1 — Expected Loss (USD) Cut-Off Optimization & US Risk-Based Pricing Matrix:**
  - Simulate the US consumer portfolio with `EL = PD × LGD × EAD` (`EAD = $2,500`, `LGD = 60%`, `7% APR` funding & operating cost), scan cut-offs on Validation to maximize expected net profit, and verify monotonic actual Bad Rate reduction across 4 tiers on NFCS 2024 Hold-out:
    - `TIER_A_PRIME`: `750–850` (`PD ≤ 2.9%`) → `$5,000 @ 12.9% APR` (`AUTO_APPROVE`)
    - `TIER_B_NEAR_PRIME`: `650–749` (`PD ≤ 11.1%`) → `$2,500 @ 18.9% APR` (`AUTO_APPROVE`)
    - `TIER_C_GRAY_PILOT`: `550–649` (`11.1% < PD ≤ 33.3%`) → `$750 @ 24.9% APR` (`GRAY_ZONE`)
    - `TIER_D_REJECT`: `300–549` (`PD > 33.3%`) → `$0` (`AUTO_REJECT`)
- **Part 4.2 — Orthogonal Rule Engine (`Model 1 = +0 pts`), ECOA Reg B & SR 11-7 Audit Trail:**
  - Implement exact gate priority **`Gate 0 (FALLBACK, paradata_loss_rate > 30%) > Gate 1 (FRAUD_BLOCK, fraud_flag == True) > Gate 2 (Pure Model 2 Credit Decision)`**. Remove all `Δ(F_CSN)` adjustments and `F_CSN < -1.5` overrides; cut strictly on integer PDO thresholds `score_low = 550` / `score_high = 650` (+ internal Model 2 `disagreement_flag` → `GRAY_ZONE`).
  - Map 100% Adverse Action Reason Codes for both models:
    - **Model 2 (`AUTO_REJECT` / `GRAY_ZONE`):** Map Top-3 positive TreeSHAP drivers to 16 ECOA Reg B codes (`RC-01..RC-16`).
    - **Model 1 (`FRAUD_BLOCK` / `FALLBACK`):** Emit Model 1 codes `FR-01..FR-04` and `FB-01`.
  - Enforce **90–180 day Retake Cooldown** for completed sessions and **waive** cooldown for `FALLBACK`.
  - Package the 6-field `Layer4_Decision` contract (`decision`, `limit_tier`, `pricing_apr`, `reason_codes`, `expected_loss`, `audit_id`) plus 100% SR 11-7 Audit Trail (`audit_id, seed, test_version, model_version, baseline_version, credit_score, pd_calibrated, decision, reason_codes`).
- **Part 4.3 — Separate Integration QA Notebook (Mode B — Option B):**
  - Build `notebooks/01_us_layer4_integration_qa.ipynb` and write synthetic test records exclusively to `data/processed/synthetic_l4_test.parquet` (mandatory `is_synthetic = 1` flag on every row).
  - **Question 1 (Are all branches & boundaries correct?):**
    - Pass 100% on **6 Personas** (all 5 decision states + **P6 False-Positive Guard** clean shared-Wi-Fi `IPC > 1` → `AUTO_APPROVE`) and a pre-specified **15–30 case Boundary Decision Table**: PDO boundaries `549/550/551` & `649/650/651` (`pd_low/pd_high ± ε`), Gate 0 boundaries (`29.9% / 30% / 30.1%`), Gate 1 boundaries (`AE MSE == P95`, single soft signal → no block), and gate conflicts (`> 30%` loss + fraud rule hit → Gate 0 wins, returns `FALLBACK`).
    - Construct **1,000–2,000 stratified independent random pairs** across `(Model 1 State: Clean/Fraud/Lag) × (PD Zone: Approve/Gray/Reject)` (**NO Caliper/Quantile correlation forcing**): `90% Clean + 10% Adversarial` combining simulated Lag (`10–100% *_E` masking, recording masked ratio) and dual-source Fraud (natural IPIP flags + synthetic speeding/straight-lining records, explicitly tagged).
    - Produce the **Branch Coverage Table** proving every rule/branch has `count > 0` (**never presented as "system approval rate"**).
  - **Question 2 (Does Model 1 truly leave Model 2 scores untouched?):**
    - Run **Metamorphic / Property-based Testing** across all 1,000–2,000 records: toggle Model 1 output (Clean / Fraud / Lag) while holding Model 2 inputs fixed → report **`0 violations / N records`** (`pd_calibrated` and `credit_score` 100% invariant; when unblocked by Model 1, `decision` depends solely on Model 2 `score/PD` & `disagreement_flag`).
  - **Question 3 (Does the system meet SLA & where is the bottleneck?):**
    - Execute the **Latency Protocol**: `Warm-up` phase + separate `Cold Start` measurement; **5-component breakdown** (`Model 1`, `Model 2`, `TreeSHAP / Reason Codes`, `Rule Engine`, `I/O + Logging`); **`≥ 10,000` runs** across multiple rounds reporting `P50 / P95 / P99` with inter-round variance; document hardware specs, sequential & concurrent execution modes, fixed `SEED` & model versions; verify `100%` Audit Log field completeness.
  - **Mandatory Limitations Section:** Explicitly state that without a linked `user_id` between US IPIP and FINRA NFCS, combined end-to-end accuracy (Gini/KS, Profit Lift) and system-wide Fairness cannot be measured.

#### Owned Deliverables & Modules (Đức Anh)
- **Code modules (`src/`):** `src/layer4_expected_loss.py`, `src/layer4_rule_engine.py`, `src/layer4_reason_codes.py`, `src/layer4_qa_harness.py`.
- **Notebook & Artifacts:**
  - `notebooks/01_us_layer4_integration_qa.ipynb` (separate Mode B QA)
  - `data/processed/synthetic_l4_test.parquet` (`is_synthetic = 1`)
- **QA Tables & Plots (`outputs/`):**
  - 6 Personas + 15–30 Boundary Decision Table (`100% pass`)
  - Branch Coverage Table & Metamorphic Testing Report (`0 violations / N`)
  - 5-Component Latency Breakdown Plot (`Cold Start` + `≥ 10,000` runs P50/P95/P99) & 100% Audit Trail check.

#### Acceptance Checklist (Đức Anh)
- [ ] Expected Loss (USD) optimization complete & monotonic Bad Rate verified across all 4 tiers on NFCS 2024 Hold-out.
- [ ] Rule Engine enforces `Gate 0 > Gate 1 > Gate 2`, `Model 1 = +0 pts` (no `Δ(F_CSN)` or `F_CSN < -1.5`), emits 6-field `Layer4_Decision` & 100% ECOA Reg B codes (`RC-01..RC-16`, `FR-01..FR-04`, `FB-01`).
- [ ] 100% pass on 6 Personas (incl. P6 False-Positive Guard) + 15–30 boundary cases; Branch Coverage shows `count > 0` for every branch (never framed as "approval rate").
- [ ] Metamorphic Testing achieves **`0 violations / N records`** on 1,000–2,000 stratified independent pairs (no Caliper/Quantile correlation).
- [ ] Latency Protocol completed across `≥ 10,000` runs (Cold Start + 5-component breakdown + hardware & sequential/concurrent modes) & `100%` Audit Log completeness.
- [ ] Zero reporting of Gini/KS, Profit Lift, or system-wide Fairness on synthetic data; explicit Limitations documented.

---

## 3. Cross-Team Interface Contracts & Handoff Matrix

All three tracks integrate seamlessly at Layer 4 via three frozen contracts:

| Contract | Producer → Consumer | Handoff Files / Artifacts | Mandatory Schema Fields | Invariant Rules |
|---|---|---|---|---|
| **`Layer1_2_Output`** | **Huy Hoàng** → **Đức Anh** | `models/baseline_stats.json`<br/>`models/anti_fraud_isoforest.joblib`<br/>`models/anti_fraud_autoencoder.pt`<br/>`data/processed/ipip_oot_scored.parquet` | `session_id`, `test_version`, `consent_ts`, `paradata_loss_rate`, `has_sensor_flag`, `isoforest_score`, `ae_anomaly_score`, `fraud_flag`, `fraud_reasons` (`FB-01`, `FR-01..FR-04`), `factor_scores` (PSI monitoring only) | `Model 1 = +0 pts` (Gates 0/1 only); AE locally imputes `≤ 30% *_E` using Train medians |
| **`Layer3_Output`** | **Minh Thiện** → **Đức Anh** | `models/pd_champion.joblib`<br/>`models/mlp_challenger.pt`<br/>`models/calibrator.joblib`<br/>`data/processed/nfcs_scored_shap.parquet` | `applicant_id`, `model_version`, `segment` (`no_file`/`thin_file`), `pd_raw`, `pd_calibrated`, `credit_score` (PDO `300–850`), `shap_top_drivers` (Top-5), `disagreement_flag` | Single Source of Truth on PDO scale: `score_low=550` (`pd_high≈33.33%`), `score_high=650` (`pd_low≈11.11%`) |
| **`Layer4_Decision`** | **Đức Anh** → Final Report & Audit | `notebooks/01_us_layer4_integration_qa.ipynb`<br/>`data/processed/synthetic_l4_test.parquet` | `decision`, `limit_tier`, `pricing_apr`, `reason_codes` (M1 or M2), `expected_loss` (USD), `audit_id` + full Audit Trail & `is_synthetic = 1` | `Gate 0 > Gate 1 > Gate 2`; `0 violations` orthogonality; no Gini/Fairness reported on synthetic data |

---

## 4. Parallel Execution Roadmap (4 Phases) & Git Workflow

### 4-Phase Parallel Execution Plan (Zero Blocking)
1. **Phase 1 — Setup & Contract Freeze (All 3 Members):**
   - Agree on exact JSON/Parquet schemas for `Layer1_2_Output`, `Layer3_Output`, and `Layer4_Decision` plus `src/` module layout.
   - **Đức Anh** starts immediately without waiting for trained models: uses mock contract payloads to implement the Rule Engine (`Gate 0 > 1 > 2`), Reason Code Mapper (`RC-*`, `FR-*`, `FB-01`), and pre-written 6 Personas + 15–30 boundary Decision Table.
2. **Phase 2 — Independent Mode A Training & Validation (Parallel):**
   - **Huy Hoàng** completes Layers 0–2 on US IPIP (`2016–2017 → 2018 OOT`) and exports Model 1 artifacts.
   - **Minh Thiện** completes Layer 3 on FINRA NFCS (`2018/2021 → 2024` & OOR West) + CFPB 2016 (Reject Inference), exports Model 2 artifacts, and runs the independent Fair Lending Audit.
   - **Đức Anh** runs Expected Loss (USD) cut-off optimization on NFCS 2024 Validation/Hold-out and finishes Rule Engine unit tests.
3. **Phase 3 — Mode B Integration & Option B QA:**
   - **Huy Hoàng** & **Minh Thiện** freeze Model 1 & Model 2 artifacts (tagged with `model_version`, `baseline_version`, `SEED`) and merge the unified Mode A notebook.
   - **Đức Anh** wires real Model 1 & Model 2 artifacts into `notebooks/01_us_layer4_integration_qa.ipynb`, running all 6 Personas + 15–30 boundary cases + 1,000–2,000 stratified independent pairs + Metamorphic Testing (`0 violations / N`) + `≥ 10,000`-run Latency Protocol + 100% Audit Trail verification.
4. **Phase 4 — Cross-Review & Final Defense Preparation:**
   - All 3 members cross-audit deliverables against layer checklists (zero leakage, consistent PDO/PD thresholds, strict Mode A vs Mode B separation).
   - **Minh Thiện** compiles Mode A + Mode B outputs, final figures, Limitations section, and defense slides.

### Git Branching & Collaboration Conventions
- **Member feature branches:**
  - Huy Hoàng: `feat/hoang-layers-0-2`
  - Minh Thiện: `feat/thien-layer-3-pd-fairness`
  - Đức Anh: `feat/anh-layer-4-qa`
- **Pull Request Policy:** Every merge into `main` requires at least 1 peer review against the relevant acceptance checklist (Huy Hoàng ↔ Minh Thiện for Mode A; Minh Thiện ↔ Đức Anh for contracts & Mode B).
- **Raw Data Hygiene:** Never commit raw CSV files under `data/raw/` (already excluded via `.gitignore`); commit only `src/`, `notebooks/`, `models/baseline_stats.json`, `docs/`, and validation plots in `outputs/`.
