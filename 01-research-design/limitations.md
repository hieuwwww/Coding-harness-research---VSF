# Hạn chế và hướng nghiên cứu tiếp

Thêm một dòng cho mỗi ngoại lệ. Ghi rõ kết luận nào phải thu hẹp hoặc bỏ khỏi slide 11.

| RQ / EID | Nguồn | Dữ liệu thiếu hoặc sai khác | Ảnh hưởng đến kết luận | Cách kiểm tra tiếp | Người theo dõi |
|---|---|---|---|---|---|
| RQ1 | S026 | “Open Code” không tách bản hoặc giao diện | Không có tỷ lệ riêng V2 CLI | Tìm khảo sát tách CLI | |
| RQ2 | S001–S013, S019 | Tài liệu V2 cập nhật liên tục; benchmark cố định 2.2.7 | Không gán điểm cho tính năng chưa đối chiếu đúng bản | Kiểm tra release nếu cần kết luận nhân quả | |
| RQ4 / OpenCode | S019–S021 | E02, E03, E05 thiếu lần lượt 10, 2, 1 cặp token; E05 thiếu 1 giá API | Trung bình trên mẫu có dữ liệu có thể lệch; USD/pass E05 là ND | Kiểm tra lại coverage khi so sánh chéo | |
| RQ1 / Codex | S026 | “OpenAI Codex” gộp các giao diện | Tỷ lệ riêng CLI là ND | Tìm khảo sát tách CLI | |
| RQ2 / Codex | S019, S028–S045 | Bản đo có hậu tố +baseten-catalog.1, tài liệu hiện hành và tag gốc không mô tả đầy đủ bản này | Không quy chênh lệch điểm cho tính năng cụ thể | Đối chiếu bản vá và cấu hình khi có mã nguồn bản đo | |
| RQ4 / Codex | S019–S021 | E01, E02, E03, E05 thiếu đồng thời token và giá ở 1, 1, 2, 2 lượt, gồm một lượt pass E01 và năm timeout | USD/pass của bốn EID là ND, trung bình token và giá chỉ dùng lượt đủ dữ liệu | Kiểm tra lại log từng lượt | |
| RQ4 / Codex | S019, S020 | E04 có lượt `Zp9dM2q` ghi 0 USD dù có token. Feed ghi giá Baseten kiểm tra ngày 2026-10-29, summary nêu models.dev khi Harbor thiếu giá | Giữ chi phí công bố, chưa xác định nguồn giá và thời điểm áp giá từng lượt | Đối chiếu hóa đơn hoặc log Harbor trước khi suy ra chi phí thực trả | |
| RQ4 / Antigravity CLI | S019, S020–S021 | E01–E05 thiếu lần lượt 7, 10, 2, 1, 2 cặp token và 7, 3, 0, 1, 2 giá API | Trung bình chi phí/token có thể lệch do thiếu quan sát; USD/pass chỉ tính được E03 | Kiểm tra coverage khi so sánh chéo | |
| RQ1 / Antigravity CLI | S026 | “Google Antigravity” gộp giao diện và phiên bản | Tỷ lệ 16,0% chỉ dùng ở cấp sản phẩm, CLI là ND | Tìm khảo sát tách CLI | |
| RQ2 / Antigravity CLI | S019, S050–S065 | Benchmark 1.4.6, tài liệu CLI hiện hành có tính năng mới như Swarm từ 1.5.5. Giấy phép mã nguồn, index ngữ nghĩa và model offline chưa xác minh | Chỉ gán tính năng cho 1.4.6 khi có bằng chứng đúng phiên bản | Đối chiếu changelog, tài liệu lưu trữ | |
| RQ4 / Antigravity CLI | S066–S067 | Giá gói công bố theo USD, quota thay đổi theo model, gói, tài khoản và vùng | Giá subscription mô tả lựa chọn người dùng, chi phí benchmark dùng API Baseten | Kiểm tra giá địa phương và gói tại thời điểm sử dụng | |
| RQ3–4 / E01–E05 | S019–S021, S083 | Leaderboard tính lượt pass có `lookup > 0` là fail. Claude Code và Copilot CLI đã áp dụng; Codex CLI và OpenCode chưa. Copilot E01/E03: 146/147 → 145/146. Codex E01–E05: 172/144/147/158/143 → 167/143/147/158/143; OpenCode: 168/129/138/154/157 → 159/127/134/151/140 | Chưa xếp hạng chéo. Ở E01, Claude Code (169) đứng sau Codex theo bảng hiện tại nhưng đứng trước khi cùng quy tắc. USD/pass của OpenCode cũng thay đổi | Người phụ trách Codex CLI và OpenCode xác nhận, áp dụng cùng quy tắc và cập nhật Pass, Điểm, USD/pass | |
| RQ4 / Claude Code | S019–S021 | E01, E02, E03, E05 thiếu đồng thời token và giá ở 5, 2, 2, 3 lượt | USD/pass của bốn EID là ND; số của leaderboard ở ghi chú chỉ dựa trên lượt có giá | Kiểm tra log từng lượt | |
| RQ4 / Claude Code | S019 | Có 4 lượt timeout ghi 0 USD: E02 ba lượt (`7oDWHmG` có 87.632 token), E03 một lượt | Giữ giá trị công bố; trung bình giá có thể thấp hơn thực tế | Đối chiếu log Harbor | |
| RQ3–4 / Claude Code | S083, S084 | Claude Code chạy model ngoài Anthropic trên Baseten qua proxy LiteLLM, effort `max` | Kết quả không đại diện cho Claude Code dùng model Claude | Tìm benchmark chạy với model Claude nếu cần kết luận này | |
| RQ1 / Claude Code | S026 | “Claude Code” gộp các giao diện (CLI, IDE, desktop, web) | Tỷ lệ riêng CLI là ND | Tìm khảo sát tách CLI | |
| RQ1 / Hermes Agent | S026 | Hermes vắng trong 33 nhãn Used | Tỷ lệ sử dụng ND | Tìm khảo sát có lựa chọn Hermes | trandinhnhatminh1452 |
| RQ1 / GitHub Copilot CLI | S124 | Khảo sát ghi nhãn GitHub Copilot chung, không tách CLI | Tỷ lệ 58,7% chỉ mô tả sản phẩm Copilot, không đại diện riêng cho CLI | Tìm khảo sát phân biệt CLI với IDE và cloud | |
| RQ2 / Hermes Agent | S068, S080–S081 | Cấu hình đo tắt memory, hồ sơ người dùng và checkpoint, bật `--yolo` | Điểm đo không cho biết tác dụng của ghi nhớ xuyên phiên hay duyệt lệnh thủ công | Phân biệt cấu hình đo và tính năng CLI | trandinhnhatminh1452 |
| RQ3–4 / Hermes Agent | S019, S021–S022 | E01–E05 có 160, 148, 158, 151, 156 pass thô. Sau kiểm tra `lookup` còn 155, 143, 151, 151, 143 | Tạm loại khỏi xếp hạng với dòng dùng pass thô. Số pass cũng ảnh hưởng USD/pass | Đối chiếu quy tắc `HACKED = "fail"` cho mọi harness trước khi tổng hợp | trandinhnhatminh1452 |
| RQ4 / Hermes Agent | S019–S021 | E01–E05 thiếu lần lượt 9, 29, 25, 2, 5 cặp token và 7, 1, 2, 0, 1 giá API. E03 giữ 0 USD do feed ghi cho `2QgBb8U` | Trung bình theo mẫu có dữ liệu. Chỉ E04 đủ giá để tính USD/pass | Kiểm tra giá từng lượt với Harbor. Feed ghi giá Baseten kiểm tra 2026-10-29, nguồn giá từng lượt ND | trandinhnhatminh1452 |
| RQ3–4 / GitHub Copilot CLI | S019–S021, S121 | E01/E03 mỗi lượt có một pass gắn `lookup`, đã tính là fail theo quy tắc leaderboard. E01–E05 thiếu 6/19/19/1/4 cặp token và 3/2/3/1/3 giá API | Điểm đã áp dụng quy tắc lookup; USD/pass ND do giá thiếu; trung bình token/chi phí dùng mẫu đủ dữ liệu | Reviewer đối chiếu hai lượt bị gắn cờ với log và xác nhận điểm đã điều chỉnh trước khi tổng hợp RQ3–4 | |

Kiểm tra độ phủ khảo sát, lệch phiên bản, cấu hình không đồng nhất, lượt lỗi hạ tầng và biến động giá. Câu hỏi ngoài phạm vi: độ ổn định qua nhiều lần chạy, chất lượng mã sau khi qua test, mức tự chủ và hiệu quả trên repo lớn.
