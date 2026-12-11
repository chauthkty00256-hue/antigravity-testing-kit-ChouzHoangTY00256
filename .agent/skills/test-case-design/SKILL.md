---
name: test-case-design
description: >-
  Thiết kế Test Scenario và bộ Test Case chi tiết theo chuẩn 10 cột từ docs/SPECIFICATIONS.md và docs/TEST_PLAN.md,
  áp dụng các kỹ thuật EP, BVA, DT, ST, EG, SEC (RBAC) và đảm bảo truy vết 100% về mã BR/NFR/R-xx.
  Sử dụng khi cần sinh test case theo module hoặc toàn bộ dự án.
---

# Kỹ Năng Thiết Kế Test Scenario & Test Case (Test Case Design)

## Mục tiêu
Xây dựng bộ kịch bản kiểm thử (`docs/TEST_CASES.md`) có độ phủ cao, không trùng lặp, truy vết ngược đầy đủ về `BR/NFR/R-xx` và sẵn sàng chuyển đổi sang Unit Test / Automation UI Test khi dự án có mã nguồn.

## Quy trình thiết kế 5 bước

### Bước 1: Nạp ngữ cảnh bắt buộc
1. Đọc `docs/SPECIFICATIONS.md` (đặc biệt mục quy tắc nghiệp vụ của module đang thiết kế và danh sách điểm mơ hồ/rủi ro).
2. Đọc `docs/TEST_PLAN.md` (nếu đã có) để khớp phạm vi In-Scope/Out-of-Scope, dữ liệu nền và bảng rủi ro `R-xx`.
3. Nếu chưa có `docs/SPECIFICATIONS.md`, yêu cầu hoặc chạy phân tích tài liệu gốc trong `docs/requirements/` trước.

### Bước 2: Phủ đủ 6 kỹ thuật kiểm thử chuẩn cho từng Module
Với mỗi chức năng trong module, rà soát và sinh kịch bản theo checklist kỹ thuật:

1. **Happy Path & Phân vùng tương đương (`EP`):**
   - Ít nhất 1 ca Positive đại diện cho mỗi phân vùng hợp lệ (mọi vai trò, mọi phương thức đầu vào hợp lệ, VD: đăng nhập bằng username/email/SĐT).
   - Các ca Negative cho từng phân vùng không hợp lệ (rỗng, chỉ khoảng trắng, sai định dạng, sai kiểu dữ liệu).
2. **Phân tích giá trị biên (`BVA`):**
   - Áp dụng cho mọi trường có giới hạn độ dài, khoảng số, thời gian, số lần thử, dung lượng file: kiểm tra `min - 1`, `min`, `max`, `max + 1`.
   - Ví dụ mẫu: mật khẩu `7`/`8` ký tự, họ tên `1`/`2`/`100`/`101` ký tự, số lượng `-1`/`0`/`1`, phần trăm `0`/`100`/`101`, rate limit lần thứ `N` vs `N+1`.
3. **Bảng quyết định (`DT`):**
   - Áp dụng cho nghiệp vụ nhiều điều kiện kết hợp (tính giá theo khung giờ, áp dụng mã khuyến mãi đa điều kiện, biểu phí hủy/hoàn tiền theo mốc thời gian, điều kiện duyệt/từ chối).
4. **Chuyển trạng thái (`ST`):**
   - Kiểm tra cả chuyển trạng thái hợp lệ (VD: `Chờ xác nhận → Đã xác nhận → Đang sử dụng → Hoàn thành`) và chuyển đổi bị cấm (thao tác trên bản ghi đã hủy/quá hạn/xóa mềm, truy cập lại sau khi đăng xuất).
5. **Đoán lỗi (`EG`):**
   - Trùng lặp dữ liệu theo biến thể (VD: SĐT `0...` vs `+84...` vs `84...`, email hoa/thường, mã khuyến mãi có khoảng trắng).
   - Trường `null`/thiếu quan hệ (VD: Manager chưa gán chi nhánh `coSoId = null`), thao tác double-submit, xóa bản ghi đang bị ràng buộc khóa ngoại.
6. **Bảo mật & Phân quyền (`SEC` / `RBAC`):**
   - Guest truy cập trang/API cần đăng nhập.
   - Truy cập chéo vai trò (Customer vào route Staff/Manager/Admin; Staff vào route Admin).
   - Cô lập dữ liệu theo phạm vi (Manager cơ sở A tác động dữ liệu cơ sở B — IDOR).
   - Chống dò tài khoản (thông báo lỗi chung khi sai mật khẩu hoặc tài khoản không tồn tại), Open Redirect (`?redirect=//evil.com`), Rate Limit, tải lên file sai MIME/magic bytes.

### Bước 3: Phân mức ưu tiên (RBT) & Gán tầng thực thi
- Gắn nhãn `P · Kỹ thuật · Tầng` cho từng ca:
  - **Ưu tiên:** `P1` (cốt lõi, Smoke, RBAC, tiền bạc/dữ liệu trọng yếu) · `P2` (biên, hồi quy, luồng phụ) · `P3` (hiếm gặp, ưu tiên thấp).
  - **Tầng thực thi dự kiến:**
    - `Unit`: Validation, công thức tính giá/khuyến mãi, rate limit, điều kiện rẽ nhánh Controller/Service.
    - `Integ`: Luồng tương tác DB/Session/nhiều Service với nhau.
    - `UI`: Luồng End-to-End cốt lõi, form tương tác người dùng, CRUD giao diện, kiểm thử đa vai trò qua trình duyệt.
    - `Manual` / `Tĩnh`: Trải nghiệm trực quan, dịch vụ bên thứ ba không mock được, rà soát code tĩnh.

### Bước 4: Đánh dấu giả thuyết lỗi & Điểm chưa rõ
- Với ca kiểm tra rủi ro `R-xx` hoặc nghi vấn thiếu chốt bảo mật/lệch tài liệu → thêm ký hiệu **`🔶`** sau ID (`TC_AUTH_14 🔶`) và ghi rõ giả thuyết lỗi trong cột `Kết quả mong đợi`.
- Với chi tiết đặc tả chưa chốt → ghi rõ `[CẦN LÀM RÕ]`, không tự bịa message hay hành vi.

### Bước 5: Xuất bảng 10 cột & Ma trận truy vết (Traceability)
1. Ghi đúng định dạng bảng 10 cột theo rule `test-artifacts-format.md`.
2. Cuối phần xuất, luôn đính kèm **Tóm tắt độ phủ & Ma trận truy vết**:
   - Tổng số ca theo module, phân bổ `Positive / Negative`, `P1 / P2 / P3`, và `Unit / Integ / UI / Manual`.
   - Kiểm tra 100% mã `BR/NFR/R-xx` trong phạm vi module đã có Test Case bao phủ (chỉ rõ mã nào chưa có nếu có).
