# Ma trận kiến trúc

Mở hồ sơ từ tên cột. Mô tả ngắn cơ chế hoặc dùng `✓` mặc định, `C` cần bật, `P` qua plugin, `✗` đã xác nhận không hỗ trợ, `ND` chưa có dữ liệu. Kèm Snnn trong từng ô có bằng chứng.

| Tiêu chí | [Claude Code](../02-harnesses/claude-code.md) | [Codex CLI](../02-harnesses/codex.md) | [Antigravity CLI](../02-harnesses/antigravity.md) | [OpenCode](../02-harnesses/opencode.md) | [Hermes Agent](../02-harnesses/hermes-agent.md) | [GitHub Copilot CLI](../02-harnesses/github-copilot.md) |
|---|---|---|---|---|---|---|
| Phiên bản | | | Docs CLI hiện hành; benchmark 1.4.6 S019, S030 | Docs V2; benchmark 2.2.7 S001, S019 | | |
| Agent loop / tự kiểm tra | | | Lập kế hoạch, gọi tool, kiểm tra phản hồi; test qua lệnh S033, S043 | Plan / Build; test qua shell S003, S004 | | |
| Index / search / đọc file | | | Tìm workspace, @ file/thư mục; index ngữ nghĩa ND S034 | glob, grep, read; index ngữ nghĩa ND S004 | | |
| Context / nén | | | Tự nén checkpoint, /compact, /context S034 | Tóm tắt phần cũ, giữ phần gần nhất S005 | | |
| Multi-agent / chạy nền | | | Subagent bất đồng bộ, /agents, /tasks; Swarm từ 1.5.5 S035, S043, S030 | Session con chạy nền S003 | | |
| MCP | | | C: mcp_config.json, duyệt quyền tool S036, S037 | C: kết nối MCP server S010 | | |
| Project instructions | | | AGENTS.md, GEMINI.md, .agents/rules/ S036 | AGENTS.md theo thư mục S008 | | |
| Skills / hooks | | | SKILL.md, C: hooks.json; P: đóng gói plugin S036 | SKILL.md; hooks qua plugin S009, S011 | | |
| SDK / headless | | | agy -p, JSON, Python SDK S038, S042 | @opencode/sdk và opencode run S012, S002 | | |
| Quyền / sandbox | | | deny > ask > allow; C: --sandbox hoặc auto; mặc định tùy phiên bản S039, S040, S030 | allow/ask/deny; sandbox mặc định ND S003, S006 | | |
| Hoàn tác / dữ liệu | | | /rewind, tắt thu thập dữ liệu qua cài đặt; thời hạn lưu ND S044, S041 | /undo; Go lưu theo model S007, S018 | | |
