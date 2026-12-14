<div align="center">

# Phân Công Nhiệm Vụ Nhóm 3 Thành Viên (Theo Từng Tầng & Hợp Đồng Bàn Giao)

**Dự án:** Psychometric Credit Scoring — Phiên Bản Khách Hàng Mỹ (US Consumer Edition)  
**Thành viên:** **Huy Hoàng** · **Minh Thiện (Team Lead)** · **Đức Anh**

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>&nbsp;
  <a href="./team_assignment.md">🇬🇧 English</a> &nbsp;|&nbsp;
  <a href="./team_assignment.vi.md"><strong>🇻🇳 Tiếng Việt (Đang xem)</strong></a> &nbsp;|&nbsp;
  <a href="../README.vi.md">⬅️ Quay lại README.vi.md</a>
</p>

</div>

---

## 1. Tổng Quan Phân Công 3 Thành Viên

Kiến trúc 5 Tầng Trực Giao tách bạch **Chế độ A** (huấn luyện & đánh giá khoa học độc lập 100%, không nối `user_id`) và **Chế độ B — Phương án B** (kiểm thử tích hợp phần mềm Tầng 4 trong notebook riêng, `is_synthetic = 1`), cho phép 3 thành viên làm việc song song theo từng khối độc lập:

| Thành viên | Vai trò chính | Phạm vi Tầng & Chế độ | Bộ dữ liệu phụ trách | Artifacts & Đầu ra cốt lõi |
|---|---|---|---|---|
| **Huy Hoàng** | Thành viên 1 — Psychometrics, SDK & Model 1 | **Tầng 0, Tầng 1 & Tầng 2** (Chế độ A — Độc lập) | **US IPIP Big Five + Paradata** (`country == 'US'`, ~546k dòng; OOT `2016–2017 → 2018`) | `layer0_item_bank_us.json`, `baseline_stats.json`, `anti_fraud_isoforest.joblib`, `anti_fraud_autoencoder.pt`, `ipip_oot_scored.parquet`, hợp đồng `Layer1_2_Output` + mã `FB-01`, `FR-01..FR-04` |
| **Minh Thiện** *(Team Lead)* | Thành viên 2 — Model 2 PD, Fairness Độc lập & Điều phối chung | **Tầng 3** (Chế độ A — Độc lập) + Điều phối hợp đồng & Git | **FINRA NFCS** (`2018/2021 → 2024` & Rich-Wave 2024, OOR West) + **CFPB NFWBS 2016** (6.394 dòng) | `pd_champion.joblib`, `mlp_challenger.pt`, `calibrator.joblib`, `nfcs_scored_shap.parquet`, `layer3_fairness_audit_dir.png`, hợp đồng `Layer3_Output` (7 trường) & báo cáo Fair Lending độc lập |
| **Đức Anh** | Thành viên 3 — Rule Engine, Expected Loss & Integration QA | **Tầng 4 & Kiểm thử Tích hợp Phương án B** (Chế độ B riêng) | Tiêu thụ `Layer1_2_Output` (Huy Hoàng) + `Layer3_Output` (Minh Thiện) | `notebooks/01_us_layer4_integration_qa.ipynb`, `synthetic_l4_test.parquet` (`is_synthetic = 1`), Rule Engine (`Cổng 0 > 1 > 2`, `M1 = +0đ`), Decision Table, Metamorphic Test (`0 vi phạm`), Latency `≥10.000` lượt & Audit Trail |

> **Tài liệu kỹ thuật tham chiếu:** [Kiến trúc 5 Tầng](./architecture/psychometric_credit_scoring_5_layers_us.pdf) · [Báo cáo Kỹ thuật 8 trang](./reports/bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf) · Action Plans: [Tầng 0](./action_plans/layer_0_action_plan_us.pdf) · [Tầng 1](./action_plans/layer_1_action_plan_us.pdf) · [Tầng 2](./action_plans/layer_2_action_plan_us.pdf) · [Tầng 3](./action_plans/layer_3_action_plan_us.pdf) · [Tầng 4](./action_plans/layer_4_action_plan_us.pdf)

---

## 2. Phân Công Chi Tiết Theo Từng Phần

### 2.1. Huy Hoàng — Tầng 0, Tầng 1 & Tầng 2 (Model 1: Psychometrics, SDK & Anti-Fraud)

**Mục tiêu cốt lõi:** Xây dựng trọn vẹn nhánh **Model 1** trên quần thể Mỹ (`country == 'US'`), đảm bảo độ tin cậy thang đo, SDK chống phình count do mạng lag, Feature Parity `Online = Offline`, và hệ thống Anti-Fraud 3 lớp chỉ gác cổng (**`Model 1 = +0đ`**, không làm méo điểm Model 2).

