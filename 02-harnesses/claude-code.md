# Hồ sơ: Claude Code

Người phụ trách: ThangVu2303 · Phạm vi: CLI · Benchmark: **2.1.308** · Truy cập: 2026-12-19 · Reviewer: chưa phân công

Mục 1–5 đã xác thực theo [tài liệu Anthropic](../06-references/sources.md) hiện hành, trừ các ý ghi ND. Tài liệu không cố định theo bản 2.1.308, nên chưa xác minh từng tính năng trên đúng bản benchmark. S068, S070–S092.

## 1. Tổng quan

- Claude Code là agent lập trình của Anthropic, chạy trong terminal. Ngoài CLI còn có extension IDE, ứng dụng desktop và bản web. Phần mềm độc quyền: giữ toàn bộ bản quyền, dùng theo Commercial Terms, không phải giấy phép mã nguồn mở. S070, S071.
- Dùng model Claude qua gói thuê bao, khóa API Anthropic hoặc nền tảng đám mây như Amazon Bedrock, Google Cloud và Microsoft Foundry. Có thể trỏ tới LLM gateway, nhưng Anthropic **không hỗ trợ** chạy model ngoài Claude qua gateway. Không tìm thấy hướng dẫn chạy model cục bộ: **ND**. S070, S072, S073.

## 2. Cơ chế hoạt động

- Agent loop gồm ba pha đan xen: thu thập ngữ cảnh, hành động, kiểm tra kết quả. Model chọn công cụ, đọc kết quả rồi quyết định bước tiếp theo, ví dụ chạy test, sửa file, chạy lại test. Chế độ `plan` cho khảo sát và lập kế hoạch trước khi sửa. S074, S075.
- Tìm file theo mẫu, tìm nội dung bằng regex và đọc file khi cần. Nhảy tới định nghĩa và tìm tham chiếu cần plugin code intelligence. Index ngữ nghĩa có sẵn: **ND** trong S074, S076; tài liệu gợi ý nối index riêng qua MCP. S074, S076.
- Tự nén hội thoại thành bản tóm tắt khi gần đầy context, hoặc gọi `/compact`. Chỉ dẫn ở đầu phiên có thể bị mất, nên quy tắc lâu dài cần đặt trong `CLAUDE.md`. S074.
- Subagent có context riêng, mặc định chạy nền và trả bản tóm tắt về phiên chính. Agent teams (nhiều phiên phối hợp) còn thử nghiệm, mặc định tắt. S077, S078.

## 3. Mở rộng

- Đọc `CLAUDE.md` đầu mỗi phiên. Từ bản 2.1.277 có thể đọc `AGENTS.md` khi không có `CLAUDE.md`. Skill nằm trong `SKILL.md`, chỉ nạp toàn bộ nội dung khi dùng. S074, S079, S080.
- Hooks như `PreToolUse` và `PostToolUse` chạy trước và sau khi gọi công cụ; `PreToolUse` có thể chặn lệnh. Thêm máy chủ MCP bằng `claude mcp add`. Plugin đóng gói skill, agent, hook và MCP để cài một lần. S081–S083.
- Dùng `claude -p` cho script/CI, Agent SDK cho Python và TypeScript, và `claude-code-action` cho GitHub Actions. S084, S085.

## 4. An toàn và kiểm soát

- Từ bản 2.1.283, phiên tương tác trong terminal mặc định ở chế độ **Auto**: một bộ phân loại duyệt hầu hết hành động và chặn hành động rủi ro thay vì hỏi người dùng. Chế độ **Manual** hỏi trước khi sửa file hoặc chạy lệnh, trừ các lệnh chỉ đọc. `claude -p` mặc định là Manual. S074, S075, S086.
- Sandbox cho lệnh shell **mặc định tắt**, hỗ trợ macOS, Linux và WSL2. Khi bật, lệnh chỉ được ghi vào thư mục làm việc và thư mục tạm, có kiểm soát kết nối mạng, nhưng vẫn đọc được phần lớn file. Anthropic nêu rõ đây không phải ranh giới bảo mật; cần cách ly thật thì dùng container hoặc máy ảo. S087.
- `/rewind` hoặc Esc hai lần để khôi phục mã, hội thoại hoặc cả hai. File chỉ bị thay đổi bởi lệnh Bash và phần lớn chỉnh sửa của subagent không được khôi phục, nên vẫn cần Git. S088.
- Tài khoản Free, Pro, Max, Ultra: dữ liệu được dùng huấn luyện khi thiết lập này bật; lưu 5 năm nếu cho phép, 30 ngày nếu không. Team, Enterprise và API: mặc định không dùng để huấn luyện, thời hạn lưu chuẩn 30 ngày. Bản ghi phiên cũng được lưu dạng văn bản thuần trên máy, mặc định 30 ngày. S089.

## 5. Chi phí

Giá chưa gồm thuế, xem ngày 2026-12-19. S090, S091.

