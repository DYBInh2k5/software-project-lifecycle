# Vai trò: Stakeholder / Client / End-user

## Tổng quan
**Stakeholder** là bất kỳ cá nhân hoặc tổ chức nào **bị ảnh hưởng bởi dự án hoặc có quyền tác động đến dự án** (Khách hàng trả tiền, Ban Giám Đốc, Trưởng phòng nghiệp vụ, Người dùng cuối). Hiểu rõ cách làm việc với Stakeholder giúp team tránh được tình trạng *"code xong đúng yêu cầu nhưng khách hàng không dùng"*.

---

## Phân loại Stakeholder (Ma trận Power – Interest)
Không phải Stakeholder nào cũng cần chăm sóc giống nhau:
- **Quyền lực cao + Quan tâm cao (Manage Closely):** Khách hàng ký hợp đồng, PO, Giám đốc sản phẩm → Phải họp định kỳ, báo cáo sát sao và xin duyệt mọi thay đổi lớn.
- **Quyền lực cao + Quan tâm ít (Keep Satisfied):** Ban Giám Đốc, Nhà đầu tư → Chỉ gửi báo cáo tóm tắt (Executive Summary) theo tháng/cột mốc lớn.
- **Quyền lực thấp + Quan tâm cao (Keep Informed):** Nhân viên vận hành, người dùng cuối → Cho dùng thử sớm, lắng nghe góp ý để cải thiện UX.
- **Quyền lực thấp + Quan tâm ít (Monitor):** Các phòng ban ít liên quan → Gửi thông báo chung khi Go-live.

---

## Stakeholder tham gia ở giai đoạn nào?

| Giai đoạn | Việc Stakeholder làm |
|-----------|----------------------|
| Sales & Requirement | Nêu bài toán kinh doanh, ngân sách kỳ vọng và thời hạn mong muốn |
| Business Analysis | Tham gia phỏng vấn/workshop với BA, duyệt tài liệu BRD/SRS |
| System Design | Duyệt giao diện UI/UX (Prototype trên Figma) |
| UAT | **Chủ lực** – trực tiếp dùng thử trên môi trường UAT và ký nghiệm thu |
| Maintenance | Đưa ra phản hồi thực tế sau khi vận hành và đề xuất nâng cấp |

---

## Cách làm việc hiệu quả với Stakeholder

### 1. Quản lý kỳ vọng (Expectation Management)
- **Tam giác quản lý dự án (Scope – Time – Cost):** Không thể đòi *thêm tính năng (Scope)* mà vẫn giữ nguyên *thời gian (Time)* và *chi phí (Cost)*.
- **Minh bạch sớm:** Nếu có nguy cơ trễ deadline, báo cho Stakeholder ngay khi phát hiện kèm phương án xử lý (cắt bớt tính năng phụ hoặc dời lịch), tuyệt đối không giấu đến sát ngày giao mới báo.

### 2. Xử lý khi Stakeholder đổi ý giữa chừng (Scope Creep)
- Không từ chối thẳng thừng (*"Không làm được"*), cũng không tự ý làm miễn phí (*"Ok để em làm thêm cho"*).
- Ghi nhận yêu cầu vào **Change Request (CR)**, đánh giá tác động (mất thêm bao nhiêu ngày, chi phí bao nhiêu) để Stakeholder tự chọn: *Làm ngay (tăng phí/dời lịch)* hay *Đưa vào Phase 2*.

### 3. Nói bằng ngôn ngữ giá trị, không nói ngôn ngữ kỹ thuật
- ❌ *"Team đang refactor lại database index và tối ưu Redis cache để giảm query time."*
- ✅ *"Team đang tối ưu hệ thống để trang báo cáo doanh thu tải nhanh gấp 3 lần cho anh/chị."*

---

## Sai lầm thường gặp khi làm việc với Stakeholder
1. **Chỉ nói chuyện với sếp của khách hàng, quên hỏi người dùng thật (End-user):** Sếp duyệt xong đến lúc bàn giao, nhân viên trực tiếp dùng lại chê khó thao tác.
2. **Thỏa thuận miệng không ghi lại:** Sau này xảy ra tranh chấp về phạm vi hợp đồng (Scope) mà không có bằng chứng đối chiếu (Meeting Minutes / Email xác nhận).
