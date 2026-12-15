<div align="center">

# Psychometric Credit Scoring — Phiên Bản Khách Hàng Mỹ (US Consumer Edition)

**Kiến trúc 5 Tầng Trực Giao • 100% Quần Thể Mỹ (Zero Domain Shift) • ECOA / Reg B, CCPA / GLBA & Fed SR 11-7**

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>&nbsp;
  <a href="./README.md">🇬🇧 English</a> &nbsp;|&nbsp;
  <a href="./README.vi.md"><strong>🇻🇳 Tiếng Việt (Đang xem)</strong></a>
</p>

</div>

---

## Tổng Quan Đề Tài

Hệ thống chấm điểm rủi ro tín dụng đầu–cuối thiết kế chuyên biệt cho phân khúc **Credit Invisibles / Thin-file tại Hoa Kỳ (~45 triệu người trưởng thành Mỹ)**, đạt **đồng bộ 100% quần thể Mỹ (Zero Cross-Country Domain Shift)** trên cả 3 nguồn dữ liệu thực tế độc lập (không nối `user_id`):

| Bộ dữ liệu Mỹ | Quy mô & Vai trò | Biến sử dụng & Nhãn mục tiêu | Chiến lược Kiểm định (Chế độ A) |
|---|---|---|---|
| **1. US IPIP Big Five + Paradata** (`country == 'US'`) | ~546.000 hồ sơ Mỹ<br/>(Tầng 0–2, **Model 1**) | 50 câu Big Five (đảo `6 - x`), 50 cột Paradata mili-giây (`*_E`), `testelapse`, `screenw/h`, `IPC`. Không có nhãn vỡ nợ & nhân khẩu học. | OOT theo thời gian (`dateload`): **US 2016–2017 (Train/Val) → US 2018 (OOT Test)** |
| **2. FINRA NFCS** (`2018 / 2021 / 2024`, 51 bang Mỹ) | ~25,5k–27,1k / sóng<br/>(Tầng 3, **Model 2**) | Target `G38 == 1` (~20%), 7 câu Số học Mỹ, tâm lý tài chính `J1..J43`, Blending Alt-Fin/App (`B31, B42, B43`). Tách riêng 5 biến bảo vệ ECOA. | **OOT 2018/2021 → 2024 & Rich-Wave 2024** + Out-of-Region West (`CENSUSREG == 4`) + **Kiểm toán Fair Lending độc lập** |
| **3. CFPB NFWBS 2016** (Khảo sát liên bang) | 6.394 hồ sơ Mỹ<br/>(**Reject Inference**) | Target `COLLECT == 1` (13,7%), cờ từ chối `REJECTED_1\|2 == 1` (1.032 hồ sơ), `PROPPLAN`, `DISCOUNT`. | Stratified 75/25 Through-the-Door (TTD) Test đối chứng Parceling, Fuzzy Augmentation & IPW (`finalwt`) |

Khung pháp lý & quản trị mô hình áp dụng: **ECOA / Regulation B**, **FCRA**, **CCPA / CPRA**, **GLBA**, **ADA WCAG 2.1 AA**, và **Fed SR 11-7**.

---

## Sơ Đồ Kiến Trúc Hệ Thống

### 1. Kiến Trúc Tổng Thể 5 Tầng Trực Giao (`Model 1 = +0đ`)
[![Sơ đồ 1: Kiến trúc 5 Tầng Trực Giao (Bản Mỹ)](./docs/architecture/diagram_1_us_5layer_workflow.png)](./docs/architecture/diagram_1_us_5layer_workflow.png)
> Bản vector & mã nguồn chỉnh sửa được: [SVG](./docs/architecture/diagram_1_us_5layer_workflow.svg) · [Mermaid `.mmd`](./docs/architecture/diagram_1_us_5layer_workflow.mmd)

