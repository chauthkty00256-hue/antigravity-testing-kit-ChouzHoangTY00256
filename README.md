# Antigravity Universal QA & Automation Testing Kit

Bộ cấu hình môi trường kiểm thử AI **đa dự án, đa nền tảng** cho **Google Antigravity IDE**, kết hợp quy trình **AI-RBT (Anh Tester)** với kiến trúc **Automation 3 tầng + Page Object Model (POM) + Báo cáo 3 lớp + GitHub Actions CI/CD** — tự động thích nghi theo stack công nghệ và quy chuẩn riêng của từng dự án đích.

---

## Ma trận Hỗ trợ Đa Nền Tảng (Auto-Detect theo Stack)

| Stack / Loại dự án | Tầng Unit Test | Tầng Servlet / Controller / API | Tầng UI E2E (POM) | Báo cáo & CI/CD |
| :--- | :--- | :--- | :--- | :--- |
| **Java Web** (Servlet/JSP, Spring Boot — Maven/Gradle) | `JUnit 5 + Mockito` | `TestNG + Mockito` (SSR Servlet) / `MockMvc` / `REST Assured` | `Selenium 4 POM` (Edge Win11 / Chrome Headless) hoặc `Playwright Java` | Surefire + TestNG HTML + Extent HTML (Base64/relative) + Excel `.xlsx` + Screenshots |
| **JS / TS** (React, Next.js, Vue, Node/Express, NestJS) | `Vitest` / `Jest` | `Supertest` / `Vitest API` | `Playwright Test POM` | Playwright HTML Report + Trace + Screenshots |
| **Python** (FastAPI, Django, Flask) | `pytest + unittest.mock` | `httpx` / `TestClient` | `Playwright` / `Selenium POM` | `pytest-html` / Allure + Screenshots |
| **Stack khác & Manual-only** (.NET, Go, PHP, chưa có code) | `xUnit` / `go test` / `PHPUnit` | HTTP Client / Contract Test | Playwright / Manual RBT | `docs/SPECIFICATIONS.md`, `TEST_PLAN.md`, `TEST_CASES.md`, `BUG_REPORTS.md` |

---

## Cấu trúc thư mục Kit

```text
D:\Testing_kit\
├── GEMINI.md                                  # Rule tổng toàn workspace (tự động nạp bởi Antigravity)
├── TIPS_QUOTA.md                              # Cẩm nang tối ưu Quota / Token (Chia Để Trị)
├── README.md                                  # Hướng dẫn tổng quan bộ Kit (không copy đè lên dự án đích)
├── .gitignore                                 # Mẫu ignore tham khảo (không copy đè lên dự án đích)
├── .agent/
│   ├── rules/                                 # 5 bộ quy tắc bắt buộc
│   │   ├── qa_core_standards.md               # Always-on: Tiếng Việt, Zero Hallucination, ID chuẩn, Data cụ thể
│   │   ├── test_artifacts_format.md           # Always-on: Bảng TC 10 cột, Test Plan 7 mục, Bug Report, Quality Gate 6 tiêu chí
│   │   ├── locator_strategy.md                # Model-decision: Thứ tự ưu tiên & quy trình xác minh Locator 4 bước
│   │   ├── automation_rules.md                # Model-decision: POM đa stack, Port-Safe Server, cô lập data, Self-Fix max 3 vòng
│   │   └── api_rules.md                       # Model-decision: HTTP Status Codes, Schema, Auth/RBAC, Rate Limit & SSR Servlet
│   ├── skills/                                # 6 kỹ năng chuyên biệt (Progressive Disclosure)
│   │   ├── requirement-analysis/SKILL.md      # Quét SRS/BRD/README/Mockup -> docs/SPECIFICATIONS.md + AMB-XX + R-xx
│   │   ├── rbt-test-case-design/
│   │   │   ├── SKILL.md                       # Master skill 2 modes: QUICK & FULL RBT (6 bước)
│   │   │   └── references/field-validation-checklist.md  # 15 loại Field Validation + Advanced Non-Functional
│   │   ├── test-data-generator/SKILL.md       # Sinh dữ liệu cụ thể, unique, khớp regex/max-length (JSON/CSV/Parameterized)
│   │   ├── bug-reporting/SKILL.md             # Chuẩn hóa Bug Report -> docs/BUG_REPORTS.md
│   │   ├── automation-framework-blueprint/
│   │   │   ├── SKILL.md                       # Quy trình 6 bước Recon build manifest & dựng khung Automation đa nền tảng
│   │   │   └── references/
│   │   │       ├── sample-architecture.md     # Kiến trúc chi tiết đa stack (Java 3-profile/Spring, JS/TS, Python)
│   │   │       └── ci-cd-and-reporting-templates.md # Mẫu DriverManager Win11, Port-Safe Server, Extent Base64 & YAML CI
│   │   └── flaky-and-locator-healer/SKILL.md  # Chẩn đoán Flaky Test & chữa Locator hỏng từ DOM thật
│   └── workflows/                             # 8 Slash Commands thực thi step-by-step
│       ├── analyze-docs.md                    # /analyze-docs
│       ├── create-test-plan.md                # /create-test-plan
│       ├── generate-test-cases.md             # /generate-test-cases (Mode QUICK)
│       ├── generate-test-cases-rbt.md         # /generate-test-cases-rbt (Mode FULL RBT 6 bước)
│       ├── generate-test-data.md              # /generate-test-data
│       ├── log-bug.md                         # /log-bug
│       ├── bootstrap-automation.md            # /bootstrap-automation
│       └── generate-ai-evidence.md            # /generate-ai-evidence (AI_EVIDENCE.md, Bảng 4 cột, Q&A & Checklist nộp)
└── docs/
    └── requirements/                          # Đặt các file tài liệu đặc tả (SRS/BRD/User Story/Mockup) tại đây
```

