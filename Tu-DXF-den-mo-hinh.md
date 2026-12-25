# Từ DXF đến mô hình

**Tiếng Việt** · [English](DXF-to-model)

`read_drawing` đọc **DXF dạng ASCII** trên máy, tối đa 64 MB. Với DWG, lưu một bản sao sang DXF ASCII. Công cụ chưa đọc trực tiếp PDF hoặc DXF nhị phân.

## 1. Nhận diện mặt bằng

> Đọc `C:\DuAn\MatBang.dxf` bằng `read_drawing` ở chế độ `recognize`. Cho tôi xem số tường, cửa đi, cửa sổ, cột, kích thước nhà và mọi mục trong `check`. Chưa dựng.

| Chế độ | Kết quả |
| --- | --- |
| `summary` | Đơn vị, phạm vi, layer và block. |
| `recognize` | Bản nháp tường thẳng, cửa đi, cửa sổ, cột và tên phòng. File có nhiều mặt bằng thì liệt kê từng mặt bằng để chọn. |
| `extract` | Nét, chữ và kích thước trong một vùng, dùng cho phần `recognize` chưa đọc. |

Kết quả `recognize` là **bản nháp**. Công cụ chưa đọc tường cong, cầu thang và tường xiên lẻ. Chiều cao phải lấy từ mặt cắt hoặc do bạn cho biết.

## 2. Duyệt trước khi dựng

- Trả lời các mục trong `check`, ví dụ khoảng hở không có ký hiệu cửa hoặc layer nào là tường.
- Cho biết cao độ từng tầng, chiều cao cửa, cao bậu cửa sổ.
- Nếu `truncated` là `true`, chia nhỏ vùng đọc hoặc lọc layer. Khi đó dữ liệu chưa đủ để kết luận.
- Bảo AI lưu bảng đã duyệt bằng `save_project`, xem [Hồ sơ dự án](An-toan-va-ho-so-du-an#hồ-sơ-dự-án).

## 3. Dựng tường và cột

`create_walls` dựng toàn bộ tường và cột trong một lệnh, lỗ cửa khoét sẵn, các tầng chồng đúng cao độ. Tường nhận được đỉnh giật cấp hoặc dốc. Mọi thứ được kiểm trước khi vẽ: nếu có lỗi, công cụ báo hết một lượt và chưa vẽ gì. Cả lệnh là một lần hỏi, một lần Undo.

> Dựng tường và cột từ bảng đã duyệt bằng `create_walls`. Xong thì chạy `check_model` và báo phần nào lệch với phương án.

Phương án được giữ trong file `.skp`. `check_model` và `read_project` so lại từng tường, cột và lỗ cửa với phương án đó, kể cả khi mở chat mới. Dời cả nhà vẫn tính là khớp, kèm khoảng dời.

## 4. Sửa cửa và nối cấu kiện

- **`edit_openings`** sửa, thêm, bỏ lỗ cửa trên tường đã dựng, kể cả tường thẳng đứng bạn tự vẽ thành một group. Lỗ có thể là chữ nhật, vòm hoặc tròn. Bộ cửa đang đứng trong lỗ không tự dời theo.
- **`fit_to_part`** cắt hoặc kéo dài đầu cấu kiện cho khít mặt khối nó chạm vào, kể cả mặt cong, dốc hay giật cấp. `check_model` tự tìm các đầu còn hở.
- Đặt cửa vào ô: xem [Thư viện cửa](Thu-vien-cua).

## 5. Kiểm tra

| Công cụ | Tìm gì |
| --- | --- |
| `check_model` | Khối hở, mặt quay ngược, khối chưa gắn tag, cạnh thừa, mối nối hở, cấu kiện lơ lửng, lệch với phương án. |
| `check_clashes` | Va chạm giữa các khối đặc. `bounds_only` nghĩa là mới so hộp bao; đo giao khối chính xác cần SketchUp Pro. |
| `inspect_entities` | Kích thước và cao độ thật của cấu kiện. |
| `capture_view` | Ảnh tối đa 8 góc trong một lệnh, có thể ẩn vài tag. |

Trên nhà lớn, phần đo mối nối tự dừng sau 12 giây và báo `joints.stopped_early`. Khi đó, chưa thể coi mọi mối nối đã đạt.

## Dựng từ ảnh hoặc bản vẽ PDF

AI có thể xem ảnh bạn gửi, nhưng thường chỉ thấy ảnh đã thu nhỏ. `crop_image` cắt từng vùng ở độ phân giải gốc để đọc đúng chữ số nhỏ. `extrude_svg` dựng cấu kiện từ nét vector theo tỉ lệ thật, giữ được cạnh vát, cung và chữ L/U. Hãy yêu cầu AI cho xem bảng cấu kiện và kích thước trước khi dựng.
