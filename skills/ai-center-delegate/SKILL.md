---
name: ai-center-delegate
description: Giao việc code cho Codex CLI hoặc Antigravity (agy) qua AI Center để tiết kiệm quota Claude, tự chọn model và mức suy luận theo độ khó. Dùng khi có việc đã rõ đầu ra và tốn nhiều token để gõ hoặc đọc (tính năng có spec, refactor, sửa bug, viết test, đọc log hay repo lớn).
---

<!-- managed by AI Center: remove this line to keep your own edits -->

# Giao việc qua AI Center

Claude lập kế hoạch, giao việc, duyệt kết quả. Codex và agy làm. Dùng các công cụ MCP `ai-center`: `quota`, `delegate`, `job`, `stop_job`. Dự án chạy trên Windows; AI Center không nhận thư mục WSL.

## Có nên giao không

Tự làm khi việc chỉ vài phút, cần ngữ cảnh cuộc trò chuyện, cần quyết định thiết kế, hoặc đụng tới bí mật và hạ tầng thật. Ngoài ra thì giao.

| Việc | agent |
|---|---|
| Cài tính năng theo spec, refactor, sửa bug có test, viết test, sửa lỗi build | `codex` |
| Đọc repo lớn hoặc log dài rồi tóm tắt, dựng giao diện từ mô tả, nhiều phương án nháp | `agy` |

Người dùng nói AI nào làm tốt việc gì hơn thì theo người dùng.

## Chọn mức

| level | Khi nào | Kết quả |
|---|---|---|
| `light` | Đổi tên, sửa văn bản, tóm tắt, tìm kiếm, việc máy móc theo mẫu có sẵn | model nhẹ (Codex), suy luận thấp |
| `standard` | Tính năng, sửa bug, viết test thông thường | model mặc định, suy luận vừa |
| `heavy` | Lỗi khó tái hiện, đụng nhiều phần, đồng thời, bảo mật, thiết kế dữ liệu | model mạnh (Codex), suy luận cao |

Chọn mức thấp nhất đủ làm được. Kết quả chưa đạt thì giao lại ở mức cao hơn. Chỉ truyền `model` hoặc `effort` khi cần khác mặc định; tên model của agy xem bằng `agy models` (ví dụ việc nhẹ chọn model Flash).

## Giao việc

1. Repo git, cây làm việc sạch, trên nhánh riêng (`git switch -c ai/<việc>`). Hai việc ghi song song thì mỗi việc một `git worktree`.
2. `task` gồm: MỤC TIÊU (một câu); BỐI CẢNH (file liên quan, quy ước); PHẠM VI (chỉ sửa gì, không commit, không push, không cài gói toàn cục, không đọc `.env`, không chạy server hay lệnh chờ nhập); XONG KHI (lệnh kiểm tra phải qua); cuối cùng in "SUMMARY:" tối đa 15 dòng. Không đưa mật khẩu, token vào task.
3. Gọi `delegate` với `mode: "write"` nếu cần sửa file. Tác tử chạy trong sandbox không có mạng.
4. Chạy lệnh `wait` mà `delegate` trả về bằng Bash với `run_in_background: true`. Bạn sẽ được báo khi việc xong; đừng gọi `job` liên tục. Nếu không chạy nền được thì dùng `job` với `wait_seconds: 50`.

AI Center tự đổi giữa Codex và agy khi một bên hết quota, chưa đăng nhập, lỗi hoặc treo. Xem `attempts` để biết ai đã làm.

## Khi xong

Xem `git diff --stat`, mở những đoạn quan trọng, tự chạy lại lệnh kiểm tra. Đừng tin lời tác tử. Sai thì giao lại một lần với lỗi cụ thể, sau đó tự sửa phần nhỏ còn lại hoặc hỏi người dùng.

## Khi không AI nào làm được

Nếu `delegate` hoặc kết quả có `next` / "No AI Center agent can do this": **dừng lại và hỏi người dùng** có muốn Claude làm thay không, kèm lý do và giờ hồi quota nếu có. Không tự làm trước khi họ đồng ý. `login_needed` thì nhắc họ đăng nhập lại công cụ đó.

Không hợp nhất nhánh, push hay deploy khi người dùng chưa đồng ý.
