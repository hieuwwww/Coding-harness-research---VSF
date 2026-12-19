# Hồ sơ: Hermes Agent

Người điền: trandinhnhatminh1452 · Reviewer: chưa phân công · CLI 0.22.5 · 2026-12-19

**Đã xác thực** theo [sổ nguồn](../06-references/sources.md) cho mục 1–6, trừ phần ghi ND. FrontierHarness dùng commit `bf0203a7` cho CLI 0.22.5 (S068). Mục 7 chờ kiểm tra chéo.

## 1. Tổng quan

- Hermes Agent của Nous Research là agent mã nguồn mở, giấy phép MIT. Hồ sơ xét CLI chạy trong terminal. S068–S069.
- Hỗ trợ Claude, GPT, Gemini, DeepSeek, GLM và Kimi tùy nhà cung cấp. Có thể dùng khóa API riêng (BYOK), Nous Portal hoặc máy chủ cục bộ như Ollama và vLLM. S070.

## 2. Cơ chế hoạt động

- Agent có thể dùng `todo_list` để chia việc, `search_files` để tìm, `read_file` để đọc và `patch` để sửa. Khi chạy test qua terminal, `AIAgent` gửi kết quả về model để quyết định sửa tiếp hay kết thúc. Chỉ mục ngữ nghĩa mặc định **ND**. S071–S072.
- Khi lịch sử dài, bộ nén mặc định tóm tắt phần giữa và giữ phần đầu, cuối. `delegate_task` giao việc song song cho agent con có ngữ cảnh riêng, rồi trả bản tóm tắt về agent chính. S073–S074.

## 3. Mở rộng

- Dùng `AGENTS.md` cho quy ước dự án và `SKILL.md` cho quy trình tái sử dụng. Khai báo máy chủ MCP qua `mcp_servers`. Hook trước khi gọi công cụ có thể chạy qua script hoặc plugin. S075–S078.
- Trong CI, dùng `hermes chat --query-file task.txt` để đọc yêu cầu từ tệp. Có thể gọi `AIAgent.run_conversation()` từ Python. S071, S079.

## 4. An toàn và kiểm soát

- `smart` (mặc định) đánh giá rủi ro và hỏi khi chưa chắc. `manual` hỏi trước lệnh nguy hiểm. `off` bỏ bước hỏi. Có thể cấu hình Docker để cô lập và bật checkpoint để hoàn tác bằng `/rollback`. S069, S080–S081.
- CLI lưu tin nhắn và thông tin phiên trong `~/.hermes/state.db`. Khi dùng API từ xa, Hermes gửi ngữ cảnh đến nhà cung cấp. Thời hạn lưu và việc dùng dữ liệu để huấn luyện tại từng nhà cung cấp **ND**. S070–S071, S079.
- **Cấu hình đo** dùng terminal local bên trong Runta, chạy với `--yolo` và tắt memory, hồ sơ người dùng, checkpoint. Kết quả chỉ phản ánh cấu hình này. S019, S068, S080.

## 5. Chi phí

CLI miễn phí. Dùng khóa riêng thì trả tiền theo provider. Nous Portal tùy chọn có Free, Plus 20, Super 100 và Ultra 200 USD/tháng. Hạn mức Super và Ultra lần lượt gấp 5 và 10 lần Plus. Dịch vụ lưu trữ hoặc tín dụng mua thêm có thể phát sinh phí. Benchmark chỉ tính API. S019–S020, S069–S070, S082.

## 6. Số liệu

- Mức sử dụng: **ND**. Stack Overflow 2026 hỏi “Have you used any of the following coding agents or assistants in the past year?” Mục Used có 12.255 người trả lời, thiếu lựa chọn Hermes Agent nên không xác định được số chọn hoặc tỷ lệ. S026.
- [E01–E05](../03-benchmarks/results.md) dùng Hermes CLI 0.22.5. Xem [ngoại lệ về điểm, token và giá](../01-research-design/limitations.md) trước khi đối chiếu. S019–S023, S046–S049, S068.

## 7. Đánh giá

- **Điểm nổi bật đã xác thực.** Agent con có terminal và ngữ cảnh riêng. Chỉ bản tóm tắt cuối được đưa về ngữ cảnh của agent chính. S074.

**Suy đoán cần kiểm tra chéo** bằng cùng một tác vụ sửa lỗi trên hai module, đối chiếu log, kết quả test và khả năng hoàn tác.

- **Điểm mạnh.** Phân việc song song có thể giảm log trong phiên chính. Dùng nhiều nhà cung cấp giúp giảm phụ thuộc vào một dịch vụ. S070, S074.
- **Điểm yếu.** Phải bật checkpoint trước khi cần phục hồi. Đổi nhà cung cấp có thể đòi hỏi cấu hình lại xác thực và kiểm tra hạn mức. S070, S081–S082.
- **Phù hợp** với nhóm dùng terminal, muốn chia việc kiểm tra nhiều module hoặc dùng model nội bộ. Tránh sao chép cấu hình `--yolo` của benchmark vào máy cần duyệt lệnh thủ công. S068, S074, S080.
