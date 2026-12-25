# Cài đặt và cập nhật

**Tiếng Việt** · [English](Installation)

Chạy SketchUp Desktop và ứng dụng AI trên **cùng máy, cùng tài khoản người dùng**.

## Chọn đúng tệp

Mở [Releases → Assets](https://github.com/kthtuan/MCP_Sketchup/releases/latest). Gói *Source code (zip)* dành cho người phát triển.

| Tệp | Khi nào cần |
| --- | --- |
| `AI_Sketch_Bridge_*.zip` | Cài lần đầu, hoặc cập nhật cả extension và máy chủ MCP. Đã chứa tệp `.rbz`. |
| `AI_Sketch_Bridge_*.rbz` | Chỉ cài hoặc cập nhật extension trong SketchUp. |
| `ai-sketch-bridge-*.tgz` | Tự cấu hình máy chủ MCP bằng Node.js. |

## Cài lần đầu trên Windows

1. **Chuẩn bị ứng dụng AI.** Mở Codex, Claude Desktop hoặc Antigravity ít nhất một lần để tạo thư mục cấu hình.
2. **Giải nén toàn bộ gói ZIP.** Kiểm tra có tệp `Cai-MCP.cmd` và thư mục `node`.
3. **Cài extension.** Trong SketchUp, mở **Extension Manager → Install Extension** và chọn tệp `.rbz`.
4. **Bật kết nối.** Mở một mô hình trống, bấm **Start bridge**. Chỉ bật ở một cửa sổ SketchUp.
5. **Đăng ký MCP.** Chạy `Cai-MCP.cmd`. Bộ cài dùng Node.js và có thể tải Node.js nếu máy chưa có. Khi được hỏi token Remote MCP, nhấn **Enter** để bỏ qua.
6. **Mở lại ứng dụng AI**, kiểm tra danh sách máy chủ MCP có `ai-sketch-bridge`, rồi tạo cuộc trò chuyện mới.

Dòng `[OK] MCP STDIO` cho biết máy chủ MCP đã trả về danh sách công cụ. Dòng `[OK] SKETCHUP` cho biết SketchUp đã phản hồi.

## Thử kết nối

Gửi yêu cầu chỉ đọc trước để chắc chắn AI đang nối đúng cửa sổ.

> Dùng AI Sketch Bridge gọi `model_info`. Báo tên mô hình, phiên bản SketchUp, phiên bản extension và số đối tượng đang chọn. Chưa thay đổi mô hình.

Nếu thông tin khớp, dựng thử một khối trong tệp trống.

> Dùng `create_boxes` tạo một nhóm tên “Mặt bàn thử”, kích thước theo X × Y × Z là 1200 × 600 × 30 mm, góc dưới tại (0, 0, 720) mm. Sau đó dùng `inspect_entities` đo lại kích thước và cao độ mặt trên.

Chọn **Yes** trong SketchUp. Mặt trên phải ở cao độ **750 mm**. Chọn **Edit → Undo** để bỏ khối thử.

## Cập nhật

1. Chọn **Extensions → AI Sketch Bridge → Check for updates…**. Plugin chỉ mở trang tải, không tự cài.
2. Cài `.rbz` mới qua **Extension Manager**, lưu công việc, rồi **thoát hẳn mọi cửa sổ SketchUp** và mở lại.
3. Bấm **Start bridge**. Từ bản 1.8.2, plugin tự cập nhật máy chủ MCP do `Cai-MCP.cmd` đã cài. Khi có thông báo đã cập nhật, mở lại ứng dụng AI.

Nếu đang dùng bản cũ hơn 1.8.2, tải gói ZIP mới và chạy lại `Cai-MCP.cmd`.

## macOS

Cài `.rbz` như trên Windows. `Cai-MCP.cmd` chỉ chạy trên Windows, nên phần MCP cần tự cấu hình: giải nén gói ZIP, cài Node.js từ 18.17 trở lên, rồi thêm mục sau vào cấu hình `mcpServers` của ứng dụng AI. Thay đường dẫn mẫu bằng đường dẫn tuyệt đối trên máy.

```json
{
  "mcpServers": {
    "ai-sketch-bridge": {
      "command": "node",
      "args": ["/duong-dan/da-giai-nen/node/bin/ai-sketch-bridge.mjs"]
    }
  }
}
```

Kiểm tra từ thư mục đã giải nén:

```shell
node node/bin/ai-sketch-bridge.mjs --test-stdio
node node/bin/ai-sketch-bridge.mjs --check
```

Lệnh `--check` cần mô hình đang mở và bridge đang bật.
