# Mục tiêu, Hợp đồng Dữ liệu & Kiến trúc Chống Rò rỉ (Schema 3.0)

## 1. Bối cảnh và Phát biểu Bài toán

Sau khi hoàn tất thu thập dữ liệu gốc ở **Milestone 1** (`papers`, `references` từ arXiv và Semantic Scholar) và phân tích cú pháp LaTeX kèm khử trùng lặp xuyên phiên bản ở **Milestone 2** (`elements`, `hierarchy`, `bibtex`), mục tiêu của **Milestone 3** là giải quyết bài toán **Đối sánh Tài liệu Tham khảo (Reference Matching / Entity Resolution)**:

- Với mỗi bài báo `arxiv_id` đã hoàn tất hợp lệ ở cả MS1 và MS2, hệ thống nhận đầu vào gồm:
  - Tập $m$ mục tài liệu tham khảo đã trích xuất từ mã nguồn LaTeX ở MS2: $B = \{b_1, \dots, b_m\}$ (`BibtexInput`).
  - Tập $n$ bài báo được trích dẫn có mã arXiv thu thập từ Semantic Scholar ở MS1: $R = \{r_1, \dots, r_n\}$ (`ReferenceInput`).
- **Bài toán xếp hạng Top-5:** Với mỗi truy vấn (*query*) $(arxiv\_id, citation\_key) \in B$, mô hình chấm điểm toàn bộ $n$ ứng viên trong không gian tích Descartes nội bộ $m \times n$ (tuyệt đối chỉ ghép cặp **trong cùng một publication**) và xuất danh sách 5 ứng viên arXiv ID có điểm cao nhất (`cand_1` … `cand_5`) vào bảng `predictions`.
- **Thước đo đánh giá chính thức:** **MRR@5** (*Mean Reciprocal Rank at 5*) tính trên tập truy vấn có nhãn hợp lệ trong tập `valid` và `test`, trong đó truy vấn không có đáp án (`unmatched`) hoặc dự đoán trượt khỏi Top-5 nhận điểm $0$ và **vẫn nằm trong mẫu số** (`include_zero_in_denominator`).

---

## 2. Các Bất biến Hợp đồng Dữ liệu (Schema 3.0 — `docs/MS3_CONTRACTS.md`)

Để bảo đảm tính nhất quán giữa 5 thành viên và loại trừ hoàn toàn lỗi ghép nối ngầm, toàn bộ đường ống Milestone 3 tuân thủ 4 nhóm bất biến nghiêm ngặt:

### 2.1. Hệ thống 4 Khóa Định danh Chuẩn hóa
Mọi mã định danh arXiv (`arxiv_id`, `ref_arxiv_id`) đều được chuẩn hóa về dạng canonical (loại bỏ hậu tố phiên bản `v1`, `v2`, …) thông qua `common.utils.normalize_id()`. Các bảng liên kết theo khóa tường minh, không bao giờ nối theo thứ tự hàng:

| Tên khóa | Thành phần | Ý nghĩa |
| :--- | :--- | :--- |
| **`PublicationKey`** | `arxiv_id` | Định danh duy nhất của một bài báo (đã hợp nhất mọi phiên bản từ MS2). |
| **`QueryKey`** | `(arxiv_id, citation_key)` | Một mục BibTeX cần tìm bài arXiv tương ứng (giữ nguyên hoa/thường `citation_key`). |
| **`ReferenceKey`** | `(arxiv_id, ref_arxiv_id)` | Một ứng viên tài liệu tham khảo có mã arXiv thuộc cùng bài báo. |
| **`PairKey`** | `(arxiv_id, citation_key, ref_arxiv_id)` | Một cặp ứng viên trong không gian tích Descartes $m \times n$. |

### 2.2. Xử lý Tham khảo Không có arXiv ID và Tập Ứng viên Rỗng ($n = 0$)
- Các bản ghi `references` từ Semantic Scholar không có `ref_arxiv_id` được giữ nguyên ở nguồn và thống kê số lượng bị loại khỏi không gian ứng viên (`excluded_non_arxiv`); **tuyệt đối không** thay thế `ref_arxiv_id` bằng Semantic Scholar ID (`ref_s2_id`).
- Khi một bài báo có $n = 0$ ứng viên arXiv hợp lệ (có bằng chứng upstream `no_data` hoặc mọi reference đều không có arXiv ID), mọi truy vấn trong `bibtex` vẫn được bảo toàn đầy đủ trong bảng `predictions` với `cand_1 = ... = cand_5 = null` — không để mất truy vấn khi `inner join` với bảng cặp.

### 2.3. Quy định Quota Chia Tập cho Nhóm 5 Thành viên ($k = 5$)
Theo đặc tả chính thức của môn học cho nhóm $k = 5$:
- **Manual Pool (Gold):** $\ge 25$ bài báo (5 bài/thành viên), mỗi bài có $\ge 20$ mục BibTeX đã gán nhãn hợp lệ và được thành viên khác review chéo (`reviewer != annotator`), tổng $\ge 500$ entries.
- **Auto Pool (Silver):** $\ge \max(\lceil 0{,}1 \times (N_{\text{eligible}} - M) \rceil, 10)$ bài báo, gán nhãn toàn bộ 100% mục BibTeX trong từng bài. Trên tập thực nghiệm $16.321$ bài có TeX đạt QA từ MS2 trừ $25$ bài manual còn $16.296$ bài đủ điều kiện, ngưỡng tối thiểu là **$1.630$ bài**; nhóm đã hoàn tất chia tập chính thức trên **$3.696$ bài báo có nhãn** (`3.676` train, `10` valid, `10` test).
- **Cấu trúc Valid & Test:** Cả hai tập `valid` và `test` đều gồm đúng **10 bài báo** (**5 bài manual + 5 bài auto**), tách biệt hoàn toàn theo `arxiv_id`.

