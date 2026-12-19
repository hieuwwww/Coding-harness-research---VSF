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

Kiểm tra độ phủ khảo sát, lệch phiên bản, cấu hình không đồng nhất, lượt lỗi hạ tầng và biến động giá. Câu hỏi ngoài phạm vi: độ ổn định qua nhiều lần chạy, chất lượng mã sau khi qua test, mức tự chủ và hiệu quả trên repo lớn.
