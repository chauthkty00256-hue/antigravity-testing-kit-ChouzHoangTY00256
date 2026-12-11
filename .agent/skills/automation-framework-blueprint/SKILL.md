---
name: automation-framework-blueprint
description: >-
  Thiết kế và khởi tạo nhanh kiến trúc Automation Testing (Unit Test, Selenium POM + TestNG, Listeners chụp ảnh
  & xuất báo cáo Excel, CI/CD GitHub Actions) kế thừa chuẩn từ dự án mẫu SOF309_SD21308_TY00256_THKChau.
  Sử dụng khi dự án đã có source code và cần dựng framework automation, viết test script từ docs/TEST_CASES.md,
  hoặc cấu hình pipeline CI/CD.
---

# Kỹ Năng Định Hướng & Triển Khai Automation Testing (Automation Framework Blueprint)

## Mục tiêu
Khi dự án mới có source code, triển khai nhanh chóng bộ khung kiểm thử tự động đồng bộ 100% với `docs/TEST_CASES.md` và kế thừa kiến trúc đã kiểm chứng từ dự án mẫu `SOF309_SD21308_TY00256_THKChau`.

> Đọc chi tiết cấu trúc thư mục, cấu hình Maven profile, Listeners và GitHub Actions mẫu tại [sample-architecture.md](./references/sample-architecture.md) trước khi sinh mã nguồn framework.

## Quy trình triển khai khi có Source Code

### Bước 1: Khảo sát mã nguồn thực tế (KHÔNG đoán mò)
1. Xác định công nghệ dự án mới (Java Maven/Gradle, Node/TypeScript, Python, .NET...).
   - **Nếu là Java (Maven/Gradle):** Áp dụng trực tiếp stack mẫu (`JUnit 5 + Mockito` cho Unit Test, `Selenium 4 + TestNG POM` cho UI Test).
   - **Nếu là stack khác (JS/TS, Python...):** Giữ nguyên **kiến trúc chuẩn** (tách tầng Unit vs E2E, POM `BasePage` + `Driver/BrowserManager`, không `sleep`, cô lập mock data, auto screenshot on fail, Excel/HTML report, CI 2-job Headless) và ánh xạ sang công cụ tương ứng (VD: Jest/Vitest + Playwright POM, hoặc Pytest + Playwright/Selenium POM).
2. Đọc mã nguồn thật để lập bảng ánh xạ thực tế:
   - Danh sách Endpoint / Route (`@WebServlet`, `@RequestMapping`, Router...).
   - Danh sách Locator thật trên DOM (`id`, `name`, `data-testid`, form action).
   - Dữ liệu seed/mock và cách khởi chạy server local (Embedded Tomcat / Spring Boot / Dev Server).
3. Đối chiếu ngược với `docs/SPECIFICATIONS.md` và `docs/TEST_CASES.md`; ghi nhận mọi điểm lệch (nếu có) thành rủi ro `R-xx` trước khi viết code test.

### Bước 2: Dựng khung dự án Automation theo 4 trụ cột chuẩn mẫu
1. **Tầng Unit & Mock Integration Test (`unit-junit5`):**
   - Ánh xạ các ca gắn tầng `Unit` / `Integ` trong `docs/TEST_CASES.md`.
   - Áp dụng `@ParameterizedTest` + `@CsvSource` cho `EP`/`BVA`, `assertThrows` cho `Negative`, `@Timeout` cho kiểm soát hiệu năng, Mockito cho cô lập dependency ngoài (SMTP, cổng thanh toán, cloud storage).
2. **Tầng UI Automation POM (`e2e-testng`):**
   - Ánh xạ các ca gắn tầng `UI` (ưu tiên `P1` → nhóm `smoke`, `P2` → nhóm `regression`).
   - Dựng đủ 4 gói: `pages/` (`BasePage` + từng Page Object), `utils/` (`DriverManager` ThreadLocal), `tests/` (`BaseUiTest` + từng lớp Test dùng `@DataProvider`), `listeners/` (`ScreenshotListener`, `ExcelReportListener`).
   - Tạo `testng.xml` cấu hình listeners và groups (`smoke`, `regression`).
3. **Báo cáo & Bằng chứng tự động (Reporting):**
   - Lưu ảnh chụp thất bại vào `screenshots/FAILED_<ClassName>_<methodName>_<yyyyMMdd_HHmmss>.png`.
   - Tự động xuất file báo cáo Excel `.xlsx` (2 sheet: `Summary` & `TestNG Results`) vào `reports/TestNG_Results.xlsx`.
4. **Tích hợp CI/CD GitHub Actions (`.github/workflows/test.yml`):**
   - Pipeline 2 job tuần tự: `unit-test` → `ui-test` (chạy Chrome Headless Linux qua `browser-actions/setup-chrome@v1`).
   - Luôn upload artifacts (`if: always()`): `target/surefire-reports/`, `screenshots/`, `reports/`.

### Bước 3: Vòng lặp thực thi & Self-Fix 6 bước
1. **Biên dịch kiểm tra:** Chạy lệnh build/compile test trước (VD: `mvn test-compile`).
2. **Chạy tầng Unit Test:** VD `mvn -B test` → đảm bảo 100% Pass.
3. **Chạy tầng UI Headless:** VD `mvn -B test -Pe2e-testng -Dheadless=true` → kiểm tra kết quả và file báo cáo.
4. **Đọc log & ảnh lỗi (nếu Fail):** Mở `target/surefire-reports/` và `screenshots/FAILED_*.png` để chẩn đoán gốc rễ.
5. **Self-Fix có kỷ luật:** Chỉ sửa khi lỗi do locator/wait/setup dữ liệu; nếu là lỗi thật của ứng dụng thì giữ nguyên test Fail và lập Bug Report bằng skill `bug-reporting`.
6. **Cập nhật truy vết:** Cập nhật trạng thái (`Pass` / `Fail`) tương ứng vào `docs/TEST_CASES.md` và ghi tóm tắt kết quả chạy.
