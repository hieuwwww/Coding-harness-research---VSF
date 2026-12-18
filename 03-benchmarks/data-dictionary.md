# Từ điển bảng kết quả

| Cột | Cách điền |
|---|---|
| EID, harness, phiên bản | Khóa là EID × harness. Ghi đúng bản chạy benchmark, không dùng bản mới nhất của hãng thay thế. |
| Hợp lệ | Số lượt được chấm, kể cả lượt model thất bại. Với timeout, dùng kết quả theo quy tắc chấm của nguồn. |
| Infra | Số lượt lỗi hạ tầng, tách khỏi mẫu hợp lệ. Chỉ trừ nếu tổng nguồn chưa loại infra. |
| Pass | Số lượt đạt trong mẫu hợp lệ, không phải số task từng đạt ít nhất một lần. |
| Điểm | Điểm công bố theo định nghĩa trong [danh mục](experiments.md), không tự thay bằng tỷ lệ pass. |
| s/lượt, token/lượt, USD API/lượt | Trung bình trên các lượt hợp lệ có dữ liệu cho từng chỉ số. Ghi ba mẫu số theo thứ tự này ở cột n. |
| USD/pass | Chi phí API cho toàn bộ mẫu hợp lệ chia số pass; nếu không pass hoặc chi phí thiếu, ghi ND. |
| Nguồn / trạng thái | Snnn, trạng thái xác thực và ngoại lệ. Ghi rõ giá báo cáo hay ước tính và thời điểm áp giá. |

Xem [công thức](../01-research-design/metrics.md). Không thay thiếu dữ liệu bằng 0. Nếu số lượt không khớp dự kiến, kiểm tra retry và phạm vi bộ lọc trước khi so sánh.
