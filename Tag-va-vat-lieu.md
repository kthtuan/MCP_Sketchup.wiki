# Tag và vật liệu

**Tiếng Việt** · [English](Tags-and-materials)

Bấm **Load Tag Template** trên thanh công cụ. AI làm việc này bằng `setup_tags`.

| Lựa chọn | Nội dung |
| --- | --- |
| **IFC4 BIM (Full)** | Bộ tag đầy đủ, `ifc_bim`. |
| **IFC4 BIM (Compact)** | Bộ rút gọn, `ifc_compact`. |
| **Import Company Template** | Nạp template của bạn từ `.xlsx`, `.csv` hoặc `.json`. |

Nếu file đã có tag, hãy dùng tag có sẵn trước.

## Quy ước đặt tên

| Nhóm | Ví dụ | Dùng cho |
| --- | --- | --- |
| Tầng | `LVL-01` | Group ngoài cùng |
| Cấu kiện | `A-WALL`, `A-WINDOW` | Tường, cửa và cấu kiện khác |
| Vật liệu | `m_brick#1`, `m_concrete#1` | Lớp vật liệu, quyết định hatch mặt cắt |
| Mặt | `face_*` | Vật liệu hoàn thiện bề mặt |
| Nét | `edge_*` | Loại nét |

Phân cấp từ ngoài vào trong: `LVL-01` → `A-WALL` → `m_brick#1`.

## Template công ty

Với bảng tính, đặt tiêu đề cột `Tag` hoặc `Name` trong 20 dòng đầu. Có thể thêm các cột `Folder`, `Color`, `Dash` và `IFC`.

## Tạo vật liệu

Hộp thoại có hai lựa chọn thêm:

- **Create missing m_\* materials** tạo vật liệu cho tag `m_*` còn thiếu, theo thứ tự ưu tiên: file `<tag>.skm`, ảnh `<tag>.jpg` hoặc `.png`, rồi màu của tag. Vật liệu đã có trong file không bị đổi.
- **Add textures to colour-only m_\* materials** thêm texture cho vật liệu `m_*` mới chỉ có màu. Nếu không có file riêng, plugin dùng vật liệu texture có sẵn của SketchUp theo nhóm. Vật liệu đã có texture không bị thay.

## Cây, người và xe

`place_entourage` lấy file từ `~/.ai_sketch_bridge/components/`. Ảnh `.png` nền trong suốt thành hình luôn quay về camera, file `.skp` được co giãn đều theo `height_mm`. Chép các mẫu hay dùng vào thư mục này trước.
