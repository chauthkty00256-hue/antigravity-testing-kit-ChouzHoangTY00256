---
name: bug-reporting
description: >-
  Phân tích sự cố kiểm thử (từ kết quả manual, log stacktrace hoặc ảnh lỗi screenshots/FAILED_*.png),
  phân loại mức độ nghiêm trọng/ưu tiên, đối chiếu với BR/NFR và TC_ID, sau đó lập Bug Report chuẩn hóa
  trong docs/BUG_REPORTS.md. Sử dụng khi phát hiện lỗi trong quá trình test hoặc review đặc tả/mã nguồn.
---

# Kỹ Năng Lập Báo Cáo Lỗi Chuẩn Hóa (Bug Reporting)

## Mục tiêu
Biến mọi phát hiện lỗi (từ kiểm thử thủ công, Unit Test, Selenium E2E hay rà soát mã nguồn) thành một **Bug Report** sắc bén, tái hiện được ngay ở lần đầu và truy vết rõ ràng về `TC_ID` và `BR/NFR`.

## Quy trình thực hiện

### Bước 1: Thu thập & Xác minh bằng chứng
1. Đọc thông tin người dùng cung cấp: mô tả hiện tượng, Test Case liên quan (`TC_<MODULE>_<XX>`), log lỗi/stacktrace, HTTP status/response, hoặc ảnh chụp (`screenshots/FAILED_*.png`).
2. Đối chiếu với `docs/SPECIFICATIONS.md` và `docs/TEST_CASES.md` để xác nhận đây là **lỗi thật (Defect)** chứ không phải hiểu nhầm nghiệp vụ hay dữ liệu test sai.
3. Nếu thiếu thông tin quan trọng để tái hiện (môi trường, tài khoản/vai trò, bước thao tác, kết quả thực tế), liệt kê rõ các mục thiếu với nhãn `[CẦN BỔ SUNG]`.

### Bước 2: Phân loại Severity & Priority
- **Severity (Mức độ nghiêm trọng kỹ thuật/nghiệp vụ):**
  - `Critical`: Sập ứng dụng/500 trên luồng chính, lỗ hổng bảo mật/vượt quyền RBAC, sai lệch tiền bạc/mất dữ liệu, chặn toàn bộ quá trình kiểm thử.
  - `High`: Chức năng chính hoạt động sai đặc tả, không có giải pháp thay thế (workaround).
  - `Medium`: Lỗi chức năng phụ hoặc lỗi validation/thông báo nhưng có workaround.
  - `Low`: Lỗi giao diện nhẹ, chính tả, căn chỉnh không ảnh hưởng nghiệp vụ.
- **Priority (Thứ tự ưu tiên xử lý):** `P1` (sửa ngay lập tức) · `P2` (sửa trong sprint/đợt phát hành hiện tại) · `P3` (xếp backlog).

### Bước 3: Ghi nhận vào `docs/BUG_REPORTS.md`
1. Kiểm tra ID lớn nhất hiện có trong `docs/BUG_REPORTS.md` cho module tương ứng để cấp mã tiếp theo `BUG_<MODULE>_<XX>`.
2. Viết đầy đủ các trường theo đúng mẫu trong rule `test-artifacts-format.md`:
   - Tiêu đề dạng `[<Module>] <Tóm tắt ngắn gọn hiện tượng & điều kiện>`
   - Bảng thuộc tính (ID, Severity, Priority, Trạng thái `Open`, Liên kết `TC_ID · BR/NFR`, Môi trường)
   - Điều kiện tiên quyết, Các bước tái hiện đánh số rõ ràng, Dữ liệu kiểm thử, Kết quả thực tế, Kết quả mong đợi (trích đúng BR), Bằng chứng và Ghi chú kỹ thuật.
3. Nếu lỗi ứng với một ca trong `docs/TEST_CASES.md`, đề xuất cập nhật cột `Trạng thái` của ca đó sang `Fail` (chỉ cập nhật khi người dùng xác nhận hoặc yêu cầu đồng bộ).
