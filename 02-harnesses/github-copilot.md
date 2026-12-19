# Hồ sơ: GitHub Copilot CLI

Người điền: chưa ghi · Reviewer: chưa phân công · Giao diện / phiên bản: Copilot CLI 1.0.103 trong benchmark; tài liệu CLI hiện hành · Ngày truy cập: 2026-12-19

Mục 1–6 đã tra cứu theo tài liệu GitHub hiện hành và Stack Overflow 2026. Dữ liệu benchmark lấy từ feed v1.1.0, bản CLI 1.0.103; đã áp dụng quy tắc leaderboard tính lượt pass mang cờ `lookup` là fail. Reviewer cần xác nhận hai lượt được gắn cờ. S108–S126.

## 1. Tổng quan

- GitHub Copilot CLI là sản phẩm thương mại, mã nguồn đóng theo giấy phép riêng; là giao diện terminal trong hệ sinh thái Copilot, trên Linux, macOS, PowerShell và WSL. S108–S109 · đã xác thực.
- Có model do GitHub cung cấp, tùy gói và chính sách tổ chức; người dùng có thể thêm provider cloud tương thích hoặc model local qua BYOK/Ollama. Mọi model tùy chỉnh cần streaming và tool calling. S110–S111 · đã xác thực.

## 2. Cơ chế hoạt động

- Ask/execute là chế độ mặc định; Plan hỏi rõ phạm vi và lập kế hoạch trước khi sửa; Autopilot tự xử lý nhiều bước theo quyền được cấp. Agent gọi công cụ, xem kết quả và có thể sửa/lặp lại. S109, S112 · đã xác thực.
- Làm việc trong thư mục dự án tin cậy, dùng công cụ terminal và có thể thêm LSP để điều hướng mã. Chỉ mục ngữ nghĩa repo mặc định: ND. Khi ngữ cảnh dài, CLI tạo checkpoint khi compact; có thể resume hoặc fork session. S112, S119, S125 · đã xác thực.
- Model có thể tự giao việc cho subagent khi thấy hữu ích; custom agents dùng tệp `.agent.md`. Không có cam kết mọi yêu cầu đều chạy song song. S112–S113 · đã xác thực.

## 3. Mở rộng

- Hỗ trợ MCP (GitHub MCP có sẵn), project instructions như `.github/copilot-instructions.md`, `AGENTS.md`, skills dạng `SKILL.md`, custom agents và hooks tại `.github/hooks/*.json`. S113–S116 · đã xác thực.
- `@github/copilot-sdk` điều khiển CLI; `copilot --headless` chạy server cho backend/CI. Plugin có thể đóng gói MCP, skills và hooks; tính năng SDK/CI không cần plugin. S115–S116, S122, S126 · đã xác thực.

## 4. An toàn và kiểm soát

- Có duyệt thủ công, assisted permissions và Allow All; local sandbox giới hạn đường dẫn, lệnh, credentials và mạng trên hệ điều hành được hỗ trợ. Tin cậy thư mục, quyền công cụ và sandbox là các lớp kiểm soát riêng. S112, S117–S118 · đã xác thực.
- Checkpoint/session có thể fork, rewind và resume. CLI lưu dữ liệu phiên cục bộ dưới `~/.copilot/session-state/` và mặc định đồng bộ lên tài khoản GitHub. Business/Enterprise không dùng prompt, code, output để huấn luyện; gói cá nhân có thể cho phép dùng dữ liệu theo cài đặt. S119, S123 · đã xác thực.

## 5. Chi phí

Copilot Free miễn phí; Pro 10, Pro+ 39, Max 100 USD/tháng. Business 19 và Enterprise 39 USD/người/tháng. Gói trả phí có quota GitHub AI Credits và dùng vượt quota có thể tính phí; giá model tùy model. BYOK phát sinh hóa đơn riêng tại provider. Đây là phí sản phẩm, không phải chi phí API benchmark. S111, S120 · đã xác thực.

## 6. Số liệu

- Adoption: **58,7% · 2026 · 7.196/12.255 ·** “Have you used any of the following coding agents or assistants in the past year?” Đây là nhãn GitHub Copilot toàn sản phẩm; khảo sát không tách CLI nên tỷ lệ riêng CLI là **ND**. S124 · Đã xác thực.
- [E01–E05](../03-benchmarks/results.md): 1.240 lượt Copilot CLI 1.0.103, 248 lượt/model, không có lỗi hạ tầng; token và giá API thiếu ở một số lượt. Một pass ở E01 và một ở E03 được tính là fail do `lookup`. Kết quả đã áp dụng quy tắc leaderboard và chờ reviewer xác nhận hai lượt gắn cờ. S019–S021, S121 · chờ kiểm tra.

## 7. Đánh giá

- **Khác biệt nổi bật:** CLI tích hợp sẵn với đăng nhập/GitHub MCP và đồng bộ session trong hệ Copilot; có thể đổi qua model BYOK/local khi cần. S109, S111, S114, S119 · đã xác thực.
- **Điểm mạnh:** chọn nhiều model; có quyền và sandbox cấu hình được; session có thể tiếp tục hoặc quay lại; SDK hỗ trợ nhúng và CI. S110–S111, S117–S118, S122 · suy đoán.
- **Điểm yếu:** CLI đóng và phụ thuộc tài khoản/chính sách GitHub; quota theo model/gói khiến chi phí dùng agent khó đoán trước; sandbox local chỉ hoạt động trên hệ điều hành và cấu hình được hỗ trợ. S108, S117–S118, S120 · suy đoán.
- **Phù hợp:** nhóm đã dùng GitHub/Copilot, muốn agent terminal có quy trình duyệt quyền và tùy chọn SDK. Cân nhắc giải pháp khác nếu yêu cầu kiểm toán mã nguồn CLI hoặc cần CLI model-agnostic không phụ thuộc tài khoản. S108, S110–S111, S117 · suy đoán.
