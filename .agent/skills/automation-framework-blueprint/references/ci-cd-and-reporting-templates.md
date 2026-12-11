# Mẫu Chuẩn CI/CD, DriverManager (Windows 11 Safe) & Báo Cáo Tự Động

Tài liệu tham chiếu tái sử dụng cho mọi dự án Web Automation sau này (đã kiểm chứng thực tế trên cả Windows 11 local lẫn GitHub Actions `ubuntu-latest`).

---

## 1. Mẫu `DriverManager` chống lỗi Windows 11 Smart App Control (`error=4551`)
- Mặc định dùng **Chrome** (chạy mượt trên Linux CI `ubuntu-latest` và máy không bị chặn unsigned driver).
- Hỗ trợ **`-Dbrowser=edge`** cho máy Windows 11 bật Smart App Control (tự động quét `msedgedriver.exe` đã ký số của Microsoft trong `%USERPROFILE%\.cache\selenium\msedgedriver\` để tránh lỗi Selenium `4.27.0` gọi domain cũ `msedgedriver.azureedge.net`).
- Đặt `implicitlyWait(Duration.ZERO)` (100% dùng Explicit Wait), tắt Chrome/Edge Password Manager bubble.

```java
private static void configureCachedEdgeDriverIfNeeded() {
    String configured = System.getProperty("webdriver.edge.driver");
    if (configured != null && !configured.isBlank() && Files.exists(Paths.get(configured))) {
        return;
    }
    String userHome = System.getProperty("user.home");
    if (userHome == null || userHome.isBlank()) return;
    Path cacheRoot = Paths.get(userHome, ".cache", "selenium", "msedgedriver");
    if (!Files.isDirectory(cacheRoot)) return;
    try (Stream<Path> walk = Files.walk(cacheRoot, 4)) {
        walk.filter(Files::isRegularFile)
            .filter(p -> p.getFileName().toString().equalsIgnoreCase("msedgedriver.exe"))
            .max(Comparator.comparing(Path::toString))
            .ifPresent(p -> System.setProperty("webdriver.edge.driver", p.toAbsolutePath().toString()));
    } catch (IOException ignored) {}
}
```

---

## 2. Mẫu chờ tải lại trang SSR/JSP không dùng `Thread.sleep()` (`BasePage`)
Tránh lỗi race condition `StaleElementReferenceException` / CDP `-32000`:
```java
protected void clickAndWaitForReload(By locator) {
    JavascriptExecutor js = (JavascriptExecutor) driver;
    js.executeScript("window.__navMarker = 1;");
    waitClickable(locator).click();
    wait.until(d -> Boolean.TRUE.equals(((JavascriptExecutor) d).executeScript(
            "return window.__navMarker !== 1 && document.readyState === 'complete';")));
}
```

---

## 3. Mẫu Bộ 3 Báo Cáo Tự Động (Surefire + Extent HTML + Excel + Screenshots)
1. **Maven Surefire:** `target/surefire-reports/`
2. **Extent Report HTML (`com.aventstack:extentreports`):** `reports/extent-testng-report.html` và `reports/extent-selenium-report.html` (đính kèm ảnh chụp).
3. **Excel Report (`.xlsx` thuần JDK):** `reports/TestNG_Results.xlsx` và `reports/Selenium_Results.xlsx` (2 sheet `Summary` & `Results`).
4. **Screenshots (`screenshots/`):** Lưu dạng `PASS_<Class>_<method>_<yyyyMMdd_HHmmss>.png` và `FAILED_<Class>_<method>_<yyyyMMdd_HHmmss>.png`.
   - **Quy tắc bàn giao:** Xóa sạch các ảnh debug cũ và chạy lại **1 lượt sạch cuối cùng** trước khi commit/nộp để `screenshots/` chỉ chứa đúng số ảnh khớp với bộ UI test hiện tại.

---

## 4. Mẫu GitHub Actions 3 Job (`.github/workflows/ci-tests.yml`)
- **Job 1 — `smoke-tests` (Required Pass):** Chạy `mvn -B test -Ptestng -Dgroups=smoke` làm cổng bắt buộc xanh, upload `smoke-testng-reports`.
- **Job 2 — `unit-and-servlet-full` (`needs: smoke-tests`):**
  - Chạy `mvn -B test -Pjunit` → sao chép `target/surefire-reports/*` vào `target/ci-reports/junit/`
  - Chạy `mvn -B test -Ptestng` → sao chép `target/surefire-reports/*` vào `target/ci-reports/testng/` *(tránh ghi đè Surefire Report)*
  - Upload `target/ci-reports/`, `target/surefire-reports/`, `reports/` với `if: always()` và `retention-days: 14`.
  - Dùng `continue-on-error: true` nếu dự án kiểm thử độc lập có chủ đích giữ nguyên ca `Fail` bắt bug thật của `src/main/`.
- **Job 3 — `selenium-ui-tests` (`needs: smoke-tests`):**
  - Cài Chrome & ChromeDriver: `browser-actions/setup-chrome@v1` với `chrome-version: stable` và `install-chromedriver: true`.
  - Chạy `mvn -B test -Pselenium -Dheadless=true` (tự bật server local qua `EmbeddedServerHelper` trong `@BeforeAll`).
  - Upload `target/surefire-reports/`, `reports/`, `screenshots/` (`if: always()`).
