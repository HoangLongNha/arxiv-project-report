# Phương pháp Triển khai: Làm sạch, 16 Đặc trưng, Gán nhãn & Mô hình Xếp hạng

Chương này trình bày chi tiết giải thuật và quyết định kỹ thuật của cả 5 thành viên trong đường ống Milestone 3, dựa trên mã nguồn thực thi tại `src/arxiv_pipeline/matching/` và các tài liệu kỹ thuật `docs/matching/`.

---

## 1. Nạp Dữ liệu & Cổng Sẵn sàng Đầu vào (TV1 — `io.py`, `pipeline/match.py`)

- **Cổng kiểm định đầu vào (`load_publication`):** Đọc đồng bộ bảng `bibtex.json` (MS2) và `references/<paper_key>.json` (MS1) từ snapshot đóng băng, không suy đoán đường dẫn ngầm. Mỗi bài báo được phân loại tường minh thành `ready`, `not_ready` hoặc `invalid` dựa trên trạng thái kiểm định QA của cả MS1 và MS2.
- **Lọc và bảo toàn ứng viên:** Các tài liệu tham khảo từ Semantic Scholar không có `ref_arxiv_id` được loại khỏi không gian ứng viên matching nhưng vẫn ghi nhận đầy đủ trong `ref_stats.excluded_non_arxiv` để minh bạch mẫu số. Các bài có `no_data` hợp lệ ở MS1 được giữ lại với tập ứng viên rỗng ($n=0$) nhằm bảo toàn toàn vẹn danh sách truy vấn.
- **Điều phối đường ống (`pipeline/match.py`):** Bọc các hàm nghiệp vụ chuẩn của TV2–TV5 thành giao diện CLI thống nhất, sinh manifest cấp run (`schema_version = "3.0"`) ghi nhận mã băm SHA-256 của toàn bộ đầu vào, `code_commit`, `split_id`, `label_snapshot_id` và `feature_schema_id`.

---

## 2. Làm sạch Văn bản, 16 Đặc trưng & Baseline Heuristic (TV2 — `cleaning.py`, `features.py`, `baseline.py`)