---

## Lộ trình sử dụng nhanh (End-to-End AI Testing Workflow)

| Bước | Giai đoạn | Lệnh Slash Command | Sản phẩm đầu ra |
| :---: | :--- | :--- | :--- |
| 1 | Chuẩn bị tài liệu | Đặt tài liệu vào `docs/requirements/` (hoặc giữ nguyên `README.md`/`BUSINESS_RULES.md` của dự án đích) | Nguồn sự thật (chỉ đọc) |
| 2 | Phân tích tài liệu | `/analyze-docs` | `docs/SPECIFICATIONS.md` + bảng `AMB-XX` + rủi ro `R-xx` |
| 3 | Lập kế hoạch kiểm thử | `/create-test-plan` | `docs/TEST_PLAN.md` (7 mục chuẩn IEEE 829) |
| 4a | Sinh TC nhanh theo module | `/generate-test-cases <MODULE>` | `docs/TEST_CASES.md` (bảng 10 cột chuẩn + đồng bộ `testcase.md` nếu có) |
| 4b | Sinh TC bài bản (dự án phức tạp) | `/generate-test-cases-rbt` | Quy trình AI-RBT 6 bước có checkpoint Q&A & Traceability |
| 5 | Sinh bộ dữ liệu kiểm thử | `/generate-test-data` | Bảng dữ liệu nền / JSON / CSV / `@CsvSource` / `@DataProvider` / `parametrize` |
| 6 | Ghi nhận lỗi phát hiện | `/log-bug` | `docs/BUG_REPORTS.md` (`BUG_<MODULE>_<XX>`) |
| 7 | Triển khai Automation (khi có code) | `/bootstrap-automation` | Recon build manifest → dựng & chạy Unit / API-Servlet / UI POM + Reports + CI/CD |
| 8 | Hoàn thiện hồ sơ AI & Bàn giao | `/generate-ai-evidence` | `AI_EVIDENCE.md` (Test Plan + 5 giai đoạn AI + Code Review), Bảng 4 cột, Q&A & Checklist |

---

## Quy trình chuẩn 10 bước khi gắn Kit vào một dự án mới

1. **Gắn bộ Kit vào dự án đích (An toàn — Không ghi đè file gốc):**
   - Clone/giải nén dự án đích ra thư mục riêng → chỉ copy **`.agent/`**, **`GEMINI.md`** (và **`TIPS_QUOTA.md`** nếu cần) vào thư mục gốc dự án đích.
   - **CẢNH BÁO:** Tuyệt đối **KHÔNG copy đè `README.md` và `.gitignore` của Kit lên dự án đích** (vì `README.md` gốc của dự án thường chứa đề bài, tài khoản mẫu, kiến trúc và lệnh chạy; `.gitignore` gốc chứa quy tắc build riêng). Chỉ gộp bổ sung các dòng ignore tạm vào `.gitignore` hiện có nếu cần.
   - Nếu có thêm tài liệu ngoài (SRS, Figma/Mockup, Jira export), tạo `docs/requirements/` và đặt vào đó → mở thư mục dự án trong Antigravity IDE (`File → Open Folder`).