| Hình thức | Giá | Hạn mức |
|---|---|---|
| Pro | 20 USD/tháng, hoặc 200 USD/năm | Theo 5 giờ và theo tuần |
| Max | 100 USD/tháng | 5 lần Pro |
| Ultra | 200 USD/tháng | 10 lần Pro theo tuần; không có giới hạn 5 giờ với tài khoản đã xác minh |
| Team | Standard 25, Premium 125 USD/người/tháng; trả theo năm còn 20 và 100 | Premium gấp 5 lần Standard |
| Enterprise | 20 USD/người/tháng trả theo năm, tối thiểu 20 người, cộng mức dùng theo giá API | Quản trị viên đặt hạn mức chi tiêu |
| API | Ví dụ Opus 5.5: 4 USD input, 20 USD output; Sonnet 5.5: 2 và 10 USD, tính trên 1 triệu token | Trả theo mức dùng |

- Gói Free không có Claude Code. Khi hết hạn mức, người dùng gói trả phí có thể mua thêm usage credits. S090, S092.
- Anthropic ước tính doanh nghiệp tốn trung bình khoảng 13 USD/lập trình viên/ngày có sử dụng, tương đương 150–250 USD/tháng. S092.
- Benchmark dùng model trên Baseten nên không phản ánh các mức giá này. S068.

## 6. Số liệu

- Stack Overflow 2026, *AI coding agents → Used*: **8.030/12.255 (65,5%)** người trả lời chọn “Claude Code” cho câu hỏi “Have you used any of the following coding agents or assistants in the past year?” (cho phép chọn nhiều đáp án). Khảo sát gộp các giao diện nên **Claude Code CLI: ND**. S026.
- [E01–E05](../03-benchmarks/results.md): 1.240 lượt hợp lệ của Claude Code 2.1.308, 248 lượt/model, không có lỗi hạ tầng. Mười hai lượt thiếu token và giá API. Claude Code chạy model ngoài Anthropic trên Baseten qua proxy, nên kết quả không đại diện cho khi dùng model Claude. Xem [hạn chế](../01-research-design/limitations.md). S019–S023, S046–S049, S068–S069. Khác biệt với bản đang mô tả: tài liệu hiện hành (`S070–S092`) không cố định theo bản `2.1.308` (các mốc tính năng có nêu trong tài liệu như `AGENTS.md` từ `2.1.277` và chế độ Auto mặc định từ `2.1.283` đều trước `2.1.308`), còn trong benchmark bản `2.1.308` chạy tự động qua Harbor và định tuyến sang model ngoài Anthropic qua `ANTHROPIC_BASE_URL` — cấu hình không được Anthropic hỗ trợ chính thức (`S069`, `S073`).

## 7. Đánh giá

Nhận định dưới đây là **suy đoán** từ cơ chế đã xác thực (ngoại trừ các thông số trích dẫn trực tiếp). Có thể kiểm chứng bằng cách chạy cùng một tác vụ sửa lỗi có test suite trên repo thật với model Claude chính thức, đối chiếu số lần ngắt hỏi quyền, mức tiêu thụ token và chi phí thực trả.

- **Một khác biệt nổi bật và bằng chứng:** Từ bản `2.1.283`, phiên tương tác mặc định chạy ở chế độ **Auto** dùng bộ phân loại đánh giá rủi ro thay cho hỏi người dùng từng bước, đi kèm hệ thống mở rộng hoàn chỉnh (`CLAUDE.md`, `SKILL.md`, hooks `PreToolUse`/`PostToolUse`, MCP, Plugin, Agent SDK) nhưng đóng kín với model Claude. S073, S075, S079–S084.
- **Điểm mạnh:** (1) Giảm gián đoạn cấp quyền nhờ Auto mode nhưng vẫn kiểm soát được hành vi trước khi gọi tool qua hook `PreToolUse` (S075, S081); (2) Subagent mặc định chạy nền với context riêng giúp tách thao tác khảo sát nặng khỏi phiên chính (S077); (3) Hệ sinh thái mở rộng đồng bộ từ CLI đến CI/CD qua Plugin, MCP, `claude -p`, Agent SDK và `claude-code-action` (S080–S085).
- **Điểm yếu (gồm vendor lock-in):** (1) **Vendor lock-in cao**: phần mềm độc quyền (All rights reserved), không hỗ trợ model ngoài Claude qua LLM gateway và chưa có hướng dẫn chạy model cục bộ (S071–S073); (2) Bash sandbox mặc định tắt và không phải ranh giới bảo mật, đồng thời `/rewind` không khôi phục được file bị sửa bởi Bash và đa số subagent (S087, S088); (3) Chi phí sử dụng cao hơn mặt bằng và phụ thuộc mạnh vào dung lượng context/hạn mức (ước tính doanh nghiệp ~13 USD/lập trình viên/ngày sử dụng, S090–S092).
- **Phù hợp với ai, tác vụ nào, khi nào nên tránh:** Phù hợp với cá nhân hoặc nhóm đã dùng hệ sinh thái Anthropic (hoặc Bedrock/Google Cloud/Microsoft Foundry), cần tự động hóa sâu qua hooks/CI trên repo có Git và bộ test kiểm chứng (S072, S081, S085, S088). Nên tránh khi bắt buộc dùng model cục bộ hoặc đa nhà cung cấp, hoặc khi làm việc với repo không tin cậy mà chưa bọc thêm container/máy ảo cách ly (S073, S087).
