# AI agent marketing team architecture

Two Telegram doors on one Hermes install. `default` handles miscellaneous work. `mkt-lead` handles marketing. Marketing drafts wait for a person to approve them, and that person posts them.

**Trạng thái:** thiết kế, chưa có skill, chưa cài lên VPS. Đã đối chiếu với [docs Hermes Agent](https://hermes-agent.nousresearch.com/docs) ngày 26/11/2026.

Mức tự chủ là L1: agent soạn nháp và ghi file. Agent không gửi email, không đăng bài, không trả lời khách.

## Server

Gateway và dispatcher nằm ở profile `default`. Bốn profile marketing nằm trong `profiles/`. Chi tiết từng file: [vps-tree.md](vps-tree.md).

```text
~/.hermes/                                   # server
├── config.yaml, .env                        # profile default: gateway chung + dispatcher
├── kanban.db                            [H]
└── profiles/
    ├── mkt-lead/                            # + .env [B], scripts/ (chép từ deploy/scripts)
    ├── mkt-research/                        # + .env [B]
    ├── mkt-content/                         # + .env [B]
    └── mkt-review/                          # + .env [B]
```

## Hai cửa

```text
Người
  │ hai bot Telegram, hai allowlist
  │
  ├─ cửa 1  default                 việc linh tinh
  │         hỏi đáp, não công ty, workspace trợ lý
  │
  └─ cửa 2  mkt-lead                việc marketing
            hỏi lại, tạo card, comment, unblock
              │
              ▼  Board Kanban. Gateway của default đẩy card
        mkt-research ──► mkt-content ──► mkt-review ──► chờ người duyệt
              │
              └ delegate_task: 5 sub-agent khi audit
```

Cửa 1 và cửa 2 là hai cuộc chat. Lịch sử và bộ nhớ không đi chung. Não công ty trên đĩa thì cửa 1 và ba worker marketing đều đọc được.

Gateway chạy một process ở `default` và phục vụ cả `mkt-lead`. Board dùng chung là `~/.hermes/kanban.db`. Đóng chat trợ lý thì card marketing vẫn chạy, vì dispatcher nằm ở gateway. Cron marketing báo vào bot của cửa 2.

## Đường dẫn

Não công ty, chỉ đọc: `/srv/hermes/company/shared-skills/company-brain`  
Việc marketing: `/srv/hermes/mkt/workspace`  
Việc linh tinh: `/srv/hermes/tro-ly/workspace`

## Profile

| Profile | Vai | Tool trên Telegram / worker | Model | Skill |
|---|---|---|---|---|
| `default` | Cửa 1: việc linh tinh. Giữ gateway và dispatcher | hỏi đáp | model sẵn có của VPS | `tl-hoi-dap`, `company-brain` |
| `mkt-lead` | Cửa 2: điều phối marketing, không tự viết | `kanban`, `clarify`, `memory`, `skills` | mạnh | `mkt-plan` |
| `mkt-research` | Brief, audit, đối thủ, SEO | `web`, `file`, `terminal`, `skills`, `delegation` | trung bình; sub-agent rẻ | `mkt-brief`, `mkt-audit`, `mkt-page-scan`, `mkt-competitors`, `mkt-seo` |
| `mkt-content` | Viết nội dung | `file`, `skills` | rẻ, viết tiếng Việt | `mkt-social`, `mkt-emails`, `mkt-copy`, `mkt-ads` |
| `mkt-review` | Chấm bài, giữ cổng duyệt | `file`, `skills` | khác model của content | `mkt-review-check` |

`mkt-lead` bật Kanban cho Telegram:

```bash
hermes -p mkt-lead tools enable kanban --platform telegram
```

Dispatcher chỉ spawn ba worker:

```yaml
kanban:
  review_dispatch: false
  dispatch_profiles: [mkt-research, mkt-content, mkt-review]
  default_workdir: /srv/hermes/mkt/workspace
```

Khóa này nằm trong `~/.hermes/config.yaml` của profile `default`, nơi gateway chạy. `review_dispatch: false` vì cổng duyệt là người và profile `mkt-review`, không phải skill review code `sdlc-review`.

## Luồng

**Cửa 1, `default`.** Người nhắn bot trợ lý. Agent trả lời trong chat đó, đọc `company-brain` và workspace `/srv/hermes/tro-ly/workspace`. Cửa này không tạo card marketing. Câu "duyệt" gửi vào đây không mở card đang chờ.

**Cửa 2, `mkt-lead`.** Người nhắn bot phòng marketing.

1. Lead hỏi lại nếu thiếu thông tin.
2. Lead tạo ba card nối bằng `parents`. Mỗi card ghim skill của profile nhận việc, và workspace là `dir:/srv/hermes/mkt/workspace`.
3. `mkt-research` viết `work/<id>/brief.md` rồi `kanban_complete`.
4. `mkt-content` đọc brief và `company-brain`, viết `work/<id>/drafts/` rồi `kanban_complete`.
5. `mkt-review` chấm theo checklist, ghi `work/<id>/review.md`.
   - **Đạt:** chép sang `outputs/review/<id>/`, rồi `kanban_block` với `kind: needs_input`. Chat của lead nhận báo.
   - **Chưa đạt:** ghi việc cần sửa vào comment, rồi `kanban_block` với `kind: needs_input`. Lead tạo card sửa cho content và card duyệt lại nối phía sau. Tối đa hai vòng. Hết vòng thì card đứng ở blocked cho người.
6. Người trả lời lead: "duyệt" hoặc "sửa chỗ này".
   - **Duyệt:** lead ghi comment và `kanban_unblock`. Review chạy lại, chuyển bản đã duyệt sang `outputs/approved/<id>/`, rồi `kanban_complete`. Người tự đăng.
   - **Sửa:** lead tạo card sửa và card duyệt lại. Vòng sửa là card mới.

Review kết thúc bằng `kanban_block` hoặc `kanban_complete`. Review không gọi `kanban_create` và không gọi `kanban_request_review`. Card do worker tạo không vào subscription Telegram của cuộc hội thoại đã mở chuỗi. Lead là profile tạo card, nên lead nhận sự kiện block và complete.

Cùng một card bị block, unblock, rồi block lại cùng một lý do sẽ bị Hermes đưa sang cột triage sau hai lần. Vì vậy vòng sửa đi bằng card mới.

## Kiến thức và bộ nhớ

| Loại | Nơi đặt | Ai đọc |
|---|---|---|
| Thương hiệu, sản phẩm, khách, claim cấm | `/srv/hermes/company/shared-skills/company-brain` | `default`, research, content, review |
| Bảng giá, khuyến mãi, lịch chiến dịch | `workspace/kb/` | worker, qua file |
| Bài học sau mỗi lần duyệt | `workspace/kb/learnings.md` | worker |
| Quy ước thư mục, nguồn sự thật, cấm tự đăng | `workspace/.hermes.md` | worker, vì cwd của card là workspace |
| Luật điều phối của lead | skill `mkt-plan` | lead |

Lead không có `terminal.cwd` và không gắn `skills.external_dirs`. Lead không nạp `.hermes.md` của workspace marketing.

Memory bật ở `default` và `mkt-lead`, kèm `memory.write_approval: true`. Ba worker tắt memory. Một profile có một bộ nhớ chung cho mọi người trong allowlist.

`company-brain` để quyền chỉ đọc với user chạy Hermes. `skills.write_approval: true` chỉ chặn tool sửa skill. Tool `file` vẫn ghi được file trong `external_dirs` nếu hệ điều hành cho phép.

## Cron

Ba job là cron no-agent của `mkt-lead`, không tốn token. `jobs.json` cài vào ở trạng thái paused. Script nằm trong `scripts/` của profile lead vì distribution không chép thư mục đó. Múi giờ `Asia/Ho_Chi_Minh`.

| Lịch | Script | Việc |
|---|---|---|
| Thứ Hai 08:00 | `weekly-social.sh` | Tạo chuỗi card lịch social tuần, có `--idempotency-key`, rồi `notify-subscribe` |
| Ngày 1 | `monthly-audit.sh` | Tạo card audit website và đối thủ cho `mkt-research` |
| Thứ Sáu 16:00 | `weekly-report.sh` | Gửi `hermes kanban stats` và `list` vào Telegram của phòng marketing |

Script cron tạo card bằng CLI, nên phải gọi `notify-subscribe`. Chat tạo card thì Hermes tự subscribe.

## Repo sẽ dựng

[vps-tree.md](vps-tree.md) là trạng thái đĩa sau khi cài. Ký hiệu: **[S]** có sẵn từ Hermes, **[C]** chép từ repo, **[H]** Hermes tự tạo, **[K]** chỉ khi bật tính năng đó. Cây server rút gọn nằm ở đầu trang.

Năm repo nguồn chưa có file trong repo này:

| Repo | Việc |
|---|---|
| `mkt-team-system` | Agent Spec, eval, `company-brain`, script cron, mẫu workspace |
| `mkt-lead` | distribution: `SOUL.md`, `config.yaml`, `mkt-plan`, `cron/jobs.json` |
| `mkt-research` | năm skill nghiên cứu |
| `mkt-content` | bốn skill viết |
| `mkt-review` | `mkt-review-check` |

Workspace và `.env` dựng lúc deploy. Distribution không mang hai thứ đó.

## Khi dựng

- Mọi card dùng workspace `dir:/srv/hermes/mkt/workspace`. Thư mục này là thư mục thường. Hermes xóa scratch workspace khi card hoàn tất.
- `hermes -p mkt-lead kanban list` và `hermes kanban list` phải ra cùng một board trước khi resume cron.
- `hermes -p <profile> skills opt-out` cho cả năm profile. `hermes update` vẫn gieo bundled skill vào mọi profile.
- Gateway dưới systemd cần `sudo loginctl enable-linger <user>`. Không có session bus thì dispatcher không spawn worker.
- `terminal.backend: docker` của research chỉ giữ khi container thấy script trong skill và `/srv/hermes/mkt`. Content và review viết markdown bằng tool `file`.
- Chạy một yêu cầu thật đến `outputs/approved/<id>/` và đo token trước khi ước tính chi phí tháng. Audit tháng spawn năm sub-agent, nên `delegation.max_concurrent_children` phải đủ năm.

## Docs Hermes dùng để chốt bản này

- [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)
- [Worker lanes](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban-worker-lanes)
- [Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles)
- [Profile distributions](https://hermes-agent.nousresearch.com/docs/user-guide/profile-distributions)
- [Multi-profile gateways](https://hermes-agent.nousresearch.com/docs/user-guide/multi-profile-gateways)
- [Skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)
- [Context files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files)
- [Script-only cron](https://hermes-agent.nousresearch.com/docs/guides/cron-script-only)