#### Phần việc theo từng Tầng
- **Tầng 0 — Thiết kế Bộ đề Chuẩn Mỹ (`en-US`), Kiểm định Thang đo & ECOA DIF:**
  - Hoàn thiện bộ đề Mini-Test 12 câu `US_MINI_V1.0_2026Q1` phủ đủ 5 trục: *Conscientiousness* (3 câu), *Emotional Stability* (2 câu), *Honesty / Lie Scale* (cặp `Q03` & `Q11`), *US Numeracy* (3 câu MCQ khớp NFCS `M6, M7, M31`), và *Discounting & Locus* (2 câu khớp CFPB `DISCOUNT, CHANGEABLE`); thiết kế 3 chặng Gamification (10–15 phút), chuẩn tiếp cận **ADA / WCAG 2.1 AA** và màn hình Informed Consent **CCPA/GLBA**.
  - Tiền xử lý `data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv` (`sep="\t"`, lọc `country == 'US'` ~546.000 dòng) tránh 2 bẫy kỹ thuật:
    1. Tính `raw_straight_line_rate` và `raw_zigzag_rate` trên đáp án thô **trước** khi đảo chiều.
    2. Thay các giá trị `≤ 0` bằng `NaN` trước khi đảo chiều `6 - x` cho 24 câu: `EXT2,4,6,8,10`; `EST1,3,5,6,7,8,9,10`; `AGR1,3,5,7`; `CSN2,4,6,8`; `OPN2,4,6`.
  - Tách OOT theo thời gian `dateload`: **US 2016–2017 (Train/Val) → US 2018 (OOT Test)** và chỉ `.fit()` các kiểm định trên tập Train: **Cronbach's Alpha (`≥ 0,70`, Item-Rest Corr > 0)**, **KMO (`> 0,60`) & Bartlett (`p < 0,001`)**, **EFA 5 nhân tố Varimax (`Loading ≥ 0,40`)**, **IRT (GRM/2PL) + Test Information Curve** phục vụ CAT, và **ECOA DIF Audit**.
- **Tầng 1 — Thu thập Dữ liệu SDK, PII Vault (CCPA/GLBA) & 5 Chốt Chống Mạng Lag:**
  - Cài đặt `PIIVaultTokenizer`: tách riêng SSN & US Phone sang PII Vault (kho ML chỉ lưu `session_token` SHA-256 + chữ ký HMAC + đồng hồ đơn điệu `monotonic clock`) và hàm `delete_user_pii()` đáp ứng CCPA Right to Delete trong 45 ngày.
  - Cài đặt & unit-test `SDKEventIngestor` với **5 chốt chống mạng lag**: (1) Offline-first Resume Session, (2) Idempotency theo `event_id`, (3) Debounce rage-click (`render_complete=True`), (4) Completed-session `IPC` & trừ `render_time_ms` khỏi `dwell_ms`, (5) ngưỡng mất `> 30%` Paradata định tuyến Cổng 0 `FALLBACK`.
  - Kiểm chứng Unit-test mô phỏng 3 kịch bản SDK (Bình thường: 12→12 sự kiện; Mạng lag reload: 32 sự kiện thô → 1 lần đổi đáp án, `IPC=1`, `paradata_loss_rate=41,7%` → `FALLBACK`; Bot speeding: 300ms/câu → `FRAUD_BLOCK`) và thực hiện EDA Paradata trên US IPIP Train (~380k+ dòng, 4 nhóm màn hình, đối chiếu `IPC == 1` vs `IPC > 1`).
- **Tầng 2 (Model 1) — Feature Parity, Xử lý Khuyết Cho Autoencoder & Anti-Fraud 3 Lớp:**
  - Xây dựng `ParadataFeaturePipeline` chỉ `.fit()` trên US IPIP Train 2016–2017: lọc `*_E ≤ 0`, `screenw == 0`; Winsorizing `1%–99%`; chuẩn hóa 4 nhóm màn hình (`Small_Mobile`, `Large_Mobile`, `Tablet`, `Desktop`) cho `device_norm_log_rt`; Within-user Z-score trên câu áp lực `EST`; xuất cứng toàn bộ thống kê vào `models/baseline_stats.json` (Unit-test Online = Offline Parity sai số `< 10⁻⁵`).
  - Xử lý khuyết cục bộ `*_E` cho Autoencoder: khi `paradata_loss_rate ≤ 30%`, impute bằng median tập Train từ `models/baseline_stats.json` + gắn cờ `has_missing_paradata` trước khi qua `RobustScaler` & Autoencoder; khi `> 30%` đẩy thẳng Cổng 0 `FALLBACK`.
  - Xây dựng **Anti-Fraud 3 lớp + False-Positive Guard**:
    - *Lớp 1 (Rule đa điều kiện):* Speeding (`< 1,5s/câu` hoặc `< P2`), Straight-lining (`≥ 80%`), Zigzag, Multi-profile (`IPC ≥ 5` hoặc `IPC > 1` kèm nhịp bất thường). **False-Positive Guard:** KHÔNG block `IPC > 1` đơn lẻ (Wi-Fi chung/CGNAT) và KHÔNG block khi chỉ có 1 tín hiệu mềm.
    - *Lớp 2 (ML):* Isolation Forest (`n_estimators=200, contamination=0.05`) trên 6 biến Paradata đã chuẩn hóa (`RobustScaler`), cắt tại ngưỡng P95 Train.
    - *Lớp 3 (Light-DL):* PyTorch Tabular Autoencoder (`10→16→6→16→10`, ~650 tham số, 30 epochs) chỉ train trên phiên sạch US (`IPC == 1`, không speeding); cắt sai số tái tạo MSE tại P95. Khi không dính Rule cứng, yêu cầu **đồng thuận `IsoF ∩ AE`** mới bật `fraud_flag`.
  - Đo **Temporal PSI** (`US 2016–2017 → US 2018 OOT`, mục tiêu `< 0,10`), thiết kế bộ Reason Codes riêng cho Model 1 (`FB-01`, `FR-01..FR-04`), đóng gói hợp đồng `Layer1_2_Output` (`Model 1 = +0đ`), và ghi rõ hạn chế US IPIP không có biến nhân khẩu học nên không đo Fairness trên Model 1.

