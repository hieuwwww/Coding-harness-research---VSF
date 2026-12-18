# Quy ước chỉ số

| Chỉ số | Cách đọc hoặc tính | Điều kiện |
|---|---|---|
| Adoption (%) | 100 × số người chọn / số người trả lời hợp lệ cho câu hỏi | Không lấy tổng số lượt chọn làm mẫu số |
| Performance | Chép đúng tên, thang điểm và cách tổng hợp từ nguồn | Chỉ gọi là pass rate khi đúng định nghĩa; nếu tự tính: 100 × lượt pass / lượt hợp lệ |
| Chênh lệch | Điểm cao nhất trừ thấp nhất trong cùng EID | Dùng điểm phần trăm nếu điểm gốc là % |
| Thời gian | Tổng giây chạy / lượt có thời gian hợp lệ | Không gộp thời gian xếp hàng; phân biệt mean và median |
| Token | Tổng input và output / lượt có đủ số liệu | Không cộng lại cached token đã nằm trong input |
| Chi phí API | Tổng USD API / lượt có chi phí hợp lệ | Không cộng subscription hay sandbox |
| USD/lượt pass | Tổng USD API cho cả lượt thành công và thất bại hợp lệ / số lượt pass cùng phạm vi | Không báo nếu thiếu chi phí hoặc không có lượt pass |

Ghi rõ số quan sát cho từng chỉ số. Mẫu số bằng 0 hoặc thiếu dữ liệu → `ND` kèm lý do, không điền 0. Không đổi số liệu mỗi task thành mỗi lượt nếu không biết cách gộp các lần thử.
