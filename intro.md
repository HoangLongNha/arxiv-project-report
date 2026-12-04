# Đồ án Khoa học Dữ liệu — arXiv Data Science Pipeline

**Nhóm 6 — Lớp Khoa học Dữ liệu**  
Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM

Nhóm xây dựng corpus source LaTeX theo phiên bản, metadata bài báo và tài liệu tham khảo để phục vụ parsing, deduplication và citation matching xuyên suốt đồ án.

---

## 1. Giới thiệu Tổng quan Đồ án

Đồ án môn học tập trung vào việc xây dựng đường ống khoa học dữ liệu toàn diện (End-to-End Data Science Pipeline) để thu thập, phân tích cú pháp phân cấp, chuẩn hóa, và khai phá tri thức từ kho lưu trữ ấn phẩm khoa học mở **arXiv**:

- **Milestone 1 — Data Collection, Crawling & Metadata Standardization:**  
  Nhóm đã xử lý phạm vi 25.000 ID, xác định 40.683 phiên bản và ghi nhận 1.005.198 quan hệ tham khảo trong bộ corpus MS1 đã chốt. Kết quả kiểm định toàn nhóm đạt 98,56%. Báo cáo phân tích phương pháp thu thập, source/corpus, metadata và references, cùng thực nghiệm kích thước trước/sau lọc hình và hiệu năng trên Google Colab CPU-only.
- **Milestone 2 — Hierarchical Parsing, Normalization & Cross-version Deduplication:**  
  Phân tích cú pháp TeX đa file, xây dựng cây phân cấp ngữ nghĩa ($\text{Document} \rightarrow \text{Section} \rightarrow \text{Sentences} \mid \text{Formulas} \mid \text{Figures}$), chuẩn hóa biểu diễn toán học và văn bản, trích xuất BibTeX, khử trùng lặp 2 cấp độ xuyên phiên bản, và xuất bản 3 bảng dữ liệu quan hệ (`elements`, `hierarchy`, `bibtex`). Trên toàn bộ 25.000 bài báo (40.677 phiên bản) của cả 5 thành viên chạy trên Google Colab CPU-only, pipeline đã chứng nhận hoàn tất và vượt kiểm định QA **18.241 bài (`72,96%`)** — gồm **16.321 bài (`65,28%`)** phân tích TeX thành công và **1.920 bài (`7,68%`)** PDF-only (`no_source`) — đồng thời ghi nhận minh bạch **6.759 bài (`27,04%`)** chưa hoàn tất (`incomplete`) cùng phân rã nguyên nhân theo từng trạm. Quá trình khử trùng lặp giúp giảm **33,04%** số phần tử (`9.821.396` → `6.576.538`) và **38,36%** số mục BibTeX (`1.424.979` → `878.307`).
- **Milestone 3 — Reference Matching Pipeline & Hugging Face Export:**  
  Đối sánh các mục BibTeX của Milestone 2 với metadata tài liệu tham khảo thu thập ở Milestone 1 trong cùng bài báo (không gian tích Descartes $m \times n$, Schema 3.0). Pipeline gồm làm sạch tất định, trích xuất **16 đặc trưng**, gán nhãn Gold (25 bài thủ công review chéo) + Silver (`heuristics v1.4.0`), chia tập chống rò rỉ theo publication (`3.696` bài: `3.676` train / `10` valid / `10` test), so sánh 5 họ mô hình và khóa **Logistic Regression (`C = 0.01`, `logreg-53571b7d07e5`)** đạt **Valid MRR@5 = `0,221411`** (`91/91` hạng 1) và **Frozen Test MRR@5 = `0,387560`** (`162/162` hạng 1 trên truy vấn có đáp án); xuất bản tập dữ liệu **6 bảng Zstd Parquet** lên Hugging Face Hub.

---

## 2. Bảng Phân công Trách nhiệm Thành viên

| Thành viên | MSSV | Vai trò chính trong Dự án | Trọng tâm Milestone 1 | Trọng tâm Milestone 2 | Trọng tâm Milestone 3 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TV1** | 24120372 | Kiến trúc trưởng, Hợp đồng & Orchestrator | Thiết kế hệ thống, Hợp đồng MS1, Discovery, Crawler Orchestrator | Hợp đồng MS2, TeX Resolver đa file, Pipeline Orchestrator (`pipeline/parse.py`) | Hợp đồng Schema 3.0 (`contracts.py`), Loader (`io.py`), Orchestrator (`pipeline/match.py`) |
| **TV2** | 24120072 | Phân tích Cú pháp Phân cấp & Kỹ thuật Dữ liệu | Tải source theo từng phiên bản, HTTP streaming, SHA-256 và lưu trữ raw source | Bộ phân tích cây phân cấp (`hierarchy.py`), Ngăn xếp thứ bậc tiêu đề, Nhận diện tiêu đề PRL | Làm sạch tất định (`cleaning.py`), Sinh cặp, 16 Đặc trưng (`features.py`) & Baseline (`baseline.py`) |
| **TV3** | 24120318 | Chuẩn hóa Văn bản, Toán học & Xử lý Ngôn ngữ | Giải nén source an toàn, lọc tệp TeX/BibTeX, tổ chức corpus và sidecar | Chuẩn hóa văn bản TeX đa tầng (`normalization.py`), Masking toán học tức thời, Phân đoạn câu | Quy trình gán nhãn Gold XLSX (`manual_workflow.py`) & Silver Heuristic v1.4.0 (`heuristics.py`) |
| **TV4** | 23122031 | Trích xuất Trích dẫn & Mô hình Xếp hạng | Trích xuất References thô, Hợp nhất metadata | Bộ trích xuất BibTeX (`bibliography.py`), Khử trùng lặp 2 cấp độ & Đổi tên `\cite{}` (`deduplication.py`) | Huấn luyện 5 họ mô hình (`model.py`), Chống rò rỉ & `--freeze` (`runner.py`), Phân tích lỗi |
| **TV5** | 24120330 | Thẩm định Chất lượng (QA Lead) & Xuất bản | Thẩm định chất lượng MS1, Giám sát tài nguyên phần cứng | Động cơ kiểm định QA MS2 (`validation.py`), Khung Benchmark (`benchmark.py`), Báo cáo Jupyter Book | Chia tập publication (`split.py`), Đánh giá MRR@5, Kiểm định 6 bảng Parquet & Xuất bản HF Hub |

