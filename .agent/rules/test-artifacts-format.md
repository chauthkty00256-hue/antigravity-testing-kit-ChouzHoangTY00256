---
trigger: always_on
description: Quy định định dạng chuẩn cho Bảng Test Case (10 cột), Bảng Dữ liệu nền, Kế hoạch kiểm thử (Test Plan) và Báo cáo lỗi (Bug Report) đồng bộ theo dự án mẫu SOF309.
---

# Quy Chuẩn Định Dạng Tài Liệu Kiểm Thử (Test Artifacts Format)

## 1. Cấu trúc chuẩn `docs/TEST_CASES.md`

### 1.1. Phần đầu file (Header & Bảng hướng dẫn đọc)
Mỗi file `docs/TEST_CASES.md` phải bắt đầu bằng:
1. **Thông tin tổng quan:** Dự án, tài liệu tham chiếu (`docs/SPECIFICATIONS.md`, `docs/TEST_PLAN.md`), môi trường/giai đoạn hiện tại, tổng số ca kiểm thử, ngày cập nhật.
2. **Bảng "Cách đọc bảng"** giải thích ký hiệu `BR / NFR`, `P · Kỹ thuật · Tầng`, ký hiệu `🔶` và dữ liệu mẫu.
3. **Bảng "Dữ liệu nền (Baseline Test Data)"** (nếu tài liệu đã cung cấp): Tài khoản theo từng vai trò, dữ liệu danh mục/thực thể mẫu, mã khuyến mãi/OTP mẫu. Nếu chưa có dữ liệu cụ thể trong đặc tả, ghi rõ `Dữ liệu giả định theo ràng buộc đặc tả — cần đồng bộ khi có Mock DB`.

### 1.2. Bảng Test Case chuẩn 10 cột (BẮT BUỘC)
Mọi bảng Test Case chia theo từng phân hệ (`## 1. TÊN PHÂN HỆ (N CA)`) và dùng **đúng 10 cột** sau:

| Test Case ID | Chức năng | Mô tả ca kiểm thử | Loại | Các bước thực hiện | Dữ liệu kiểm thử | Kết quả mong đợi | BR / NFR | P · Kỹ thuật · Tầng | Trạng thái |
| :---: | :---: | :--- | :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| **TC_AUTH_01** | Đăng nhập | Mô tả ngắn gọn điều kiện & mục tiêu ca | Positive | 1. Bước 1<br>2. Bước 2<br>3. Bước 3 | Dữ liệu đầu vào cụ thể | Kết quả quan sát được (UI/API/DB/Session/Thông báo) | BR-2.1B | P1 · EP · Unit, UI | Chưa chạy |

#### Quy ước giá trị hợp lệ trong bảng:
- **Loại:** `Positive` | `Negative` | `Positive / Negative`
- **Các bước thực hiện:** Đánh số `1. ...<br>2. ...<br>3. ...`, viết ngắn gọn, hành động cụ thể, có thể lặp lại độc lập.
- **Mức ưu tiên (`P`):**
  - `P1`: Bắt buộc đạt (luồng cốt lõi, Smoke, bảo mật/RBAC, chặn phát hành).
  - `P2`: Hồi quy quan trọng (Regression, giá trị biên, quy tắc phụ).
  - `P3`: Chấp nhận rủi ro thấp / ca biên hiếm gặp / giao diện phụ.
- **Kỹ thuật kiểm thử:**
  - `EP`: Phân vùng tương đương (Equivalence Partitioning)
  - `BVA`: Phân tích giá trị biên (Boundary Value Analysis)
  - `DT`: Bảng quyết định (Decision Table)
  - `ST`: Chuyển trạng thái (State Transition)
  - `EG`: Đoán lỗi (Error Guessing)
  - `SEC`: Bảo mật, phân quyền RBAC, chống lạm dụng (Rate limit, Open Redirect, MIME)
- **Tầng thực thi:** `Unit` | `Integ` | `UI` | `Manual` | `Tĩnh` (có thể ghép nhiều tầng, VD: `Unit, UI`).
- **Trạng thái:** `Chưa chạy` | `Pass` | `Fail` | `Blocked` | `Skip` (có thể kèm ghi chú nghiêng nếu cần, VD: `Pass *(đã xác nhận lỗi)*`).

---

## 2. Cấu trúc chuẩn `docs/TEST_PLAN.md` (7 Mục — IEEE 829)
1. **Mục tiêu kiểm thử** (mục tiêu chức năng, Unit/UI Automation, RBAC, CI/CD)
2. **Phạm vi kiểm thử** (`2.1 Trong phạm vi — In-Scope`, `2.2 Ngoài phạm vi — Out-of-Scope`)
3. **Chiến lược kiểm thử** (Bảng ánh xạ Loại kiểm thử ↔ Phương pháp/Kỹ thuật ↔ Công cụ/Phạm vi thực thi)
4. **Tiêu chí Vào / Ra / Tạm dừng & Tiếp tục** (`Entry`, `Exit`, `Suspension / Resumption Criteria`)
5. **Môi trường & Dữ liệu kiểm thử** (Bảng so sánh Local vs CI/CD + Dữ liệu kiểm thử chuẩn)
6. **Quản lý Rủi ro & Biện pháp giảm thiểu** (Bảng: `Mã rủi ro (R-xx) | Mô tả rủi ro | Mức độ (Cao/Trung bình/Thấp) | Biện pháp giảm thiểu`)
7. **Lịch trình & Sản phẩm bàn giao** (Các giai đoạn từ Phân tích đặc tả → Thiết kế Test Case → Unit Test → UI Automation POM → CI/CD & Báo cáo)

---

## 3. Cấu trúc chuẩn Báo cáo Lỗi (`docs/BUG_REPORTS.md`)
Mỗi lỗi được ghi nhận theo mẫu thống nhất:

```markdown
### BUG_<MODULE>_<XX>: [<Tên Module>] <Mô tả lỗi ngắn gọn, nêu rõ điều kiện và hiện tượng>

| Thuộc tính | Giá trị |
| :--- | :--- |
| **ID Lỗi** | `BUG_<MODULE>_<XX>` |
| **Mức độ nghiêm trọng (Severity)** | `Critical` / `High` / `Medium` / `Low` |
| **Mức độ ưu tiên (Priority)** | `P1` / `P2` / `P3` |
| **Trạng thái** | `Open` / `In Progress` / `Fixed` / `Verified` / `Closed` / `Won't Fix` |
| **Liên kết truy vết** | `TC_<MODULE>_<XX>` · `BR-x.y` / `NFR-x` / `R-xx` |
| **Môi trường** | OS / Trình duyệt / Phiên bản app / Chế độ DB (VD: Mock Mode / Staging) |

- **Điều kiện tiên quyết (Preconditions):** ...
- **Các bước tái hiện (Steps to Reproduce):**
  1. ...
  2. ...
  3. ...
- **Dữ liệu kiểm thử:** ...
- **Kết quả thực tế (Actual Result):** Mô tả chính xác hành vi lỗi, mã HTTP, thông báo hoặc exception.
- **Kết quả mong đợi (Expected Result):** Trích đúng theo `BR/NFR` trong `docs/SPECIFICATIONS.md`.
- **Bằng chứng (Evidence):** Đường dẫn ảnh chụp (`screenshots/FAILED_...png`), stacktrace hoặc log liên quan.
- **Ghi chú kỹ thuật / Nguyên nhân nghi ngờ (nếu có):** File/dòng code hoặc giả thuyết kỹ thuật (không khẳng định khi chưa kiểm chứng).
```