2. **Chạy thử ứng dụng gốc *(nếu có source code)*:** Kiểm tra `README.md` và build manifest (`pom.xml`, `package.json`, `pyproject.toml`...) của dự án đích, khởi chạy server đúng cách (VD: `mvn compile exec:java`, `npm run dev`, `uvicorn ...`) để nắm giao diện, API và tài khoản mẫu. *(Nếu là dự án kiểm thử độc lập: tuyệt đối không sửa mã nguồn DEV như `src/main/`.)*
3. **Phân tích đặc tả:** Gõ `/analyze-docs` → AI quét cả `docs/requirements/` lẫn `BUSINESS_RULES.md` / `README.md` của dự án đích → sinh `docs/SPECIFICATIONS.md`, mã `BR / NFR`, hợp đồng dự án, `AMB-XX` và `R-xx`.
4. **Lập Kế hoạch Kiểm thử:** Gõ `/create-test-plan` → sinh `docs/TEST_PLAN.md` (7 mục IEEE 829).
5. **Sinh Test Cases theo từng Module:** Mở hội thoại mới cho từng module → gõ `/generate-test-cases <MODULE>` (QUICK) hoặc `/generate-test-cases-rbt` (FULL 6 bước) → sinh `docs/TEST_CASES.md` và đồng bộ `testcase.md` nếu dự án đích có sẵn (đảm bảo đạt đủ định mức tối thiểu của dự án).
6. **Triển khai Automation cuốn chiếu theo Stack:** Gõ `/bootstrap-automation` → AI Recon cấu trúc `pom.xml`/`package.json`/`pyproject.toml` trước rồi lần lượt dựng & chạy:
   - *Java 3-profile:* `mvn -B test -Pjunit` → `mvn -B test -Ptestng -Dgroups=smoke` & `-Ptestng` → `mvn -B test -Pselenium -Dbrowser=edge` (Win11) / `-Dheadless=true` (CI).
   - *JS/TS:* `npm test` → `npx playwright test --grep @smoke` → `npx playwright test`.
   - *Python:* `pytest -m unit` → `pytest -m smoke` → `pytest`.
7. **Phân loại lỗi & Lập Bug Report:** Lỗi script → Self-Fix tối đa 3 vòng; lỗi thật của ứng dụng → giữ nguyên `Fail` trung thực, không sửa assertion để ép Pass, và gọi `/log-bug` vào `docs/BUG_REPORTS.md`.
8. **Hoàn thiện CI/CD GitHub Actions:** Chọn mẫu YAML tương ứng từ `ci-cd-and-reporting-templates.md` (`.github/workflows/ci-tests.yml` có `workflow_dispatch`, cổng `smoke`, tách report từng runner, Chrome/Playwright Headless + `actions/upload-artifact@v4`).
9. **Chốt sạch ảnh, Hồ sơ AI & Bảng Tổng Hợp:** Dọn ảnh debug cũ trong `screenshots/`, chạy lại 1 lượt sạch cuối cùng → gõ `/generate-ai-evidence` để hoàn thiện `AI_EVIDENCE.md` / `docs/AI_LOGS.md`, Bảng tổng hợp 4 cột và bộ Q&A bảo vệ/review. *(Không tự ý xóa đề bài gốc trong `README.md` của dự án đích; chỉ bổ sung phần tóm tắt kết quả nếu cần.)*
10. **Push GitHub & Đóng gói bàn giao:** Kiểm tra mã nguồn DEV nguyên vẹn (`git diff --name-only -- src/main`) → `git add / commit / push` → kiểm tra tab GitHub Actions Xanh & tải Artifacts (xác nhận ảnh trong HTML/Extent Report hiển thị đầy đủ) → nén `.zip` sạch (giữ `reports/` + `screenshots/` sạch; loại `.git/`, `target/`, `node_modules/`, `.venv/`, `tomcat.*/`; cân nhắc loại `.agent/` & `TIPS_QUOTA.md` nếu nộp bài kiểm thử độc lập).
