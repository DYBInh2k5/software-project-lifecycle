# Vai trò: AI / ML Engineer

## Tổng quan
Trong các dự án phần mềm hiện đại, **AI / ML Engineer** là người đưa trí tuệ nhân tạo vào sản phẩm — từ các bài toán Machine Learning truyền thống (dự đoán, gợi ý sản phẩm, phân loại ảnh/văn bản) đến ứng dụng **Generative AI / LLM** (Chatbot CSKH, RAG tìm kiếm tài liệu nội bộ, AI Agent tự động hóa quy trình).

---

## Tham gia ở giai đoạn nào?

| Giai đoạn | Việc AI / ML Engineer làm |
|-----------|---------------------------|
| Business Analysis | Đánh giá bài toán có *thực sự cần AI* không hay chỉ cần logic `if-else` / SQL là đủ |
| System Design | Thiết kế kiến trúc AI (chọn Model, Vector Database, chiến lược RAG/Fine-tuning, ước tính chi phí API/GPU) |
| Development | Thu thập & làm sạch dữ liệu, huấn luyện model hoặc tích hợp LLM API, viết Prompt & Guardrails |
| Testing | Đánh giá độ chính xác (Accuracy, F1-score) hoặc chất lượng LLM (Hallucination, Latency, Cost) |
| Deployment | Triển khai model lên production (MLOps), theo dõi model drift & tối ưu chi phí token/GPU |

---

## Công việc chi tiết

### 1. Với bài toán Machine Learning truyền thống
- **Data Preprocessing & Feature Engineering:** Làm sạch dữ liệu nhiễu, xử lý dữ liệu thiếu/mất cân bằng (Imbalanced Data).
- **Training & Evaluation:** Huấn luyện model (Scikit-learn, XGBoost, PyTorch, TensorFlow), chia tập Train/Validation/Test chuẩn để tránh học vẹt (Overfitting).
- **Serving:** Đóng gói model thành REST/gRPC API (FastAPI, Triton) để Backend gọi.

### 2. Với bài toán Generative AI / LLM
- **RAG (Retrieval-Augmented Generation):**
  - Cắt nhỏ tài liệu (Chunking), tạo Vector Embeddings, lưu vào Vector Database (`pgvector`, `Qdrant`, `Pinecone`).
  - Tìm kiếm kết hợp (Hybrid Search: Vector + Keyword) để AI trả lời chính xác dựa trên dữ liệu riêng của công ty, có trích dẫn nguồn.
- **Prompt Engineering & Guardrails:**
  - Thiết kế System Prompt rõ ràng, ép AI trả về đúng định dạng JSON (Structured Output).
  - Cài lớp kiểm duyệt (Guardrails) chống **Prompt Injection** và ngăn AI bịa đặt thông tin nhạy cảm.
- **Evaluation (Evals) & Tối ưu chi phí:**
  - Xây dựng bộ câu hỏi test tự động (Golden Dataset) để đo tỷ lệ **ảo giác (Hallucination)**, **độ trễ (Latency)** và **chi phí token**.
  - Dùng mô hình nhỏ/rẻ cho tác vụ đơn giản, chỉ dùng mô hình lớn cho tác vụ suy luận phức tạp.

---

## Cách phối hợp với các role khác
- **Với PO / BA:** Tư vấn kỳ vọng thực tế (AI không bao giờ chính xác 100% như code truyền thống, cần thiết kế UX dự phòng khi AI trả lời sai hoặc chậm).
- **Với Backend / Data Engineer:** Phối hợp lấy dữ liệu sạch từ Data Pipeline và tối ưu caching (Semantic Cache) cho API AI.
- **Với QA:** Phối hợp xây dựng bộ test đánh giá chất lượng câu trả lời AI (AI Evals) thay vì chỉ test `true/false` như phần mềm thường.

---

## Deliverables (Đầu ra chính)
- AI Architecture & Cost Estimation Document
- Trained Model / RAG Pipeline & Inference API
- Evaluation Report (Accuracy, Latency, Cost per 1,000 requests)

---

## Sai lầm thường gặp
1. **Dùng AI cho mọi thứ:** Bài toán chỉ cần 5 dòng code `if-else` hoặc tìm kiếm SQL nhưng vẫn cố nhét LLM vào gây chậm và tốn tiền.
2. **Không có bộ Eval:** Chỉnh prompt theo cảm tính — sửa được câu hỏi này thì hỏng câu hỏi khác mà không biết.
3. **Quên tính chi phí khi scale:** Demo cho 10 người hết 1 USD/ngày, nhưng khi 10,000 người dùng thật thì hóa đơn API tăng vọt ngoài tầm kiểm soát.