### 2. Chế Độ A (Đánh Giá Độc Lập) → Chế Độ B (Kiểm Thử Tích Hợp Tầng 4 Phương Án B)
[![Sơ đồ 2: Chế độ A độc lập sang Chế độ B Phương án B](./docs/architecture/diagram_2_us_split_and_test_merge.png)](./docs/architecture/diagram_2_us_split_and_test_merge.png)
> Bản vector & mã nguồn chỉnh sửa được: [SVG](./docs/architecture/diagram_2_us_split_and_test_merge.svg) · [Mermaid `.mmd`](./docs/architecture/diagram_2_us_split_and_test_merge.mmd)

---

## Nguyên Tắc Kiến Trúc Cốt Lõi (Đã Thống Nhất Với Giảng Viên)

1. **Chế Độ A — Huấn Luyện & Đánh Giá Khoa Học Độc Lập 100%:**
   - Model 1 (US IPIP) và Model 2 (FINRA NFCS + CFPB) được huấn luyện và đánh giá hoàn toàn độc lập trên nguồn dữ liệu thật riêng biệt, không nối `user_id`.
   - **Kiểm toán Công bằng (Fair Lending) Độc Lập:** `Four-Fifths Rule (DIR ≥ 0,80)` & `Equal Opportunity (TPR/FPR)` trên 5 nhóm bảo vệ ECOA (`A3Ar_w`, `A50A`, `A4A_new_w`, `A5_2015`, `A8_2021`) **chỉ thực hiện trên Model 2 (tập thật NFCS 2024)** — tuyệt đối không chạy trên bộ giả lập Tầng 4.

2. **Rule Engine Tầng 4 Trực Giao Bất Đối Xứng (`Model 1 = +0đ`):**
   - **Thứ tự ưu tiên khi xung đột cổng:** `Cổng 0 (FALLBACK, paradata_loss_rate > 30%)` **>** `Cổng 1 (FRAUD_BLOCK, fraud_flag == True)` **>** `Cổng 2 (Credit Decision)`.
   - **Không làm méo điểm Model 2:** Model 1 chỉ gác Cổng 0 (Fallback mạng lag) & Cổng 1 (Anti-Fraud), bỏ hoàn toàn cộng/trừ `Δ(F_CSN)` và chốt `F_CSN < -1,5`; giữ nguyên 100% `credit_score` và `pd_calibrated`.
   - **Xử lý khuyết cục bộ cho Tabular Autoencoder:** Khi mất `≤ 30%` cột `*_E`, impute bằng median tập Train lưu trong `models/baseline_stats.json` + gắn cờ thiếu; mất `> 30%` định tuyến thẳng Cổng 0 `FALLBACK`.
   - **Hệ ngưỡng chính nhất quán (Thang PDO `300–850`, `Base=600 @ Odds 4:1 [PD=20%], PDO=50`):**
     - `score ≥ score_high (650)` *(tương đương `PD ≤ pd_low ≈ 11,11%`)* → `AUTO_APPROVE` (`Prime $5,000 @ 12,9% APR` · `Near-Prime $2,500 @ 18,9% APR`)
     - `score_low (550) ≤ score < score_high (650)` *(tương đương `11,11% < PD ≤ pd_high ≈ 33,33%`)* → `GRAY_ZONE` (`$750 Pilot` / Thẩm định bổ sung + Top-3 SHAP; hoặc bất đồng nội bộ Blending của Model 2)
     - `score < score_low (550)` *(tương đương `PD > pd_high ≈ 33,33%`)* → `AUTO_REJECT` (`$0` + Top-3 ECOA Reg B Reason Codes + khóa thi lại 90–180 ngày)
   - **Minh bạch ECOA / Reg B cho cả 2 mô hình:** Bộ mã lý do riêng cho Model 2 (`RC-01..RC-16` từ TreeSHAP) và Model 1 (`FR-01..FR-04` cho `FRAUD_BLOCK`, `FB-01` cho `FALLBACK`).

