# Hồ sơ: OpenCode V2

Phạm vi: CLI/TUI V2 · Benchmark: **2.2.7** · Truy cập: 2026-12-18 · Reviewer: chưa phân công

Mục 1–5 đối chiếu [tài liệu V2 hiện hành](../06-references/sources.md), không mặc định mọi tính năng đều có ở bản benchmark. Mục 6 dùng dữ liệu công bố; mục 7 là nhận định cần kiểm tra chéo.

## 1. Tổng quan

- OpenCode của Anomaly là coding agent mã nguồn mở, có terminal, desktop và web. Bản 2.2.7 dùng giấy phép MIT. S001, S027.
- Chọn provider và model bằng `/connect`, `/models`; có thể dùng khóa riêng, endpoint tùy chỉnh hoặc Ollama local. Model khả dụng phụ thuộc provider và tài khoản. S013.

## 2. Cơ chế hoạt động

- TUI kết nối dịch vụ nền quản lý session, plugin và quyền. **Plan** khảo sát mà không sửa file dự án thông thường; **Build** là agent mặc định. Người dùng có thể yêu cầu Build tìm file, sửa và chạy test qua shell. Đây không phải cam kết tự chạy test sau mọi lần sửa. S016, S003, S004.
- `glob` tìm đường dẫn, `grep` tìm nội dung, `read` đọc file. Chưa xác minh index ngữ nghĩa mặc định. Khi gần đầy context, compaction tóm tắt phần cũ và giữ chi tiết gần nhất. S004, S005.
- Subagent chạy nền trong session con và báo về khi rảnh; agent chính có thể tiếp tục làm việc. S003.

## 3. Mở rộng

- `AGENTS.md` theo thư mục; `SKILL.md` cho hướng dẫn tái sử dụng. MCP kết nối công cụ ngoài; plugin server bổ sung hooks, tools và agent. S008–S011.
- `opencode run` chạy không tương tác cho script/CI. `@opencode/sdk` nhúng server trong ứng dụng mà không cần mở cổng HTTP. S002, S012.

## 4. An toàn và kiểm soát

- Quy tắc `allow` / `ask` / `deny` theo hành động và tài nguyên; quy tắc khớp cuối cùng thắng. Build mặc định có quyền rộng, kể cả ngoài workspace. **Chưa xác minh sandbox hệ điều hành mặc định**; Runta là môi trường benchmark. S003, S006, S019.
- Snapshot và `/undo` có thể hoàn tác hội thoại cùng thay đổi file gần đây, không thay backup Git. Thời hạn giữ dữ liệu của Go khác nhau theo model; không áp chính sách Go cho BYOK. S007, S018.

## 5. Chi phí

Console tính theo mức dùng, giá token tùy model. Go tùy chọn: **10 USD/tháng**, Plus **40 USD/tháng**, Teams **20 USD/người/tháng**. Hạn mức dùng chung giữa model: 20% quota tháng trong cửa sổ 5 giờ, 50% mỗi tuần. Đây không phải chi phí API trong benchmark. S017–S019.

## 6. Số liệu

- Stack Overflow 2026, *AI coding agents → Used*: **1.662/12.255 (13,6%)** chọn “Open Code” cho câu hỏi “Have you used any of the following coding agents or assistants in the past year?” Không tách phiên bản/giao diện → **V2 CLI: ND**. S026.
- [E01–E05](../03-benchmarks/results.md): 1.240 lượt của `opencode-2.2.7`, 248 lượt/model, không có lỗi infra. Xem [cách tính và phần thiếu](../01-research-design/limitations.md). Không dùng chênh lệch giữa các model để kết luận hiệu ứng harness. S019–S023.

## 7. Đánh giá

**Điểm khác biệt đáng chú ý:** có thể giữ quy ước repo và workflow CLI khi chuyển giữa API và model local. S008, S013.

- **Điểm mạnh:** giảm phụ thuộc một nhà cung cấp model; tái sử dụng hướng dẫn qua skills; có cả cách chạy CI lẫn SDK nhúng. S002, S009, S012, S013.
- **Điểm yếu:** cần rà quyền Build trước khi giao repo nhạy cảm; chuyển provider phải kiểm tra lại giá và lưu giữ dữ liệu; plugin riêng gắn với API OpenCode. S003, S006, S011, S017, S018.
- **Phù hợp:** nhóm quen terminal, cần đổi provider hoặc tự động hóa tác vụ repo. Nếu yêu cầu cô lập nghiêm ngặt, xác minh môi trường chạy trước khi cho phép shell. S002, S006, S013.
