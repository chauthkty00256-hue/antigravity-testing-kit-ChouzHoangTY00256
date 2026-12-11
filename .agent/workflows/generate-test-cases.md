---
description: Sinh bộ kịch bản kiểm thử chi tiết (Test Cases) theo từng module hoặc toàn hệ thống vào docs/TEST_CASES.md theo đúng bảng 10 cột chuẩn, phủ EP/BVA/DT/ST/EG/SEC và truy vết BR/NFR.
---

# Quy Trình Sinh Test Case Theo Module (`/generate-test-cases`)

Kích hoạt skill `test-case-design` và tuân thủ tuyệt đối `.agent/rules/qa-core-standards.md` cùng `.agent/rules/test-artifacts-format.md`.

## Cách gọi
- `/generate-test-cases <TÊN_MODULE>` (VD: `/generate-test-cases AUTH`, `/generate-test-cases Đăng ký`) — khuyên dùng để tối ưu độ sâu và ngữ cảnh.
- `/generate-test-cases ALL` — sinh lần lượt cho toàn bộ các module trong `docs/SPECIFICATIONS.md`.

## Các bước thực hiện

### Bước 1: Đọc ngữ cảnh & Xác định phạm vi Module
- Đọc `docs/SPECIFICATIONS.md` và `docs/TEST_PLAN.md` (nếu có).
- Đọc `docs/TEST_CASES.md` (nếu đã tồn tại) để kiểm tra mã `TC_<MODULE>_<XX>` lớn nhất hiện tại, tránh trùng ID và giữ nguyên phần đầu/bảng dữ liệu nền đã có.
- Xác định danh sách `BR`, `NFR`, `R-xx` thuộc module mục tiêu.

### Bước 2: Thiết kế kịch bản đa kỹ thuật
Với module mục tiêu, liệt kê và thiết kế đầy đủ các nhóm ca:
1. **Positive (`EP`)**: Luồng chính thành công cho mọi vai trò và phương thức hợp lệ.
2. **Boundary (`BVA`)**: Tất cả giá trị biên `min - 1`, `min`, `max`, `max + 1` được nêu trong đặc tả.
3. **Negative & Validation (`EP`, `EG`)**: Rỗng, khoảng trắng, sai định dạng, trùng lặp biến thể, thiếu điều kiện tiên quyết.
4. **Decision Table & State Transition (`DT`, `ST`)**: Tổ hợp nhiều điều kiện và chuyển đổi trạng thái hợp lệ/bị cấm.
5. **Security & RBAC (`SEC`)**: Truy cập chưa đăng nhập, truy cập chéo vai trò, cô lập dữ liệu theo phạm vi, rate limit, file upload giả MIME (nếu liên quan).
6. **Giả thuyết lỗi / Rủi ro (`🔶`)**: Gắn ký hiệu `🔶` cho các ca kiểm tra rủi ro `R-xx` hoặc lỗ hổng nghi vấn.

### Bước 3: Ghi/Cập nhật vào `docs/TEST_CASES.md`
- Nếu file chưa tồn tại: tạo đầy đủ Header, bảng "Cách đọc bảng", bảng "Dữ liệu nền" và mục `## 1. <TÊN PHÂN HỆ> (N CA)`.
- Nếu file đã tồn tại: bổ sung hoặc cập nhật đúng mục phân hệ tương ứng mà không làm mất các phân hệ khác, cập nhật lại tổng số ca ở phần đầu file.
- Bắt buộc dùng **đúng 10 cột chuẩn**:
  `| Test Case ID | Chức năng | Mô tả ca kiểm thử | Loại | Các bước thực hiện | Dữ liệu kiểm thử | Kết quả mong đợi | BR / NFR | P · Kỹ thuật · Tầng | Trạng thái |`
- Mọi ca mới đặt `Trạng thái` là `Chưa chạy`.

### Bước 4: Tự kiểm tra độ phủ & Trả báo cáo
- Kiểm tra chéo 100% `BR / NFR / R-xx` của module đã có ít nhất 1 `TC_ID` bao phủ.
- Trả về bảng thống kê nhanh: Tổng số ca vừa sinh, tỷ lệ `Positive / Negative`, số ca `P1 / P2 / P3`, phân bổ tầng (`Unit / Integ / UI / Manual`), và danh sách `[CẦN LÀM RÕ]` (nếu phát sinh).
