# Thiết kế bộ khung nghiên cứu Coding Harness — VSF

## Mục tiêu và phạm vi

Nhóm cùng trả lời 4 câu hỏi của `Nghien cuu Coding Harness.docx` và chuẩn bị bài trình bày 11 slide, 15 phút. Tập trung vào ảnh hưởng của harness, không xếp hạng năng lực LLM. Dùng Markdown tiếng Việt, giữ thuật ngữ kỹ thuật tiếng Anh.

## Phương án

- **A — Research Template (đã chọn):** nhóm tự thu thập và đối chiếu số liệu theo biểu mẫu thống nhất. Không cần cài công cụ, đổi lại cần kiểm tra thủ công.
- B — Tự động hóa xử lý dữ liệu và biểu đồ: dễ chạy lại nhưng cần duy trì script.
- C — Nghiên cứu hoàn chỉnh: có báo cáo và kết luận sẵn nhưng không còn là bộ khung để từng thành viên tự nghiên cứu.

## Tài liệu sẽ tạo

| Vị trí | Nội dung |
|---|---|
| `README.md`, `CONTRIBUTING.md` | Cách bắt đầu, luồng điền form, kiểm tra chéo và tổng hợp |
| `01-research-design/` | Mục tiêu, RQ1–RQ4, phương pháp, định nghĩa chỉ số, hạn chế |
| `02-harnesses/` | Một mẫu và sáu form khoảng một trang mỗi form: Claude Code, Codex CLI, Antigravity CLI, OpenCode, Hermes Agent, GitHub Copilot CLI. Bảy mục: tổng quan, cơ chế, mở rộng, an toàn, chi phí, số liệu, đánh giá |
| `03-benchmarks/` | Hướng dẫn thu thập thủ công, danh mục thí nghiệm, từ điển dữ liệu và bảng trống theo model × harness |
| `04-analysis/` | Bốn mẫu phân tích RQ, ma trận kiến trúc và hướng dẫn chọn biểu đồ |
| `05-presentation/` | Dàn ý, thời lượng và ghi chú diễn giả. Slide 10 chuyển từ so sánh hai IDE sang kiểm tra thứ hạng qua các model |
| `06-references/` | Sổ nguồn, mẫu trích dẫn, ngày truy cập và trạng thái xác thực |
| `07-management/` | Phân công, theo dõi tiến độ và checklist review; để trống tên người phụ trách |

## Quy tắc đối chiếu

- RQ1: ghi rõ đối tượng khảo sát và mẫu số. Không suy ra tỷ lệ dùng CLI từ số liệu chung của cả sản phẩm. RQ2: ưu tiên tài liệu chính thức, ghi phiên bản.
- RQ3–RQ4: đề xuất E01 DeepSeek-V4.1-Flash-1017, E02 GLM-5.3, E03 GLM-5.3-Flash, E04 Kimi-K3, E05 Muse Spark Open. Dùng OpenCode 2.2.7 trong bảng chính. Nguồn đối chiếu: [FrontierHarness v1.1](https://frontierharness.org/leaderboard/v1.1/deepseek-v4.1-flash-1017/).
- Trong từng thí nghiệm chỉ so sánh cùng model, cấu hình và bộ task. Ghi phiên bản harness, đơn vị, số lượt hợp lệ, lỗi hạ tầng và nguồn. So sánh thứ hạng giữa các thí nghiệm sau khi kiểm tra phạm vi tương đồng.
- Phân biệt đã xác thực, suy đoán và chưa có dữ liệu. Không thay số liệu thiếu bằng 0. Không điền trước điểm, nhận định hoặc kết luận.

## Tiêu chí bàn giao

Sáu form thống nhất, có chỗ dẫn nguồn; mỗi RQ liên kết tới biểu mẫu đầu vào và slide tương ứng; thời lượng cộng đủ 15 phút; liên kết nội bộ hoạt động. Không kèm dữ liệu thô, script, biểu đồ dựng sẵn hay báo cáo hoàn chỉnh. Người triển khai tự chọn tên file con và cách trình bày bảng.
