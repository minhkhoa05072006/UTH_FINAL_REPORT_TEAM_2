# Báo cáo Cuối kỳ Môn học Machine Learning (LaTeX) — Team 2

* **Trường:** Trường Đại học Giao thông Vận tải TP. Hồ Chí Minh (UTH) — Khoa Công nghệ Thông tin
* **Học phần:** Machine Learning — Mã lớp học phần: `012012710405`
* **Giảng viên hướng dẫn:** Ph.D. Nguyen Thi Khanh Tien
* **Nhóm thực hiện:** Team 2 (7 thành viên — chỉ cần bổ sung MSSV của Ngô Tấn Khang trong `chapters/00_frontmatter.tex`)

### Kho Mã nguồn GitHub của 3 Bài Thực hành
* **Lab 1 (SMS Spam Classification):** https://github.com/nguyenhuy1232006-collab/sms-spam-classification (`git clone https://github.com/nguyenhuy1232006-collab/sms-spam-classification.git`)
* **Lab 2 (Customer Shopping Behavior):** https://github.com/nguyenhuy1232006-collab/customer-shopping-behavior (`git clone https://github.com/nguyenhuy1232006-collab/customer-shopping-behavior.git`)
* **Lab 3 (Customer Segmentation):** https://github.com/nguyenhuy1232006-collab/customer-segmentation-lab3 (`git clone https://github.com/nguyenhuy1232006-collab/customer-segmentation-lab3.git`)

---

## 1. Cấu trúc Thư mục Dự án

```text
UTH_FINAL_REPORT_TEAM_2/
├── main.tex                         # Tệp LaTeX gốc điều phối preamble và toàn bộ các chương
├── README.md                        # Hướng dẫn cấu trúc báo cáo và biên dịch PDF
├── .gitignore                       # Bỏ qua các tệp tạm sinh ra khi biên dịch LaTeX
├── chapters/
│   ├── 00_frontmatter.tex           # Trang bìa chuẩn UTH, danh sách Team 2, Lời cảm ơn, Mục lục, Danh mục hình & bảng
│   ├── 01_executive_summary.tex     # Tổng quan báo cáo, kiến trúc pipeline chung & bảng tổng hợp 3 Lab
│   ├── 02_lab01_sms_spam.tex        # Chương 1: Lab 1 — Phân loại SMS Spam (TF-IDF, NB/LR/Linear SVM từ đầu)
│   ├── 03_lab02_shopping.tex        # Chương 2: Lab 2 — Hồi quy Hành vi Mua sắm (LR/DT/RF/GB từ đầu)
│   ├── 04_lab03_segmentation.tex    # Chương 3: Lab 3 — Phân cụm Khách hàng (Hierarchical/DBSCAN/K-Medoids từ đầu)
│   ├── 05_conclusion.tex            # Tổng kết chung, bài học kinh nghiệm & hướng phát triển
│   └── 06_references.tex            # Tài liệu tham khảo chuẩn học thuật
└── figures/
    ├── lab01/                       # 4 biểu đồ PNG từ SMS_SPAM/reports/
    ├── lab02/                       # 4 biểu đồ PNG từ customer_shopping_behavior/reports/ & notebooks/reports/
    └── lab03/                       # 5 biểu đồ PNG từ customer_segmentation/reports/
```

---

## 2. Hướng dẫn Biên dịch PDF

Dự án hỗ trợ tiếng Việt UTF-8 đầy đủ trên cả **`pdflatex`** (khuyến nghị, chạy mượt mặc định trên Overleaf, TeX Live và MiKTeX) lẫn **`xelatex`** / **`lualatex`**.

### Cách 1: Biên dịch trên máy cá nhân với `pdflatex` (Khuyến nghị)
Chạy 2 lần liên tiếp để LaTeX cập nhật đầy đủ Mục lục, Danh mục hình/bảng và số trang `LastPage`:

```bash
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

### Cách 2: Biên dịch bằng `xelatex` (Unicode font trực tiếp)

```bash
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```

### Cách 3: Biên dịch bằng `latexmk` (Tự động chạy đủ số lượt)

```bash
latexmk -pdf main.tex
```

### Cách 4: Biên dịch trực tuyến trên Overleaf
1. Nén toàn bộ thư mục `UTH_FINAL_REPORT_TEAM_2` thành tệp `.zip`.
2. Trên [Overleaf](https://www.overleaf.com/), chọn **New Project → Upload Project** và tải tệp `.zip` lên.
3. Trong mục **Menu → Compiler**, giữ mặc định **`pdfLaTeX`** (hoặc chọn **`XeLaTeX`**) và nhấn **Recompile**.

---

## 3. Lưu ý Trước khi Nộp Báo cáo
Mở tệp `chapters/00_frontmatter.tex` và điền bổ sung MSSV cho thành viên **Ngô Tấn Khang** tại vị trí `[Đang cập nhật]` trước khi xuất bản PDF nộp bài.
