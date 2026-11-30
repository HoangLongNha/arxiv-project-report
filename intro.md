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
- **Milestone 3 — Reference Matching Pipeline:**\
  Đối sánh các mục BibTeX của Milestone 2 với metadata tài liệu tham khảo thu thập ở Milestone 1 trong cùng bài báo. Pipeline gồm làm sạch dữ liệu, gán nhãn, xây dựng đặc trưng, huấn luyện mô hình và đánh giá bằng MRR@5; kết quả Top-5 được lưu trong bảng `predictions`.

---

## 2. Bảng Phân công Trách nhiệm Thành viên

| Thành viên | MSSV | Vai trò chính trong Dự án | Trọng tâm Milestone 1 | Trọng tâm Milestone 2 |
| :--- | :--- | :--- | :--- | :--- |
| **TV1** | 24120372 | Kiến trúc trưởng, Hợp đồng & Orchestrator | Thiết kế hệ thống, Hợp đồng MS1, Discovery, Crawler Orchestrator | Hợp đồng MS2, TeX Resolver đa file, Pipeline Orchestrator (`pipeline/parse.py`) |
| **TV2** | 24120072 | Phân tích Cú pháp Phân cấp & Kỹ thuật Dữ liệu | Tải source theo từng phiên bản, HTTP streaming, SHA-256 và lưu trữ raw source | Bộ phân tích cây phân cấp (`hierarchy.py`), Ngăn xếp thứ bậc tiêu đề, Nhận diện tiêu đề PRL |
| **TV3** | 24120318 | Chuẩn hóa Văn bản, Toán học & Xử lý Ngôn ngữ | Giải nén source an toàn, lọc tệp TeX/BibTeX, tổ chức corpus và sidecar | Chuẩn hóa văn bản TeX đa tầng (`normalization.py`), Masking toán học tức thời, Phân đoạn câu |
| **TV4** | 23122031 | Trích xuất Trích dẫn & Khử trùng lặp Xuyên phiên bản | Trích xuất References thô, Hợp nhất metadata | Bộ trích xuất BibTeX (`bibliography.py`), Khử trùng lặp 2 cấp độ & Đổi tên `\cite{}` (`deduplication.py`) |
| **TV5** | 24120330 | Thẩm định Chất lượng (QA Lead) & Hiệu năng | Thẩm định chất lượng MS1, Giám sát tài nguyên phần cứng | Động cơ kiểm định QA MS2 (`validation.py`), Khung Benchmark (`benchmark.py`), Báo cáo Jupyter Book |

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
3. [**Nguồn tham khảo**](references.md): Danh mục tài liệu kỹ thuật, API và đặc tả đề tài.

---

## 4. Liên kết Dự án & Mã nguồn

- [Báo cáo Milestone 1](milestone1/index.md)
- [Báo cáo Milestone 2](milestone2/index.ipynb)
- **Mã nguồn pipeline chính (Source Code):** [GitHub: LeoTkiet/arxiv-data-science](https://github.com/LeoTkiet/arxiv-data-science)
- **Repository báo cáo (Report Repository):** [GitHub: HoangLongNha/arxiv-project-report](https://github.com/HoangLongNha/arxiv-project-report)
- **Đề bài & Quy định chính thức:** [HCMUS CS Lab Book — Project Statements](https://hcmus-cs-ta.github.io/lab-book/intro-ds/statement/)
