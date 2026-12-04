# Thảo luận, Phân tích Hạn chế & Tổng kết 3 Milestone

Chương này phân tích chuyên sâu các phát hiện định lượng từ quá trình huấn luyện, đánh giá mô hình và xuất bản 6 bảng dữ liệu lên Hugging Face Hub ở Milestone 3, đồng thời tổng kết toàn bộ hành trình 3 Milestone của Nhóm 6.

---

## 1. Giải mã Hiện tượng Bão hòa Tập Valid & Trần Lý thuyết của MRR@5

Một phát hiện nổi bật của Milestone 3 là cả 5 họ mô hình — từ **Heuristic Baseline** đến **Logistic Regression**, **Random Forest**, **HistGradientBoosting** và **LightGBM LambdaMART** — đều đạt chính xác cùng một mức **Valid MRR@5 = `0,221411`**:

- **Bản chất của con số `0,221411`:** Theo Hợp đồng §7 (`include_zero_in_denominator`), toàn bộ **411 truy vấn** trên 10 bài báo `valid` đều nằm trong mẫu số MRR@5, trong đó chỉ có **91 truy vấn có đáp án arXiv (`matched`)** và **320 truy vấn không có đáp án arXiv (`unmatched`)**. Do đó, trần lý thuyết tuyệt đối của MRR@5 trên tập `valid` là:
  $$\text{Ceiling}_{\text{valid}} = \frac{91}{411} \approx 0{,}221411$$
  Tất cả 5 họ mô hình đều xếp đúng **91 / 91 truy vấn `matched` ngay tại hạng 1 (100% Hit@1)** nên cùng chạm trần tuyệt đối.
- **Tương tự trên tập Test khóa cứng:** Trên toàn bộ 10 bài báo `test` (**418 truy vấn**, gồm **162 `matched`** và **256 `unmatched`**), mô hình được chọn theo nguyên tắc giản lược (*parsimony*) — **Logistic Regression (`C = 0.01`, `logreg-53571b7d07e5`)** — tiếp tục xếp đúng **162 / 162 truy vấn `matched` ở hạng 1 (100% Hit@1)**, đạt chính xác trần lý thuyết:
  $$\text{Test MRR@5} = \frac{162}{418} \approx 0{,}387560$$
- **Ý nghĩa của sự chênh lệch MRR@5 giữa các thành viên:** Khi tách theo từng dải thành viên trên tập `test`, điểm MRR@5 dao động mạnh từ `0,1333` (TV5: `20/150` truy vấn có đáp án arXiv) tới `0,6875` (TV2: `77/112` truy vấn có đáp án arXiv). Sự chênh lệch này **không phải do chất lượng mô hình kém đi trên dải TV5** (vì cả 4 dải đều đạt **100% Hit@1 trên truy vấn có đáp án**), mà phản ánh tỷ lệ tài liệu tham khảo thuộc kho arXiv khác nhau giữa các lĩnh vực/bài báo cụ thể.

---

## 2. Phân tích Lỗi trên Tập Train & Thiên lệch Nhãn Silver

Mặc dù đạt 100% Rank-1 trên cả 10 bài `valid` và 10 bài `test`, việc kiểm kê chi tiết trên **2.844 bài báo `train`** (`122.687` truy vấn, `29.846` truy vấn `matched`) từ 4 phân vùng độc nhất trên Hugging Face cho thấy mô hình vẫn còn một tỷ lệ lỗi rất nhỏ (`46 / 29.846` truy vấn không ở hạng 1, tương đương `0,15%`, trong đó chỉ có **`14` truy vấn trượt khỏi Top-5**, chiếm `0,047%`):

1. **Thiên lệch nhãn Silver (`>99%` nhãn huấn luyện từ heuristic):** Vì phần lớn tập `train` được gán nhãn tự động bằng heuristic dựa trên độ tương đồng tiêu đề, tác giả và mã định danh, một mô hình tuyến tính đơn giản (`Logistic Regression`, 16 đặc trưng) đã đủ tái tạo gần như trọn vẹn ranh giới quyết định của heuristic. Đây cũng là nguyên nhân khiến các mô hình phi tuyến mạnh hơn (`Random Forest`, `HistGradientBoosting`, `LambdaMART`) chưa thể hiện khoảng cách vượt trội trên tập `valid` hiện tại.
2. **Các nhóm ca khó (Hard Cases):** Bộ công cụ chẩn đoán lỗi của TV4 (3-fold grouped CV & feature group ablation) chỉ ra các nhóm ca khó tiềm ẩn cần ưu tiên thu thập thêm nhãn thủ công:
   - `no_title_signal`: Bản ghi BibTeX bị thiếu tiêu đề hoặc tiêu đề bị biến dạng mạnh giữa bản preprint (arXiv) và bản camera-ready (hội nghị/tạp chí).
   - `no_author_signal` & trùng họ phổ biến: Thiếu danh sách tác giả hoặc nhiều bài trích dẫn cùng nhóm tác giả có họ phổ biến (như *Wang*, *Zhang*, *Smith*).
   - `bib_year_missing`: Mục BibTeX không ghi năm xuất bản, buộc mô hình phụ thuộc hoàn toàn vào tín hiệu tiêu đề và cờ `is_bib_year_missing`.

---

