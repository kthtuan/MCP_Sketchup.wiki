# Mặt cắt và hatch

**Tiếng Việt** · [English](Sections-and-hatching)

Section Fill gốc của SketchUp chỉ tô một màu. Plugin dựng mặt cắt thật và tô hatch theo vật liệu, dùng được trong scene và LayOut.

## Chuẩn bị mô hình

- Chạy `check_model` trước. Khối hở không dựng được mặt cắt.
- Muốn mặt cắt hiện đúng từng lớp (trát, gạch, cách nhiệt), đặt mỗi lớp trong một group gắn tag `m_*`, ví dụ `m_brick#1`, nằm trong group cấu kiện (`A-WALL`) và group tầng (`LVL-01`).
- Phần chưa gắn `m_*` vẫn tô được: plugin gom theo tag cấu kiện và vật liệu SketchUp, ví dụ `A-WALL · Concrete`.

## Bảng Section Hatch

Bấm **Section Hatch** trên thanh công cụ.

1. Đánh dấu các section cần tô, kể cả section plane bạn tự đặt.
2. Với từng vật liệu, chọn mẫu, tỉ lệ, màu nền, màu nét, kiểu tô hoặc ảnh riêng.
3. Nhập tỷ lệ in của từng section nếu muốn nét cắt dày đúng theo tỷ lệ.
4. Bấm **Apply to ticked sections**. Cài đặt được lưu trong file `.skp`.

Mẫu có sẵn: ANSI31, ANSI32, ANSI33, ANSI37, bê tông, vữa trát, cách nhiệt, gỗ, đất, đá, kính, màng chống thấm và tô đặc. Plugin tự đoán mẫu theo tên tag hoặc vật liệu; bạn đổi lại được từng dòng.

## Giao cho AI

| Công cụ | Việc |
| --- | --- |
| `create_section` | Tạo section plane, scene cùng tên và mặt cắt đã tô. |
| `update_section` | Dựng lại mặt cắt sau khi sửa mô hình. Dùng được cả với section vẽ tay. |
| `create_key_board` | Bảng KEY gồm ô mẫu và tên các tag `m_*`, `face_*`, `edge_*` đang dùng. Chạy lại thì thay tại chỗ. |

**Mặt bằng** (`kind: "plan"`) cắt ngang ở `elevation_mm + cut_height_mm`, mặc định cao 1200 mm. **Mặt cắt đứng** (`kind: "section"`) cắt theo hai điểm `line_mm`, nhìn sang trái hoặc phải.

> Tạo mặt bằng tầng 1 ở cao độ 0, cắt cao 1200 mm, tỷ lệ in 1/75. Tạo thêm một scene trên cùng mặt cắt, ẩn tag nội thất.

| Tham số | Tác dụng |
| --- | --- |
| `crop_mm` | Trích đoạn: hai góc của vùng cần lấy. |
| `scale` | Tỷ lệ in, ví dụ `75` là 1/75. Nét cắt thành dải đen và cỡ hatch chỉnh theo tỷ lệ. |
| `cut_line_mm` | Bề rộng nét cắt trên giấy, mặc định 0,3 mm. |
| `extra_scenes` | Thêm scene trên cùng mặt cắt, mỗi scene ẩn các tag riêng. |
| `fill` | `hatch` (mặc định), `material`, `white` hoặc `black`. |
| `hatch_overrides` | Chỉnh mẫu, tỉ lệ, màu cho từng vật liệu (chỉ có ở `update_section`). |
| `show_in_scenes` | Chọn các scene được hiện mặt cắt (chỉ có ở `update_section`). |

## Đưa sang LayOut

Đặt khung nhìn ở chế độ **Hybrid** hoặc **Raster**. Chế độ **Vector** làm mất hatch.

## Giới hạn

- Section plane phải nằm ở gốc mô hình. Plane nằm trong group chưa tô được.
- Khi style đang dùng không hiện được texture, scene của mặt cắt nhận style riêng; style cũ giữ nguyên. Undo không hoàn tác việc gán style này.
- Mặt cắt không tự cập nhật khi bạn sửa mô hình. Bấm **Apply to ticked sections** lại hoặc gọi `update_section`.
