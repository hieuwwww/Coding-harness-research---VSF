# Hồ sơ: Codex CLI

Người phụ trách: pnt2504 · Phạm vi: CLI/TUI · Benchmark: **0.164.0+baseten-catalog.1** · Truy cập: 2026-12-18 · Reviewer: chưa phân công

Mục 1–5 đã xác thực theo [tài liệu OpenAI](../06-references/sources.md) hiện hành hoặc tag `rust-v0.164.0`, trừ các mục ND. Chưa xác minh toàn bộ tính năng trên bản Baseten. S019, S028–S045.

## 1. Tổng quan

- Codex CLI là agent lập trình mã nguồn mở của OpenAI, chạy trong terminal. Bản 0.164.0 dùng Apache-2.0. IDE extension, ứng dụng desktop và Codex Web là các giao diện khác. S028, S029.
- Đăng nhập bằng ChatGPT hoặc khóa API riêng. Dùng `/model` để chọn model (ví dụ GPT-6.2 Sol) và mức suy luận, tùy gói và cấu hình. Có thể cấu hình endpoint tương thích Responses hoặc chạy model cục bộ qua `--oss` với Ollama hay LM Studio. S028, S030–S032, S043, S045.

## 2. Cơ chế hoạt động

- Có thể lập kế hoạch với `/plan`. Model yêu cầu gọi công cụ, CLI thực thi trong phạm vi quyền rồi trả kết quả cho model để quyết định bước tiếp theo. Agent có thể sửa mã và chạy test qua shell. Cần kiểm tra log để biết test nào thực sự đã chạy. S030, S031, S033.
- Agent có thể tìm và đọc file bằng lệnh shell, ví dụ `cat README.md`. Index ngữ nghĩa mặc định **ND** trong S030, S033. Codex tự nén hội thoại khi đạt ngưỡng hoặc người dùng gọi `/compact`. S031, S033.
- Bản hiện hành bật sẵn khả năng dùng subagent. Có thể giao các phần độc lập chạy song song rồi tổng hợp kết quả. S034.

## 3. Mở rộng

- Đọc `AGENTS.md` từ gốc repo đến thư mục làm việc. Khi chọn skill, agent đọc hướng dẫn trong `SKILL.md`. Hooks như `PreToolUse` và `PostToolUse` chạy trước và sau khi gọi công cụ. S036–S038.
- Thêm máy chủ MCP bằng `codex mcp add`. Dùng `codex exec` cho script/CI và `@openai/codex-sdk` để điều khiển agent từ TypeScript. S035, S039, S040.

## 4. An toàn và kiểm soát

- Với Auto (`workspace-write`, `on-request`), agent được sửa file và chạy lệnh trong vùng làm việc, cần xin phép khi ghi ra ngoài hoặc chạy lệnh cần mạng. Có thể chọn `read-only` qua `/permissions`. S041.
- TUI 0.164.0 cho quay lại prompt trước bằng Esc hai lần rồi Enter. Khả năng khôi phục file theo checkpoint **ND** trong S031, S042. Nên xem `/diff` và tạo mốc Git trước khi chỉnh sửa lớn.
- Codex dùng thiết lập huấn luyện của tài khoản ChatGPT. Với OpenAI API, mặc định dữ liệu không dùng để huấn luyện, nhật ký giám sát lạm dụng thường được giữ tối đa 30 ngày, có ngoại lệ. S043, S044.

## 5. Chi phí

ChatGPT Plus **20 USD/tháng**, Pro từ **100 USD/tháng**. Hạn mức phụ thuộc gói, có thể áp dụng giới hạn tuần. Xem mức còn lại và thời điểm đặt lại trong Settings → Usage. Gói đủ điều kiện có thể mua thêm credit hoặc trả theo mức dùng. Phiên dùng khóa API tính riêng theo giá API. Benchmark dùng Baseten. S045, S019.

## 6. Số liệu

- Stack Overflow 2026, *AI coding agents → Used*: **3.620/12.255 (29,5%)** người trả lời chọn “OpenAI Codex” cho câu hỏi “Have you used any of the following coding agents or assistants in the past year?” Khảo sát không tách giao diện nên **Codex CLI: ND**. S026.
- [E01–E05](../03-benchmarks/results.md) có 1.240 lượt hợp lệ của `codex` bản 0.164.0+baseten-catalog.1, 248 lượt/model, không có lỗi hạ tầng. Sáu lượt thiếu token và giá API. Xem [hạn chế](../01-research-design/limitations.md). S019–S023, S046–S049.

## 7. Đánh giá

Nhận định dưới đây là **suy đoán** từ cơ chế đã xác thực. Có thể kiểm tra bằng cùng một tác vụ sửa lỗi trên repo thử nghiệm, đối chiếu quyền, kết quả test và token giữa các cấu hình.

- **Khác biệt đáng chú ý:** có thể cấu hình riêng nơi được ghi file và khi nào cần xin phép chạy lệnh. S041.
- **Điểm mạnh:** dùng chung hướng dẫn dự án cho nhiều tác vụ, tự động hóa qua CI, chia việc khảo sát repo cho nhiều agent. S034, S036, S040.
- **Điểm yếu:** subagent có thể tăng token. Chuyển nhà cung cấp cần kiểm tra tương thích API và công cụ. Hạn mức ChatGPT không chuyển sang phiên dùng khóa API. S032, S034, S045.
- **Phù hợp:** nhóm dùng Git và có test chạy được từ terminal. Với repo hạn chế truyền dữ liệu ra ngoài, cần kiểm tra endpoint và quyền mạng trước khi giao việc. S030, S032, S041, S044.