### 2.1. Chính sách Chuẩn hóa Văn bản Tất định (`cleaning.py`)
Mọi phép làm sạch đều cố định (không học tham số từ corpus) để có thể chạy trước bước chia tập mà không gây rò rỉ dữ liệu:
1. **Chuẩn hóa Unicode & Chữ thường:** Áp dụng `Unicode NFKC` kết hợp `.casefold()` nhằm xử lý ổn định các ký tự có dấu và văn bản đa ngôn ngữ.
2. **Giải mã LaTeX & Bóc vỏ Định dạng:** Chuyển đổi các macro dấu thanh LaTeX (như `` \`{e} `` $\rightarrow$ `è`, `\"{o}` $\rightarrow$ `ö`, `\c{c}` $\rightarrow$ `ç`) về Unicode chuẩn; bóc vỏ các lệnh `\textbf`, `\emph`, `\textit` và ngoặc bảo vệ `{...}` của BibTeX; thay thế các đoạn toán nội dòng (`$...$`, `\(...\)`) bằng khoảng trắng để tránh nhiễu token.
3. **Bảo toàn từ dừng (Stopwords):** Giữ nguyên stopwords trong `normalize_title` để không làm sai lệch phép so khớp tiêu đề chính xác (*exact match*) và tỷ lệ độ dài tiêu đề.
4. **Phân tách Tác giả, Năm & Mã Định danh:** Tách danh sách tác giả theo `and` / `;`, chuẩn hóa cả hai dạng *Last, First* và *First Last*, loại bỏ hậu tố *et al.*; trích xuất năm 4 chữ số hợp lệ trong khoảng `[1900, 2030]`; chuẩn hóa DOI (bỏ tiền tố `https://doi.org/`, `doi:`) và trích xuất mã arXiv hiện đại (`YYMM.NNNNN`) lẫn cổ điển (`archive/YYMMNNN`) từ `url`, `journal` và `citation_key`.

### 2.2. Từ điển 16 Đặc trưng Đã Đăng ký (Schema `5176b5c5...` — v3.0)
Mọi cặp ứng viên $(arxiv\_id, citation\_key, ref\_arxiv\_id)$ trong tích Descartes $m \times n$ được biểu diễn bằng đúng **16 đặc trưng số và nhị phân** chia thành 4 nhóm ngữ nghĩa (thứ tự cột cố định theo `docs/matching/feature_schema.json`):

| Nhóm (#) | Tên đặc trưng | Kiểu & Miền giá trị | Chính sách khuyết & Cơ sở miền |
| :--- | :--- | :---: | :--- |
| **Tiêu đề (5)** | `title_exact_match` | `int64` `[0, 1]` | Mặc định `0`. So khớp chính xác chuỗi tiêu đề đã chuẩn hóa. |
| | `title_jaccard_word` | `float64` `[0, 1]` | Mặc định `0.0`. Độ tương đồng Jaccard trên tập từ: $\frac{\|A \cap B\|}{\|A \cup B\|}$. |
| | `title_levenshtein_ratio` | `float64` `[0, 1]` | Mặc định `0.0`. Tỷ lệ tương đồng Levenshtein mức ký tự (quy hoạch động tất định). |
| | `title_char_ngram_cosine` | `float64` `[0, 1]` | Mặc định `0.0`. Cosine trên vector tần suất 3-gram ký tự, bền vững trước đảo từ. |
| | `title_len_diff_ratio` | `float64` `[0, 1]` | Mặc định `1.0`. Chênh lệch độ dài tương đối $\frac{\|l_1 - l_2\|}{\max(l_1, l_2, 1)}$, phạt tiêu đề bị cắt cụt. |
| **Tác giả (3)** | `author_jaccard_last` | `float64` `[0, 1]` | Mặc định `0.0`. Độ tương đồng Jaccard trên tập họ tác giả đã chuẩn hóa. |
| | `first_author_match` | `int64` `[0, 1]` | Mặc định `0`. Khớp chính xác họ của tác giả đứng đầu (tín hiệu mạnh trong trích dẫn). |
| | `author_count_diff` | `int64` `[0, 100]` | Mặc định `0`. Hiệu tuyệt đối số lượng tác giả (chặn trên tại 100). |
| **Định danh (3)** | `doi_exact_match` | `int64` `[0, 1]` | Mặc định `0`. Khớp chính xác DOI chuẩn hóa. |
| | `has_doi_both` | `int64` `[0, 1]` | Mặc định `0`. Cờ báo cả hai vế đều có DOI, tách biệt trường hợp thiếu DOI với lệch DOI. |
| | `arxiv_id_match` | `int64` `[0, 1]` | Mặc định `0`. Khớp trực tiếp mã arXiv trích từ `url`/`journal`/`citation_key` với `ref_arxiv_id`. |
| **Thời gian (5)** | `year_exact_match` | `int64` `[0, 1]` | Mặc định `0`. Khớp chính xác năm xuất bản và năm nộp arXiv (`ref_submission_year`). |
| | `year_diff_abs` | `float64` `[0, 100]` | Điền khuyết `99.0`. Hiệu tuyệt đối giữa hai mốc năm. |
| | `year_is_chronological` | `int64` `[0, 1]` | Mặc định `1`. Kiểm tra tính hợp lệ nhân quả: $\text{year}(\text{ref}) \le \text{year}(\text{citing})$. |
| | `is_bib_year_missing` | `int64` `[0, 1]` | Cờ `0/1` báo thiếu trường `year` bên BibTeX cho mô hình tuyến tính học độ lệch khuyết. |
| | `is_ref_year_missing` | `int64` `[0, 1]` | Cờ `0/1` báo thiếu ngày nộp bên `ReferenceInput`. |

### 2.3. Bộ Xếp hạng Baseline Tất định (`baseline.py`)
Để làm mốc đối chứng không thể gian lận (*un-cheatable benchmark*) cho các mô hình học máy, TV2 xây dựng hàm chấm điểm heuristic 3 tầng:
- **Tầng 1 (Định danh trực tiếp):** `arxiv_id_match == 1` $\rightarrow 1{,}00$; `doi_exact_match == 1` $\rightarrow 0{,}98$.
- **Tầng 2 (Khớp tiêu đề chính xác):** `title_exact_match == 1` $\rightarrow 0{,}90$ (tăng lên $0{,}95$ nếu `first_author_match == 1`).
- **Tầng 3 (Tổ hợp trọng số có phạt):**
  $$\text{Score} = 0{,}50 \cdot \text{cos}_{3\text{-gram}} + 0{,}20 \cdot \text{jac}_{\text{title}} + 0{,}15 \cdot \text{jac}_{\text{author}} + 0{,}05 \cdot \text{first\_author} + 0{,}10 \cdot \text{year\_exact}$$
  Nhân phạt $0{,}5$ nếu vi phạm thứ tự thời gian (`year_is_chronological == 0`) và nhân $(1{,}0 - 0{,}5 \cdot \text{title\_len\_diff\_ratio})$ nếu chênh lệch độ dài tiêu đề vượt $0{,}5$.

---

## 3. Quy trình Gán nhãn Gold (Thủ công) & Silver (Tự động) (TV3 — `manual_workflow.py`, `heuristics.py`)

### 3.1. Nhãn Gold Thủ công (T3-04 — 25 Bài báo, 5 Thành viên)
- **Chuẩn bị và kiểm soát phiếu XLSX (`annotation_workbook.py`):** Nhóm chọn 25 bài báo đạt chuẩn MS1/MS2 (5 bài/thành viên, mỗi bài $\ge 20$ BibTeX entries) trong `configs/ms3_manual_assignments.json`. Công cụ xuất phiếu khóa cứng ID dưới dạng văn bản (chống Excel tự đổi kiểu số), cấm công thức, cấm xóa dòng hoặc sửa metadata gốc.
- **Ba quyết định tường minh (`decision`):** `matched` (khớp đúng 1 `ref_arxiv_id` trong cùng bài), `unmatched` (không có ứng viên arXiv phù hợp) và `uncertain` (chưa đủ căn cứ, **tuyệt đối không ép thành nhãn âm**).
- **Kiểm định chéo độc lập:** Một nhãn thủ công chỉ được tính vào tập supervised (`review_status = "accepted"`) khi có thành viên khác trong nhóm review (`reviewer != annotator`). Nhãn `pending`/`uncertain`/`rejected` bị loại tự động khỏi tập huấn luyện và đánh giá.

### 3.2. Nhãn Silver Tự động (`heuristics v1.4.0` — T3-05)
- Trên tập $16.296$ bài có TeX đủ điều kiện còn lại (ngoài 25 bài manual), thuật toán heuristic đa tín hiệu kết hợp khớp arXiv ID tường minh kèm **chốt chặn xung đột tiêu đề** (nếu độ tương đồng tiêu đề $< 0{,}25$ dù trùng ID thì đánh dấu `uncertain` thay vì gán mù) và điểm tin cậy đã hiệu chuẩn trong $[0, 1]$.
- Các trường hợp mơ hồ được đưa vào trạng thái `uncertain` (abstention) để kiểm tra chéo; nhóm đồng thời tiến hành audit đối chiếu mẫu ngẫu nhiên phân tầng để kiểm soát tỷ lệ nhiễu nhãn silver.
- Tổng hợp snapshot nhãn chính thức mang định danh `label_snapshot_id = labels-3c50644b9c964edf`, cung cấp đầy đủ **$3.696$ bài báo có nhãn hợp lệ** cho bước chia tập.

---

## 4. Huấn luyện, Chọn Mô hình & Khóa Đánh giá (TV4 — `model.py`, `runner.py`)

- **Dữ liệu huấn luyện:** Khoảng **$3{,}7$ triệu cặp ứng viên** từ $3.676$ bài báo trong tập `train` (kết hợp nhãn manual + heuristic đã `accepted`, loại bỏ hoàn toàn `uncertain`/`pending`). Không sử dụng negative sampling để giữ nguyên phân bố ứng viên thật; xử lý mất cân bằng lớp bằng `class_weight="balanced"`.
- **5 họ mô hình đối chứng:**
  1. **Heuristic Baseline** (`baseline.py`) — quy tắc cố định không huấn luyện.
  2. **Logistic Regression** (`StandardScaler` + `LogisticRegression`, `class_weight="balanced"`, quét $C$).
  3. **Random Forest** (`200` cây, `max_samples=0.2` để kiểm soát thời gian chạy trên 3,7 triệu cặp).
  4. **HistGradientBoosting** (`300` vòng lặp, tốc độ học $\text{lr} \in \{0{,}05; 0{,}1\}$).
  5. **LightGBM LambdaMART** (`300` cây, tối ưu xếp hạng trực tiếp theo nhóm query `lambdarank`).
- **Tiêu chí lựa chọn mô hình:** So sánh bằng **MRR@5 trên tập `valid`** thông qua hàm chấm chính thức `metrics.score_mrr_at_5`. Khi nhiều cấu hình đạt cùng điểm MRR@5 trên `valid`, quy tắc hòa điểm ưu tiên **mô hình đơn giản hơn (parsimony)** nhằm giảm rủi ro quá khớp và tối ưu chi phí suy luận. Kết quả chọn **Logistic Regression (`C = 0.01`, `logreg-53571b7d07e5`)**, sau đó khóa bằng `--freeze` (`model_sha256 = 070ec4b3...`) trước khi chấm duy nhất một lần trên tập `test`.

---

## 5. Xếp hạng, Đánh giá MRR@5 & Xuất bản 6 Bảng Parquet (TV5 — `prediction.py`, `evaluation.py`, `export.py`)

- **Xếp hạng tất định:** Với mỗi truy vấn `(arxiv_id, citation_key)`, ứng viên được sắp xếp theo `score` **giảm dần**, hòa điểm phân xử theo `ref_arxiv_id` **tăng dần** (thứ tự từ điển chuẩn). Nếu bài báo có ít hơn 5 ứng viên, các vị trí còn lại được điền `null`. Thiếu điểm, trùng điểm hoặc giá trị `NaN`/`Infinity` đều bị coi là lỗi hợp đồng.
- **Công thức MRR@5 chính thức:**
  $$\text{MRR@5} = \frac{1}{|Q|} \sum_{q \in Q} \begin{cases} \dfrac{1}{\text{rank}(q)} & \text{nếu đáp án } g_q \neq \text{null} \text{ và } \text{rank}(q) \le 5 \\ 0 & \text{nếu } g_q = \text{null} \text{ (unmatched) hoặc trượt Top-5} \end{cases}$$
  Do các truy vấn `unmatched` nằm trong mẫu số $|Q|$, trần lý thuyết tối đa của MRR@5 trên bất kỳ phân vùng nào chính bằng tỷ lệ truy vấn có đáp án: $\text{Ceiling} = \frac{|Q_{\text{matched}}|}{|Q|}$.
- **Kiểm định 6 bảng & Xuất bản Hugging Face (`validate_six_tables`):** Trước khi tải lên Hugging Face Hub, bộ kiểm định của TV5 xác minh khóa chính duy nhất, tính toàn vẹn khóa ngoại giữa 6 bảng (`papers`, `references`, `elements`, `hierarchy`, `bibtex`, `predictions`), kiểu `dictionary<int8>` cho cột `partition`, không rò rỉ split, nén Parquet Zstd tối đa `100.000` hàng/shard và đọc ngược toàn bộ shard để đối chiếu SHA-256 (`readback_verified = True`).