#### Deliverables & Module phụ trách (Huy Hoàng)
- **Code modules (`src/`):** `src/layer0_psychometrics.py`, `src/layer1_sdk_ingestor.py`, `src/layer2_model1_antifraud.py` (hoặc cấu trúc tương đương đã thống nhất cùng Minh Thiện) + Phần Tầng 0–2 trong notebook Chế độ A.
- **Artifacts bàn giao:**
  - `data/processed/layer0_item_bank_us.json`
  - `data/processed/ipip_oot_scored.parquet`
  - `models/baseline_stats.json`
  - `models/anti_fraud_isoforest.joblib`
  - `models/anti_fraud_autoencoder.pt`
- **Biểu đồ kiểm định (`outputs/`):**
  - `outputs/layer0_psychometric_validation.png`
  - `outputs/layer1_paradata_eda.png`
  - `outputs/layer2_antifraud_3layers.png`
  - `outputs/layer2_temporal_psi.png`

#### Checklist Nghiệm Thu (Huy Hoàng)
- [ ] Bộ đề 12 câu `en-US` phủ đủ 5 trục + cặp trung thực `Q03/Q11` + ADA WCAG 2.1 AA + CCPA Consent.
- [ ] Đã lọc `country == 'US'`, tính straight-lining/zigzag **trước** khi đảo `6 - x`, tách OOT `2016–2017 → 2018` không rò rỉ.
- [ ] Đạt Cronbach's Alpha `≥ 0,70`, KMO `> 0,60`, EFA Loading `≥ 0,40`, hoàn tất IRT TIC & ECOA DIF.
- [ ] Unit-test `SDKEventIngestor` pass 3 kịch bản (lag 32 sự kiện → 1 đổi đáp án, `IPC=1`, `paradata_loss_rate=41,7%` → `FALLBACK`) & `delete_user_pii()` pass 0 rò rỉ PII.
- [ ] Phiên hỏng `< 5%`, Feature Parity Online = Offline sai số `< 10⁻⁵`, AE chạy ổn định khi che `10–30% *_E`.
- [ ] Pass False-Positive Guard (trùng Wi-Fi `IPC > 1` sạch không bị chặn), Temporal PSI `< 0,10`, xuất đủ bảng mã `FB-01` & `FR-01..FR-04` trong `Layer1_2_Output`.

---

### 2.2. Minh Thiện *(Team Lead)* — Tầng 3 (Model 2: Dự báo PD, Reject Inference, PDO/SHAP & Fairness Độc Lập) + Điều Phối Chung

**Mục tiêu cốt lõi:** Xây dựng trọn vẹn nhánh **Model 2** (Chế độ A — Độc lập 100% trên FINRA NFCS & CFPB 2016), thực hiện **Kiểm toán Fair Lending độc lập** trên dữ liệu thật NFCS 2024, đồng thời điều phối chung kiến trúc, khóa hợp đồng giao tiếp giữa 3 thành viên và quản lý hợp nhất mã nguồn / báo cáo cuối kỳ.

#### Phần việc theo từng Bước (Tầng 3 & Điều phối)
- **Điều phối chung (Team Lead):**
  - Chốt schema chuẩn của 3 hợp đồng `Layer1_2_Output`, `Layer3_Output` và `Layer4_Decision` ngay từ Giai đoạn 1 để cả 3 thành viên phát triển song song.
  - Quản lý nhánh Git, review PR chéo đảm bảo tuân thủ tuyệt đối nguyên tắc Chế độ A (Zero Data Leakage, không ghép IPIP vào NFCS/CFPB) và Chế độ B (Phương án B).
  - Hợp nhất notebook Chế độ A (Tầng 0–2 của Huy Hoàng + Tầng 3 của Minh Thiện) và tổng hợp kết quả toàn nhóm vào báo cáo & slide bảo vệ.
