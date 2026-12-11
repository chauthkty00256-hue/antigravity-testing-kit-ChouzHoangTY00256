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
│   │   │   ├── SKILL.md                       # Quy trình 6 bước dựng khung Automation khi có source code
│   │   │   └── references/sample-architecture.md  # Kiến trúc chi tiết kế thừa từ SOF309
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
