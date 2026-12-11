# Tài Liệu Đặc Tả & Yêu Cầu Đầu Vào (Requirements)

Đặt toàn bộ tài liệu đặc tả của dự án mới vào thư mục này trước khi chạy lệnh `/analyze-docs`:
- Tài liệu SRS / BRD / PRD (`.md`, `.txt`, `.docx`, `.pdf`)
- User Stories / Acceptance Criteria
- Thiết kế màn hình / Wireframe / API Specification

> **Nguyên tắc:** Các file đặt trong `docs/requirements/` là nguồn sự thật (Source of Truth) chỉ đọc; AI sẽ chuẩn hóa và xuất tài liệu kiểm thử ra thư mục `docs/` (`SPECIFICATIONS.md`, `TEST_PLAN.md`, `TEST_CASES.md`, `BUG_REPORTS.md`).