- **Bước 3.1 — Chuẩn hóa FINRA NFCS, Anti-Leakage, Tách 5 Biến ECOA & Feature Governance:**
  - Nạp `nfcs_{2018,2021,2024}_state_data.csv` (`encoding="utf-8-sig"`, Target `G38 == 1` ~20%, loại mã `98, 99`); thiết lập tập kiểm định **OOT `2018/2021 → 2024`**, **Rich-Wave 2024**, và **Out-of-Region West (`CENSUSREG == 4`)**.
  - Loại tuyệt đối 5 biến rò rỉ (`J32, F2_4, E15_2015, G35, G20`) và tách riêng 5 biến bảo vệ ECOA (`A3Ar_w` Age, `A50A` Gender, `A5_2015` Education, `A8_2021` Income, `A4A_new_w` Race/Ethnicity) → `0` biến bảo vệ & `0` biến rò rỉ trong tập train PD.
  - Chấm điểm 7 câu US Numeracy (`M6..M10, M31, M50`), đảo chiều `J3, J20`; chia bin Optimal Monotonic WoE/IV chỉ fit trên Train (`IV ≥ 0,02` đơn / `≥ 0,10` nhóm), lọc `VIF < 5` trước Logistic Regression, kiểm tra Regional `CSI < 0,10` sang vùng OOR West.
- **Bước 3.2 — Đối sánh Công bằng 4 Mô hình PD (SR 11-7 Champion–Challenger + Light-DL):**
  - Huấn luyện & đối sánh 4 mô hình: (1) **Logistic Regression + WoE/IV** (Baseline minh bạch, `VIF < 5`), (2) **LightGBM đơn điệu** (`max_depth=4, num_leaves=15, lr=0.03, monotone_constraints`), (3) **XGBoost đơn điệu** (`max_depth=4, min_child_weight=25, lr=0.03, monotone_constraints`), (4) **PyTorch Tabular MLP** (`In→64→BN→ReLU→Drop(0.25)→32→BN→ReLU→Drop(0.2)→1`, ~3.500 tham số, `BCEWithLogitsLoss(pos_weight)`, train `< 60s` trên CPU).
  - Báo cáo đầy đủ `AUC / Gini / KS / PR-AUC / Brier / ECE` trên cả OOT 2024 & OOR West (có và không trọng số khảo sát `wgt_n2`), kiểm soát Overfitting `Gap < 0,03`.
- **Bước 3.3 — Suy luận Hồ sơ Bị Từ Chối (Reject Inference) trên CFPB NFWBS 2016:**
  - Nạp `cfpb_2016_financial_wellbeing.csv` (6.394 dòng, Target `COLLECT == 1` ~13,7%, 1.032 hồ sơ `REJECTED_1 | REJECTED_2 == 1`), tách Stratified 75/25 Through-the-Door (TTD) Test theo cặp `(COLLECT, is_rejected)`.
  - Đối chứng KGB-only với 3 kỹ thuật: **Parceling** (`uplift = 1,25`), **Fuzzy Augmentation** và **Inverse Propensity Weighting (IPW)**, đo Gini/KS/Brier có trọng số `finalwt` trên TTD Test.
- **Bước 3.4 — Blending Nội bộ Model 2 (Thin-file Anti-Domination Fusion):**
  - Kết hợp nhánh Psychometric + nhánh Alt-Fin/App Mỹ (`F1, F2_*, G25_*, G60, B4, B31, B42, B43, B41_2`) với 4 lớp bảo vệ: Platt Scaling độc lập trên Val + Positive Meta-LR (`w ≥ 0`, L-BFGS-B kẹp logit `[0,02; 0,98]`) + Geometric Mean + Disagreement Zone (`|pA − pB| > 0,30` → bật `disagreement_flag = True`). Chứng minh Lift Gini/KS và chặn 1 nhánh overconfident kéo vượt ngưỡng.
- **Bước 3.5 — Prior Odds Correction, Calibration, FICO-Aligned PDO & Core TreeSHAP:**
  - Áp Prior Odds Correction (dịch log-odds cho MLP dùng `pos_weight`) + Platt/Isotonic trên Validation đạt **`ECE < 0,02`**.
  - Quy đổi thang điểm FICO-Aligned PDO (`300–850`, dấu `+`): pass Unit-test chuẩn ngân hàng (`Base=600 @ Odds=50:1, PDO=20` → `50→600`, `100→620`, `25→580`) và chốt tham số triển khai US NFCS (`Base=600 @ Odds=4:1 [PD=20%], PDO=50`: `score_high = 650 ↔ pd_low ≈ 11,11%`, `score_low = 550 ↔ pd_high ≈ 33,33%`).
  - Đóng gói Core TreeSHAP trong `predict_and_explain()` xuất chuẩn hợp đồng 7 trường `Layer3_Output` (`applicant_id`, `model_version`, `segment`, `pd_raw`, `pd_calibrated`, `credit_score`, `shap_top_drivers` Top-5, `disagreement_flag`).
