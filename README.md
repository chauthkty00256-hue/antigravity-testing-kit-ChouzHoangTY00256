# Antigravity Testing Kit — ChouzHoangTY00256

Bộ cấu hình môi trường kiểm thử AI chuẩn cho **Google Antigravity IDE**, kết hợp kiến trúc chuẩn từ **Anh Tester — Antigravity Testing Kit (`anhtester/antigravity-testing-kit`)** và toàn bộ tiêu chuẩn thiết kế tài liệu, báo cáo lỗi, kiến trúc Automation Testing (JUnit 5 + Mockito, Selenium 4 POM + TestNG, Screenshot & Excel Report Listeners, GitHub Actions CI/CD) từ dự án mẫu **SOF309 (`SOF309_SD21308_TY00256_THKChau`)**.

---

## Cấu trúc thư mục

```text
D:\Testing_kit\
├── GEMINI.md                                  # Rule tổng toàn workspace (tự động nạp bởi Antigravity)
├── TIPS_QUOTA.md                              # Cẩm nang tối ưu Quota / Token (Chia Để Trị)
├── README.md
├── .gitignore
├── .agent/
│   ├── rules/                                 # 5 bộ quy tắc bắt buộc
│   │   ├── qa_core_standards.md               # Always-on: Tiếng Việt, Zero Hallucination, ID chuẩn, Data cụ thể
│   │   ├── test_artifacts_format.md           # Always-on: Bảng TC 10 cột SOF309, Test Plan 7 mục, Bug Report, Quality Gate
│   │   ├── locator_strategy.md                # Model-decision: Thứ tự ưu tiên & quy trình xác minh Locator 4 bước
│   │   ├── automation_rules.md                # Model-decision: POM, cấm Thread.sleep, cô lập mock, Self-Fix max 3 vòng
│   │   └── api_rules.md                       # Model-decision: HTTP Status Codes, Schema, Auth/RBAC & Rate Limit
│   ├── skills/                                # 6 kỹ năng chuyên biệt (Progressive Disclosure)
│   │   ├── requirement-analysis/SKILL.md      # Quét SRS/BRD/Mockup -> docs/SPECIFICATIONS.md + AMB-XX + R-xx
│   │   ├── rbt-test-case-design/
│   │   │   ├── SKILL.md                       # Master skill 2 modes: QUICK & FULL RBT (6 bước)
│   │   │   └── references/field-validation-checklist.md  # 15 loại Field Validation + Advanced Non-Functional
│   │   ├── test-data-generator/SKILL.md       # Sinh dữ liệu cụ thể, unique, traceable (JSON/CSV/@CsvSource/@DataProvider)
│   │   ├── bug-reporting/SKILL.md             # Chuẩn hóa Bug Report -> docs/BUG_REPORTS.md
│   │   ├── automation-framework-blueprint/
│   │   │   ├── SKILL.md                       # Quy trình 6 bước dựng khung Automation đa nền tảng Web (Java/JS/Python)
│   │   │   └── references/
│   │   │       ├── sample-architecture.md     # Kiến trúc chi tiết kế thừa từ SOF309
│   │   │       └── ci-cd-and-reporting-templates.md # Mẫu DriverManager Edge Win11, clickAndWaitForReload, Extent/Excel & CI 3 Job
│   │   └── flaky-and-locator-healer/SKILL.md  # Chẩn đoán Flaky Test & chữa Locator hỏng từ DOM thật
│   └── workflows/                             # 8 Slash Commands thực thi step-by-step
│       ├── analyze-docs.md                    # /analyze-docs
│       ├── create-test-plan.md                # /create-test-plan
│       ├── generate-test-cases.md             # /generate-test-cases (Mode QUICK)
│       ├── generate-test-cases-rbt.md         # /generate-test-cases-rbt (Mode FULL RBT 6 bước)
│       ├── generate-test-data.md              # /generate-test-data
│       ├── log-bug.md                         # /log-bug
│       ├── bootstrap-automation.md            # /bootstrap-automation
│       └── generate-ai-evidence.md            # /generate-ai-evidence (AI_EVIDENCE.md + Bảng bảo vệ 4 cột)
└── docs/
    └── requirements/                          # Đặt các file tài liệu đặc tả (SRS/BRD/User Story/Mockup) tại đây
```

---

## Lộ trình sử dụng nhanh (End-to-End AI Testing Workflow)

