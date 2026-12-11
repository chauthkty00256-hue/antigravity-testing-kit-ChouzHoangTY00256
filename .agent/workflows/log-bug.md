---
description: Phân tích lỗi phát hiện khi kiểm thử (manual, unit test, Selenium hoặc review tài liệu/code) và ghi nhận Bug Report chuẩn hóa vào docs/BUG_REPORTS.md.
---

# Quy Trình Ghi Nhận Báo Cáo Lỗi (`/log-bug`)

Kích hoạt skill `bug-reporting` và tuân thủ `.agent/rules/qa-core-standards.md` cùng `.agent/rules/test-artifacts-format.md`.

## Các bước thực hiện

### Bước 1: Thu thập & Đối chiếu đặc tả
- Đọc mô tả lỗi, log/stacktrace hoặc ảnh chụp màn hình (`screenshots/FAILED_*.png`) mà người dùng cung cấp.
- Đối chiếu với `docs/SPECIFICATIONS.md` và `docs/TEST_CASES.md` để xác định chính xác `TC_<MODULE>_<XX>` và mã `BR / NFR / R-xx` bị vi phạm.

### Bước 2: Đánh giá mức độ & Cấp mã lỗi
- Xác định `Severity` (`Critical` / `High` / `Medium` / `Low`) và `Priority` (`P1` / `P2` / `P3`).
- Kiểm tra `docs/BUG_REPORTS.md` (nếu đã có) để cấp ID tiếp theo dạng `BUG_<MODULE>_<XX>`.

### Bước 3: Ghi Bug Report chuẩn hóa
- Ghi vào `docs/BUG_REPORTS.md` theo đúng mẫu chuẩn (Tiêu đề `[Module] ...`, bảng thuộc tính, Preconditions, Steps to Reproduce, Test Data, Actual Result vs Expected Result, Evidence, Ghi chú kỹ thuật).
- Nếu thiếu thông tin tái hiện, đánh dấu rõ `[CẦN BỔ SUNG]` và hỏi lại người dùng.
- Đề xuất cập nhật trạng thái `Fail` cho `TC_<MODULE>_<XX>` tương ứng trong `docs/TEST_CASES.md`.