- **Bước 3.6 — Kiểm toán Fair Lending Độc lập (ECOA — Chỉ trên Model 2, NFCS 2024 thật):**
  - Thực hiện trực tiếp trên tập Test thật FINRA NFCS 2024 (tuyệt đối không chạy trên bộ giả lập Tầng 4): đo **Four-Fifths Rule (`DIR ≥ 0,80`)**, **Equal Opportunity (`TPR/FPR`)** và **Subgroup Gini** trên cả 5 biến bảo vệ ECOA; tách rõ tỷ lệ duyệt 3 mức của riêng Model 2 (chưa có Cổng 0/1 của Model 1).

#### Deliverables & Module phụ trách (Minh Thiện)
- **Code modules (`src/`):** `src/layer3_feature_governance.py`, `src/layer3_model2_pd.py`, `src/layer3_reject_inference.py`, `src/layer3_blending_calibration.py`, `src/layer3_fairness_audit.py` + hoàn thiện & hợp nhất notebook Chế độ A (`notebooks/`).
- **Artifacts bàn giao:**
  - `models/pd_champion.joblib`
  - `models/mlp_challenger.pt`
  - `models/calibrator.joblib`
  - `data/processed/nfcs_scored_shap.parquet`
- **Biểu đồ & báo cáo kiểm định (`outputs/`):**
  - `outputs/layer3_fairness_audit_dir.png`
  - Biểu đồ đối sánh 4 mô hình (ROC/KS/Calibration/Reliability), Reject Inference Lift, Blending Anti-Domination & Global/Local SHAP.

#### Checklist Nghiệm Thu (Minh Thiện)
- [ ] `0` biến leakage & `0` biến bảo vệ ECOA trong tập train PD; mọi Imputer/Scaler/WoE/Calibrator chỉ `.fit()` trên Train/Val.
- [ ] Hoàn tất đủ 4 mô hình (LR WoE `VIF < 5`, LightGBM & XGBoost đơn điệu, Tabular MLP `< 60s` CPU) với OOT 2024 & OOR West (có/không `wgt_n2`), `Gap < 0,03`.
- [ ] Hoàn tất 3 kỹ thuật Reject Inference trên CFPB (Parceling, Fuzzy, IPW trên TTD Test `finalwt`).
- [ ] Chứng minh Lift Gini Blending & chặn overconfident kéo vượt ngưỡng; đạt `ECE < 0,02`; pass Unit-test PDO + TreeSHAP xuất đủ 7 trường `Layer3_Output`.
- [ ] Hoàn tất Kiểm toán Fair Lending độc lập trên NFCS 2024 thật (`DIR ≥ 0,80`, `TPR/FPR`, Subgroup Gini trên 5 biến ECOA) và ghi rõ phạm vi chỉ áp dụng cho Model 2.

---

### 2.3. Đức Anh — Tầng 4 & Kiểm Thử Tích Hợp Phần Mềm (Chế Độ B — Phương Án B)

**Mục tiêu cốt lõi:** Xây dựng **Rule Engine Trực Giao** (`Model 1 = +0đ`, thứ tự xung đột `Cổng 0 > Cổng 1 > Cổng 2`), tối ưu Expected Loss (USD) & Pricing 4 hạng, ánh xạ 100% ECOA Reg B Reason Codes cho cả 2 mô hình, và thực thi trọn vẹn **Notebook Kiểm thử Tích hợp riêng (Phương án B)** trả lời 3 câu hỏi cốt lõi của Hội đồng.

#### Phần việc theo từng Phần (Tầng 4 & QA Phương án B)
- **Phần 4.1 — Tối ưu Cut-Off Theo Expected Loss (USD) & Ma trận US Risk-Based Pricing:**
  - Mô phỏng danh mục tín dụng tiêu dùng Mỹ với `EL = PD × LGD × EAD` (`EAD = $2,500`, `LGD = 60%`, chi phí vốn & vận hành `7%/năm`), quét ngưỡng trên Validation để tối ưu lợi nhuận ròng kỳ vọng và kiểm chứng Bad Rate thực tế giảm đơn điệu qua 4 hạng trên Hold-out Test NFCS 2024:
    - `TIER_A_PRIME`: `750–850` (`PD ≤ 2,9%`) → `$5,000 @ 12,9% APR` (`AUTO_APPROVE`)
    - `TIER_B_NEAR_PRIME`: `650–749` (`PD ≤ 11,1%`) → `$2,500 @ 18,9% APR` (`AUTO_APPROVE`)
    - `TIER_C_GRAY_PILOT`: `550–649` (`11,1% < PD ≤ 33,3%`) → `$750 @ 24,9% APR` (`GRAY_ZONE`)
    - `TIER_D_REJECT`: `300–549` (`PD > 33,3%`) → `$0` (`AUTO_REJECT`)