3. **Chế Độ B — Kiểm Thử Tích Hợp Phần Mềm Tầng 4 Theo Phương Án B (Notebook Riêng, `is_synthetic = 1`):**
   - Chỉ phục vụ kiểm thử luồng tích hợp phần mềm — **không** báo cáo lại Gini/KS, Profit Lift, Fairness chung và **không** trình bày tỷ lệ 5 trạng thái như "tỷ lệ duyệt" của hệ thống.
   - Kết hợp **6 Personas (gồm cả False-Positive Guard chống chặn oan khi trùng Wi-Fi `IPC > 1`) + Decision Table 15–30 ca biên** với **1.000–2.000 hồ sơ ghép ngẫu nhiên có phân tầng** (`Trạng thái M1 × Vùng PD`, giả định độc lập, không ép tương quan Caliper/Quantile; `90% Clean + 10% Adversarial` gồm Lag mô phỏng che `10–100% *_E` và Fraud trộn cờ tự nhiên + hồ sơ cố ý tạo).
   - Trả lời trọn vẹn 3 câu hỏi Hội đồng:
     1. **Logic có đúng mọi nhánh & biên không?** 100% pass 6 Personas + 15–30 ca biên + Bảng độ phủ nhánh (`count > 0` mọi nhánh/rule).
     2. **Model 1 có thực sự không làm méo điểm Model 2 không?** Kiểm thử bất biến (Metamorphic / Property-based Testing): `0 vi phạm / N hồ sơ` khi thay đổi trạng thái M1 và giữ nguyên đầu vào M2.
     3. **Hệ thống có đạt SLA & thành phần nào chậm nhất?** Giao thức Latency có `Warm-up` + báo cáo riêng `Cold Start`, đo tách 5 thành phần (`Model 1`, `Model 2`, `TreeSHAP`, `Rule Engine`, `I/O + Log`), lặp `≥ 10.000` lượt nhiều vòng (khoảng dao động P50/P95/P99), ghi rõ cấu hình máy & chế độ chạy tuần tự/đồng thời, và kiểm chứng `100%` Audit Log đủ trường.

4. **Mục Hạn Chế (Limitations) Bắt Buộc Ghi Thẳng:**
   - Vì không có khóa nối `user_id` giữa US IPIP và FINRA NFCS, đề tài **chỉ đánh giá hiệu quả và tính công bằng độc lập cho từng mô hình**, **không đánh giá được hiệu quả và tính công bằng của toàn hệ thống tích hợp** (ví dụ: không đo được tỷ lệ `FRAUD_BLOCK` theo nhóm được bảo vệ vì IPIP không có biến nhân khẩu học).

---

## Cấu Trúc Thư Mục Dự Án (Chuẩn Phẳng 100% Bản Mỹ)