## 3. Kiểm toán Minh bạch các Kho Dữ liệu Xuất bản trên Hugging Face Hub

Quá trình đối chiếu tự động trực tiếp tệp `export_manifest.json` và `data/predictions/*.parquet` trên cả **5 liên kết Hugging Face Hub** của nhóm xác nhận:
- **100% (5/5) kho dữ liệu** đều đạt kiểm định cấu trúc 6 bảng (`validation.valid = True`, `0` lỗi, `0` cảnh báo), xác minh đọc ngược Parquet (`readback_verified = True`), dùng chung đúng một mã commit (`ec60057f`), một `group_split_id` (`7a08e01a...`), một `label_snapshot_id` (`labels-3c50644b9c964edf`) và một mô hình đã khóa (`logreg-53571b7d07e5`).
- **Khác biệt phạm vi xuất bản (`export_scope`):**
  - `TV1`, `TV3`, `TV5` xuất ở chế độ `split_only` (chỉ gồm các bài thuộc split MS3: lần lượt `754`, `865`, `835` bài).
  - `TV2` xuất ở chế độ `all_available` (`3.195` bài sẵn sàng trên toàn dải MS2 của TV2, trong đó `407` bài thuộc split có `predictions`).
- **Bất thường nhãn phạm vi tại kho Hugging Face của TV4 (`nguyenhh3305/hcmus-arxiv-group6-23122031`):**
  - Tệp `export_manifest.json` trong kho này ghi nhận `provenance.member = "tv1"`, `member_range = "2508.12872:2508.17871"`, `export_scope = "all_available"` (`3.323` bài báo; `33.703` dòng `predictions` có cùng `member_split_id = 3bacb67e...` trùng khớp 100% với kho của TV1).
  - Do đó, trong báo cáo này, nhóm **tuyệt đối không cộng trùng** dữ liệu TV1 khi tổng hợp các kho Hugging Face: tổng hợp cấp split trên HF Hub tính trên **4 phân vùng thành viên độc nhất (`TV1`, `TV2`, `TV3`, `TV5`)** với `2.861` bài split (bao phủ đủ **10/10 bài `test`** và **7/10 bài `valid`**). Phần dữ liệu thuộc dải `TV4` (`2410.18025:2410.23024`, gồm `835` bài split: `832` train + `3` valid) đã được đưa đầy đủ vào quá trình huấn luyện và benchmark toàn nhóm `3.696` bài, và cần được xuất bản bổ sung đúng dải lên kho `nguyenhh3305/hcmus-arxiv-group6-23122031` để hoàn thiện 5/5 dải độc lập trên Hub.

---

## 4. Tổng kết Toàn trình 3 Milestone & Hướng Phát triển

| Milestone | Phạm vi & Sản phẩm Cốt lõi | Kết quả Định lượng Chính |
| :--- | :--- | :--- |
| **Milestone 1** | Thu thập đa luồng arXiv + Semantic Scholar (Schema v1.0) | **25.000/25.000 ID** (`40.683` phiên bản), **178.651** tệp `.tex/.bib`, **1.005.198** quan hệ tham khảo, **98,56%** (`24.641`) đạt QA. |
| **Milestone 2** | Phân tích cây phân cấp LaTeX & Khử trùng lặp 2 cấp (Schema v2.0) | **18.241/25.000 bài (`72,96%`)** đạt QA (`16.321` TeX + `1.920` PDF-only); giảm **33,04%** `elements` (`9,82M` $\rightarrow$ `6,58M`) và **38,36%** `bibtex` (`1,42M` $\rightarrow$ `0,88M`); **0** lỗi DAG/FK. |
| **Milestone 3** | Đối sánh tham khảo chống rò rỉ & Xuất bản 6 bảng Parquet (Schema v3.0) | **3.696** bài split (`3.676` / `10` / `10`), **16** đặc trưng tất định, **Logistic Regression (`C=0.01`)** đạt **Valid MRR@5 = `0,221411`** (`91/91` hạng 1) & **Test MRR@5 = `0,387560`** (`162/162` hạng 1); xuất bản 6 bảng Zstd Parquet lên Hugging Face Hub. |

**Hướng phát triển tiếp theo:**
1. **Hoàn thiện đồng bộ xuất bản HF Hub cho TV4:** Chạy lại bước xuất bản với dải `2410.18025:2410.23024` cho kho `nguyenhh3305/hcmus-arxiv-group6-23122031` để phủ đủ 5/5 phân vùng độc lập trên Hub.
2. **Mở rộng nhãn thủ công trên các ca khó (Hard Cases):** Tập trung gán nhãn Gold cho các trích dẫn bị khuyết tiêu đề, thay đổi tiêu đề giữa preprint và bản xuất bản chính thức, hoặc trùng họ tác giả để tận dụng sức mạnh của các mô hình phi tuyến (`LightGBM LambdaMART`, `HistGradientBoosting`) và đặc trưng ngữ nghĩa từ embedding văn bản.
3. **Khai thác ngữ cảnh trích dẫn từ cây phân cấp MS2:** Kết hợp câu chứa `\cite{...}` từ bảng `elements`/`hierarchy` (MS2) với kết quả khớp `predictions` (MS3) để mở rộng sang các bài toán phân loại mục đích trích dẫn (*citation intent*) và đồ thị tri thức học thuật.