- **Phần 4.2 — Rule Engine Trực Giao (`Model 1 = +0đ`), ECOA Reg B & Audit Trail SR 11-7:**
  - Cài đặt chính xác thứ tự ưu tiên xung đột **`Cổng 0 (FALLBACK, paradata_loss_rate > 30%) > Cổng 1 (FRAUD_BLOCK, fraud_flag == True) > Cổng 2 (Credit Decision thuần Model 2)`**. Bỏ hoàn toàn `Δ(F_CSN)` và chốt `F_CSN < -1,5`; chốt ngưỡng cắt chính trên điểm PDO nguyên `score_low = 550` / `score_high = 650` (+ cờ `disagreement_flag` nội bộ M2 đẩy `GRAY_ZONE`).
  - Ánh xạ 100% Adverse Action Reason Codes cho cả 2 mô hình:
    - **Model 2 (`AUTO_REJECT` / `GRAY_ZONE`):** Ánh xạ Top-3 SHAP dương sang 16 mã ECOA Reg B (`RC-01..RC-16`).
    - **Model 1 (`FRAUD_BLOCK` / `FALLBACK`):** Ánh xạ trực tiếp bộ mã `FR-01..FR-04` và `FB-01`.
  - Áp dụng **Retake Cooldown `90–180 ngày`** cho phiên nộp hoàn chỉnh và **miễn trừ** cho trạng thái `FALLBACK`.
  - Đóng gói đầu ra chuẩn 6 trường `Layer4_Decision` (`decision`, `limit_tier`, `pricing_apr`, `reason_codes`, `expected_loss`, `audit_id`) kèm **Audit Trail SR 11-7** đủ 100% trường (`audit_id, seed, test_version, model_version, baseline_version, credit_score, pd_calibrated, decision, reason_codes`).
- **Phần 4.3 — Notebook Kiểm Thử Tích Hợp Riêng (Chế Độ B — Phương Án B):**
  - Xây dựng notebook tách biệt `notebooks/01_us_layer4_integration_qa.ipynb` và lưu tập dữ liệu kiểm thử tách biệt `data/processed/synthetic_l4_test.parquet` (bắt buộc gắn cột `is_synthetic = 1`).
  - **Trả lời Câu 1 (Logic đúng mọi nhánh & biên?):**
    - Kiểm thử **6 Personas đại diện** (đủ 5 trạng thái + **P6 False-Positive Guard** trùng Wi-Fi `IPC > 1` nhưng hành vi sạch vẫn `AUTO_APPROVE`) và **Decision Table 15–30 ca biên** viết sẵn kỳ vọng: biên PDO `549/550/551` & `649/650/651` (`pd_low/pd_high ± ε`), biên Cổng 0 (`29,9% / 30% / 30,1%`), biên Cổng 1 (`AE MSE == P95`, chỉ 1 tín hiệu mềm không block), và xung đột cổng (mất `> 30%` + dính Rule fraud → Cổng 0 thắng trả `FALLBACK`).
    - Sinh **1.000–2.000 hồ sơ ghép ngẫu nhiên phân tầng** theo ô `(Trạng thái M1: Sạch/Fraud/Lag) × (Vùng PD: Duyệt/Xám/Từ chối)` dưới giả định độc lập (**KHÔNG dùng Caliper/Quantile ép tương quan `r`**): `90% Clean + 10% Adversarial` gồm Lag mô phỏng (che ngẫu nhiên `10–100%` cột `*_E`, lưu tỷ lệ che) và Fraud trộn 2 nguồn (cờ tự nhiên từ Test IPIP + hồ sơ cố ý tạo speeding/straight-lining, ghi nhãn rõ từng loại).
    - Xuất **Bảng độ phủ nhánh** chứng minh mọi rule/nhánh có `count > 0` (**tuyệt đối không trình bày là "tỷ lệ duyệt" hệ thống**).
  - **Trả lời Câu 2 (Model 1 có thực sự không làm méo điểm Model 2 không?):**
    - Thực hiện **Metamorphic / Property-based Testing** trên toàn bộ 1.000–2.000 hồ sơ: thay đổi đầu ra M1 (sạch / fraud / lag) trong khi giữ nguyên đầu vào M2 → xuất bảng kết quả **`0 vi phạm / N hồ sơ`** (`pd_calibrated` và `credit_score` bất biến 100%; khi M1 không chặn thì `decision` chỉ phụ thuộc `score/PD` & `disagreement_flag` của M2).
  - **Trả lời Câu 3 (Hệ thống có đạt SLA & thành phần nào là nút cổ chai?):**
    - Thực thi **Latency Protocol**: có giai đoạn `Warm-up` + báo cáo tách riêng `Cold Start`; đo tách **5 thành phần** (`Model 1`, `Model 2`, `TreeSHAP / Reason Codes`, `Rule Engine`, `I/O + ghi log`); chạy lặp nhiều vòng với tổng **`≥ 10.000` lượt** báo cáo `P50 / P95 / P99` kèm khoảng dao động giữa các vòng; ghi rõ cấu hình máy, chế độ chạy (tuần tự & đồng thời nhiều request), cố định `SEED` & phiên bản mô hình; xác nhận `100%` Audit Log đủ trường.
  - **Mục Hạn chế (Limitations) bắt buộc:** Ghi rõ không có `user_id` nối giữa US IPIP và FINRA NFCS nên không đánh giá được hiệu quả (Gini/KS, Profit Lift) hay Fairness của toàn hệ thống tích hợp.

