# Xử lý sự cố

**Tiếng Việt** · [English](Troubleshooting)

## Kết nối

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Ứng dụng AI không thấy `ai-sketch-bridge` | Mở ứng dụng ít nhất một lần, chạy lại `Cai-MCP.cmd` hoặc bấm **Đăng ký MCP cho ứng dụng AI** trong **AI Connection**, rồi mở lại ứng dụng. |
| Có `[OK] MCP STDIO` nhưng chưa có `[OK] SKETCHUP` | Bấm **Start bridge** hoặc **Reload bridge**, rồi gọi lại `model_info`. |
| `More than one active bridge (…)` | Nhiều cửa sổ SketchUp cùng bật bridge. Bấm **Stop bridge** ở các cửa sổ thừa. |
| `The active model changed` | Gọi lại `model_info`, xác nhận đúng file rồi mới tiếp tục. |

## Thiếu công cụ hoặc sai phiên bản

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Đã cài bản mới nhưng vẫn thấy bản cũ | Thoát mọi cửa sổ SketchUp rồi mở lại. **Reload bridge** chỉ khởi động lại kết nối. |
| Thiếu công cụ mới, hoặc `model_info` có `gateway_warning` | Bấm **Start bridge** một lần (từ 1.8.2) hoặc chạy lại `Cai-MCP.cmd`, rồi mở lại ứng dụng AI. |
| Chỉ thấy `remote_status`, thiếu `plan_*` | Tải lại máy chủ MCP trong ứng dụng AI hoặc mở lại ứng dụng. |

## Dựng hình

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| AI báo hết thời gian | Xem hộp thoại xác nhận trong SketchUp. Bảo AI tra `receipt_id` bằng `model_info` trước khi gửi lại. |
| Thiếu hatch hoặc mặt cắt | Chạy `check_model` tìm khối hở. Kiểm tra section plane nằm ở gốc mô hình. |
| Hatch mất trong LayOut | Đổi khung nhìn sang **Hybrid** hoặc **Raster**. |

## Thư viện cửa

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Không hiện loại cửa có sẵn | Kiểm tra mạng, rồi mở **AI Connection → Kiểm tra kết nối** để xem token. Bản 1.11.0 có lỗi không lấy được danh mục; hãy cập nhật. |
| Chọn thư mục cửa công ty nhưng trông như trống | Bản 1.12.0 dùng hộp chọn thư mục của Windows nên không hiện file. Từ 1.13.0, chọn một file `.skp` bất kỳ trong thư mục. |
| Cửa công ty sai cỡ hoặc lệch khỏi tường | Cập nhật lên 1.13.1 trở lên. Nếu vẫn sai, nhập lại cỡ ô của mẫu. |

## Báo lỗi

[Tạo Issue](https://github.com/kthtuan/MCP_Sketchup/issues/new) và ghi hệ điều hành, phiên bản SketchUp, phiên bản plugin, ứng dụng AI, các bước tái hiện, kết quả mong đợi và thông báo lỗi. Che token, đường dẫn riêng tư và thông tin dự án trước khi đăng ảnh.
