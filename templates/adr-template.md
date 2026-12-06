# Architecture Decision Record (ADR)

ADR ghi lại **lý do** của mỗi quyết định kỹ thuật quan trọng. Khi có người join sau hoặc team muốn đổi hướng, họ hiểu tại sao quyết định đó được đưa ra thay vì đoán mò.

---

## ADR-[NNN]: [Tiêu đề quyết định]

**Ngày:** DD/MM/YYYY  
**Người đề xuất:** [Tên Tech Lead / Architect]  
**Trạng thái:** Proposed / Accepted / Deprecated / Superseded by ADR-[NNN]

---

## Context (Bối cảnh)

> Mô tả vấn đề hoặc tình huống đang gặp. Tại sao cần đưa ra quyết định này?

[Ví dụ: Hệ thống cần lưu trữ cấu hình giao diện POS (màu sắc, logo, layout) cho từng cửa hàng. Cấu hình này thay đổi thường xuyên theo yêu cầu khách hàng và cần truy xuất nhanh khi tải màn hình POS.]

---

## Decision (Quyết định)

> Quyết định được đưa ra là gì?

[Ví dụ: Lưu cấu hình giao diện dưới dạng JSON trong cột `config JSONB` của bảng `stores` trong PostgreSQL, không tạo bảng riêng.]

---

## Options Considered (Các phương án đã xem xét)

**Phương án 1: [Tên]**
- Mô tả: [...]
- Ưu điểm: [...]
- Nhược điểm: [...]

**Phương án 2: [Tên]**
- Mô tả: [...]
- Ưu điểm: [...]
- Nhược điểm: [...]

**Phương án 3: [Tên]** *(được chọn)*
- Mô tả: [...]
- Ưu điểm: [...]
- Nhược điểm: [...]

---

## Consequences (Hệ quả)

**Tích cực:**
- [Điều tốt khi áp dụng quyết định này]

**Tiêu cực / Đánh đổi:**
- [Điều phải chấp nhận, giới hạn khi áp dụng]

**Rủi ro:**
- [Rủi ro cần theo dõi]

---

## Ví dụ điền đầy đủ

---

## ADR-001: Dùng PostgreSQL thay vì MongoDB

**Ngày:** 10/01/2024  
**Người đề xuất:** Nguyễn Văn A (Tech Lead)  
**Trạng thái:** Accepted

## Context

Hệ thống POS cần lưu trữ dữ liệu giao dịch (đơn hàng, thanh toán, tồn kho). Dữ liệu có nhiều quan hệ chặt chẽ giữa các entity. Tính nhất quán của dữ liệu giao dịch là yêu cầu hàng đầu.

## Decision

Sử dụng PostgreSQL 15 làm database chính.

## Options Considered

**MongoDB:**
- Ưu: Schema linh hoạt, horizontal scaling dễ
- Nhược: Không có ACID transaction đầy đủ, JOIN không hiệu quả

**MySQL:**
- Ưu: Phổ biến, nhiều tài liệu
- Nhược: Một số tính năng kém PostgreSQL (JSONB, full-text search)

**PostgreSQL:** *(được chọn)*
- Ưu: ACID transactions, JSONB khi cần linh hoạt, full-text search, hiệu năng tốt
- Nhược: Horizontal scaling khó hơn MongoDB

## Consequences

**Tích cực:**
- Đảm bảo tính nhất quán dữ liệu giao dịch
- JOIN query hiệu quả giữa orders, products, inventory

**Tiêu cực:**
- Nếu cần scale horizontally sau này, phải dùng read replicas
- Schema migration cần cẩn thận hơn

---

## Danh sách ADR trong dự án

| ADR | Tiêu đề | Ngày | Trạng thái |
|-----|---------|------|-----------|
| ADR-001 | | | |
| ADR-002 | | | |