| Bước | Giai đoạn | Lệnh Slash Command | Sản phẩm đầu ra |
| :---: | :--- | :--- | :--- |
| 1 | Chuẩn bị tài liệu | Đặt file đặc tả vào `docs/requirements/` | Nguồn sự thật (chỉ đọc) |
| 2 | Phân tích tài liệu | `/analyze-docs` | `docs/SPECIFICATIONS.md` + bảng `AMB-XX` + rủi ro `R-xx` |
| 3 | Lập kế hoạch kiểm thử | `/create-test-plan` | `docs/TEST_PLAN.md` (7 mục chuẩn IEEE 829) |
| 4a | Sinh TC nhanh theo module | `/generate-test-cases <MODULE>` | `docs/TEST_CASES.md` (bảng 10 cột chuẩn SOF309) |
| 4b | Sinh TC bài bản (dự án phức tạp) | `/generate-test-cases-rbt` | Quy trình AI-RBT 6 bước có checkpoint Q&A & Traceability |
| 5 | Sinh bộ dữ liệu kiểm thử | `/generate-test-data` | Bảng dữ liệu nền / JSON mock / `@CsvSource` / `@DataProvider` |
| 6 | Ghi nhận lỗi phát hiện | `/log-bug` | `docs/BUG_REPORTS.md` (`BUG_<MODULE>_<XX>`) |
| 7 | Triển khai Automation (khi có code) | `/bootstrap-automation` | Unit Test (JUnit 5), Selenium POM + TestNG, Extent/Excel Report, CI/CD |
| 8 | Hoàn thiện hồ sơ AI & Bảo vệ | `/generate-ai-evidence` | `AI_EVIDENCE.md` (Y2 + 5 giai đoạn AI Y6 + Code Review) & Bảng bảo vệ 4 cột |

---

## Quy trình chuẩn 10 bước khi bắt đầu test một dự án Web mới

1. **Gắn bộ Kit vào dự án mới:** Clone/giải nén dự án web mới ra thư mục riêng → copy `.agent/`, `GEMINI.md` (và `TIPS_QUOTA.md`) từ repo này vào thư mục gốc dự án → tạo `docs/requirements/` chứa tài liệu đặc tả → mở thư mục dự án trong Antigravity IDE (`File → Open Folder`).
2. **Chạy thử ứng dụng gốc *(nếu có source code)*:** Chạy đúng server của dự án (VD: `mvn compile exec:java`, tránh xung đột Tomcat ngoài) để nắm màn hình & tài khoản mẫu. *(Nếu là bài kiểm thử độc lập: tuyệt đối không sửa `src/main/`).*
3. **Phân tích đặc tả:** Gõ `/analyze-docs` → sinh `docs/SPECIFICATIONS.md`, mã `BR / NFR`, điểm mơ hồ `AMB-XX` và rủi ro `R-xx`.
4. **Lập Kế hoạch Kiểm thử:** Gõ `/create-test-plan` → sinh `docs/TEST_PLAN.md` (7 mục IEEE 829).
5. **Sinh Test Cases theo từng Module:** Mở hội thoại mới cho từng module → gõ `/generate-test-cases <MODULE>` (QUICK) hoặc `/generate-test-cases-rbt` (FULL 6 bước) → sinh `docs/TEST_CASES.md` và đồng bộ `testcase.md` (nếu dự án có). *(Dùng `/generate-test-data` khi cần thêm bộ dữ liệu biên/mock).*
6. **Triển khai Automation cuốn chiếu 3 đợt:** Gõ `/bootstrap-automation` → lần lượt dựng và chạy Unit Test (`-Pjunit`) → Servlet/API Test (`-Ptestng -Dgroups=smoke` & full) → UI E2E POM (`-Pselenium -Dbrowser=edge` trên Windows 11 hoặc `-Dheadless=true` trên CI).
7. **Phân loại lỗi & Lập Bug Report:** Lỗi script → Self-Fix tối đa 3 vòng; lỗi thật của app (`src/main/`) → giữ nguyên `Fail` trung thực và gọi `/log-bug` vào `docs/BUG_REPORTS.md`.
8. **Hoàn thiện CI/CD GitHub Actions:** Dùng mẫu 3 Job trong `ci-cd-and-reporting-templates.md` (Smoke Gate bắt buộc Pass → Full Unit/Servlet tách `target/ci-reports/` → Selenium Chrome Headless + upload Artifacts).
9. **Chốt sạch ảnh, Hồ sơ AI & Bảng Bảo Vệ:** Dọn ảnh debug cũ trong `screenshots/`, chạy lại 1 lượt sạch cuối cùng → gõ `/generate-ai-evidence` để hoàn thiện `AI_EVIDENCE.md` / `docs/AI_LOGS.md` (đủ 5 giai đoạn Y6 + AI Code Review), Bảng bảo vệ 4 cột và `README.md` gốc.
10. **Push GitHub & Nộp bài:** Kiểm tra `git diff --name-only -- src/main` (trống) → `git add / commit / push` → kiểm tra tab GitHub Actions Xanh & tải Artifacts → nén `.zip` sạch (loại `.git/`, `target/`, `tomcat.*/`).
