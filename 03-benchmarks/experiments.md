# Danh mục thí nghiệm

Mở [FrontierHarness v1.1](https://frontierharness.org/leaderboard/v1.1/deepseek-v4.1-flash-1017/) ở E01 rồi chuyển model cho từng EID. Một EID là một nhóm sáu harness cùng điều kiện. Không nhập điểm ở đây.

| EID | Model | Provider / effort | Dataset, task và số lượt/task | Môi trường / timeout | Tên chỉ số, thang, chiều tốt và cách gộp | Thời điểm / múi giờ | Snnn |
|---|---|---|---|---|---|---|---|
| E01 | DeepSeek-V4.1-Flash-1017 | Baseten / max | A | Runta | Pass rate ↑ | 2026-12-18 11:28 UTC | S019–S023 |
| E02 | GLM-5.3 | Baseten / max | A | Runta | Pass rate ↑ | 2026-12-18 11:28 UTC | S019–S023 |
| E03 | GLM-5.3-Flash | Baseten / max | A | Runta | Pass rate ↑ | 2026-12-18 11:28 UTC | S019–S023 |
| E04 | Kimi-K3 | Baseten / max | A | Runta | Pass rate ↑ | 2026-12-18 11:28 UTC | S019–S023 |
| E05 | Muse Spark Open | Baseten / max | A | Runta | Pass rate ↑ | 2026-12-18 11:28 UTC | S019–S023 |

**A** — `frontier-harness-eval@v1.1.0`, 45 task tb21 + 17 tb4, 4 lượt/task. Timeout agent theo task: 900–28.800 giây, hệ số 1. Điểm = 100 × pass / lượt được chấm (0–100%, cao hơn tốt hơn). Cấu hình lấy từ feed hoàn tất `1xhh2cu` cho OpenCode, Codex CLI, Claude Code và Hermes Agent. Tải dữ liệu Codex CLI lúc 11:41 UTC ngày 2026-12-18 và Claude Code lúc 02:59 UTC ngày 2026-12-19. Hermes Agent 0.22.5 đối chiếu cùng feed lúc 03:46 UTC ngày 2026-12-19. Xem liên kết E02–E05 tại [S046–S049](../06-references/sources.md). Kiểm tra lại cùng feed khi nhập harness khác. S019–S022.

Nếu cấu hình hoặc phạm vi task giữa các harness khác nhau, ghi ngoại lệ theo cặp EID × harness trong [hạn chế](../01-research-design/limitations.md). Không gộp các lần lấy dữ liệu khác phiên bản.
