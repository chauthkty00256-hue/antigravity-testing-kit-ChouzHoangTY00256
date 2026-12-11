# Kiến Trúc Automation Tham Chiếu (Kế Thừa Từ SOF309_SD21308_TY00256_THKChau)

Tài liệu tham chiếu này tổng hợp các mẫu thiết kế thực tế đã kiểm chứng từ dự án mẫu V-SPORT (`SOF309_SD21308_TY00256_THKChau`) để tái sử dụng nhanh khi dự án mới có source code.

---

## 1. Cấu trúc thư mục chuẩn (`src/test/java/` & thư mục gốc)

```text
<project-root>/
├── .github/
│   └── workflows/
│       └── test.yml                  # CI 2 Job: unit-test -> ui-test (Chrome Headless)
├── docs/
│   ├── SPECIFICATIONS.md             # Đặc tả chuẩn hóa (BR/NFR)
│   ├── TEST_PLAN.md                  # Kế hoạch kiểm thử (7 mục + bảng R-xx)
│   ├── TEST_CASES.md                 # Bộ kịch bản kiểm thử (10 cột)
│   └── BUG_REPORTS.md                # Nhật ký lỗi
├── mock-data/                        # Dữ liệu seed/mock gốc (không sửa trực tiếp khi test)
├── reports/                          # Báo cáo Excel tự sinh (TestNG_Results.xlsx)
├── screenshots/                      # Ảnh chụp màn hình khi Fail (FAILED_*.png)
├── testng.xml                        # Khai báo Suite, Listeners & Groups (smoke, regression)
└── src/test/java/<base-package>/
    ├── controllers/                  # Unit Test Servlet / Controller (JUnit 5 + Mockito)
    ├── service/                      # Unit Test Business Logic (Pricing, Promo, Auth, ...)
    ├── util/                         # Unit Test tiện ích (Phone, Validation, RateLimiter, ...)
    └── ui/
        ├── pages/
        │   ├── BasePage.java         # Đóng gói WebDriverWait, waitVisible/Clickable, type(), click(), jsClick()
        │   ├── LoginPage.java
        │   ├── RegisterPage.java
        │   └── <Feature>Page.java
        ├── tests/
        │   ├── BaseUiTest.java       # @BeforeSuite/@AfterSuite khởi chạy server + cô lập mock data + FluentWait
        │   ├── LoginTest.java
        │   ├── AuthDataDrivenTestNGTest.java
        │   └── <Feature>FlowTestNGTest.java
        ├── utils/
        │   └── DriverManager.java    # ThreadLocal<WebDriver>, hỗ trợ Chrome Headless & tắt Password Manager
        └── listeners/
            ├── ScreenshotListener.java   # ITestListener: chụp screenshots/FAILED_<Class>_<method>_<ts>.png
            └── ExcelReportListener.java  # ISuiteListener + ITestListener: xuất reports/TestNG_Results.xlsx (2 sheets)
```

---

## 2. Công nghệ & Thư viện chuẩn (Stack Java 17 + Maven)

| Thành phần | Thư viện / Phiên bản mẫu | Mục đích |
| :--- | :--- | :--- |
| JDK & Build | JDK 17 + Maven (`UTF-8`) | Biên dịch và quản lý profile test tách biệt |
| Unit Test | `junit-jupiter` (`5.10.2`) + `mockito-core` (`5.11.0`) | `@ParameterizedTest`, `@CsvSource`, `assertThrows`, `@Timeout`, mock request/service |
| UI Automation | `selenium-java` (`4.20.0`) + `testng` (`7.10.2`) | POM, `WebDriverWait`, `@DataProvider`, `groups`, `ITestListener` |
| Mock DB / Server | H2 In-Memory (`2.2.224`) + Embedded Tomcat (`10.1.31`) | Chạy độc lập không phụ thuộc DB production, dễ chạy trên GitHub Actions |
| Báo cáo Excel | `ExcelReportListener` (chuẩn OOXML `.xlsx` bằng JDK thuần) | Không cần dependency ngoài, xuất 2 sheet `Summary` & `TestNG Results` |

---

## 3. Tách Profile chạy Test trong `pom.xml`

1. **Profile mặc định `unit-junit5`** (`activeByDefault = true`):
   - Dùng `maven-surefire-plugin` + `surefire-junit-platform`.
   - Loại trừ các lớp E2E Selenium (`<exclude>**/e2e/**</exclude>`, `<exclude>**/ui/tests/**</exclude>`).
   - Lệnh chạy: `mvn -B test`
2. **Profile E2E `e2e-testng`**:
   - Dùng `maven-surefire-plugin` + `surefire-testng`, trỏ `<suiteXmlFile>${testng.suite}</suiteXmlFile>` (mặc định `testng.xml`).
   - Lệnh chạy Headless (CI/Local): `mvn -B test -Pe2e-testng -Dheadless=true -De2e.port=18080`
   - Lệnh chạy mở Chrome thật (Demo/Debug): `mvn -B test -Pe2e-testng -Dheadless=false`

---

## 4. Điểm nhấn thiết kế cốt lõi từ dự án mẫu

- **`BasePage`:**
  - `wait = new WebDriverWait(driver, Duration.ofSeconds(15))`
  - `waitForPageReady()` kiểm tra `document.readyState` là `interactive` hoặc `complete`.
  - `type(By, String)` có fallback `JavascriptExecutor` + dispatch event `input`/`change` nếu `sendKeys` bị mất ký tự trên Chrome Headless.
- **`DriverManager`:**
  - Dùng `ThreadLocal<WebDriver>` để `ScreenshotListener` luôn truy cập đúng driver đang lỗi.
  - Tự nhận biến môi trường `CI=true` hoặc `-Dheadless=true` để bật `--headless=new --no-sandbox --disable-dev-shm-usage --disable-gpu --window-size=1440,900`.
  - Tắt Chrome Password Manager (`credentials_enable_service=false`, `profile.password_manager_enabled=false`) tránh popup chiếm focus làm rỗng input.
- **`BaseUiTest`:**
  - Khởi động **duy nhất 1 server** cho toàn suite (`@BeforeSuite` / `@AfterSuite`), cho phép ghi đè URL ngoài bằng `-De2e.baseUrl=...`.
  - Sao chép file mock gốc sang `target/test-mock-data/` để không làm bẩn file nguồn Git.
  - Chờ server mở cổng bằng `FluentWait` kết hợp `HttpURLConnection` (không dùng `Thread.sleep`).
- **GitHub Actions (`.github/workflows/test.yml`):**
  - `Job 1 (unit-test)`: Setup Temurin JDK 17 + Maven cache → `mvn -B test` → upload `target/surefire-reports/`.
  - `Job 2 (ui-test)` (`needs: unit-test`): Setup Chrome & ChromeDriver bằng `browser-actions/setup-chrome@v1` → chạy `mvn -B test -Pe2e-testng -Dheadless=true` → upload `target/surefire-reports/`, `screenshots/`, `reports/` với `if: always()`.
