# VSF Research Template Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tạo bộ Markdown để sáu thành viên tự nghiên cứu và tổng hợp bài nói 15 phút.

**Architecture:** Form cá nhân dùng chung mã nguồn tham khảo `Snnn` và mã thí nghiệm `E01`–`E05`. Bảng benchmark là nơi nhập số liệu duy nhất cho RQ3–RQ4; các file phân tích dẫn trở lại bảng.

**Tech Stack:** GitHub Markdown, liên kết tương đối, không cần cài công cụ.

**Spec:** [Thiết kế đã duyệt](../specs/2026-12-18-research-template-design.md)

## Global Constraints

- Viết tiếng Việt, giữ thuật ngữ kỹ thuật tiếng Anh. Giữ 4 RQ, 11 slide, 15 phút.
- Không kèm dữ liệu thô, script, biểu đồ dựng sẵn hay báo cáo hoàn chỉnh. Không điền trước điểm, nhận định hoặc kết luận.
- Trong từng thí nghiệm chỉ so sánh cùng model, cấu hình và bộ task. Dùng OpenCode 2.2.7 trong bảng chính.

## Review Focus

1. Khảo sát về cả sản phẩm không đại diện cho CLI.
2. Thiếu bằng chứng không đồng nghĩa không hỗ trợ hoặc điểm 0.
3. Không gộp các phiên bản OpenCode.
4. Không tính lỗi hạ tầng như thất bại của model.
5. Không kết luận luôn dẫn đầu khi có ô trống hay đồng hạng.

---

### Task 1: Form và quy tắc thu thập

**Files:** Tạo `01-research-design/{overview,research-questions,methodology,metrics,limitations}.md`, `02-harnesses/{TEMPLATE,claude-code,codex,antigravity,opencode,hermes-agent,github-copilot}.md`, `06-references/{sources,citation-guidelines}.md`.

**Interfaces:** Từ mục 1–2 tài liệu gốc → bảy mục dùng chung, trường phiên bản, nguồn `Snnn`, ngày truy cập, trạng thái.

- [ ] Chép đúng bốn RQ và quy định phạm vi, đơn vị, mẫu số, giới hạn từng phép so sánh.
- [ ] Tạo sổ nguồn và hướng dẫn phân biệt đã xác thực, suy đoán, chưa có dữ liệu.
- [ ] Tạo mẫu theo bảy mục trong spec và sáu bản chỉ khác tiêu đề, có ô người điền và reviewer.
- [ ] Chạy `rg -c '^## [1-7][.]' 02-harnesses/`; kỳ vọng 7 file × 7 mục. Thử trên giấy hai trường hợp: khảo sát chỉ ghi sản phẩm → không suy ra CLI; thiếu tài liệu sandbox → chưa có dữ liệu, không đánh dấu ✗.
- [ ] Commit `docs: add research protocol, harness forms and citation register`.

### Task 2: Benchmark và phân tích

**Files:** Tạo `03-benchmarks/{README,experiments,data-dictionary,results}.md`, `04-analysis/{RQ1-popularity,RQ2-architecture,RQ3-performance,RQ4-cost-efficiency,comparison-matrix}.md`.

**Interfaces:** Nhận form và `Snnn` từ Task 1 → mỗi dòng kết quả có khóa `(EID, harness)`; bốn RQ liên kết đầu vào và `../05-presentation/slide-outline.md` kèm số slide.

- [ ] Khai báo E01 DeepSeek-V4.1-Flash-1017, E02 GLM-5.3, E03 GLM-5.3-Flash, E04 Kimi-K3, E05 Muse Spark Open; dẫn đến FrontierHarness v1.1. Ghi cấu hình, task và thời điểm lấy dữ liệu từng EID.
- [ ] Tạo bảng trống có phiên bản, lượt hợp lệ, lỗi hạ tầng, điểm, thời gian, token, chi phí, nguồn. Định nghĩa đơn vị và cách xử lý mẫu số 0.
- [ ] Tạo ma trận kiến trúc và mẫu trả lời từng RQ gồm bằng chứng, cách vẽ, nhận xét, giới hạn. RQ3 tách chênh lệch trong model khỏi thay đổi hạng giữa model.
- [ ] Chạy `rg -c '^\| E0[1-5] ' 03-benchmarks/results.md` → 30; kiểm tra mỗi EID có đúng sáu harness, chỉ OpenCode 2.2.7. Thử trường hợp lỗi hạ tầng → loại khỏi mẫu hợp lệ; thiếu điểm hoặc hòa → không ghi người thắng duy nhất.
- [ ] Commit `docs: add manual benchmark sheets and RQ analysis templates`.

### Task 3: Hướng dẫn nhóm và trình bày

**Files:** Tạo `README.md`, `CONTRIBUTING.md`, `05-presentation/{slide-outline,speaker-notes}.md`, `07-management/{assignments,progress,review-checklist}.md`.

**Interfaces:** Nhận bốn RQ và sáu form → đường dẫn từ phân công đến form, phân tích và slide.

- [ ] Tạo bảng phân công trống, tiến độ và checklist kiểm tra chéo; hướng dẫn luồng làm việc từ README.
- [ ] Tạo 11 slide và ghi chú theo thứ tự tài liệu gốc; dùng số giây 30, 60, 90, 120, 60, 60, 150, 90, 90, 60, 90. Ánh xạ RQ1→6, RQ2→4, RQ3→7/10, RQ4→8/9. Slide 10 kiểm tra thứ hạng qua model.
- [ ] Chạy `awk -F'|' '/^[|] [0-9]+ /{n++;s+=$3} END{print n,s}' 05-presentation/slide-outline.md` → `11 900`. Mở các liên kết tương đối từ README và bốn RQ, kiểm tra tất cả đích tồn tại và đối chiếu slide với ghi chú.
- [ ] Chạy `git diff --cached --check` sau khi stage tài liệu, kỳ vọng không có lỗi; commit `docs: connect team workflow to 15-minute presentation`.
