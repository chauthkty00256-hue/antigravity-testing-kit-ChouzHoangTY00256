---
description: Lập Kế hoạch Kiểm thử tổng thể (docs/TEST_PLAN.md) đầy đủ 7 mục chuẩn IEEE 829 & dự án mẫu SOF309 từ docs/SPECIFICATIONS.md.
---

# Quy Trình Tạo Kế Hoạch Kiểm Thử (`/create-test-plan`)

Tuân thủ chặt chẽ `.agent/rules/qa-core-standards.md` và `.agent/rules/test-artifacts-format.md`.

## Các bước thực hiện

### Bước 1: Kiểm tra tài liệu đầu vào
- Đọc `docs/SPECIFICATIONS.md` (và các file bổ sung trong `docs/requirements/` nếu cần).
- Nếu chưa có `docs/SPECIFICATIONS.md`, nhắc người dùng chạy `/analyze-docs` trước (hoặc xin phép phân tích trực tiếp từ `docs/requirements/`).

### Bước 2: Xây dựng đầy đủ 7 phần của `docs/TEST_PLAN.md`
1. **Mục tiêu kiểm thử:** Chức năng cốt lõi, kiểm thử logic backend (Unit Test), kiểm thử UI Automation (POM), kiểm thử phân quyền đa vai trò (RBAC) và tích hợp CI/CD.
2. **Phạm vi kiểm thử:**
   - `2.1. Trong phạm vi (In-Scope)`: Liệt kê theo từng phân hệ và vai trò trong `docs/SPECIFICATIONS.md`.
   - `2.2. Ngoài phạm vi (Out-of-Scope)`: Nêu rõ dịch vụ bên thứ ba thật chưa có môi trường sandbox/key, kiểm thử tải/pen-test chuyên sâu hoặc các mục tài liệu loại trừ.
3. **Chiến lược kiểm thử:** Bảng ánh xạ giữa Loại kiểm thử (`Functional`, `BVA & EP`, `Negative & Exception`, `State Transition`, `Security & RBAC`, `UI & Cross-Flow Automation`) với Kỹ thuật áp dụng và Công cụ/Tầng thực thi dự kiến.
4. **Tiêu chí Vào / Ra / Tạm dừng & Tiếp tục (`Entry`, `Exit`, `Suspension / Resumption Criteria`):** Định lượng rõ ràng (VD: 100% ca `P1` đạt Pass, 0 lỗi `Critical/Blocker` mở).
5. **Môi trường & Dữ liệu kiểm thử:** Bảng so sánh Local vs CI/CD và tóm tắt dữ liệu nền chuẩn (ghi rõ `[CẦN CẬP NHẬT KHI CÓ SOURCE/MOCK]` nếu hiện tại mới có tài liệu).
6. **Quản lý Rủi ro & Biện pháp giảm thiểu:** Hợp nhất và bổ sung bảng rủi ro `R-01..R-xx` (`Mã rủi ro | Mô tả rủi ro | Mức độ | Biện pháp giảm thiểu`).
7. **Lịch trình & Sản phẩm bàn giao:** Phân chia theo các giai đoạn từ Phân tích đặc tả → Test Cases → Unit Test → UI Automation POM → CI/CD & Báo cáo.

### Bước 3: Ghi file & Xác nhận
- Lưu kế hoạch vào `docs/TEST_PLAN.md`.
- Báo cáo tóm tắt phạm vi, số lượng rủi ro `R-xx` đã nhận diện và đề xuất chạy `/generate-test-cases` cho từng module ưu tiên `P1`.