```text
psychometrics/
├── data/
│   ├── raw/                                               # Dữ liệu thô bản Mỹ (git-ignored)
│   │   ├── layer_1_2_paradata/
│   │   │   └── ipip_big_five_paradata.csv                 # IPIP-FFM Big Five (TSV; lọc country=='US' ~546k)
│   │   └── layer_3_4_credit_risk/
│   │       ├── nfcs_2018_state_data.csv                   # FINRA NFCS 2018 (27.091 dòng)
│   │       ├── nfcs_2021_state_data.csv                   # FINRA NFCS 2021 (27.118 dòng)
│   │       ├── nfcs_2024_state_data.csv                   # FINRA NFCS 2024 (25.539 dòng, 51 bang Mỹ)
│   │       └── cfpb_2016_financial_wellbeing.csv          # CFPB NFWBS 2016 (6.394 dòng, Reject Inference)
│   └── processed/                                         # Dữ liệu đã xử lý & synthetic_l4_test.parquet
├── docs/
│   ├── codebooks/                                         # Bộ tài liệu codebook gốc IPIP & FINRA NFCS 2018/2021/2024
│   ├── architecture/                                      # PDF Kiến trúc 5 Tầng & Sơ đồ (PNG/SVG/MMD)
│   │   ├── psychometric_credit_scoring_5_layers_us.pdf
│   │   ├── diagram_1_us_5layer_workflow.{png,svg,mmd}
│   │   └── diagram_2_us_split_and_test_merge.{png,svg,mmd}
│   ├── action_plans/                                      # Action Plans Tầng 0–4 (PDF bản Mỹ)
│   │   └── layer_{0..4}_action_plan_us.pdf
│   ├── reports/                                           # Báo cáo kỹ thuật tổng hợp 8 trang (PDF)
│   │   └── bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf
│   ├── team_assignment.md                                 # Phân công chi tiết 3 thành viên (Tiếng Anh)
│   └── team_assignment.vi.md                              # Phân công chi tiết 3 thành viên (Tiếng Việt)
├── models/                                                # Mô hình đã huấn luyện & baseline_stats.json
├── notebooks/                                             # Notebooks bản Mỹ (đường dẫn phẳng)
│   ├── 00_us_end_to_end_layers_0_4_baseline.ipynb         # Bản baseline cũ (chờ refactor Tầng 4 Phương án B)
│   └── 00b_us_end_to_end_layers_0_4_with_4_merge_rules.ipynb # Bản 4-rule cũ (chờ refactor Tầng 4 Phương án B)
├── outputs/                                               # Biểu đồ đánh giá, SHAP, PSI/CSI, Fairness Audit
├── src/                                                   # Các module Python dùng lại
├── .gitignore
├── README.md                                              # Tài liệu Tiếng Anh (Mặc định)
└── README.vi.md                                           # Tài liệu Tiếng Việt
```

### Truy Cập Nhanh Tài Liệu & Phân Công
- **Kiến trúc Hệ thống 5 Tầng (4 trang):** [psychometric_credit_scoring_5_layers_us.pdf](./docs/architecture/psychometric_credit_scoring_5_layers_us.pdf)
- **Báo cáo Kỹ thuật Tổng hợp (8 trang):** [bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf](./docs/reports/bao_cao_he_thong_psychometric_credit_scoring_5_tang_us.pdf)
- **Action Plans từng Tầng:** [Tầng 0](./docs/action_plans/layer_0_action_plan_us.pdf) · [Tầng 1](./docs/action_plans/layer_1_action_plan_us.pdf) · [Tầng 2](./docs/action_plans/layer_2_action_plan_us.pdf) · [Tầng 3](./docs/action_plans/layer_3_action_plan_us.pdf) · [Tầng 4](./docs/action_plans/layer_4_action_plan_us.pdf)
- **Phân công chi tiết 3 thành viên (Deliverables, Hợp đồng & Checklist):** [team_assignment.vi.md](./docs/team_assignment.vi.md) · [English](./docs/team_assignment.md)

---

## Nguồn Dữ Liệu & Liên Kết Tải Về

Các file CSV thô không đưa lên Git (xem `.gitignore`). Tải từng bộ dữ liệu bên dưới và đặt các file CSV đã giải nén vào đúng đường dẫn trong thư mục `data/raw/` ở máy cục bộ:

| Bộ dữ liệu | Cổng chính thức | Link tải trực tiếp / Mirror | Đường dẫn đích cục bộ |
|---|---|---|---|
| **1. US IPIP Big Five + Paradata** | [OpenPsychometrics Raw Data](https://openpsychometrics.org/_rawdata/) · [IPIP Item Key](https://ipip.ori.org/newBigFive5broadKey.htm) | [Tải trực tiếp ZIP (`IPIP-FFM-data-8Nov2018.zip`)](https://openpsychometrics.org/_rawdata/IPIP-FFM-data-8Nov2018.zip) *(giải nén `data-final.csv`)*<br/>Mirror: [Kaggle (`tunguz/big-five-personality-test`)](https://www.kaggle.com/datasets/tunguz/big-five-personality-test) | `data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv` |
| **2a. FINRA NFCS 2018** *(State-by-State)* | [FINRA NFCS Data & Downloads](https://finrafoundation.org/nfcs-data-and-downloads) | [Tải trực tiếp ZIP (`2018-SxS-Data-and-Data-Info.zip`)](https://finrafoundation.org/sites/finrafoundation/files/2018-SxS-Data-and-Data-Info.zip) *(giải nén CSV)* | `data/raw/layer_3_4_credit_risk/nfcs_2018_state_data.csv` |
| **2b. FINRA NFCS 2021** *(State-by-State)* | [FINRA NFCS Data & Downloads](https://finrafoundation.org/nfcs-data-and-downloads) | [Tải trực tiếp ZIP (`2021-SxS-Data-and-Data-Info.zip`)](https://finrafoundation.org/sites/finrafoundation/files/2021-SxS-Data-and-Data-Info.zip) *(giải nén CSV)* | `data/raw/layer_3_4_credit_risk/nfcs_2021_state_data.csv` |
| **2c. FINRA NFCS 2024** *(State-by-State)* | [FINRA NFCS Data & Downloads](https://finrafoundation.org/nfcs-data-and-downloads) | [Tải trực tiếp ZIP (`2024-SxS-Data-and-Data-Info.zip`)](https://finrafoundation.org/sites/finrafoundation/files/2025-07/2024-SxS-Data-and-Data-Info.zip) *(giải nén CSV)* | `data/raw/layer_3_4_credit_risk/nfcs_2024_state_data.csv` |
| **3. CFPB NFWBS 2016** *(Reject Inference)* | [CFPB Financial Well-Being Survey Data](https://www.consumerfinance.gov/data-research/financial-well-being-survey-data/) | Mirror: [Kaggle (`cfpb/financial-well-being-survey`)](https://www.kaggle.com/datasets/cfpb/financial-well-being-survey)<br/>CSV trực tiếp dự phòng: [Wayback Archive (`NFWBS_PUF_2016_data.csv`)](https://web.archive.org/web/20240122081115if_/https://files.consumerfinance.gov/f/documents/NFWBS_PUF_2016_data.csv) *(dùng nếu CDN của CFPB báo 404)* | `data/raw/layer_3_4_credit_risk/cfpb_2016_financial_wellbeing.csv` |

### Lưu Ý Nạp Dữ Liệu Thô

- **US IPIP Big Five (`data/raw/layer_1_2_paradata/ipip_big_five_paradata.csv`):** Phân tách bằng Tab — đọc với `pd.read_csv(..., sep="\t")`, lọc `country == 'US'` (~546k dòng) tại Tầng 0, tách OOT theo `dateload` (`2016–2017 Train/Val → 2018 OOT`).
- **FINRA NFCS (`nfcs_{2018,2021,2024}_state_data.csv`):** UTF-8 có BOM — đọc với `pd.read_csv(..., encoding="utf-8-sig")`. Nhãn `G38 == 1`, OOT `2018/2021 → 2024` & Out-of-Region `CENSUSREG == 4` (West).
- **CFPB (`cfpb_2016_financial_wellbeing.csv`):** CSV chuẩn (`encoding="utf-8"`). Nhãn `COLLECT == 1` kèm `REJECTED_1 | REJECTED_2 == 1` cho Reject Inference.

---

## Phân Công 3 Thành Viên & Bước Tiếp Theo

| Thành viên | Vai trò & Phạm vi phụ trách | Bộ dữ liệu & Đầu vào | Nhiệm vụ & Artifacts cốt lõi |
|---|---|---|---|
| **Huy Hoàng** | **Thành viên 1 — Tầng 0–2 (Model 1: Tâm lý học, SDK & Anti-Fraud)** | US IPIP Big Five + Paradata (`country == 'US'`, ~546k; OOT `2016–17 → 2018`) | Mini-Test 12 câu `en-US` (`US_MINI_V1.0_2026Q1`, ADA WCAG 2.1 AA, ECOA DIF); Cronbach's Alpha/KMO/EFA/IRT–CAT; `PIIVaultTokenizer` & `SDKEventIngestor` (5 chốt chống lag); `ParadataFeaturePipeline` (`baseline_stats.json`, Parity `< 10⁻⁵`, impute cục bộ `≤ 30% *_E` cho AE); Anti-Fraud 3 lớp (Rule + FP Guard `IPC > 1`, IsoForest, Tabular AE); Temporal PSI (`< 0,10`); `Layer1_2_Output` + mã `FB-01`, `FR-01..FR-04` (`Model 1 = +0đ`). |
| **Minh Thiện** *(Team Lead)* | **Thành viên 2 — Tầng 3 (Model 2: Dự báo PD, Scorecard & Fairness Độc Lập) + Điều phối chung** | FINRA NFCS (`2018/2021 → 2024` & OOR West) + CFPB 2016 (6.394 dòng) | Điều phối hợp đồng giao tiếp & Git; Anti-Leakage & tách 5 biến ECOA; WoE/IV, `VIF < 5`, Regional `CSI < 0,10`; 4 mô hình PD (LR WoE, Monotonic LGBM/XGB, PyTorch Tabular MLP, `Gap < 0,03`); Reject Inference (Parceling/Fuzzy/IPW trên TTD `finalwt`); Blending nội bộ M2 (Platt + Positive Meta-LR `w ≥ 0` + GeoMean + Disagreement `> 0,30`); Prior Odds + Calibration (`ECE < 0,02`), PDO `300–850`, Core TreeSHAP (`Layer3_Output` 7 trường) và **Kiểm toán Fair Lending độc lập (`DIR ≥ 0,80`, `TPR/FPR`) trên NFCS 2024 thật**. |
| **Đức Anh** | **Thành viên 3 — Tầng 4 & Kiểm Thử Tích Hợp (Chế độ B — Phương Án B)** | Tiêu thụ `Layer1_2_Output` (Huy Hoàng) + `Layer3_Output` (Minh Thiện) | Tối ưu Expected Loss (USD) & Pricing 4 hạng; Rule Engine Trực Giao (`Cổng 0 > Cổng 1 > Cổng 2`, `Model 1 = +0đ`, PDO `550/650`); 100% ECOA Reg B Reason Codes (`RC-01..RC-16`, `FR-01..FR-04`, `FB-01`) + Retake Cooldown; notebook QA riêng `notebooks/01_us_layer4_integration_qa.ipynb` & `synthetic_l4_test.parquet` (`is_synthetic = 1`): 6 Personas (gồm FP Guard) + 15–30 ca biên, 1.000–2.000 hồ sơ ghép phân tầng độc lập, Bảng độ phủ nhánh, Metamorphic (`0 vi phạm / N`), Latency `≥ 10.000` lượt (Cold Start + 5 phần) & 100% Audit Trail. |

> **Chi tiết đầy đủ theo từng tầng, hợp đồng bàn giao, lộ trình 4 giai đoạn & checklist nghiệm thu:** Xem tại [docs/team_assignment.vi.md](./docs/team_assignment.vi.md).
>
> **Lộ trình lập trình tiếp theo:** Refactor thư mục `notebooks/` thành 1 notebook Chế độ A (Tầng 0–2 của Huy Hoàng + Tầng 3 & Fairness độc lập của Minh Thiện) và 1 notebook Chế độ B riêng (`notebooks/01_us_layer4_integration_qa.ipynb` do Đức Anh phụ trách) thực thi trọn vẹn Phương án B đã thống nhất với giảng viên.
