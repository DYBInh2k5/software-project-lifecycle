# Vai trò: AI / ML Engineer

## Tổng quan
Trong các dự án phần mềm hiện đại, **AI / ML Engineer** là người đưa trí tuệ nhân tạo vào sản phẩm — từ các bài toán truyền thống (dự đoán, gợi ý sản phẩm, phân loại ảnh) đến ứng dụng **GenAI / LLM** (Chatbot, RAG tìm kiếm tài liệu nội bộ, AI Agent tự động hóa).

---

## Tham gia ở giai đoạn nào?

| Giai đoạn | Việc AI / ML Engineer làm |
|-----------|---------------------------|
| Business Analysis | Đánh giá bài toán có *thực sự cần AI* không hay chỉ cần logic/rule bình thường |
| System Design | Thiết kế kiến trúc AI (chọn Model, Vector Database, chiến lược RAG/Fine-tuning, ước tính chi phí API/GPU) |
| Development | Thu thập & làm sạch dữ liệu, huấn luyện/tinh chỉnh model hoặc tích hợp LLM API, viết Prompt Engineering |
| Testing | Đánh giá độ chính xác (Accuracy, F1-score) hoặc chất lượng câu trả lời LLM (Hallucination, Latency, Cost) |
| Deployment | Triển khai model lên production (MLOps), theo dõi model drift & tối ưu chi phí token/GPU |

---

## Công việc chi tiết

### 1. Với bài toán Machine Learning truyền thống
- Chuẩn bị & làm sạch dữ liệu (Data Preprocessing, Feature Engineering).
- Huấn luyện model (Scikit-learn, PyTorch, TensorFlow), tinh chỉnh siêu tham số (Hyperparameter Tuning).
- Đóng gói model thành API (FastAPI) để Backend gọi.

### 2. Với bài toán Generative AI / LLM
- **Prompt Engineering & Guardrails:** Thiết kế prompt chuẩn xác, kiểm soát đầu ra (JSON format) và chặn các nội dung độc hại/sai lệch (Prompt Injection).
- **RAG (Retrieval-Augmented Generation):** Chunking tài liệu, tạo Embeddings, lưu vào Vector Database (Pinecone, Qdrant, pgvector) để AI trả lời dựa trên dữ liệu riêng của doanh nghiệp.
- **Evaluation (Evals):** Xây dựng bộ test tự động để đo tỷ lệ ảo giác (Hallucination), độ trễ (Latency) và chi phí token mỗi request.

---

## Kỹ năng cần thiết
- **Ngôn ngữ & Framework:** Python, PyTorch/TensorFlow, LangChain/LlamaIndex, HuggingFace.
- **Dữ liệu & Hạ tầng:** SQL, Vector DB, Docker, GPU Cloud (AWS SageMaker, GCP Vertex AI).
- **Tư duy sản phẩm:** Biết cân bằng giữa *độ thông minh của AI* với *chi phí vận hành và tốc độ phản hồi*.
