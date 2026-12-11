---
trigger: model_decision
description: Áp dụng bắt buộc khi thiết kế, viết, refactor, debug hoặc chạy mã nguồn Automation Testing (Unit Test, Integration Test, Selenium POM, TestNG, Listeners, CI/CD) sau khi dự án đã có source code.
---

# Quy Chuẩn Mã Nguồn Automation Testing (Automation Coding Standards)

Áp dụng nhất quán kiến trúc đã chuẩn hóa từ dự án mẫu `SOF309_SD21308_TY00256_THKChau`:

## 1. Quy tắc vàng khi viết Automation
1. **Không đoán mò Locator hay Endpoint:** Luôn kiểm tra mã nguồn UI (HTML/JSP/JSX/Template) và Controller/Router thật trước khi khai báo locator hoặc gọi API.
2. **Ưu tiên Locator ổn định theo thứ tự:** `id` → `data-testid` / `name` → CSS selector tường minh → XPath tương đối ngắn gọn (cấm XPath tuyệt đối `/html/body/...` và cấm phụ thuộc class CSS thuần trang trí dễ thay đổi).
3. **Tuyệt đối cấm `Thread.sleep()`:**
   - Mọi thao tác chờ phần tử trên UI phải dùng `WebDriverWait` + `ExpectedConditions` (`visibilityOfElementLocated`, `elementToBeClickable`, `presenceOfElementLocated`, `urlContains`, ...).
   - Mọi thao tác chờ server/API sẵn sàng phải dùng `FluentWait` có timeout và polling interval rõ ràng.
4. **Tách bạch hoàn toàn Page Object Model (POM):**
   - `pages/` (`BasePage` + từng `<Feature>Page`): chỉ chứa locator (`private static final By ...`) và hành vi thao tác trang. **Không đặt assertion nghiệp vụ phức tạp trong Page Object.**
   - `tests/` (`BaseUiTest` + từng `<Feature>Test`): chứa kịch bản kiểm thử, dữ liệu `@DataProvider`, và assertion đối chiếu đúng `TC_ID`.
   - `utils/` (`DriverManager`): quản lý `ThreadLocal<WebDriver>` tập trung, hỗ trợ cấu hình qua system properties (`-Dheadless=true|false`, `-Dchrome.binary=...`, `-De2e.baseUrl=...`, `-De2e.port=...`).
   - `listeners/`: bắt sự kiện vòng đời test để chụp ảnh màn hình lỗi (`ScreenshotListener`) và xuất báo cáo Excel `.xlsx` (`ExcelReportListener`).

## 2. Quy chuẩn cô lập dữ liệu & Trạng thái
- **Không ghi bẩn dữ liệu mẫu gốc:** Nếu ứng dụng dùng file mock/seed DB, phải sao chép sang thư mục tạm (`target/test-mock-data/`) trước mỗi suite/class test.
- **Không làm khóa tài khoản dùng chung:** Các ca kiểm thử Rate Limit hoặc khóa OTP sai nhiều lần phải dùng định danh/tài khoản riêng biệt (VD: `ratelimit_user_*`, `otp_lock_*`), không dùng tài khoản mẫu chính (`admin`, `khach1`, `manager1`...).
- **Tắt popup trình duyệt gây nhiễu:** Trong `ChromeOptions`, luôn tắt password manager (`credentials_enable_service=false`, `profile.password_manager_enabled=false`, `--disable-save-password-bubble`) và đặt kích thước cửa sổ cố định (`--window-size=1440,900`).

## 3. Quy chuẩn Unit Test & TestNG Suite
- **Unit Test (JUnit 5 + Mockito):**
  - Dùng `@ParameterizedTest` + `@CsvSource` cho các ca `EP`/`BVA`.
  - Dùng `assertThrows(...)` cho các ca `Negative`/Exception và `@Timeout` cho các hàm cần kiểm soát thời gian.
  - Mỗi test method đặt tên rõ ràng hoặc dùng `@DisplayName("TC_MODULE_XX: Mô tả ngắn")` để truy vết thẳng về `docs/TEST_CASES.md`.
- **UI / E2E Test (Selenium 4 + TestNG):**
  - Phân nhóm bắt buộc bằng `groups = {"smoke"}` và `groups = {"regression"}` để chạy chọn lọc qua `testng.xml`.
  - Chạy mặc định ở chế độ Chrome Headless (`--headless=new --no-sandbox --disable-dev-shm-usage`) để tương thích 100% với GitHub Actions Linux runner; cho phép bật GUI bằng `-Dheadless=false` khi demo local.

## 4. Quy tắc Self-Fix khi chạy test thất bại
- Khi một test case FAIL, **phải phân tích log + ảnh `screenshots/FAILED_*.png`** để phân biệt:
  1. **Lỗi do test script** (locator đổi, wait chưa đủ điều kiện, dữ liệu test bẩn) → sửa script và chạy lại xác nhận xanh.
  2. **Lỗi thật của ứng dụng (Application Defect)** → **TUYỆT ĐỐI KHÔNG nới lỏng hay xóa assertion để ép test Pass**; giữ nguyên phát hiện, ghi nhận vào `docs/BUG_REPORTS.md` và báo rõ nguyên nhân cho người dùng.