#### Deliverables & Module phụ trách (Đức Anh)
- **Code modules (`src/`):** `src/layer4_expected_loss.py`, `src/layer4_rule_engine.py`, `src/layer4_reason_codes.py`, `src/layer4_qa_harness.py`.
- **Notebook & Artifacts bàn giao:**
  - `notebooks/01_us_layer4_integration_qa.ipynb` (Chế độ B riêng)
  - `data/processed/synthetic_l4_test.parquet` (mọi dòng có `is_synthetic = 1`)
- **Bảng & Biểu đồ kiểm thử (`outputs/`):**
  - Bảng kết quả 6 Personas + Decision Table 15–30 ca biên (`100% pass`)
  - Bảng độ phủ nhánh (Branch Coverage) & Bảng Metamorphic Testing (`0 vi phạm / N hồ sơ`)
  - Biểu đồ Latency Breakdown 5 thành phần (`Cold Start` + `≥ 10.000` lượt P50/P95/P99) & báo cáo Audit Trail 100%.

#### Checklist Nghiệm Thu (Đức Anh)
- [ ] Hoàn tất tối ưu Expected Loss (USD) & kiểm chứng Bad Rate giảm đơn điệu qua 4 hạng điểm trên Hold-out NFCS 2024.
- [ ] Rule Engine đảm bảo `Cổng 0 > Cổng 1 > Cổng 2`, `Model 1 = +0đ` (bỏ `Δ(F_CSN)` & `F_CSN < -1,5`), xuất đủ 6 trường `Layer4_Decision` & 100% ECOA Reg B Codes (`RC-01..RC-16`, `FR-01..FR-04`, `FB-01`).
- [ ] Pass 100% 6 Personas (gồm P6 False-Positive Guard) + 15–30 ca biên; Bảng độ phủ không nhánh nào bằng 0 (không gọi là "tỷ lệ duyệt").
- [ ] Bảng Metamorphic Test đạt **`0 vi phạm / N hồ sơ`** trên 1.000–2.000 hồ sơ ghép phân tầng độc lập (không Caliper/Quantile).
- [ ] Hoàn tất Latency Protocol `≥ 10.000` lượt (Cold Start + 5 thành phần + cấu hình máy + tuần tự/đồng thời) & `100%` Audit Log đủ trường.
- [ ] Tuyệt đối **không** báo cáo Gini/KS, Profit Lift hay Fairness chung trên bộ giả lập; ghi đầy đủ mục Hạn chế (Limitations).

---

## 3. Hợp Đồng Giao Tiếp & Điểm Bàn Giao Giữa 3 Thành Viên

Để 3 thành viên làm việc độc lập mà tích hợp khớp 100% tại Tầng 4, mọi đầu ra phải tuân thủ đúng 3 hợp đồng dữ liệu dưới đây:

| Hợp đồng | Người xuất → Người nhận | File / Artifact bàn giao | Trường dữ liệu bắt buộc | Quy tắc bất biến |
|---|---|---|---|---|
| **`Layer1_2_Output`** | **Huy Hoàng** → **Đức Anh** | `models/baseline_stats.json`<br/>`models/anti_fraud_isoforest.joblib`<br/>`models/anti_fraud_autoencoder.pt`<br/>`data/processed/ipip_oot_scored.parquet` | `session_id`, `test_version`, `consent_ts`, `paradata_loss_rate`, `has_sensor_flag`, `isoforest_score`, `ae_anomaly_score`, `fraud_flag`, `fraud_reasons` (`FB-01`, `FR-01..FR-04`), `factor_scores` (chỉ giám sát PSI) | `Model 1 = +0đ` (chỉ gác Cổng 0/1); AE tự impute cục bộ `≤ 30% *_E` bằng median tập Train |
| **`Layer3_Output`** | **Minh Thiện** → **Đức Anh** | `models/pd_champion.joblib`<br/>`models/mlp_challenger.pt`<br/>`models/calibrator.joblib`<br/>`data/processed/nfcs_scored_shap.parquet` | `applicant_id`, `model_version`, `segment` (`no_file`/`thin_file`), `pd_raw`, `pd_calibrated`, `credit_score` (PDO `300–850`), `shap_top_drivers` (Top-5), `disagreement_flag` | Single Source of Truth trên điểm PDO: `score_low=550` (`pd_high≈33,33%`), `score_high=650` (`pd_low≈11,11%`) |
| **`Layer4_Decision`** | **Đức Anh** → Báo cáo & Audit | `notebooks/01_us_layer4_integration_qa.ipynb`<br/>`data/processed/synthetic_l4_test.parquet` | `decision`, `limit_tier`, `pricing_apr`, `reason_codes` (M1 hoặc M2), `expected_loss` (USD), `audit_id` + Audit Trail đủ trường & `is_synthetic = 1` | `Cổng 0 > Cổng 1 > Cổng 2`; `0 vi phạm` bất biến trực giao; không báo cáo Gini/Fairness trên bộ giả lập |

