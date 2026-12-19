# Ma trận kiến trúc

Mở hồ sơ từ tên cột. Mô tả ngắn cơ chế hoặc dùng `✓` mặc định, `C` cần bật, `P` qua plugin, `✗` đã xác nhận không hỗ trợ, `ND` chưa có dữ liệu. Kèm Snnn trong từng ô có bằng chứng.

| Tiêu chí | [Claude Code](../02-harnesses/claude-code.md) | [Codex CLI](../02-harnesses/codex.md) | [Antigravity CLI](../02-harnesses/antigravity.md) | [OpenCode](../02-harnesses/opencode.md) | [Hermes Agent](../02-harnesses/hermes-agent.md) | [GitHub Copilot CLI](../02-harnesses/github-copilot.md) |
|---|---|---|---|---|---|---|
| Phiên bản | Docs hiện hành; benchmark 2.1.308 S068, S070 | Docs hiện hành, benchmark 0.164.0+baseten-catalog.1 S019, S030 | | Docs V2; benchmark 2.2.7 S001, S019 | | |
| Agent loop / tự kiểm tra | plan mode, gọi tool và tự kiểm tra qua shell S074, S075 | /plan, gọi tool và đọc kết quả, test qua shell S030, S031, S033 | | Plan / Build; test qua shell S003, S004 | | |
| Index / search / đọc file | Tìm theo mẫu/regex, đọc file; P: code intelligence; index ngữ nghĩa ND (gợi ý MCP) S074, S076 | Tìm và đọc qua shell, index ngữ nghĩa ND S030, S033 | | glob, grep, read; index ngữ nghĩa ND S004 | | |
| Context / nén | ✓ Tự nén khi gần đầy hoặc /compact S074 | Tự nén theo ngưỡng hoặc /compact S031, S033 | | Tóm tắt phần cũ, giữ phần gần nhất S005 | | |
| Multi-agent / chạy nền | ✓ Subagent context riêng mặc định chạy nền; C: Agent teams (thử nghiệm) S077, S078 | ✓ Subagent song song ở bản hiện hành S034 | | Session con chạy nền S003 | | |
| MCP | C: claude mcp add S082 | C: codex mcp add S035 | | C: kết nối MCP server S010 | | |
| Project instructions | ✓ CLAUDE.md; AGENTS.md từ 2.1.277 khi thiếu CLAUDE.md S074, S079 | ✓ AGENTS.md từ gốc đến thư mục làm việc S036 | | AGENTS.md theo thư mục S008 | | |
| Skills / hooks | SKILL.md (nạp khi dùng), C: hooks PreToolUse/PostToolUse, P: plugin S080, S081, S083 | SKILL.md, C: hooks trước/sau tool S037, S038 | | SKILL.md; hooks qua plugin S009, S011 | | |
| SDK / headless | claude -p, Agent SDK (Python/TS), claude-code-action S084, S085 | @openai/codex-sdk và codex exec S039, S040 | | @opencode/sdk và opencode run S012, S002 | | |
| Quyền / sandbox | Auto mặc định từ 2.1.283 (bộ phân loại), Manual; C: bash sandbox (mặc định tắt) S075, S086, S087 | Auto: workspace-write, on-request. Có read-only S041 | | allow/ask/deny; sandbox mặc định ND S003, S006 | | |
| Hoàn tác / dữ liệu | /rewind (trừ Bash/đa số subagent). Free/Pro/Max/Ultra lưu 5 năm nếu bật train, 30 ngày nếu tắt; Team/Ent/API không train, lưu 30 ngày S088, S089 | Quay lại prompt, khôi phục file ND. ChatGPT theo thiết lập, API mặc định không huấn luyện S042–S044 | | /undo; Go lưu theo model S007, S018 | | |
