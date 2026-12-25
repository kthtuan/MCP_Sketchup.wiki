# Thư viện cửa

**Tiếng Việt** · [English](Door-library)

Bấm **Doors and Windows** trên thanh công cụ, hoặc **Extensions → AI Sketch Bridge → Doors and Windows…**. AI dùng cùng thư viện này qua công cụ `place_doors`.

| <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/wood_panel.png" height="110" alt="Gỗ"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/alu_sliding.png" height="110" alt="Nhôm kính"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/glass_door.png" height="110" alt="Kính cường lực"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/wood_arch_fan.png" height="110" alt="Vòm"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/round_cross.png" height="110" alt="Tròn"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/glass_block.png" height="110" alt="Gạch kính"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/vent_petals.png" height="110" alt="Bông gió"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/fins_vertical.png" height="110" alt="Lam"> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Gỗ | Nhôm kính | Kính cường lực | Vòm | Tròn | Gạch kính | Bông gió | Lam |

| Tab | Nội dung |
| --- | --- |
| **Cửa đi** | Gỗ, nhôm kính, kính cường lực, thép, cửa cuốn, cửa vòm. |
| **Cửa sổ, vách, lam** | Cửa sổ, vách kính, cửa vòm và tròn, gạch kính, gạch bông gió, lam trang trí. |
| **Cửa công ty** | File `.skp` trong thư mục của bạn và các mẫu thông số đã lưu. |

Hai tab đầu cần token và mạng vì hình cửa do máy chủ tính. Máy chủ chỉ nhận loại cửa, kích thước ô và thông số, không nhận mô hình. Loại nhôm kính là mô phỏng, không phải hệ của một hãng.

## Đặt cửa mới

1. Chọn loại trong bảng hình.
2. Bấm **Bấm vào mô hình**.
3. Bấm vào ô cửa. Giữ **Shift** khi bấm để dựng cho mọi ô cùng kích thước. Bấm lên tường trống thì plugin khoét ô và dựng cửa cùng lúc.

Bạn cũng có thể chọn tường trước rồi bấm **Áp cho phần đang chọn**. Nhiều ô khác cỡ làm một lượt được; ô bằng nhau dùng chung component và mã (D1, W1).

## Đổi cửa đã dựng

1. Bấm **Chọn cửa trong mô hình**. Chế độ này tự bật khi mở bảng mà chưa chọn gì.
2. Bấm vào cửa, kể cả khi cửa nằm trong nhiều lớp group. Shift+bấm để chọn thêm.
3. Đổi loại hoặc thông số rồi bấm **Áp cho phần đang chọn**. Cửa được dựng lại tại chỗ.

## Kích thước và dạng ô

- Để trống *Rộng ô, Cao ô, Cao bậu* thì cửa theo ô trên tường. Nhập số thì ô và cửa cùng đổi.
- Khung, cánh, tay nắm không bị kéo giãn khi đổi cỡ.
- *Dạng ô* đổi giữa chữ nhật, vòm bán nguyệt, vòm thấp và tròn trước khi đặt cửa.
- Nếu bạn tự sửa ô trên tường, bấm áp lại để cửa theo ô mới.
- Với gạch kính và gạch bông gió, viên giữ đúng cỡ thật: mạch vữa co giãn từ 5 đến 15 mm, phần dư thành viền trát quanh ô.
- Lam nhập được khoảng cách, bề dày, góc xoay và chiều sâu.

## Tag và mẫu

- **Tag theo template của công ty**: chọn một lần, file `.skp` sẽ nhớ.
- **Lưu mẫu**: giữ bộ thông số hay dùng để chọn lại.

## Cửa công ty

1. Mở tab **Cửa công ty**, bấm **Chọn file .skp trong thư mục cửa** và chọn một file bất kỳ. Cả thư mục chứa nó sẽ hiện ra. Bạn cũng có thể dán đường dẫn thư mục rồi nhấn Enter.
2. Dùng **Lên một cấp** khi mỗi mẫu nằm trong một thư mục riêng.
3. Chọn file và đặt như cửa thư viện.

- **Dữ liệu ở lại trên máy.** File chỉ được đọc tại chỗ, không cần token.
- **Cỡ ô đo theo khung cửa**, không tính cánh đang mở, nẹp và ký hiệu mặt bằng. Nếu chưa đúng, nhập lại một lần.
- **Dùng chung trong văn phòng.** Cỡ đã nhập và mẫu đã lưu nằm trong `ai_sketch_doors.json` của thư mục đó, nên máy khác trỏ vào là dùng được.
- **Ô khác cỡ mẫu**: mặc định ô trên tường đổi theo cửa. Nếu chọn *Kéo cửa theo ô*, cả khối cửa bị kéo giãn.
- **Thư mục lẫn đồ nội thất** (từ bản 1.14.1): chỉ hiện file có tên hoặc thư mục giống cửa; bấm **Hiện tất cả** để xem phần còn lại.

Nên trỏ vào thư mục chỉ có cửa. Plugin cảnh báo khi file nằm ngang, sai tỷ lệ hoặc là cả cụm cổng, và từ chối bản vẽ 2D. Thông số Dynamic Component trong file chưa được dùng.

## Giao cho AI

> Dùng `place_doors` đặt cửa cho các ô ở tầng 1: cửa đi chính là gỗ pano 2 cánh, cửa sổ là nhôm kính lùa. Liệt kê loại và kích thước từng ô cho tôi duyệt trước khi dựng.