---

## 3. Kiến trúc Luồng Xử lý & Cơ chế Chống Rò rỉ Dữ liệu (Zero-Leakage Architecture)

```text
[MS1 Frozen Snapshot + MS2 Certified Tables]
                    │
                    ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 1. TV1 — Loader & Readiness Gate (io.py, match.py)       │
  │    - Kiểm tra QA M1/M2, tách ready / not_ready / invalid │
  └─────────────────────────────┬────────────────────────────┘
                                │
                                ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 2. TV2 — Cleaning & Candidate Pairs (m × n)              │
  │    - Chuẩn hóa cố định (không học từ corpus)             │
  │    - Khai báo 16 feature (Schema 5176b5c5) + Baseline    │
  └─────────────────────────────┬────────────────────────────┘
                                │
                                ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 3. TV3 — Gold (Manual) & Silver (Heuristic v1.4.0)       │
  │    - 25 bài Gold (review chéo) + Auto Pool có abstention │
  │    - Snapshot nhãn: labels-3c50644b9c964edf              │
  └─────────────────────────────┬────────────────────────────┘
                                │
                                ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 4. TV5 — Publication-Grouped Split (seed=42, stratify)   │
  │    - split_id: 7a08e01a4975... (3.676 / 10 / 10 bài)     │
  │    - Khóa nhãn test riêng tại TV5 (chặn đọc lúc train)   │
  └─────────────────────────────┬────────────────────────────┘
                                │
                                ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 5. TV4 — Train & Model Selection (train/valid only)      │
  │    - Fit imputer/scaler CHỈ trên train (~3,7M cặp)       │
  │    - Chọn model trên valid -> --freeze -> score test     │
  └─────────────────────────────┬────────────────────────────┘
                                │
                                ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 6. TV5 — Official MRR@5 & 6-Table Zstd Parquet Export    │
  │    - validate_six_tables(), SHA-256 read-back & HF Hub   │
  └──────────────────────────────────────────────────────────┘
```

**Các chốt chặn chống rò rỉ dữ liệu bắt buộc trong mã nguồn:**
1. **Chia tập ở cấp bài báo (`Publication-Grouped Split`):** Toàn bộ cặp và truy vấn của cùng một `arxiv_id` chỉ nằm trong đúng một phân vùng (`train`, `valid` hoặc `test`), ngăn rò rỉ thông tin chéo giữa các mục trích dẫn cùng bài.
2. **Cách ly tuyệt đối nhãn Test:** `matching/runner.py` chặn đọc theo tên tệp đối với `labels_test_tv5_only.json` và `labels_all_merged.json`, đồng thời dừng chạy ngay lập tức nếu phát hiện bất kỳ nhãn nào thuộc tập `test` xuất hiện trong gói huấn luyện.
3. **Fit biến đổi chỉ trên Train:** Bộ điền khuyết (`SimpleImputer`) và chuẩn hóa tỷ lệ (`StandardScaler`) nằm trong `sklearn.pipeline.Pipeline` và chỉ được `fit` trên tập `train`. Ma trận đặc trưng $X$ chỉ chứa đúng 16 cột số/nhị phân đã đăng ký trong `feature_schema.json` (tuyệt đối không truyền `arxiv_id`, `label_source`, `confidence` hay `groundtruth`).
4. **Chấm Test một lần sau khi khóa (`--freeze`):** Mô hình chỉ được chấm trên `test` sau khi ghi tệp `frozen.json` (chứa `model_id`, `split_id`, `code_commit`, `model_sha256`), và mọi lần truy cập test đều được ghi nhật ký bất biến tại `test_access.jsonl`.

---

## 4. Đặc tả 6 Bảng Dữ liệu Xuất bản trên Hugging Face Hub

Mỗi kho dữ liệu trên Hugging Face Hub được xuất ở định dạng **Apache Parquet nén Zstd** (phân mảnh tối đa `100.000` hàng/shard), kiểm tra toàn vẹn khóa chính/khóa ngoại qua `validate_six_tables()` và xác minh đọc ngược (`readback_verified = True`):

| Bảng Parquet | Nguồn gốc | Khóa chính | Vai trò trong Tập dữ liệu Cuối |
| :--- | :--- | :--- | :--- |
| **`papers`** | Milestone 1 | `arxiv_id` | Siêu dữ liệu bài báo (tiêu đề, tác giả, tóm tắt, phân loại, ngày nộp). |
| **`references`** | Milestone 1 | `(arxiv_id, ref_arxiv_id)` | Danh mục bài báo được trích dẫn có mã arXiv hợp lệ từ Semantic Scholar. |
| **`elements`** | Milestone 2 | `element_id` | Các phần tử nội dung đã chuẩn hóa và khử trùng lặp xuyên phiên bản. |
| **`hierarchy`** | Milestone 2 | `(arxiv_id, version, element_id)` | Quan hệ cây phân cấp cha – con theo từng phiên bản LaTeX. |
| **`bibtex`** | Milestone 2 | `(arxiv_id, citation_key)` | Bảng tài liệu tham khảo BibTeX đã hợp nhất xuyên phiên bản. |
| **`predictions`** | Milestone 3 | `(arxiv_id, citation_key)` | Kết quả xếp hạng Top-5 (`cand_1`…`cand_5`), `partition` (`dict<int8>`) và `groundtruth_arxiv_id`. |
