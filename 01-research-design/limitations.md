# Hạn chế và hướng nghiên cứu tiếp

Thêm một dòng cho mỗi ngoại lệ. Ghi rõ kết luận nào phải thu hẹp hoặc bỏ khỏi slide 11.

| RQ / EID | Nguồn | Dữ liệu thiếu hoặc sai khác | Ảnh hưởng đến kết luận | Cách kiểm tra tiếp | Người theo dõi |
|---|---|---|---|---|---|
| RQ1 | S026 | “Open Code” không tách bản hoặc giao diện | Không có tỷ lệ riêng V2 CLI | Tìm khảo sát tách CLI | |
| RQ2 | S001–S013, S019 | Tài liệu V2 cập nhật liên tục; benchmark cố định 2.2.7 | Không gán điểm cho tính năng chưa đối chiếu đúng bản | Kiểm tra release nếu cần kết luận nhân quả | |
| RQ4 / OpenCode | S019–S021 | E02, E03, E05 thiếu lần lượt 10, 2, 1 cặp token; E05 thiếu 1 giá API | Trung bình trên mẫu có dữ liệu có thể lệch; USD/pass E05 là ND | Kiểm tra lại coverage khi so sánh chéo | |
| RQ4 / Antigravity CLI | S019, S020–S021 | E01–E05 thiếu lần lượt 7, 10, 2, 1, 2 cặp token và 7, 3, 0, 1, 2 giá API | Trung bình chi phí/token có thể lệch do thiếu quan sát; USD/pass chỉ tính được E03 | Kiểm tra coverage khi so sánh chéo | |
| RQ1 / Antigravity CLI | S026 | “Google Antigravity” gộp giao diện và phiên bản | Tỷ lệ 16,0% chỉ dùng ở cấp sản phẩm, CLI là ND | Tìm khảo sát tách CLI | |
| RQ2 / Antigravity CLI | S019, S029–S044 | Benchmark 1.4.6, tài liệu CLI hiện hành có tính năng mới như Swarm từ 1.5.5. Giấy phép mã nguồn, index ngữ nghĩa và model offline chưa xác minh | Chỉ gán tính năng cho 1.4.6 khi có bằng chứng đúng phiên bản | Đối chiếu changelog, tài liệu lưu trữ | |
| RQ4 / Antigravity CLI | S045–S046 | Giá gói công bố theo USD, quota thay đổi theo model, gói, tài khoản và vùng | Giá subscription mô tả lựa chọn người dùng, chi phí benchmark dùng API Baseten | Kiểm tra giá địa phương và gói tại thời điểm sử dụng | |

Kiểm tra độ phủ khảo sát, lệch phiên bản, cấu hình không đồng nhất, lượt lỗi hạ tầng và biến động giá. Câu hỏi ngoài phạm vi: độ ổn định qua nhiều lần chạy, chất lượng mã sau khi qua test, mức tự chủ và hiệu quả trên repo lớn.
