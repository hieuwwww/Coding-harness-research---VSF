# Hồ sơ: Hermes Agent

Người điền: trandinhnhatminh1452 · Reviewer: chưa phân công · CLI 0.22.5 · 2026-12-19

**Đã xác thực** theo [sổ nguồn](../06-references/sources.md) cho mục 1–6, trừ phần ghi ND. FrontierHarness dùng commit `bf0203a7` cho CLI 0.22.5 (S068). Mục 7 chờ kiểm tra chéo.

## 1. Tổng quan

- Hermes Agent của Nous Research là agent mã nguồn mở, giấy phép MIT. Hồ sơ xét CLI chạy trong terminal. S068–S069.
- Hỗ trợ Claude, GPT, Gemini, DeepSeek, GLM và Kimi tùy nhà cung cấp. Có thể dùng khóa API riêng (BYOK), Nous Portal hoặc máy chủ cục bộ như Ollama và vLLM. S070.

## 2. Cơ chế hoạt động

- Agent có thể dùng `todo_list` để chia việc, `search_files` để tìm, `read_file` để đọc và `patch` để sửa. Khi chạy test qua terminal, `AIAgent` gửi kết quả về model để quyết định sửa tiếp hay kết thúc. Chỉ mục ngữ nghĩa mặc định **ND**. S071–S072.
- **RQ2 · Quản lý ngữ cảnh.** Khi lịch sử dài, Hermes mặc định tóm tắt phần giữa và giữ phần đầu, cuối. Khi giao việc qua `delegate_task`, mỗi agent con có terminal và hội thoại riêng. Agent con nhận mục tiêu, ngữ cảnh được giao và quy ước dự án nếu có. Phiên chính nhận bản tóm tắt cuối. S073–S075.

## 3. Mở rộng

- Hermes ưu tiên `.hermes.md` trước `AGENTS.override.md` và `AGENTS.md`. Dùng `SKILL.md` cho quy trình tái sử dụng. Khai báo máy chủ MCP qua `mcp_servers`. Hook trước khi gọi công cụ có thể chạy qua script hoặc plugin. S075–S078.
- Trong CI, dùng `hermes chat --query-file task.txt` để đọc yêu cầu từ tệp. Có thể gọi `AIAgent.run_conversation()` từ Python. S071, S079.

## 4. An toàn và kiểm soát

- `smart` (mặc định) đánh giá rủi ro và hỏi khi chưa chắc. `manual` hỏi trước lệnh nguy hiểm. `off` bỏ bước hỏi. Có thể dùng Docker để giới hạn thư mục được gắn và quyền mạng. Để hoàn tác bằng `/rollback`, cần bật checkpoint trước khi sửa. S069, S080–S081.
- CLI lưu tin nhắn và thông tin phiên trong `~/.hermes/state.db`. Khi dùng API từ xa, Hermes gửi ngữ cảnh đến nhà cung cấp. Thời hạn lưu và việc dùng dữ liệu để huấn luyện tại từng nhà cung cấp **ND**. S070–S071, S079.
- **Cấu hình đo.** FrontierHarness dùng bộ công cụ `hermes-cli` và terminal `local` trong Runta, bật `--yolo`, tắt memory, hồ sơ người dùng và checkpoint. Vì vậy, kết quả không cho biết việc ghi nhớ qua nhiều phiên, duyệt lệnh thủ công hay hoàn tác có cải thiện hiệu năng hay không. S019, S068, S080–S081.

## 5. Chi phí

CLI miễn phí. Dùng khóa riêng thì trả tiền theo provider. Nous Portal tùy chọn có Free, Plus 20, Super 100 và Ultra 200 USD/tháng. Hạn mức Super và Ultra lần lượt gấp 5 và 10 lần Plus. Dịch vụ lưu trữ hoặc tín dụng mua thêm có thể phát sinh phí. Benchmark chỉ tính API. S019–S020, S069–S070, S082.

## 6. Số liệu và đóng góp cho các câu hỏi nghiên cứu

- **RQ1 · Mức sử dụng — ND.** Câu hỏi của Stack Overflow 2026 trong mục *Used* là “Have you used any of the following coding agents or assistants in the past year?” Người trả lời có thể chọn nhiều công cụ. Hermes không có nhãn riêng trong 33 lựa chọn của 12.255 người trả lời, nên không thể suy ra tỷ lệ sử dụng hoặc thứ hạng. S026.
- **RQ3 · Kết quả.** Trên [E01–E05](../03-benchmarks/results.md), mỗi model có 62 task × 4 lượt. Trong 773 lượt Hermes đạt ban đầu, 30 lượt có `lookup > 0` bị chuyển thành trượt theo quy tắc chấm. Kết quả gộp là **743/1.240 lượt đạt (59,92%)**. Giữa các EID, nhóm giữ nguyên Hermes và đổi model. Muốn đo ảnh hưởng của harness, cần đối chiếu trong cùng EID và cùng quy tắc chấm. S019–S023, S046–S049, S068.
- **RQ4 · Thời gian và chi phí.** Hermes đạt cùng số lượt thành công ở E03 (GLM-5.3-Flash) và E04 (Kimi-K3). E04 nhanh hơn trung bình **502,07 giây/lượt** trên đủ 248 lượt mỗi bên. Chỉ E04 đủ giá để tính **1,8210 USD/lượt đạt**. Bốn EID còn lại thiếu tổng cộng 11 giá API nên USD/lượt đạt là **ND**. Chưa thể chọn cấu hình rẻ nhất theo chỉ số này. [Giới hạn dữ liệu](../01-research-design/limitations.md). S019–S021, S023, S046–S049.

## 7. Đánh giá

- **Điểm nổi bật đã xác thực.** Agent con có thể chạy nền. Khi agent con kết thúc, các tiến trình nền do nó khởi chạy cũng bị dừng. Vì thế, nếu cần duy trì máy chủ kiểm thử sau khi giao việc, hãy khởi chạy máy chủ từ phiên chính. S074.

**Nhận định cần kiểm tra chéo.** Với cùng model và cùng lỗi liên quan hai module, thử một phiên tự xử lý và một phiên giao việc qua `delegate_task`. Đối chiếu log và kết quả test để kiểm tra giả thuyết dưới đây. S071, S074.

- **Điểm mạnh.** Phân việc song song có thể giảm log trong phiên chính. Dùng nhiều nhà cung cấp giúp giảm phụ thuộc vào một dịch vụ. S070, S074.
- **Điểm yếu.** Phải bật checkpoint trước khi cần phục hồi. Đổi nhà cung cấp có thể đòi hỏi cấu hình lại xác thực và kiểm tra hạn mức. S070, S081–S082.
- **Phù hợp** với nhóm dùng terminal, muốn chia việc kiểm tra nhiều module hoặc dùng model nội bộ. Tránh sao chép cấu hình `--yolo` của benchmark vào máy cần duyệt lệnh thủ công. S068, S074, S080.
