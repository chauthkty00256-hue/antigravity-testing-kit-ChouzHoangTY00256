---
description: Hoàn thiện hồ sơ bảo vệ & nộp bài gồm AI_EVIDENCE.md (Test Plan ngắn gọn Y2 + Minh chứng 5 giai đoạn AI Y6 gồm AI Code Review), đồng bộ Bảng bảo vệ 4 cột trong testcase.md và xác minh src/main/ nguyên vẹn.
skills:
  - requirement-analysis
  - bug-reporting
---

> **BẮT BUỘC:** Đọc `.agent/rules/qa_core_standards.md` và `.agent/rules/test_artifacts_format.md` trước khi thực hiện.

# Quy Trình Hoàn Thiện Hồ Sơ AI Evidence & Bảng Bảo Vệ (`/generate-ai-evidence`)

Dùng ở giai đoạn cuối trước khi đóng gói nộp bài / bảo vệ dự án kiểm thử (SOF309 hoặc dự án QA doanh nghiệp).

## Các bước thực hiện

### Bước 1: Kiểm kê thực tế & Xác minh nguyên tắc không sửa code DEV
1. Kiểm tra trạng thái Git read-only (`git status`, `git diff --name-only -- src/main`) để xác nhận **0 file trong `src/main/` bị chỉnh sửa** (nếu là dự án kiểm thử độc lập).
2. Đọc các file hiện có trong dự án:
   - Tài liệu đặc tả (`BUSINESS_RULES.md`, `docs/SPECIFICATIONS.md`, `docs/TEST_PLAN.md`)
   - Danh sách Test Case (`testcase.md`, `docs/TEST_CASES.md`)
   - Báo cáo lỗi (`docs/BUG_REPORTS.md`)
   - File CI/CD (`.github/workflows/*.yml`) và các báo cáo kết quả thực tế (`target/surefire-reports/`, `reports/`, `screenshots/`)
   - Khung `AI_EVIDENCE.md` ở thư mục gốc (nếu dự án có sẵn).

### Bước 2: Thực hiện AI Code Review nhanh trên `src/test/`
Rà soát toàn bộ mã nguồn kiểm thử trong `src/test/` theo 5 tiêu chí:
1. Tuân thủ POM (không đặt Assertion trong Page Object, không hardcode locator dễ vỡ).
2. Không có `Thread.sleep()`, không còn debug log (`System.out.println` thừa) hay code bị comment.
3. Tính độc lập của test (reset `DataStore` / cô lập mock data / sinh dữ liệu động có timestamp).
4. Assertion có thông báo rõ ràng, không sửa Assertion để che giấu lỗi thật của `src/main/`.
5. Ghi lại rõ **góp ý review của AI** và **quyết định tiếp thu / chỉnh sửa thực tế**.

### Bước 3: Điền hoàn chỉnh `AI_EVIDENCE.md` (hoặc `docs/AI_LOGS.md`)
Nếu dự án có sẵn `AI_EVIDENCE.md` ở root thì điền trực tiếp theo khung sẵn có (ngược lại tạo mới `AI_EVIDENCE.md`), đảm bảo đủ **2 phần**:
- **Phần 1 — Test Plan Ngắn gọn (Y2):** Mục tiêu, phạm vi (các Service/Servlet/JSP), môi trường & công cụ, chiến lược dữ liệu test (unique/timestamp, reset DataStore), tiêu chí Pass/Fail.
- **Phần 2 — Minh chứng 5 Giai đoạn Sử dụng AI (Y6):**
  1. **Giai đoạn 1:** Gen AI + RAG phân tích `BUSINESS_RULES.md` & thiết kế Test Case (Prompt + kết quả AI + phần chỉnh sửa/bổ sung ca biên & ca `🔶`).
  2. **Giai đoạn 2:** Sinh Page Object & Test Script (JUnit 5 `@ParameterizedTest`, TestNG + Mockito + `smoke`, Selenium POM + Extent/Excel Report).
  3. **Giai đoạn 3:** Debug stack trace / xử lý sự cố thực tế (lỗi môi trường, locator, wait, phân biệt lỗi script vs bug thật).
  4. **Giai đoạn 4:** Sinh & giải thích file YAML GitHub Actions CI/CD (các Job, `smoke` gate, Chrome Headless, tách Surefire report & upload Artifacts).
  5. **Giai đoạn 5:** AI Code Review, quyết định tiếp thu & đối soát đầy đủ các Bug thật phát hiện được so với `BUSINESS_RULES.md` (kèm tên file & dòng lỗi chính xác trong `src/main/`).

### Bước 4: Cập nhật Bảng Bảo Vệ 4 Cột, `README.md`, Dọn Screenshots & Kiểm tra bàn giao
1. Xác nhận `testcase.md` đã cập nhật đúng trạng thái `Pass` / `Fail` thực tế cho mọi TC và có **Bảng Tổng Hợp Trình Bày / Bảo Vệ 4 cột (`JUnit | TestNG | Selenium`)** ở cuối file.
2. Xác nhận mọi bug thật đã được ghi chuẩn trong `docs/BUG_REPORTS.md` (trỏ đúng tên file ảnh lỗi mới nhất trong `screenshots/`).
3. Kiểm tra `screenshots/` không còn ảnh debug cũ thừa; nếu dự án chưa có `README.md` tóm tắt ở root thì đề xuất/tạo `README.md` ngắn gọn kèm lệnh chạy 3 bộ test và link tài liệu.
4. Trả về checklist kiểm tra cuối cùng + lệnh push GitHub & nén `.zip` sạch (loại bỏ `.git/`, `target/`, `tomcat.*/`).
