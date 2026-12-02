# Medical-RAG-LLM-Diagnosis
Clinical decision-support and retrieval system for respiratory diseases using RAG, ChromaDB, PyVi, and LLMs.
# Vietnamese Medical RAG Embedding & Hybrid Retrieval Benchmark

Dự án đánh giá và so sánh hiệu năng của các mô hình **Embedding đa ngôn ngữ / tiếng Việt** kết hợp với phương pháp truy xuất lai (**Hybrid Retrieval: Dense + BM25 qua Reciprocal Rank Fusion**) trên tập dữ liệu y khoa tiếng Việt (hướng dẫn chẩn đoán và điều trị bệnh lý hô hấp / phổi).

---

## Tổng quan (Overview)

Notebook thực hiện đánh giá định lượng khả năng truy xuất thông tin (Information Retrieval) trên bộ dữ liệu tài liệu y khoa tiếng Việt:
* **Tập dữ liệu tài liệu (`medical_rag_dataset_v3_1.csv`)**: Kho văn bản hướng dẫn y khoa đã được tiền xử lý.
* **Bộ câu hỏi đánh giá (`bo_danh_gia_retrieval.csv`)**: Tập truy vấn kiểm thử kèm nhãn tài liệu/bệnh lý mục tiêu.
* **Phương pháp đánh giá**: So sánh giữa **Dense Retrieval** thuần túy và **Hybrid Retrieval (Dense + BM25 RRF)** kèm kiểm định ý nghĩa thống kê bằng Bootstrap.

---

## Các mô hình được đánh giá (Evaluated Models)

| Tên mô hình (Hugging Face ID) | Nhóm / Kiến trúc | Ghi chú |
| :--- | :--- | :--- |
| `BAAI/bge-m3` | Multilingual (M3-Embedding) | Hỗ trợ đa ngôn ngữ, ngữ cảnh dài |
| `intfloat/multilingual-e5-large` | Multilingual E5 (Large) | Dùng tiền tố `query:` / `passage:` |
| `intfloat/multilingual-e5-base` | Multilingual E5 (Base) | Dùng tiền tố `query:` / `passage:` |
| `Alibaba-NLP/gte-multilingual-base` | GTE Multilingual | Mô hình gọn nhẹ, hỗ trợ tiếng Việt |
| `Qwen/Qwen3-Embedding-0.6B` | Qwen3 Embedding | Hỗ trợ instruction-aware query |
| `dangvantuan/vietnamese-document-embedding` | Vietnamese Specialized | Tối ưu riêng cho văn bản tiếng Việt |
| `bkai-foundation-models/vietnamese-bi-encoder` | Vietnamese Bi-Encoder | Kết hợp tách từ tiếng Việt (`pyvi`) |
| `sentence-transformers/paraphrase-multilingual-mpnet-base-v2` | Multilingual MPNet | Baseline đa ngôn ngữ phổ biến |

---

## Phương pháp & Chỉ số đánh giá (Methodology & Metrics)

### 1. Chiến lược truy xuất
* **Dense Retrieval**: Tính độ tương đồng Cosine trên vector embedding đã chuẩn hóa (L_2-normalized).
* **Sparse Retrieval (BM25)**: Sử dụng `rank_bm25` (BM25Okapi) kết hợp bộ tách từ tiếng Việt `pyvi` (`ViTokenizer`).
* **Hybrid Retrieval (RRF)**: Kết hợp bảng xếp hạng từ Dense và BM25 theo công thức Reciprocal Rank Fusion với hằng số k = 60.

### 2. Chỉ số đo lường
Đánh giá tại các ngưỡng $K \in \{1, 3, 5, 10\}$:
* **Hit Rate@K (Recall@K)**: Tỷ lệ truy vấn tìm thấy tài liệu đúng trong top $K$.
* **MRR@K (Mean Reciprocal Rank)**: Trung bình nghịch đảo thứ hạng của kết quả đúng đầu tiên.
* **nDCG@K (Normalized Discounted Cumulative Gain)**: Đánh giá chất lượng xếp hạng có tính đến vị trí xuất hiện.
* **Bootstrap Confidence Interval (`N_BOOT = 2000`)**: Ước lượng khoảng tin cậy 95% và kiểm định p-value khi so sánh các cặp mô hình.
* **Đo lường hiệu năng hệ thống**: Thời gian encode corpus (giây), độ trễ truy vấn (ms/query), và dung lượng bộ nhớ index (MB).

---

## Cấu trúc thư mục & Dữ liệu đầu vào

```text
├── danh_gia_embedding.ipynb        # Notebook chính chạy thực nghiệm & xuất báo cáo
├── medical_rag_dataset_v3_1.csv    # Dữ liệu văn bản y khoa (cần tải lên khi chạy)
├── bo_danh_gia_retrieval.csv       # Bộ câu hỏi kiểm thử retrieval (cần tải lên khi chạy)
└── so_sanh_embedding.xlsx          # File Excel kết quả tổng hợp sau khi chạy