---

## 4. Lộ Trình Triển Khai Song Song (4 Giai Đoạn) & Quy Ước Git

### Lộ trình 4 Giai đoạn (Không chờ đợi chéo)
1. **Giai đoạn 1 — Khởi tạo & Chốt Hợp đồng (Cả 3 thành viên):**
   - Thống nhất schema JSON/Parquet cho `Layer1_2_Output`, `Layer3_Output`, `Layer4_Decision` và cấu trúc thư mục `src/`.
   - **Đức Anh** không cần chờ Model 1 & Model 2 huấn luyện xong: dùng dữ liệu mock theo đúng schema hợp đồng để xây trước Rule Engine (`Cổng 0 > 1 > 2`), bộ ánh xạ Reason Codes (`RC-*`, `FR-*`, `FB-01`) và viết sẵn bảng kỳ vọng 6 Personas + 15–30 ca biên.
2. **Giai đoạn 2 — Huấn luyện & Kiểm định Độc lập Chế độ A (Song song):**
   - **Huy Hoàng** hoàn thiện Tầng 0–2 trên US IPIP (`2016–2017 → 2018 OOT`) và xuất bộ artifacts Model 1.
   - **Minh Thiện** hoàn thiện Tầng 3 trên FINRA NFCS (`2018/2021 → 2024` & OOR West) + CFPB 2016 (Reject Inference), xuất bộ artifacts Model 2 và báo cáo Fair Lending độc lập.
   - **Đức Anh** hoàn thiện mô phỏng Expected Loss (USD) trên Validation/Hold-out NFCS 2024 và hoàn tất unit-test Rule Engine.
3. **Giai đoạn 3 — Tích hợp & Kiểm thử Chế độ B (Phương án B):**
   - **Huy Hoàng** & **Minh Thiện** đóng băng artifacts Model 1 & Model 2 (ghi rõ `model_version`, `baseline_version`, `SEED`) và ghép trọn bộ notebook Chế độ A.
   - **Đức Anh** nạp artifacts thật vào `notebooks/01_us_layer4_integration_qa.ipynb`, chạy đầy đủ 6 Personas + 15–30 ca biên + 1.000–2.000 hồ sơ ghép phân tầng độc lập + Metamorphic Testing (`0 vi phạm / N`) + Latency Protocol `≥ 10.000` lượt + Audit Trail 100%.
4. **Giai đoạn 4 — Review Chéo & Hoàn thiện Bảo vệ:**
   - Cả 3 thành viên rà soát chéo theo Checklist nghiệm thu từng tầng (đặc biệt: không rò rỉ dữ liệu, không nhầm chiều PDO/PD, không báo cáo metric bị cấm trên tập giả lập).
   - **Minh Thiện** hợp nhất kết quả Chế độ A & Chế độ B, cập nhật biểu đồ và hoàn thiện slide/báo cáo bảo vệ cuối cùng.

### Quy ước Git & Làm việc nhóm
- **Nhánh phát triển riêng cho từng thành viên:**
  - Huy Hoàng: `feat/hoang-layers-0-2`
  - Minh Thiện: `feat/thien-layer-3-pd-fairness`
  - Đức Anh: `feat/anh-layer-4-qa`
- **Quy tắc Pull Request:** Mọi PR merge vào `main` đều cần ít nhất 1 thành viên khác kiểm tra theo Checklist nghiệm thu tương ứng (Huy Hoàng ↔ Minh Thiện cho Chế độ A; Minh Thiện ↔ Đức Anh cho hợp đồng & Chế độ B).
- **Bảo vệ dữ liệu thô:** Tuyệt đối không commit file CSV trong `data/raw/` (đã cấu hình trong `.gitignore`); chỉ commit mã nguồn `src/`, `notebooks/`, cấu hình `models/baseline_stats.json`, tài liệu `docs/` và biểu đồ kiểm định `outputs/`.
