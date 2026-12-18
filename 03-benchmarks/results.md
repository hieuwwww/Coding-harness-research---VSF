# Bảng kết quả chung

[Danh mục](experiments.md) · [Từ điển](data-dictionary.md) · [Sổ nguồn](../06-references/sources.md)

Ô trống: chưa xử lý. `ND`: đã kiểm tra nhưng không đủ dữ liệu, nêu lý do ở cột cuối. Không điền số liệu minh họa.

**OpenCode 2.2.7** — Tính lại từ `finished` trong feed `1xhh2cu` theo `finished_fields`, lọc `opencode-2.2.7` và model từng EID. Lấy trung bình `run_seconds` (agent + verifier, không phải trung vị trên giao diện), `input_tokens + output_tokens` và `cost_usd` trên từng mẫu có dữ liệu. USD/pass dùng tổng chi phí chưa làm tròn. Giá do Harbor báo hoặc ước tính theo bảng giá khi thiếu, không gồm sandbox; không phân biệt được từng nguồn giá trong feed. S019–S023, [sổ nguồn](../06-references/sources.md).

| EID | Harness | Phiên bản | Hợp lệ | Infra | Pass | Điểm | s/lượt | token/lượt | USD API/lượt | n (s/token/USD) | USD/pass | Nguồn / trạng thái / ghi chú |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E01 | Claude Code | | | | | | | | | | | |
| E01 | Codex CLI | | | | | | | | | | | |
| E01 | Antigravity CLI | | | | | | | | | | | |
| E01 | OpenCode | 2.2.7 | 248 | 0 | 168 | 67,74% | 1627,84 | 4107675 | 0,1734 | 248/248/248 | 0,2559 | S019–S023 · Đã xác thực |
| E01 | Hermes Agent | | | | | | | | | | | |
| E01 | GitHub Copilot CLI | | | | | | | | | | | |
| E02 | Claude Code | | | | | | | | | | | |
| E02 | Codex CLI | | | | | | | | | | | |
| E02 | Antigravity CLI | | | | | | | | | | | |
| E02 | OpenCode | 2.2.7 | 248 | 0 | 129 | 52,02% | 1798,59 | 2355838 | 0,7816 | 248/238/248 | 1,5027 | S019–S023 · Đã xác thực; thiếu token 10 lượt |
| E02 | Hermes Agent | | | | | | | | | | | |
| E02 | GitHub Copilot CLI | | | | | | | | | | | |
| E03 | Claude Code | | | | | | | | | | | |
| E03 | Codex CLI | | | | | | | | | | | |
| E03 | Antigravity CLI | | | | | | | | | | | |
| E03 | OpenCode | 2.2.7 | 248 | 0 | 138 | 55,65% | 1994,96 | 2442796 | 0,1370 | 248/246/248 | 0,2462 | S019–S023 · Đã xác thực; thiếu token 2 lượt |
| E03 | Hermes Agent | | | | | | | | | | | |
| E03 | GitHub Copilot CLI | | | | | | | | | | | |
| E04 | Claude Code | | | | | | | | | | | |
| E04 | Codex CLI | | | | | | | | | | | |
| E04 | Antigravity CLI | | | | | | | | | | | |
| E04 | OpenCode | 2.2.7 | 248 | 0 | 154 | 62,10% | 1009,94 | 1228172 | 0,9818 | 248/248/248 | 1,5811 | S019–S023 · Đã xác thực |
| E04 | Hermes Agent | | | | | | | | | | | |
| E04 | GitHub Copilot CLI | | | | | | | | | | | |
| E05 | Claude Code | | | | | | | | | | | |
| E05 | Codex CLI | | | | | | | | | | | |
| E05 | Antigravity CLI | | | | | | | | | | | |
| E05 | OpenCode | 2.2.7 | 248 | 0 | 157 | 63,31% | 1087,51 | 2764485 | 0,7173 | 248/247/247 | ND | S019–S023 · Đã xác thực; thiếu 1 giá API và 1 số token |
| E05 | Hermes Agent | | | | | | | | | | | |
| E05 | GitHub Copilot CLI | | | | | | | | | | | |
