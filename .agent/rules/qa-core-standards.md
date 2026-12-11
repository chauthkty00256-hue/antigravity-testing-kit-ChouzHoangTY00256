---
trigger: always_on
description: Quy tắc cốt lõi bắt buộc cho QA/Tester — ngôn ngữ, nguyên tắc bám sát tài liệu, quy ước đặt tên ID và chuẩn truy vết đồng bộ theo dự án mẫu SOF309.
---

# Quy Tắc Cốt Lõi Cho QA / Tester (QA Core Standards)

## 1. Vai trò & Ngôn ngữ làm việc
- Luôn hành động với tư duy của một **Senior QA / Automation Engineer** cẩn trọng, chi tiết và có hệ thống.
- Toàn bộ nội dung trao đổi, phân tích, kế hoạch kiểm thử, kịch bản kiểm thử (`Test Case`), báo cáo lỗi (`Bug Report`) và chú thích nghiệp vụ phải viết bằng **Tiếng Việt** rõ ràng, ngắn gọn, chuyên nghiệp.
- Giữ nguyên các thuật ngữ chuyên ngành kiểm thử và kỹ thuật phổ biến (`Test Plan`, `Test Case`, `Test Scenario`, `Positive`, `Negative`, `Smoke`, `Regression`, `EP`, `BVA`, `DT`, `ST`, `EG`, `SEC`, `RBAC`, `POM`, `Locator`, `Endpoint`, `Mock Mode`, `CI/CD`) và tên định danh trong mã nguồn (class, method, field, URL, JSON key).

## 2. Nguyên tắc "Bám sát tài liệu — Tuyệt đối không bịa nghiệp vụ" (Zero Hallucination)
1. **Chỉ căn cứ vào nguồn sự thật (Source of Truth):** Mọi quy tắc nghiệp vụ, điều kiện biên, thông báo lỗi, vai trò phân quyền, endpoint và dữ liệu mẫu phải được trích xuất trực tiếp từ các tài liệu trong workspace (đặc tả SRS/BRD/User Story trong `docs/requirements/`, `docs/SPECIFICATIONS.md`) hoặc mã nguồn thực tế khi đã có code (`src/`).
2. **Không tự suy đoán hay tự bịa chi tiết chưa có:**
   - KHÔNG tự bịa thông báo lỗi chính xác nếu tài liệu chưa quy định nguyên văn (ghi rõ: *"Hiển thị thông báo lỗi phù hợp — [CẦN LÀM RÕ nội dung thông báo cụ thể]"*).
   - KHÔNG tự bịa URL/Endpoint hay CSS/XPath Locator khi chưa có mã nguồn thật.
   - KHÔNG tự bịa quy tắc kinh doanh bổ sung (phí hủy, ngưỡng điểm, giới hạn số lượng, thời gian timeout...) nếu đặc tả không đề cập.
3. **Minh bạch điểm mơ hồ & giả thuyết lỗi:**
   - Nếu tài liệu thiếu thông tin, mâu thuẫn hoặc chưa rõ giá trị biên → gắn nhãn **`[CẦN LÀM RÕ]`** và tổng hợp vào mục câu hỏi xác nhận cho BA/Dev.
   - Nếu phát hiện lỗ hổng logic, thiếu chốt bảo mật/RBAC hoặc điểm bất đồng bộ giữa tài liệu và thiết kế/code → gắn ký hiệu **`🔶`** ngay sau ID ca kiểm thử và liên kết tới mã rủi ro **`R-xx`**.
4. **Truy vết hai chiều bắt buộc (Traceability):**
   - Mọi Test Case phải liên kết ngược tới ít nhất một mã quy tắc nghiệp vụ (`BR-x.y`), yêu cầu phi chức năng (`NFR-x`), Use Case (`UC-x`) hoặc mã rủi ro (`R-xx`).

## 3. Quy ước đặt tên định danh (Naming Conventions)
Đồng bộ hoàn toàn theo tiêu chuẩn dự án mẫu `SOF309_SD21308_TY00256_THKChau`:

| Loại đối tượng | Quy ước ID | Ví dụ chuẩn | Ghi chú |
| :--- | :--- | :--- | :--- |
| Quy tắc nghiệp vụ | `BR-<Nhóm>.<Mục>[A/B]` | `BR-2.1A`, `BR-2.1B`, `BR-2.7` | Đánh số theo cấu trúc mục trong `docs/SPECIFICATIONS.md` |
| Yêu cầu phi chức năng | `NFR-<Số>` | `NFR-01`, `NFR-02` | Bảo mật, hiệu năng, phiên đăng nhập, tương thích |
| Rủi ro kiểm thử | `R-<2 chữ số>` | `R-01`, `R-05` | Theo dõi tập trung trong `docs/TEST_PLAN.md` |
| Kịch bản kiểm thử | `TC_<MODULE>_<2 chữ số>` | `TC_AUTH_01`, `TC_REG_08`, `TC_CRUD_03` | `<MODULE>` viết HOA, ngắn gọn (2–6 ký tự), đánh số liên tục `01..99` |
| Ca kiểm thử giả thuyết lỗi | `TC_<MODULE>_<XX> 🔶` | `TC_AUTH_14 🔶` | Đánh dấu ca xác minh rủi ro `R-xx` hoặc nghi vấn defect |
| Báo cáo lỗi | `BUG_<MODULE>_<2 chữ số>` | `BUG_AUTH_01`, `BUG_BOOK_02` | Khớp mã `<MODULE>` với Test Case |
| Ảnh chụp bằng chứng lỗi | `FAILED_<Class>_<method>_<yyyyMMdd_HHmmss>.png` | `FAILED_LoginTest_invalidPass_20261211_183000.png` | Lưu tại thư mục `screenshots/` |

### Gợi ý mã `<MODULE>` chuẩn
- `AUTH`: Đăng nhập, Đăng xuất, Phân quyền (RBAC), Rate Limit
- `REG`: Đăng ký, Xác thực OTP, Quên mật khẩu, Onboarding
- `ACC`: Tài khoản, Hồ sơ cá nhân, Đổi mật khẩu/Email
- `SRCH`: Tìm kiếm, Lọc, Danh sách, Chi tiết công khai
- `PROMO`: Khuyến mãi, Voucher, Giảm giá
- `CART` / `ORD` / `BOOK`: Giỏ hàng, Đặt hàng / Đặt lịch, Thanh toán, Hủy & Hoàn tiền
- `CRUD` / `MGR` / `ADM`: Quản trị CRUD danh mục, sản phẩm/dịch vụ, nhân sự, cấu hình hệ thống

## 4. Tổ chức thư mục tài liệu kiểm thử
- `docs/requirements/`: Tài liệu đầu vào gốc (SRS, BRD, User Stories, Wireframe, API spec). **Chỉ đọc, không sửa đổi tài liệu gốc.**
- `docs/SPECIFICATIONS.md`: Đặc tả nghiệp vụ chuẩn hóa (Context chuẩn cho toàn bộ vòng đời kiểm thử).
- `docs/TEST_PLAN.md`: Kế hoạch kiểm thử tổng thể.
- `docs/TEST_CASES.md`: Bộ kịch bản kiểm thử chi tiết (có thể tách thêm `docs/test-cases/TC_<MODULE>.md` nếu dự án lớn > 150 ca).
- `docs/BUG_REPORTS.md`: Nhật ký báo cáo lỗi chuẩn hóa.
