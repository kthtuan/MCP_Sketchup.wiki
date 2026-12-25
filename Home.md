# AI Sketch Bridge cho SketchUp

**Tiếng Việt** · [English](Home-EN)

AI Sketch Bridge kết nối SketchUp Desktop với ứng dụng AI hỗ trợ MCP trên cùng máy, như ChatGPT (Codex), Claude Desktop và Antigravity. Bạn trò chuyện với AI trong ứng dụng đó; AI đọc bản vẽ DXF, dựng hình và đo lại kích thước ngay trong mô hình đang mở. Theo mặc định, bạn duyệt từng thay đổi trong SketchUp.

Plugin cũng có hai bảng dùng trực tiếp trên thanh công cụ, không cần qua AI: **Doors and Windows** (thư viện cửa) và **Section Hatch** (hatch mặt cắt).

**[Tải bản mới nhất](https://github.com/kthtuan/MCP_Sketchup/releases/latest)** · [Mã nguồn](https://github.com/kthtuan/MCP_Sketchup) · [Báo lỗi](https://github.com/kthtuan/MCP_Sketchup/issues/new)

## Bạn muốn làm gì?

| Việc | Trang |
| --- | --- |
| Cài lần đầu, cập nhật, thử kết nối | [Cài đặt và cập nhật](Cai-dat) |
| Dựng tường, cột từ mặt bằng DXF | [Từ DXF đến mô hình](Tu-DXF-den-mo-hinh) |
| Đặt cửa, đổi loại cửa, dùng cửa của công ty | [Thư viện cửa](Thu-vien-cua) |
| Làm mặt bằng, mặt cắt có hatch cho LayOut | [Mặt cắt và hatch](Mat-cat-va-hatch) |
| Nạp template tag, tạo vật liệu | [Tag và vật liệu](Tag-va-vat-lieu) |
| Tra tên và cách dùng công cụ | [Công cụ MCP](Cong-cu-MCP) |
| Tự động duyệt, chạy Ruby, lưu tiến độ, dữ liệu gửi đi đâu | [An toàn và hồ sơ dự án](An-toan-va-ho-so-du-an) |
| Không kết nối được, thiếu công cụ, dựng trùng | [Xử lý sự cố](Xu-ly-su-co) |

## Thanh công cụ

| Nút | Khi nào dùng |
| --- | --- |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/connect_24.png) **AI Connection** | Đăng ký MCP cho ứng dụng AI, lưu hoặc xóa token máy chủ, xem cầu nối đang chạy hay tắt. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/tags_24.png) **Load Tag Template** | Nạp bộ tag IFC4 hoặc template công ty. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/hatch_24.png) **Section Hatch** | Chọn hatch cho từng vật liệu trên mặt cắt. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/doors_24.png) **Doors and Windows** | Đặt cửa mới hoặc đổi cửa đã dựng. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/start_24.png) **Start bridge** | Cho ứng dụng AI kết nối với cửa sổ SketchUp này. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/stop_24.png) **Stop bridge** | Ngắt kết nối và tắt tự động duyệt. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/reload_24.png) **Reload bridge** | Khởi động lại kết nối khi AI không nhận được phản hồi. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/auto_24.png) **Auto-approve AI edits** | Tự duyệt chỉnh sửa trong 30 phút, 2 giờ hoặc 8 giờ. |

Từ bản 1.8.5, plugin không còn khung chat trong SketchUp.

## Phần nào cần token máy chủ?

| Không cần token | Cần token và mạng |
| --- | --- |
| Các công cụ cục bộ, đọc DXF, dựng tường, mặt cắt, Section Hatch, cửa công ty (file `.skp`) | Các loại cửa có sẵn trong thư viện, công cụ lập phương án `plan_*` |

Dán token ở nút **AI Connection**. Khi mới cài, bạn có thể bỏ qua bước này.
