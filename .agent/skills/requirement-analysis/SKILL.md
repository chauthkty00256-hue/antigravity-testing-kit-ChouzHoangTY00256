---
name: requirement-analysis
description: >-
  Phân tích tài liệu đặc tả yêu cầu (SRS, BRD, User Story, API spec, Wireframe) trong workspace để trích xuất
  vai trò (RBAC), quy tắc nghiệp vụ (BR/NFR), ràng buộc dữ liệu, sơ đồ trạng thái, điểm mơ hồ và rủi ro kiểm thử,
  chuẩn hóa thành docs/SPECIFICATIONS.md. Sử dụng khi bắt đầu dự án mới, có tài liệu yêu cầu mới hoặc khi đặc tả thay đổi.
---

# Kỹ Năng Phân Tích Tài Liệu Đặc Tả (Requirement Analysis)

## Mục tiêu
Chuyển đổi các tài liệu yêu cầu thô (SRS/BRD/User Story/Ghi chú nghiệp vụ) thành một bản đặc tả kiểm thử chuẩn hóa (`docs/SPECIFICATIONS.md`) làm nguồn sự thật (Source of Truth) cho toàn bộ giai đoạn lập Test Plan, thiết kế Test Case và Automation sau này.

## Quy trình thực hiện

### Bước 1: Kiểm kê tài liệu đầu vào
1. Quét toàn bộ file trong `docs/requirements/` (và thư mục gốc nếu người dùng đặt tài liệu ở đó).
2. Liệt kê danh sách file tìm thấy (tên file, định dạng, phiên bản/ngày nếu có).
3. Nếu một file có định dạng nhị phân khó đọc trực tiếp (`.docx`, `.pdf`, `.xlsx`, ảnh wireframe), thông báo rõ hoặc dùng công cụ đọc phù hợp — tuyệt đối không suy đoán nội dung chưa đọc được.

### Bước 2: Trích xuất cấu trúc hệ thống & Quy tắc nghiệp vụ
Đọc kỹ từng tài liệu và trích xuất đủ 6 nhóm thông tin sau:

1. **Tổng quan dự án & Hệ thống vai trò (Roles / RBAC Matrix):**
   - Liệt kê từng vai trò (`RoleID` nếu có, tên vai trò, trang chủ mặc định, phạm vi quyền, giới hạn dữ liệu theo chi nhánh/tenant nếu có).
2. **Danh sách phân hệ / Module & Mã viết tắt `<MODULE>`:**
   - Ánh xạ từng phân hệ về mã chuẩn (`AUTH`, `REG`, `ACC`, `SRCH`, `PROMO`, `BOOK`/`ORD`, `CRUD`/`MGR`, `ADM`...).
3. **Quy tắc nghiệp vụ chi tiết (`BR-x.y`):**
   - Đánh mã nhất quán theo nhóm (VD: `BR-2.1A`, `BR-2.1B`, `BR-2.2A`...).
   - Với mỗi chức năng, lập **Bảng trường dữ liệu & Validation**:
     `| Trường | Bắt buộc | Kiểu & Ràng buộc (Min/Max/Regex/Trùng lặp) | Thông báo lỗi (theo tài liệu) |`
   - Ghi nhận rõ thứ tự kiểm tra, giá trị mặc định, điều kiện tiên quyết và tác động lên trạng thái dữ liệu.
4. **Vòng đời & Chuyển trạng thái (State Transitions):**
   - Liệt kê các thực thể có trạng thái (Đơn hàng/Đặt lịch, Tài khoản, Duyệt đối tác, Khuyến mãi, Kho hàng...) kèm điều kiện chuyển hợp lệ và các chuyển đổi bị cấm.
5. **Yêu cầu phi chức năng (`NFR-xx`):**
   - Bảo mật (mã hóa mật khẩu, session timeout, rate limit, upload MIME/dung lượng, RBAC), hiệu năng, tương thích trình duyệt, phụ thuộc dịch vụ bên thứ ba (cổng thanh toán, SMTP, lưu trữ ảnh, bản đồ...).
6. **Danh sách Điểm mơ hồ (`[CẦN LÀM RÕ]`) & Rủi ro sơ bộ (`R-xx`):**
   - Chỉ ra mọi lỗ hổng đặc tả: thiếu giá trị biên, thiếu thông báo lỗi, mâu thuẫn giữa các tài liệu, thiếu quy định phân quyền hoặc xử lý ngoại lệ.
   - Đề xuất câu hỏi cụ thể cho BA/PO/Dev để chốt trước khi bước vào kiểm thử chính thức.

### Bước 3: Xuất `docs/SPECIFICATIONS.md` và tự kiểm tra
1. Ghi kết quả vào `docs/SPECIFICATIONS.md` theo cấu trúc chuẩn của dự án mẫu.
2. **Checklist tự kiểm tra trước khi hoàn tất:**
   - [ ] Mọi con số, giới hạn biên, tên vai trò, thông báo lỗi đều có nguồn trích dẫn từ tài liệu đầu vào.
   - [ ] Không có chi tiết nào bị tự bịa thêm; mọi điểm thiếu đều gắn nhãn `[CẦN LÀM RÕ]`.
   - [ ] Mỗi quy tắc nghiệp vụ đều có mã `BR-x.y` và mỗi rủi ro đều có mã `R-xx` để các bước sau truy vết trực tiếp.
