# Ma trận kiến trúc

Mở hồ sơ từ tên cột. Mô tả ngắn cơ chế hoặc dùng `✓` mặc định, `C` cần bật, `P` qua plugin, `✗` đã xác nhận không hỗ trợ, `ND` chưa có dữ liệu. Kèm Snnn trong từng ô có bằng chứng.

| Tiêu chí | [Claude Code](../02-harnesses/claude-code.md) | [Codex CLI](../02-harnesses/codex.md) | [Antigravity CLI](../02-harnesses/antigravity.md) | [OpenCode](../02-harnesses/opencode.md) | [Hermes Agent](../02-harnesses/hermes-agent.md) | [GitHub Copilot CLI](../02-harnesses/github-copilot.md) |
|---|---|---|---|---|---|---|
| Phiên bản | | | | Docs V2; benchmark 2.2.7 S001, S019 | | |
| Agent loop / tự kiểm tra | | | | Plan / Build; test qua shell S003, S004 | | |
| Index / search / đọc file | | | | glob, grep, read; index ngữ nghĩa ND S004 | | |
| Context / nén | | | | Tóm tắt phần cũ, giữ phần gần nhất S005 | | |
| Multi-agent / chạy nền | | | | Session con chạy nền S003 | | |
| MCP | | | | C: kết nối MCP server S010 | | |
| Project instructions | | | | AGENTS.md theo thư mục S008 | | |
| Skills / hooks | | | | SKILL.md; hooks qua plugin S009, S011 | | |
| SDK / headless | | | | @opencode/sdk và opencode run S012, S002 | | |
| Quyền / sandbox | | | | allow/ask/deny; sandbox mặc định ND S003, S006 | | |
| Hoàn tác / dữ liệu | | | | /undo; Go lưu theo model S007, S018 | | |
