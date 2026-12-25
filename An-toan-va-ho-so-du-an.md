# An toàn và hồ sơ dự án

**Tiếng Việt** · [English](Safety-and-project-record)

Khi làm trên hồ sơ thật, hãy lưu một bản sao và giữ chế độ xác nhận từng lệnh.

## Tự động duyệt

**Auto-approve AI edits** cho AI chỉnh sửa mà không hỏi trong 30 phút, 2 giờ hoặc 8 giờ, chỉ với file đang mở.

- **Xóa**: chỉ khối do chính lượt đó dựng và chưa ai sửa mới được xóa không hỏi. Xóa khối khác vẫn hỏi.
- **Boolean**: luôn hỏi.
- **Script Ruby**: nếu bạn đã cho phép, script chạy không hỏi trong 30 phút đầu, sau đó hỏi lại.
- **Tự tắt** khi mở file khác, dừng hoặc tải lại bridge.

## Script Ruby

`run_ruby` tắt sẵn. Bật ở **Extensions → AI Sketch Bridge → Allow AI to run Ruby code**. Mỗi lần chạy, SketchUp hiện toàn bộ đoạn code để bạn duyệt, trừ 30 phút đầu của Auto-approve. Cả đoạn là một lần Undo và tự hoàn tác nếu lỗi. Code được lưu ở `~/.ai_sketch_bridge/run_ruby/`.

> **Rủi ro.** SketchUp không cô lập được Ruby: script chạy với quyền của bạn, kể cả với file và mạng. Undo chỉ trả lại mô hình, không trả lại file bên ngoài. Chỉ duyệt code bạn hiểu, và không nên bật cùng lúc với Auto-approve nếu không cần.

## Hồ sơ dự án

`save_project` lưu một bảng JSON ngay trong file `.skp`, tối đa 64 KB: kích thước đọc từ bản vẽ, cao độ, giả định, câu trả lời của bạn và tiến độ. Kèm được tối đa 8 ảnh hoặc PDF tham khảo. Nếu file đã lưu, ảnh được chép vào thư mục `<tên file>_AI_Sketch_Bridge` bên cạnh.

Khi mở chat mới hoặc đổi ứng dụng AI:

> Gọi `read_project` rồi tóm tắt việc đã dựng, việc còn lại và các giả định chưa được tôi duyệt. Chưa dựng gì.

**Kích thước đã chốt.** `locked_sizes` giữ tối đa 64 kích thước bạn đã duyệt. `read_project` và `check_model` đo lại trên mô hình và trả `pass`, `fail` hoặc `unverified`. `unverified` nghĩa là không tìm thấy cấu kiện hoặc có nhiều cấu kiện trùng tên, không phải là đạt.

## Chống dựng trùng

Mỗi lệnh sửa có một mã. Khi lệnh quá thời gian, AI gọi `model_info` với `receipt_id` để biết lệnh đã chạy chưa. Gửi lại cùng mã thì plugin trả kết quả cũ, không dựng lần hai. Sổ giữ 200 lệnh gần nhất và mất khi dừng hoặc tải lại bridge.

## Dữ liệu đi đâu?

| Dữ liệu | Nơi nhận |
| --- | --- |
| File DXF, file cửa công ty | Đọc trên máy |
| Kết quả đọc, thông tin mô hình, ảnh chụp | Ứng dụng AI, có thể gửi đến nhà cung cấp AI |
| Tham số của `plan_*`; loại cửa, kích thước ô và thông số | Máy chủ remote, qua HTTPS |
| Hồ sơ `save_project` | Lưu trong file `.skp`, không gửi lên máy chủ remote; AI đọc được qua `read_project` |

Kiểm tra quyền chia sẻ trước khi dùng dữ liệu khách hàng. Không đăng token, API key hoặc bản vẽ mật lên Issues.
