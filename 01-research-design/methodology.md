# Phương pháp đối chiếu

1. **Khảo sát:** tìm câu hỏi gốc trong Stack Overflow Developer Survey 2026. Ghi năm, nhóm người trả lời, cỡ mẫu hợp lệ và có cho chọn nhiều đáp án không. Nếu khảo sát chỉ nêu tên sản phẩm, không suy ra tỷ lệ dùng CLI. Để riêng các nguồn khác mẫu số.
2. **Kiến trúc:** ưu tiên tài liệu chính thức hoặc mã nguồn đúng release. Phân biệt mặc định, cần bật và qua plugin. Không tìm thấy tài liệu sandbox là *chưa có dữ liệu*, không phải bằng chứng không hỗ trợ.
3. **Benchmark:** chốt [danh mục thí nghiệm](../03-benchmarks/experiments.md) trước khi chép điểm. Trong một EID chỉ thay harness; giữ cùng model, provider, effort, bộ task, số lượt dự kiến và giới hạn môi trường. Nếu không xác minh được, ghi lý do và tạm loại khỏi so sánh trực tiếp.
4. **Đối chiếu:** một người khác kiểm lại từng nguồn, đơn vị và mẫu số. Đánh dấu khác biệt giữa phiên bản trong tài liệu và bản benchmark. Không quy nguyên nhân cho một tính năng chỉ vì điểm cao hơn.

Ghi mọi ngoại lệ vào [hạn chế](limitations.md). Không bắt buộc chạy lại benchmark.
