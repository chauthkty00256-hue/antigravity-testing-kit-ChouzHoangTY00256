---
description: Quét và phân tích toàn bộ tài liệu đặc tả (SRS/BRD/User Story) trong workspace để chuẩn hóa thành docs/SPECIFICATIONS.md, danh sách điểm mơ hồ và bảng rủi ro sơ bộ.
---

# Quy Trình Quét & Phân Tích Tài Liệu Đặc Tả (`/analyze-docs`)

Kích hoạt skill `requirement-analysis` và tuân thủ tuyệt đối các quy tắc trong `.agent/rules/qa-core-standards.md`.

## Các bước thực hiện

### Bước 1: Quét tài liệu trong workspace
- Tìm toàn bộ file tài liệu đặc tả/yêu cầu trong `docs/requirements/` (và thư mục gốc dự án, loại trừ `.agent/`, `.git/`, `README.md` của bộ kit).
- Liệt kê rõ danh sách file đã phát hiện và định dạng từng file.
- Nếu chưa tìm thấy file đặc tả nào, dừng lại và hướng dẫn người dùng đặt file tài liệu (`.md`, `.txt`, `.pdf`, `.docx`...) vào `docs/requirements/` rồi chạy lại `/analyze-docs`.

### Bước 2: Đọc kỹ & Trích xuất thông tin nghiệp vụ
- Đọc toàn bộ nội dung từng tài liệu đã tìm thấy (không bỏ sót bảng biểu, ràng buộc biên, ghi chú nhỏ).
- Trích xuất có cấu trúc:
  1. **Tổng quan dự án & Hệ thống vai trò (Roles / RBAC)**
  2. **Danh sách phân hệ / Module** kèm mã viết tắt chuẩn `<MODULE>` (VD: `AUTH`, `REG`, `ACC`, `BOOK`, `CRUD`...)
  3. **Quy tắc nghiệp vụ (`BR-x.y`)** kèm **Bảng trường dữ liệu & Validation** (bắt buộc, kiểu, biên min/max, regex, thông báo lỗi đúng theo tài liệu)
  4. **Vòng đời & Chuyển trạng thái (State Transitions)** của các thực thể chính
  5. **Yêu cầu phi chức năng (`NFR-xx`)** (bảo mật, rate limit, session, hiệu năng, tích hợp ngoài)
  6. **Dữ liệu nền mẫu** (nếu tài liệu có cung cấp)

### Bước 3: Phát hiện điểm mơ hồ & Rủi ro sơ bộ
- Liệt kê toàn bộ điểm thiếu, mâu thuẫn hoặc chưa rõ giá trị biên / thông báo lỗi dưới nhãn **`[CẦN LÀM RÕ]`** kèm câu hỏi cụ thể cho BA/Dev.
- Xác định các rủi ro kiểm thử ban đầu và đánh mã **`R-01`, `R-02`, ...** (mức độ `Cao` / `Trung bình` / `Thấp`).
- **Tuyệt đối không tự bịa nghiệp vụ** cho các phần còn thiếu.

### Bước 4: Xuất `docs/SPECIFICATIONS.md` & Báo cáo tóm tắt
- Tạo hoặc cập nhật file `docs/SPECIFICATIONS.md` đầy đủ, rõ ràng, dễ tra cứu.
- Trả về tóm tắt gồm:
  - Số lượng tài liệu đã đọc, danh sách Module & mã `<MODULE>` đề xuất
  - Tổng số `BR` / `NFR` đã trích xuất
  - Danh sách câu hỏi `[CẦN LÀM RÕ]` và rủi ro `R-xx` cần lưu ý
  - Gợi ý bước tiếp theo: chạy `/create-test-plan` hoặc `/generate-test-cases <MODULE>`.
