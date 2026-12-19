# Hồ sơ: Antigravity CLI

Phạm vi: CLI/TUI (`agy`) · Benchmark: **1.4.6** (2026-10-23) · Truy cập: 2026-12-19 · Reviewer: chưa phân công. S019, S030.

Mục 1–5 mô tả tài liệu CLI hiện hành, đối chiếu changelog khi có bằng chứng cho 1.4.6. Xem [hạn chế](../01-research-design/limitations.md).

## 1. Tổng quan

- Google phát triển Antigravity CLI, dùng chung harness với Antigravity App, có giao diện IDE và SDK riêng. Giấy phép mã nguồn và mã nguồn đầy đủ CLI: ND (đã kiểm tra tài liệu giới thiệu và FAQ). S029, S041, S042. · Đã xác thực theo phạm vi nguồn; ND cho phần chưa rõ.
- `/model` chọn Gemini và model đối tác Claude tùy gói. BYOK qua `modelProvider: gemini`, `GEMINI_API_KEY` và endpoint tương thích Gemini qua `GOOGLE_GEMINI_BASE_URL`. Model offline trong CLI: ND. Năm model Baseten được xác nhận trong benchmark 1.4.6. S031, S032, S019. · Đã xác thực theo phạm vi nguồn; ND cho phần chưa rõ.

## 2. Cơ chế hoạt động

- Agent lặp việc lập kế hoạch, gọi tool đọc/sửa file, chạy lệnh, kiểm tra kết quả và điều chỉnh theo phản hồi. Mức tự kiểm tra phụ thuộc nhiệm vụ. S033, S043. · Đã xác thực theo phạm vi nguồn.
- Tìm file/thư mục qua `@`, tìm trong workspace bằng agent. Index ngữ nghĩa mặc định: ND. `/context` hiển thị mức dùng token, context tự nén thành checkpoint hoặc gọi `/compact` (từ 1.2.15). S034. · Đã xác thực theo phạm vi nguồn; ND cho phần chưa rõ.
- Agent chính giao việc cho subagent bất đồng bộ, quản lý qua `/agents`, theo dõi lệnh nền bằng `/tasks`. Bản 1.4.6 có bằng chứng về quyền subagent; Swarm preview từ 1.5.5. S035, S030, S043. · Đã xác thực theo phạm vi nguồn.

## 3. Mở rộng

- MCP qua `mcp_config.json`, quy ước repo qua `AGENTS.md`, `GEMINI.md` hoặc `.agents/rules/`, skill `SKILL.md`, hook `hooks.json`, custom agent Markdown. Plugin có thể đóng gói các thành phần này. S036, S037, S030. · Đã xác thực theo phạm vi nguồn.
- `agy -p` chạy headless cho script/CI, hỗ trợ đầu ra JSON. Python SDK `google-antigravity` dùng chung harness. S038, S042. · Đã xác thực theo phạm vi nguồn.

## 4. An toàn và kiểm soát

- CLI hiện hành dùng quy tắc `deny` > `ask` > `allow` theo tài nguyên. `request-review` yêu cầu duyệt thao tác nhạy cảm; `auto` và `--sandbox` hỗ trợ cô lập lệnh. Phạm vi file/mạng và mặc định phụ thuộc chế độ, hệ điều hành và phiên bản. Changelog 1.4.6 ghi nhận bảo vệ thông tin xác thực bổ sung trong sandbox. S039, S040, S030. · Đã xác thực theo phạm vi nguồn.
- `/rewind` hoàn tác hội thoại và file đã sửa. FAQ cho phép tắt thu thập dữ liệu trong cài đặt; gói tổ chức có chính sách riêng. Thời hạn lưu dữ liệu theo chế độ tài khoản: ND. S044, S041, S045. · Đã xác thực theo phạm vi nguồn; ND cho phần chưa rõ.

## 5. Chi phí

- Free/Plus có quota tuần; Pro/Ultra có quota làm mới mỗi 5 giờ và giới hạn tuần. Bài công bố giá nêu Pro **20 USD/tháng**, Ultra **100 hoặc 200 USD/tháng** tại thời điểm công bố. Pro/Ultra có thể bật AI credit vượt quota; BYOK Gemini tính theo giá API. Giá địa phương và hạn mức token cố định: ND. S045, S046, S032. · Đã xác thực theo phạm vi nguồn; ND cho phần chưa rõ.

## 6. Số liệu

- Stack Overflow 2026, *AI coding agents → Used*: **1.956/12.255 (16,0%)** chọn “Google Antigravity” trong câu hỏi về coding agent/assistant đã dùng trong 12 tháng qua (chọn nhiều lựa chọn). Khảo sát theo sản phẩm, nên **CLI 1.4.6: ND**. S026. · Đã xác thực theo phạm vi nguồn; ND cho phần chưa rõ.
- [E01–E05](../03-benchmarks/results.md): 1.240 lượt của `antigravity-cli` 1.4.6, 248 lượt/model, không có lỗi infra. Thiếu token và giá API ở một số lượt, xem [hạn chế](../01-research-design/limitations.md). S019, S020–S023. · Đã xác thực theo phạm vi nguồn.

## 7. Đánh giá

**Điểm khác biệt đáng chú ý:** CLI chia sẻ harness với các giao diện Antigravity của Google, kết hợp agent chính, subagent và tự động hóa terminal. S029, S035, S038. · Đã xác thực theo phạm vi nguồn.

- **Điểm mạnh (suy đoán):** phù hợp tác vụ song song nhờ subagent; tái sử dụng quy ước dự án qua skills/rules; có headless và BYOK cho CI. S035, S036, S038, S032.
- **Điểm yếu (suy đoán):** quota và danh mục model phụ thuộc gói Google; độ linh hoạt provider phụ thuộc tương thích endpoint; khả năng kiểm chứng internals cần rà soát theo phiên bản. S031, S032, S030.
- **Phù hợp (suy đoán):** nhóm dùng Gemini/Google Cloud, làm việc qua terminal, chia tác vụ hoặc chạy CI. Khi cần chạy offline hoặc kiểm toán mã nguồn harness, cần xác minh khả năng đáp ứng. S029, S032, S035, S038.
