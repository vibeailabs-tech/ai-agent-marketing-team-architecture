# Cây VPS sau khi cài

Hermes đã chạy sẵn trên VPS. Cây này là trạng thái sau khi đưa hệ thống marketing lên.

- **[S]** có sẵn từ Hermes
- **[C]** chép từ repo
- **[H]** Hermes tự tạo lúc cài hoặc lúc chạy
- **[K]** chỉ khi bật tính năng đó

`auth.json` của profile nào thì chỉ profile đó dùng. Skill không có file OAuth riêng. Hệ thống dùng API key thì chưa có `auth.json`, key nằm trong `.env` của từng profile.

```text
~/.hermes/                                              # profile default = trợ lý chung
├── hermes-agent/                                       [S] runtime, không đụng
├── gateway.pid                                         [S]
├── gateway_state.json                                  [S]
├── processes.json                                      [S]
├── cache/                                              [S]
├── cron/                                               [S] cron của Hermes, không đặt job marketing ở đây
├── SOUL.md                                             [C] tro-ly/SOUL.md
├── config.yaml                                         [C] merge vào file sẵn có, giữ model/provider cũ
│                                                         skills.external_dirs: [/srv/hermes/company/shared-skills]
│                                                         skills.write_approval: true
│                                                         memory.write_approval: true
│                                                         terminal.cwd: /srv/hermes/tro-ly/workspace
│                                                         kanban.review_dispatch: false
│                                                         kanban.dispatch_profiles: [mkt-research, mkt-content, mkt-review]
│                                                         kanban.default_workdir: /srv/hermes/mkt/workspace
├── .env                                                [H] chmod 600
│                                                         key model
│                                                         TELEGRAM_BOT_TOKEN của trợ lý
│                                                         TELEGRAM_ALLOWED_USERS
│                                                         TELEGRAM_HOME_CHANNEL
├── .env.EXAMPLE                                        [H]
├── auth.json                                           [H] OAuth riêng của default
├── mcp-tokens/                                         [K] khi default khai mcp_servers
├── kanban.db                                           [H] một board cho mọi profile
├── skills/
│   └── tl-hoi-dap/
│       └── SKILL.md                                    [C]
├── memories/                                           [H]
│   ├── MEMORY.md                                       [H]
│   └── USER.md                                         [H]
├── sessions/                                           [H]
├── state.db                                            [H]
├── logs/                                               [H]
├── home/                                               [H]
└── profiles/
    │
    ├── mkt-lead/
    │   ├── distribution.yaml                           [H] có source và installed_at
    │   ├── SOUL.md                                     [C]
    │   ├── config.yaml                                 [C]
    │   │                                                 model mạnh
    │   │                                                 platform_toolsets.telegram: [kanban, clarify, memory, skills]
    │   │                                                 memory.write_approval: true
    │   │                                                 skills.write_approval: true
    │   ├── .env                                        [H] chmod 600
    │   │                                                 key model
    │   │                                                 TELEGRAM_BOT_TOKEN của phòng marketing
    │   │                                                 TELEGRAM_ALLOWED_USERS
    │   │                                                 TELEGRAM_HOME_CHANNEL
    │   ├── .env.EXAMPLE                                [H]
    │   ├── auth.json                                   [H] OAuth riêng của mkt-lead
    │   ├── mcp-tokens/                                 [K]
    │   ├── skills/
    │   │   └── mkt-plan/
    │   │       └── SKILL.md                            [C]
    │   ├── cron/
    │   │   ├── jobs.json                               [C] paused lúc install, TZ Asia/Ho_Chi_Minh
    │   │   │                                             weekly-social    Thứ Hai 08:00
    │   │   │                                             monthly-audit    ngày 1
    │   │   │                                             weekly-report    Thứ Sáu 16:00
    │   │   ├── output/                                 [H]
    │   │   └── executions.db                           [H]
    │   ├── scripts/                                    [C] mkt-team-system/deploy/scripts/
    │   │   ├── weekly-social.sh                        [C]
    │   │   ├── monthly-audit.sh                        [C]
    │   │   └── weekly-report.sh                        [C]
    │   ├── memories/                                   [H]
    │   │   ├── MEMORY.md                               [H]
    │   │   └── USER.md                                 [H]
    │   ├── sessions/                                   [H]
    │   ├── state.db                                    [H]
    │   ├── logs/                                       [H]
    │   └── home/                                       [H]
    │
    ├── mkt-research/
    │   ├── distribution.yaml                           [H]
    │   ├── SOUL.md                                     [C]
    │   ├── config.yaml                                 [C]
    │   │                                                 model trung bình
    │   │                                                 toolset: web, file, terminal, skills, delegation
    │   │                                                 terminal.backend: docker
    │   │                                                 terminal.cwd: /srv/hermes/mkt/workspace
    │   │                                                 delegation.model: model rẻ
    │   │                                                 skills.external_dirs: [/srv/hermes/company/shared-skills]
    │   │                                                 skills.write_approval: true
    │   │                                                 memory tắt
    │   ├── .env                                        [H] chmod 600, key model, key web search nếu có
    │   ├── .env.EXAMPLE                                [H]
    │   ├── auth.json                                   [H] OAuth riêng của mkt-research
    │   ├── mcp-tokens/                                 [K]
    │   ├── skills/
    │   │   ├── mkt-brief/
    │   │   │   └── SKILL.md                            [C]
    │   │   ├── mkt-audit/
    │   │   │   ├── SKILL.md                            [C]
    │   │   │   ├── references/
    │   │   │   │   ├── content.md                      [C]
    │   │   │   │   ├── conversion.md                   [C]
    │   │   │   │   ├── competitive.md                  [C]
    │   │   │   │   ├── technical.md                    [C]
    │   │   │   │   └── strategy.md                     [C]
    │   │   │   └── scripts/
    │   │   │       └── score.py                        [C]
    │   │   ├── mkt-page-scan/
    │   │   │   ├── SKILL.md                            [C]
    │   │   │   └── scripts/
    │   │   │       └── analyze_page.py                 [C]
    │   │   ├── mkt-competitors/
    │   │   │   ├── SKILL.md                            [C]
    │   │   │   └── scripts/
    │   │   │       └── competitor_scanner.py           [C]
    │   │   └── mkt-seo/
    │   │       └── SKILL.md                            [C]
    │   ├── sessions/                                   [H]
    │   ├── state.db                                    [H]
    │   ├── logs/                                       [H]
    │   └── home/                                       [H]
    │
    ├── mkt-content/
    │   ├── distribution.yaml                           [H]
    │   ├── SOUL.md                                     [C]
    │   ├── config.yaml                                 [C]
    │   │                                                 model rẻ, viết tiếng Việt
    │   │                                                 toolset: file, skills
    │   │                                                 terminal.cwd: /srv/hermes/mkt/workspace
    │   │                                                 skills.external_dirs: [/srv/hermes/company/shared-skills]
    │   │                                                 skills.write_approval: true
    │   │                                                 memory tắt
    │   ├── .env                                        [H] chmod 600, key model
    │   ├── .env.EXAMPLE                                [H]
    │   ├── auth.json                                   [H] OAuth riêng của mkt-content
    │   ├── mcp-tokens/                                 [K]
    │   ├── skills/
    │   │   ├── mkt-social/
    │   │   │   ├── SKILL.md                            [C]
    │   │   │   └── templates/
    │   │   │       └── content-calendar.md             [C]
    │   │   ├── mkt-emails/
    │   │   │   ├── SKILL.md                            [C]
    │   │   │   └── templates/                          [C]
    │   │   ├── mkt-copy/
    │   │   │   └── SKILL.md                            [C]
    │   │   └── mkt-ads/
    │   │       └── SKILL.md                            [C]
    │   ├── sessions/                                   [H]
    │   ├── state.db                                    [H]
    │   ├── logs/                                       [H]
    │   └── home/                                       [H]
    │
    └── mkt-review/
        ├── distribution.yaml                           [H]
        ├── SOUL.md                                     [C]
        ├── config.yaml                                 [C]
        │                                                 model khác content
        │                                                 toolset: file, skills
        │                                                 terminal.cwd: /srv/hermes/mkt/workspace
        │                                                 skills.external_dirs: [/srv/hermes/company/shared-skills]
        │                                                 skills.write_approval: true
        │                                                 memory tắt
        ├── .env                                        [H] chmod 600, key model
        ├── .env.EXAMPLE                                [H]
        ├── auth.json                                   [H] OAuth riêng của mkt-review
        ├── mcp-tokens/                                 [K]
        ├── skills/
        │   └── mkt-review-check/
        │       ├── SKILL.md                            [C]
        │       └── references/
        │           └── checklist.md                    [C]
        ├── sessions/                                   [H]
        ├── state.db                                    [H]
        ├── logs/                                       [H]
        └── home/                                       [H]

/srv/hermes/company/shared-skills/                      [C] user chạy Hermes chỉ đọc
└── company-brain/
    ├── SKILL.md                                        [C]
    └── references/
        ├── thuong-hieu.md                              [C]
        ├── san-pham.md                                 [C]
        ├── khach-hang.md                               [C]
        └── claim-cam.md                                [C]

/srv/hermes/mkt/workspace/                              [C] cwd của research, content, review
├── .hermes.md                                          [C]
├── kb/
│   └── learnings.md                                    [C]
├── work/                                               [C] trống lúc mới chép
│   └── <id>/                                           [H] một yêu cầu một thư mục
│       ├── brief.md                                    [H] mkt-research
│       ├── drafts/                                     [H] mkt-content
│       └── review.md                                   [H] mkt-review
└── outputs/
    ├── review/<id>/                                    [H] chờ người duyệt
    └── approved/<id>/                                  [H] đã duyệt, người tự đăng

/srv/hermes/tro-ly/workspace/                           [C] cwd của default
├── .hermes.md                                          [C]
├── kb/                                                 [C]
└── outputs/                                            [H]
```

Năm profile đọc não công ty qua `skills.external_dirs`: `default`, `mkt-research`, `mkt-content`, `mkt-review`. `mkt-lead` không gắn `external_dirs`. `company-brain` và hai workspace nằm ngoài `~/.hermes`, backup riêng khỏi backup Hermes home.
