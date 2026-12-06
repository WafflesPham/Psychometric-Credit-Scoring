# Psychometric Credit Scoring

Dự án xây dựng mô hình chấm điểm tín dụng dựa trên dữ liệu tâm lý học (psychometrics).

## Tài liệu tham khảo trong repo

- `Psychometric_Credit_Scoring_5_Layers.pdf` — Kiến trúc 5 lớp của hệ thống Psychometric Credit Scoring.
- `NFCS 2024 State Data File Info 250623.pdf` — Mô tả cấu trúc file dữ liệu NFCS 2024.
- `NFCS-2024-State-by-State-Methodology.pdf` — Phương pháp khảo sát NFCS 2024.
- `NFCS-2024-State-by-State-Questionnaire.pdf` — Bộ câu hỏi khảo sát NFCS 2024.

## Dữ liệu thô (không lưu trên Git)

Các file dữ liệu lớn đã được bỏ qua trong `.gitignore` (vì vượt hoặc gần giới hạn 100 MB của GitHub):

- `raw/`
- `IPIP-FFM-data-8Nov2018.zip` (~151 MB)
- `2024-SxS-Data-and-Data-Info.zip` (~6.8 MB)

Các thành viên cần chia sẻ riêng bộ dữ liệu này (qua Google Drive hoặc OneDrive) và đặt trực tiếp vào thư mục gốc của repo (hoặc giải nén vào `raw/`) trước khi chạy code.

## Quy trình làm việc với Git

1. Clone repo về máy:
   ```bash
   git clone <URL-repo-GitHub>
   cd psychometrics
   ```
2. Trước khi bắt đầu làm việc, kéo code mới nhất từ `main`:
   ```bash
   git pull origin main
   ```
3. Tạo nhánh riêng cho tính năng hoặc thí nghiệm mới:
   ```bash
   git checkout -b feature/<ten-tinh-nang>
   ```
4. Lưu thay đổi và đẩy nhánh lên GitHub:
   ```bash
   git add .
   git commit -m "Mô tả ngắn gọn thay đổi"
   git push -u origin feature/<ten-tinh-nang>
   ```
5. Tạo **Pull Request (PR)** trên GitHub để review và merge vào `main`.
