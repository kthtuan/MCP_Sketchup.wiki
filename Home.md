# AI Sketch Bridge cho SketchUp

AI Sketch Bridge kết nối SketchUp Desktop với ứng dụng AI hỗ trợ MCP trên cùng máy. Bạn có thể yêu cầu AI đọc mô hình, lấy kích thước từ bản vẽ DXF, dựng hình và kiểm tra kết quả ngay trong SketchUp.

**Hướng dẫn cho Windows · [Bản 1.5.1](https://github.com/kthtuan/MCP_Sketchup/releases/tag/v1.5.1)**  
[Tải bản mới nhất](https://github.com/kthtuan/MCP_Sketchup/releases/latest) · [Xem mã nguồn](https://github.com/kthtuan/MCP_Sketchup) · [Báo lỗi](https://github.com/kthtuan/MCP_Sketchup/issues/new)

## Cài đặt trên Windows

| Bạn cần làm gì? | Tệp cần tải |
| --- | --- |
| Cài lần đầu hoặc cập nhật cả plugin và kết nối MCP | [AI_Sketch_Bridge_1.5.1.zip](https://github.com/kthtuan/MCP_Sketchup/releases/download/v1.5.1/AI_Sketch_Bridge_1.5.1.zip) |
| Chỉ cập nhật extension trong SketchUp | [AI_Sketch_Bridge_1.5.1.rbz](https://github.com/kthtuan/MCP_Sketchup/releases/download/v1.5.1/AI_Sketch_Bridge_1.5.1.rbz) |

1. **Chuẩn bị ứng dụng AI.** Mở Codex, Claude Desktop hoặc Antigravity ít nhất một lần để ứng dụng tạo thư mục cấu hình. Dùng cùng tài khoản Windows với SketchUp.
2. **Giải nén toàn bộ gói ZIP.** Trong thư mục đã giải nén, kiểm tra có tệp `Cai-MCP.cmd` và thư mục `node`. Chọn đúng gói ở bảng trên khi tải từ GitHub. Gói *Source code (zip)* dành cho người phát triển.
3. **Cài extension.** Trong SketchUp, mở **Extension Manager → Install Extension** và chọn tệp `.rbz`. Nếu đang nâng cấp, lưu công việc, thoát hẳn SketchUp rồi mở lại.
4. **Bật kết nối.** Mở một tệp SketchUp thử nghiệm, chọn **Extensions → AI Sketch Bridge → Start bridge**. Chỉ bật bridge ở một cửa sổ SketchUp.
5. **Đăng ký MCP.** Chạy `Cai-MCP.cmd` trong thư mục đã giải nén. Bộ cài dùng Node.js và có thể tải Node.js nếu máy chưa có. Lần đầu cài, khi được hỏi API Token cho Remote MCP, nhấn **Enter** để dùng các công cụ cục bộ.
6. **Mở lại ứng dụng AI** và bắt đầu cuộc trò chuyện mới. Kiểm tra xem `ai-sketch-bridge` đã có trong danh sách máy chủ MCP chưa.

> **Kiểm tra kết nối.** Dòng `[OK] MCP STDIO` cho biết bộ cài đã đọc được danh sách công cụ. Dòng `[OK] SKETCHUP` kèm tên mô hình và phiên bản extension cho biết SketchUp đã phản hồi.

## Chạy thử trên mô hình trống

**Bước 1 · Đọc mô hình**  
Gửi câu sau trong ứng dụng AI và đối chiếu tên tệp với cửa sổ SketchUp đang mở.

> Dùng AI Sketch Bridge gọi `model_info`. Cho tôi biết tên mô hình, phiên bản SketchUp và số đối tượng đang chọn. Chưa thay đổi mô hình.

**Bước 2 · Dựng và đo lại**  
Khi đã xác nhận đúng tệp, gửi tiếp yêu cầu sau.

> Dùng `create_boxes` tạo một nhóm tên “Mặt bàn thử”, kích thước X × Y × Z là 1200 × 600 × 30 mm. Đặt góc dưới tại (0, 0, 720) mm. Dùng `inspect_entities` đo lại và báo cao độ mặt trên. Không tạo thêm đối tượng khác.

Đọc yêu cầu trong SketchUp rồi chọn **Yes** nếu đúng. Mặt trên phải ở cao độ **750 mm** (720 + 30). Dùng **Edit → Undo** để bỏ khối thử.

## Thanh công cụ

| Nút | Khi nào dùng |
| --- | --- |
| **Open AI Chat** | Mở bảng trò chuyện trong SketchUp. |
| **Start bridge** | Cho phép ứng dụng AI kết nối với cửa sổ SketchUp này. |
| **Stop bridge** | Ngắt kết nối và tắt tự động duyệt. |
| **Reload bridge** | Khởi động lại kết nối khi AI không nhận được phản hồi. |
| **Auto-approve AI edits** | Tự duyệt các chỉnh sửa trong 30 phút. Lệnh xóa và phép Boolean trên khối đặc vẫn cần xác nhận. |

Khi mới dùng, hãy giữ chế độ xác nhận từng lần. Tự động duyệt sẽ tắt khi chuyển sang mô hình khác, dừng hoặc tải lại bridge.

## Đọc mặt bằng DXF

Công cụ `read_drawing` đọc **DXF dạng ASCII**. Nếu có DWG, hãy lưu một bản sao dưới dạng DXF ASCII trước. Công cụ này chưa đọc PDF trực tiếp.

1. **Xem tổng quan.** Thay đường dẫn trong câu mẫu bằng đường dẫn thực tế trên máy.
   > Đọc `C:\DuAn\MatBang.dxf` bằng `read_drawing` ở chế độ `summary`. Liệt kê đơn vị, phạm vi, layer và block. Hỏi tôi nếu chưa xác định được layer tường, cửa hoặc trục.
2. **Chốt kích thước.** Chọn vùng mặt bằng và giao điểm hai trục làm gốc.
   > Dùng `extract` cho vùng đã chọn. Quy đổi về mm, lập bảng kích thước tường và cửa. Đánh dấu các số đo còn thiếu và chờ tôi duyệt trước khi dựng.
3. **Dựng và đối chiếu.** Sau khi duyệt bảng, cung cấp chiều cao tường và cao độ cửa còn thiếu. Yêu cầu AI dựng thử một phòng, đo lại bằng `inspect_entities` rồi mới triển khai các phòng còn lại.

> **Dữ liệu dự án.** Bridge đọc DXF trên máy. Kết quả trả về cho ứng dụng AI có thể được gửi đến nhà cung cấp AI. Hãy kiểm tra quyền chia sẻ dữ liệu trước khi dùng bản vẽ của khách hàng.

## Tra cứu công cụ MCP

[Gói Node.js phiên bản 1.5.1](https://github.com/kthtuan/MCP_Sketchup/blob/v1.5.1/node/lib/gateway.mjs) khai báo 22 công cụ cục bộ.

| Công việc | Công cụ |
| --- | --- |
| Xem mô hình, vật liệu và extension | `model_info`, `list_materials`, `list_extensions` |
| Tìm, chọn, đo và chụp góc nhìn | `list_entities`, `select_entities`, `inspect_entities`, `capture_view` |
| Đọc bản vẽ và kiểm tra giao khối | `read_drawing`, `check_clashes` |
| Dựng khối, đùn biên dạng, tạo lưới và đường cong | `create_boxes`, `create_extrusions`, `create_mesh`, `create_curves`, `follow_me` |
| Chỉnh sửa và sao chép đối tượng | `boolean_solid`, `transform_entities`, `clone_entities`, `delete_entities` |
| Quản lý nhóm, component, vật liệu và tag | `group_entities`, `place_component`, `apply_materials`, `setup_tags` |

## Xử lý sự cố

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Ứng dụng AI chưa thấy `ai-sketch-bridge` | Mở ứng dụng một lần, chạy lại `Cai-MCP.cmd`, xem kết quả đăng ký của ứng dụng đó rồi khởi động lại ứng dụng. |
| Có `[OK] MCP STDIO` nhưng chưa có `[OK] SKETCHUP` | Kiểm tra cửa sổ SketchUp đang mở, chọn **Start bridge** hoặc **Reload bridge** rồi thử lại `model_info`. |
| AI báo hết thời gian khi dựng hình | Kiểm tra hộp thoại xác nhận và mô hình trước khi gửi lại để tránh dựng trùng. |
| Báo `The active model changed` | Gọi lại `model_info` và xác nhận đúng tên tệp trước khi tiếp tục. |
| Đã cài bản mới nhưng vẫn thấy phiên bản cũ | Lưu tệp, thoát hẳn SketchUp và mở lại. **Reload bridge** chỉ khởi động lại kết nối. |

## Cập nhật và báo lỗi

Chọn **Extensions → AI Sketch Bridge → Check for updates…** để kiểm tra phiên bản. Nếu có bản mới, plugin có thể mở trang tải xuống. Cài tệp `.rbz` bằng **Extension Manager** rồi khởi động lại SketchUp. Nếu cần cập nhật cả phần MCP, tải gói ZIP cùng phiên bản và chạy lại `Cai-MCP.cmd`.

Khi [tạo Issue](https://github.com/kthtuan/MCP_Sketchup/issues/new), hãy ghi phiên bản SketchUp, phiên bản AI Sketch Bridge, ứng dụng AI, các bước tái hiện, kết quả mong đợi và thông báo lỗi. Che token, đường dẫn riêng tư và thông tin dự án trước khi đăng ảnh.