---

## 3. Cấu trúc Tài liệu Báo cáo

Trang web báo cáo được tổ chức thành các chương mục logic:
1. [**Milestone 1 — Thu thập Dữ liệu & Trích xuất Metadata**](milestone1/index.md): Báo cáo chi tiết quá trình thu thập 25.000 bài báo, kiểm tra tính toàn vẹn và đo lường tài nguyên.
2. [**Milestone 2 — Phân tích Cú pháp Phân cấp & Khử trùng lặp**](milestone2/index.ipynb): Báo cáo chi tiết đường ống 5 trạm phân tích cú pháp phân cấp, chuẩn hóa và khử trùng lặp dữ liệu TeX.
   - [Mục tiêu & Luồng xử lý Dữ liệu](milestone2/introduction.md)
   - [Phương pháp Triển khai & Hợp đồng Kỹ thuật](milestone2/methodology.md)
   - [Thống kê Phân tích Cú pháp & Khử trùng lặp (Notebook)](milestone2/statistics.ipynb)
   - [Đo lường Hiệu năng Thực thi (Notebook)](milestone2/performance.ipynb)
   - [Thảo luận, Phân tích Trường hợp Biên & Sẵn sàng cho MS3](milestone2/discussion.md)
3. [**Milestone 3 — Đối sánh Tài liệu Tham khảo & Xuất bản Tập dữ liệu**](milestone3/index.ipynb): Báo cáo toàn trình đường ống đối sánh chống rò rỉ (16 đặc trưng, Gold/Silver labeling, 5 họ mô hình, MRR@5) và kiểm kê 6 bảng Parquet trên Hugging Face Hub.
   - [Mục tiêu, Hợp đồng Dữ liệu & Kiến trúc Chống Rò rỉ](milestone3/introduction.md)
   - [Phương pháp Triển khai](milestone3/methodology.md)
   - [Đánh giá Mô hình & Kiểm chứng theo Từng Bài báo (Notebook)](milestone3/evaluation.ipynb)
   - [Kiểm kê Tập dữ liệu 6 Bảng trên Hugging Face Hub (Notebook)](milestone3/hf-dataset.ipynb)
   - [Thảo luận, Phân tích Hạn chế & Tổng kết 3 Milestone](milestone3/discussion.md)
4. [**Nguồn tham khảo**](references.md): Danh mục tài liệu kỹ thuật, API và đặc tả đề tài.

---

## 4. Liên kết Dự án & Mã nguồn

- [Báo cáo Milestone 1](milestone1/index.md)
- [Báo cáo Milestone 2](milestone2/index.ipynb)
- [Báo cáo Milestone 3](milestone3/index.ipynb)
- **Tập dữ liệu 6 bảng trên Hugging Face Hub (MS3):**
  - TV1: [leotkiet911/hcmus-arxiv-group6-tv1-24120356](https://huggingface.co/datasets/leotkiet911/hcmus-arxiv-group6-tv1-24120356)
  - TV2: [KoasInHCMUS/hcmus-arxiv-group6-tv2](https://huggingface.co/datasets/KoasInHCMUS/hcmus-arxiv-group6-tv2)
  - TV3: [ZanHop/hcmus-arxiv-group6-tv3](https://huggingface.co/datasets/ZanHop/hcmus-arxiv-group6-tv3)
  - TV4: [nguyenhh3305/hcmus-arxiv-group6-23122031](https://huggingface.co/datasets/nguyenhh3305/hcmus-arxiv-group6-23122031)
  - TV5: [HoangLong166/hcmus-arxiv-group6-tv5](https://huggingface.co/datasets/HoangLong166/hcmus-arxiv-group6-tv5)
- **Mã nguồn pipeline chính (Source Code):** [GitHub: LeoTkiet/arxiv-data-science](https://github.com/LeoTkiet/arxiv-data-science)
- **Repository báo cáo (Report Repository):** [GitHub: HoangLongNha/arxiv-project-report](https://github.com/HoangLongNha/arxiv-project-report)
- **Đề bài & Quy định chính thức:** [HCMUS CS Lab Book — Project Statements](https://hcmus-cs-ta.github.io/lab-book/intro-ds/statement/)
