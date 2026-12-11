---
description: Khởi tạo nhanh khung Automation Testing (Unit Test, Selenium POM + TestNG, Screenshot & Excel Listeners, GitHub Actions CI/CD) khi dự án đã có source code, đồng bộ theo dự án mẫu SOF309.
---

# Quy Trình Khởi Tạo Automation Testing Khi Có Source Code (`/bootstrap-automation`)

Kích hoạt skill `automation-framework-blueprint` và tuân thủ tuyệt đối `.agent/rules/automation-coding-standards.md`.

## Các bước thực hiện

### Bước 1: Kiểm tra điều kiện tiên quyết & Khảo sát Source Code
- Kiểm tra sự hiện diện của mã nguồn ứng dụng (`src/`, `pom.xml`, `package.json`, v.v.). Nếu workspace chưa có source code, dừng lại và thông báo rõ rằng quy trình này chỉ chạy sau khi đã có mã nguồn dự án.
- Quét và trích xuất **thực tế từ mã nguồn** (không đoán mò):
  - Stack công nghệ & build tool (`Maven`/`Gradle`/`npm`/`pytest`).
  - Danh sách Endpoint/Router thật và phương thức HTTP.
  - Danh sách Locator thật trên giao diện (`id`, `name`, `data-testid`).
  - Cơ chế chạy local server & dữ liệu seed/mock.
- Đối chiếu ngược với `docs/SPECIFICATIONS.md` và `docs/TEST_CASES.md`; liệt kê mọi điểm lệch (nếu có) trước khi viết code.

### Bước 2: Đề xuất kế hoạch dựng khung & Xin xác nhận
- Trình bày ngắn gọn cấu trúc sẽ tạo theo chuẩn mẫu `SOF309_SD21308_TY00256_THKChau`:
  1. Tầng Unit Test (`JUnit 5 + Mockito` hoặc công cụ tương đương theo stack) cho các ca `Unit`/`Integ`.
  2. Tầng UI Automation theo **POM** (`BasePage`, `<Feature>Page`, `DriverManager` ThreadLocal, `BaseUiTest` với `FluentWait`, `testng.xml` nhóm `smoke`/`regression`).
  3. Hệ thống Listeners (`ScreenshotListener` → `screenshots/`, `ExcelReportListener` → `reports/TestNG_Results.xlsx`).
  4. Workflow CI/CD GitHub Actions (`.github/workflows/test.yml` 2 job `unit-test` → `ui-test` Chrome Headless + upload artifacts).

### Bước 3: Triển khai & Xác minh vòng đầu (Smoke Run)
- Tạo bộ khung base (`BasePage`, `DriverManager`, `BaseUiTest`, Listeners, `testng.xml`, cấu hình profile test và `.github/workflows/test.yml`).
- Chuyển đổi trước các ca `P1` (`smoke`) từ `docs/TEST_CASES.md` sang mã nguồn kiểm thử.
- Chạy biên dịch & thực thi test thật (Unit Test + UI Headless), kiểm tra log, ảnh chụp và file báo cáo.
- Nếu gặp lỗi: phân biệt rõ lỗi script (tự sửa và chạy lại) vs lỗi thật của ứng dụng (giữ nguyên Fail và dùng `/log-bug`).

### Bước 4: Cập nhật truy vết
- Cập nhật trạng thái thực thi thực tế (`Pass` / `Fail`) và kết quả chạy vào `docs/TEST_CASES.md`.
