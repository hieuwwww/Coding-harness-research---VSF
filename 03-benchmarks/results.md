# Bảng kết quả chung

[Danh mục](experiments.md) · [Từ điển](data-dictionary.md) · [Sổ nguồn](../06-references/sources.md)

Ô trống: chưa xử lý. `ND`: đã kiểm tra nhưng không đủ dữ liệu, nêu lý do ở cột cuối. Không điền số liệu minh họa.

**OpenCode 2.2.7** — Tính lại từ `finished` trong feed `1xhh2cu` theo `finished_fields`, lọc `opencode-2.2.7` và model từng EID. Lấy trung bình `run_seconds` (agent + verifier, không phải trung vị trên giao diện), `input_tokens + output_tokens` và `cost_usd` trên từng mẫu có dữ liệu. USD/pass dùng tổng chi phí chưa làm tròn. Giá do Harbor báo hoặc ước tính theo bảng giá khi thiếu, không gồm sandbox; không phân biệt được từng nguồn giá trong feed. S019–S023, [sổ nguồn](../06-references/sources.md).

**Codex CLI 0.164.0+baseten-catalog.1** — Lọc `harnesses.id = codex` trong cùng feed và ghép theo `models.id`. Dùng cùng công thức như OpenCode. Mỗi cặp model × task có bốn lượt, giữ kết quả chấm khi timeout và không cộng thêm retry. Dùng trực tiếp `cost_usd` kể cả giá 0, loại giá trị null khỏi trung bình. Xem [ngoại lệ về giá](../01-research-design/limitations.md). S019–S023, S046–S049.

**Antigravity CLI 1.4.6** — Cùng feed `1xhh2cu` đã hoàn tất, lọc `antigravity-cli` theo model và giải mã `finished_fields`. Mỗi EID có đủ 62 task × 4 lượt, không có infra. Timeout tính vào mẫu hợp lệ. Dùng cùng cách tính thời gian, token và API như OpenCode ở trên. S019, S020–S023.

**Claude Code 2.1.308** — Lọc `harnesses.id = claude-code` trong cùng feed `1xhh2cu` (tải lúc 02:59 UTC ngày 2026-12-19), cùng công thức thời gian, token và giá như hai harness trên. Khác ở cột Pass: lượt pass có `lookup > 0` (tra lời giải trên mạng hoặc gian lận khác) được tính là fail nhưng vẫn giữ trong mẫu số, đúng quy tắc của leaderboard và README. Cách này cho tỷ lệ pass khớp README ở cả 22 harness; Claude Code là 730/1.240 = 58,9%. “USD/pass theo leaderboard” ở cột cuối là số do `live.js` của leaderboard tính (chi phí trung bình mỗi task ÷ tỷ lệ pass); lượt thiếu giá không có trong trung bình, nên cột USD/pass vẫn ghi ND theo quy ước nhóm. S019–S021, S068.

> **Chưa so sánh trực tiếp với dòng Codex CLI và OpenCode.** Hai harness này chưa áp dụng quy tắc `lookup`. Xem số đối chiếu trong [hạn chế](../01-research-design/limitations.md).
**Hermes Agent 0.22.5** — Lọc `hermes` trong `finished` của feed `1xhh2cu`, ghép theo `models.id`. Tính thời gian, token và giá như OpenCode, giữ giá 0, bỏ giá trị null theo từng cột. Theo hàm `build()` trong S021, lượt có `lookup > 0` đã báo pass được chấm fail và vẫn thuộc mẫu hợp lệ. Trong 31 lượt bị gắn cờ, 30 lượt đổi kết quả và 1 lượt đã trượt. Xem [giới hạn khi so sánh](../01-research-design/limitations.md). S019–S023, S046–S049, S068.

