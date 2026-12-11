# Kiến Trúc Automation Tham Chiếu (Kế Thừa Từ SOF309_SD21308_TY00256_THKChau)

Tài liệu tham chiếu này tổng hợp các mẫu thiết kế đã kiểm chứng từ dự án mẫu V-SPORT (`SOF309_SD21308_TY00256_THKChau`) để tái sử dụng nhanh ngay khi dự án mới có source code.

## 1. Cấu trúc thư mục chuẩn (`src/test/java/` & thư mục gốc)

```text
<project-root>/
├── .github/workflows/test.yml        # CI 2 Job: unit-test -> ui-test (Chrome Headless)
├── docs/
│   ├── SPECIFICATIONS.md             # Đặc tả chuẩn hóa (BR/NFR/AMB)
│   ├── TEST_PLAN.md                  # Kế hoạch kiểm thử (7 mục + bảng R-xx)
│   ├── TEST_CASES.md                 # Bộ kịch bản kiểm thử (10 cột)
│   └── BUG_REPORTS.md                # Nhật ký lỗi
├── mock-data/                        # Dữ liệu seed/mock gốc (không ghi trực tiếp khi chạy test)
├── reports/                          # Báo cáo Excel tự sinh (TestNG_Results.xlsx)
├── screenshots/                      # Ảnh chụp khi Fail (FAILED_<Class>_<method>_<ts>.png)
├── testng.xml                        # Khai báo Suite, Listeners & Groups (smoke, regression)
└── src/test/java/<base-package>/
    ├── controllers/                  # Unit Test Servlet / Controller (JUnit 5 + Mockito)
    ├── service/                      # Unit Test Business Logic (Pricing, Promo, Auth, ...)
    ├── util/                         # Unit Test tiện ích (Phone, Validation, RateLimiter, ...)
    └── ui/
        ├── pages/                    # BasePage + LoginPage + RegisterPage + <Feature>Page
        ├── tests/                    # BaseUiTest + LoginTest + <Feature>FlowTestNGTest
        ├── utils/                    # DriverManager (ThreadLocal) + DataGenerator
        └── listeners/                # ScreenshotListener + ExcelReportListener
```

## 2. Stack chuẩn (Java 17 + Maven) & Tách Profile

| Thành phần | Thư viện / Phiên bản mẫu | Mục đích |
| :--- | :--- | :--- |
| Build & JDK | JDK 17 + Maven (`UTF-8`) | Tách profile `unit-junit5` (mặc định) và `e2e-testng` |
| Unit & Mock | `junit-jupiter` (`5.10.2`) + `mockito-core` (`5.11.0`) | `@ParameterizedTest`, `@CsvSource`, `assertThrows`, `@Timeout` |
| UI Automation | `selenium-java` (`4.20.0`) + `testng` (`7.10.2`) | POM, `WebDriverWait`, `@DataProvider`, `groups`, `ITestListener` |
| Local Server & DB | Embedded Tomcat (`10.1.x`) + H2 In-Memory / CSV `DataStore` | Chạy độc lập không phụ thuộc DB/dịch vụ ngoài trên CI |
| Báo cáo HTML (Extent) | `com.aventstack:extentreports` (`5.1.x`) | Xuất báo cáo HTML trực quan `reports/extent-testng-report.html` & `reports/extent-selenium-report.html` (nhúng ảnh chụp) |
| Báo cáo Excel | `ExcelReportListener` / `SimpleExcelReportWriter` (OOXML `.xlsx` JDK thuần) | Xuất 2 sheet `Summary` & `Results` (`reports/*.xlsx`), không cần thư viện ngoài |

### Lệnh chạy chuẩn
- **Unit Test (JUnit 5):** `mvn -B test -Pjunit` *(hoặc `mvn -B test` nếu mặc định)*
- **Servlet Test (TestNG Smoke / Full):** `mvn -B test -Ptestng -Dgroups=smoke` · `mvn -B test -Ptestng`
- **UI Local Windows 11 (Edge đã ký số, tránh Smart App Control `error=4551`):** `mvn -B test -Pselenium -Dbrowser=edge` *(thêm `-Dheadless=true` khi chạy ẩn)*
- **UI Headless trên CI Linux:** `mvn -B test -Pselenium -Dheadless=true`

## 3. Điểm nhấn thiết kế cốt lõi cần giữ nguyên
- **`BasePage`:** `WebDriverWait(driver, Duration.ofSeconds(15))`; `waitForPageReady()` kiểm tra `document.readyState === 'complete'`; hàm `clickAndWaitForReload()` dùng `window.__navMarker` tránh `StaleElementReferenceException`; hàm `type()` có fallback JS + dispatch event `input`/`change`.
- **`DriverManager`:** `ThreadLocal<WebDriver>`; đặt `implicitlyWait(Duration.ZERO)`; hỗ trợ cả **Chrome** (CI) và **Edge (`-Dbrowser=edge`)** (local Windows 11). Khi chọn Edge mà chưa truyền `-Dwebdriver.edge.driver`, tự quét tìm `msedgedriver.exe` mới nhất trong `%USERPROFILE%\.cache\selenium\msedgedriver\` (tránh lỗi Selenium 4.27 gọi domain cũ `msedgedriver.azureedge.net`). Tắt password manager (`credentials_enable_service=false`, `profile.password_manager_enabled=false`, `--disable-save-password-bubble`).
- **`BaseUiTest`:** Khởi chạy **1 Embedded Server duy nhất** cho cả suite (`@BeforeAll` / `@BeforeSuite`), hỗ trợ ghi đè `-De2e.baseUrl=...`, cô lập dữ liệu mock / dọn dữ liệu test cuối ca, và chờ server sẵn sàng bằng `FluentWait` (không `Thread.sleep`).
- **GitHub Actions (`.github/workflows/ci-tests.yml` — 3 Job chuẩn):**
  1. `Job 1 (smoke-tests — Required Pass)`: Chạy `mvn -B test -Ptestng -Dgroups=smoke` làm cổng bắt buộc xanh.
  2. `Job 2 (unit-and-servlet-full)`: Chạy `mvn -B test -Pjunit` rồi copy `target/surefire-reports/*` sang `target/ci-reports/junit/`; tiếp tục chạy `mvn -B test -Ptestng` rồi copy sang `target/ci-reports/testng/` (tránh ghi đè Surefire report); dùng `continue-on-error: true` nếu có ca bắt bug DEV thật (`🔶`) chưa được phép sửa `src/main/`.
  3. `Job 3 (selenium-ui-tests)`: Setup Chrome & ChromeDriver (`browser-actions/setup-chrome@v1` kèm `install-chromedriver: true`), chạy `mvn -B test -Pselenium -Dheadless=true` → upload đủ `target/surefire-reports/`, `reports/`, `screenshots/` (`if: always()`).
