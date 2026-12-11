# Antigravity Testing Kit — ChouzHoangTY00256

Bộ cấu hình môi trường kiểm thử AI (`.agent/`) dành cho **Google Antigravity IDE**, kết hợp cấu trúc chuẩn `rules / skills / workflows` và kế thừa toàn bộ tiêu chuẩn thiết kế tài liệu kiểm thử, báo cáo lỗi, kiến trúc Automation Testing (JUnit 5, Selenium 4 POM + TestNG, Screenshot & Excel Report Listeners, GitHub Actions CI/CD) từ dự án mẫu `SOF309_SD21308_TY00256_THKChau`.

## Cấu trúc thư mục

```text
.
├── .agent/
│   ├── rules/                         # Quy tắc bắt buộc AI luôn tuân thủ
│   │   ├── qa-core-standards.md       # Ngôn ngữ, Zero Hallucination, quy ước ID (BR/NFR/R/TC/BUG)
│   │   ├── test-artifacts-format.md   # Bảng Test Case 10 cột, Test Plan 7 mục, Bug Report chuẩn
│   │   └── automation-coding-standards.md # Chuẩn POM, cấm Thread.sleep, cô lập mock data, Self-Fix
│   ├── skills/                        # Kỹ năng chuyên biệt theo từng giai đoạn kiểm thử
│   │   ├── requirement-analysis/SKILL.md
│   │   ├── test-case-design/SKILL.md
│   │   ├── bug-reporting/SKILL.md
│   │   └── automation-framework-blueprint/
│   │       ├── SKILL.md
│   │       └── references/sample-architecture.md
│   └── workflows/                     # Slash commands thực thi từng bước
│       ├── analyze-docs.md            # /analyze-docs
│       ├── create-test-plan.md        # /create-test-plan
│       ├── generate-test-cases.md     # /generate-test-cases
│       ├── log-bug.md                 # /log-bug
│       └── bootstrap-automation.md    # /bootstrap-automation
└── docs/
    └── requirements/                  # Đặt các file tài liệu đặc tả (SRS/BRD/User Story) tại đây
```

## Quy trình sử dụng nhanh

1. **Đặt tài liệu đặc tả** của dự án mới vào thư mục `docs/requirements/`.
2. **Phân tích tài liệu:** Gõ `/analyze-docs` → sinh `docs/SPECIFICATIONS.md`, danh sách `[CẦN LÀM RÕ]` và rủi ro `R-xx`.
3. **Lập kế hoạch kiểm thử:** Gõ `/create-test-plan` → sinh `docs/TEST_PLAN.md` (7 mục chuẩn IEEE 829).
4. **Thiết kế Test Cases:** Gõ `/generate-test-cases <MODULE>` (hoặc `ALL`) → sinh `docs/TEST_CASES.md` (bảng 10 cột chuẩn).
5. **Ghi nhận lỗi (khi có):** Gõ `/log-bug` → chuẩn hóa lỗi vào `docs/BUG_REPORTS.md`.
6. **Triển khai Automation (khi đã có source code):** Gõ `/bootstrap-automation` → dựng khung Unit Test, Selenium POM + TestNG, Listeners và GitHub Actions CI/CD đồng bộ với `docs/TEST_CASES.md`.