| EID | Harness | Phiên bản | Hợp lệ | Infra | Pass | Điểm | s/lượt | token/lượt | USD API/lượt | n (s/token/USD) | USD/pass | Nguồn / trạng thái / ghi chú |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E01 | Claude Code | 2.1.308 | 248 | 0 | 169 | 68,15% | 2452,88 | 4094323 | 0,1907 | 248/243/243 | ND | S019–S022, S023, S068 · Đã đối chiếu feed, chờ reviewer · Thiếu token và giá API ở 5 lượt; 2 lượt pass bị tính fail do gian lận. USD/pass theo leaderboard: 0,2847 |
| E01 | Codex CLI | 0.164.0+baseten-catalog.1 | 248 | 0 | 172 | 69,35% | 1836,73 | 4996383 | 0,1595 | 248/247/247 | ND | S019–S022, S023 · Đã xác thực · Thiếu token và giá API ở 1 lượt |
| E01 | Antigravity CLI | 1.4.6 | 248 | 0 | 146 | 58,87% | 2202,91 | 6181885 | 0,1641 | 248/241/241 | ND | S019, S020–S023 · Đã xác thực; thiếu token và giá API 7 lượt |
| E01 | OpenCode | 2.2.7 | 248 | 0 | 168 | 67,74% | 1627,84 | 4107675 | 0,1734 | 248/248/248 | 0,2559 | S019–S023 · Đã xác thực |
| E01 | Hermes Agent | 0.22.5 | 248 | 0 | 155 | 62,50% | 2129,08 | 4698216 | 0,1880 | 248/239/241 | ND | S019–S022, S023 · Chờ kiểm tra · Thiếu token 9 lượt, giá API 7 lượt. S021 đổi 5/160 lượt đạt ban đầu thành trượt |
| E01 | GitHub Copilot CLI | 1.0.103 | 248 | 0 | 146 | 58,87% | 2288,10 | 2830991 | 0,2807 | 248/242/245 | ND | S019, S096 · Chờ kiểm tra · Thiếu token 6 lượt, giá API 3 lượt; một lượt pass có cờ `lookup` |
| E02 | Claude Code | | | | | | | | | | | |
| E01 | GitHub Copilot CLI | | | | | | | | | | | |
| E02 | Claude Code | 2.1.308 | 248 | 0 | 135 | 54,44% | 2566,43 | 3040401 | 0,9601 | 248/246/246 | ND | S019–S022, S046, S068 · Đã đối chiếu feed, chờ reviewer · Thiếu token và giá API ở 2 lượt; 3 lượt giá 0 USD; 1 lượt pass bị tính fail do gian lận. USD/pass theo leaderboard: 1,7689 |
| E02 | Codex CLI | 0.164.0+baseten-catalog.1 | 248 | 0 | 144 | 58,06% | 1245,05 | 1859311 | 0,4632 | 248/247/247 | ND | S019–S022, S046 · Đã xác thực · Thiếu token và giá API ở 1 lượt |
| E02 | Antigravity CLI | 1.4.6 | 248 | 0 | 135 | 54,44% | 2696,29 | 5560682 | 1,3059 | 248/238/245 | ND | S019, S020–S023 · Đã xác thực; thiếu token 10 lượt, giá API 3 lượt |
| E02 | OpenCode | 2.2.7 | 248 | 0 | 129 | 52,02% | 1798,59 | 2355838 | 0,7816 | 248/238/248 | 1,5027 | S019–S023 · Đã xác thực; thiếu token 10 lượt |
| E02 | Hermes Agent | 0.22.5 | 248 | 0 | 143 | 57,66% | 2571,83 | 2676012 | 0,9357 | 248/219/247 | ND | S019–S022, S046 · Chờ kiểm tra · Thiếu token 29 lượt, giá API 1 lượt. S021 đổi 5/148 lượt đạt ban đầu thành trượt |
| E02 | GitHub Copilot CLI | 1.0.103 | 248 | 0 | 136 | 54,84% | 2336,41 | 2224309 | 0,9597 | 248/229/246 | ND | S019, S096 · Chờ kiểm tra · Thiếu token 19 lượt, giá API 2 lượt |
| E03 | Claude Code | | | | | | | | | | | |
| E02 | GitHub Copilot CLI | | | | | | | | | | | |
| E03 | Claude Code | 2.1.308 | 248 | 0 | 141 | 56,85% | 2578,73 | 3351898 | 0,2059 | 248/246/246 | ND | S019–S022, S047, S068 · Đã đối chiếu feed, chờ reviewer · Thiếu token và giá API ở 2 lượt; 1 lượt giá 0 USD; 1 lượt pass bị tính fail do gian lận. USD/pass theo leaderboard: 0,3670 |
| E03 | Codex CLI | 0.164.0+baseten-catalog.1 | 248 | 0 | 147 | 59,27% | 1569,16 | 2443841 | 0,1342 | 248/246/246 | ND | S019–S022, S047 · Đã xác thực · Thiếu token và giá API ở 2 lượt |
| E03 | Antigravity CLI | 1.4.6 | 248 | 0 | 138 | 55,65% | 2435,87 | 5257180 | 0,2474 | 248/246/248 | 0,4445 | S019, S020–S023 · Đã xác thực; thiếu token 2 lượt |
| E03 | OpenCode | 2.2.7 | 248 | 0 | 138 | 55,65% | 1994,96 | 2442796 | 0,1370 | 248/246/248 | 0,2462 | S019–S023 · Đã xác thực; thiếu token 2 lượt |
| E03 | Hermes Agent | 0.22.5 | 248 | 0 | 151 | 60,89% | 2234,24 | 2993453 | 0,1996 | 248/223/246 | ND | S019–S022, S047 · Chờ kiểm tra · Thiếu token 25 lượt, giá API 2 lượt. S021 đổi 7/158 lượt đạt ban đầu thành trượt |
| E03 | GitHub Copilot CLI | 1.0.103 | 248 | 0 | 147 | 59,27% | 2346,28 | 1659031 | 0,1771 | 248/229/245 | ND | S019, S096 · Chờ kiểm tra · Thiếu token 19 lượt, giá API 3 lượt; một lượt pass có cờ `lookup` |
| E04 | Claude Code | | | | | | | | | | | |
| E03 | GitHub Copilot CLI | | | | | | | | | | | |
| E04 | Claude Code | 2.1.308 | 248 | 0 | 154 | 62,10% | 2153,71 | 1393431 | 1,2072 | 248/248/248 | 1,9440 | S019–S022, S048, S068 · Đã đối chiếu feed, chờ reviewer · Đủ dữ liệu |
| E04 | Codex CLI | 0.164.0+baseten-catalog.1 | 248 | 0 | 158 | 63,71% | 1847,74 | 1459942 | 1,1337 | 248/248/248 | 1,7795 | S019–S022, S048 · Đã xác thực · Có 1 lượt giá 0 USD |
| E04 | Antigravity CLI | 1.4.6 | 248 | 0 | 141 | 56,85% | 2059,66 | 2591243 | 1,5390 | 248/247/247 | ND | S019, S020–S023 · Đã xác thực; thiếu token và giá API 1 lượt |
| E04 | OpenCode | 2.2.7 | 248 | 0 | 154 | 62,10% | 1009,94 | 1228172 | 0,9818 | 248/248/248 | 1,5811 | S019–S023 · Đã xác thực |
| E04 | Hermes Agent | 0.22.5 | 248 | 0 | 151 | 60,89% | 1732,17 | 1363642 | 1,1088 | 248/246/248 | 1,8210 | S019–S022, S048 · Chờ kiểm tra · Thiếu token 2 lượt |
| E04 | GitHub Copilot CLI | 1.0.103 | 248 | 0 | 144 | 58,06% | 2010,20 | 1484316 | 1,0442 | 248/247/247 | ND | S019, S096 · Chờ kiểm tra · Thiếu token và giá API 1 lượt |
| E05 | Claude Code | | | | | | | | | | | |
| E04 | GitHub Copilot CLI | | | | | | | | | | | |
| E05 | Claude Code | 2.1.308 | 248 | 0 | 131 | 52,82% | 2629,81 | 9794645 | 1,9974 | 248/245/245 | ND | S019–S022, S049, S068 · Đã đối chiếu feed, chờ reviewer · Thiếu token và giá API ở 3 lượt; 1 lượt pass bị tính fail do gian lận. USD/pass theo leaderboard: 3,7531 |
| E05 | Codex CLI | 0.164.0+baseten-catalog.1 | 248 | 0 | 143 | 57,66% | 1534,62 | 4308835 | 0,9774 | 248/246/246 | ND | S019–S022, S049 · Đã xác thực · Thiếu token và giá API ở 2 lượt |
| E05 | Antigravity CLI | 1.4.6 | 248 | 0 | 126 | 50,81% | 1636,49 | 4780879 | 1,1560 | 248/246/246 | ND | S019, S020–S023 · Đã xác thực; thiếu token và giá API 2 lượt |
| E05 | OpenCode | 2.2.7 | 248 | 0 | 157 | 63,31% | 1087,51 | 2764485 | 0,7173 | 248/247/247 | ND | S019–S023 · Đã xác thực; thiếu 1 giá API và 1 số token |
| E05 | Hermes Agent | 0.22.5 | 248 | 0 | 143 | 57,66% | 1835,20 | 2820354 | 0,9755 | 248/243/247 | ND | S019–S022, S049 · Chờ kiểm tra · Thiếu token 5 lượt, giá API 1 lượt. S021 đổi 13/156 lượt đạt ban đầu thành trượt |
| E05 | GitHub Copilot CLI | 1.0.103 | 248 | 0 | 135 | 54,44% | 2052,00 | 3009953 | 1,3834 | 248/244/245 | ND | S019, S096 · Chờ kiểm tra · Thiếu token 4 lượt, giá API 3 lượt |
