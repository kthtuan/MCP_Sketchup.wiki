# Công cụ MCP

**Tiếng Việt** · [English](MCP-tools)

Plugin có **36 công cụ cục bộ**, khai báo trong [gateway.mjs](https://github.com/kthtuan/MCP_Sketchup/blob/main/node/lib/gateway.mjs). Kích thước tính bằng mm.

## Xem và đo

| Công cụ | Việc |
| --- | --- |
| `model_info` | Tên mô hình, phiên bản, đối tượng đang chọn, `model_token`. Nhận `receipt_id` để tra lệnh cũ. |
| `list_entities`, `select_entities`, `inspect_entities` | Tìm, chọn và đo đối tượng. |
| `list_materials`, `list_extensions` | Vật liệu trong file và extension đã cài. |
| `capture_view` | Chụp tối đa 8 góc trong một lệnh. Camera và tag của bạn được trả lại như cũ. |

## Đọc bản vẽ và kiểm tra

| Công cụ | Việc |
| --- | --- |
| `read_drawing` | Đọc DXF ASCII. Xem [Từ DXF đến mô hình](Tu-DXF-den-mo-hinh). |
| `crop_image` | Cắt một vùng ảnh ở độ phân giải gốc, kết quả tối đa 2000 px mỗi chiều. |
| `check_model` | Khối hở, tag thiếu, mối nối hở, lệch phương án, kích thước đã chốt. |
| `check_clashes` | Va chạm giữa các khối. |

## Dựng hình

| Công cụ | Việc |
| --- | --- |
| `create_walls` | Tường và cột của cả nhà trong một lệnh. |
| `create_boxes` | Khối hộp. |
| `create_extrusions` | Đùn biên dạng, có lỗ và cung. |
| `extrude_svg` | Đùn cấu kiện từ path SVG theo tỉ lệ thật. |
| `create_curves` | Đường cong hàn. |
| `create_mesh` | Lưới tự do; `smooth_edges` chọn cạnh cần làm mịn. |
| `follow_me` | Quét tiết diện theo tuyến, như phào và gờ chỉ. |

Mẫu biên dạng có sẵn: [Mat_da_R35.json](https://github.com/kthtuan/MCP_Sketchup/blob/main/examples/Mat_da_R35.json), mặt đá 2500 × 800 × 45 mm bo góc R35.

## Chỉnh sửa

| Công cụ | Việc |
| --- | --- |
| `edit_openings` | Sửa, thêm, bỏ lỗ cửa trên tường đã dựng. |
| `place_doors` | Đặt hoặc đổi cửa. Loại có sẵn trong thư viện cần token. Xem [Thư viện cửa](Thu-vien-cua). |
| `fit_to_part` | Cắt hoặc kéo dài đầu cấu kiện cho khít khối bên cạnh. |
| `boolean_solid` | Trừ, cắt, hợp, giao khối đặc. |
| `transform_entities`, `clone_entities`, `delete_entities` | Di chuyển, xoay, sao chép, xóa. Từ 4 bản sao trở lên, một cấu kiện đơn dùng chung component. |

## Tổ chức mô hình

| Công cụ | Việc |
| --- | --- |
| `group_entities`, `apply_materials`, `setup_tags` | Nhóm, vật liệu, tag. |
| `place_component`, `place_entourage` | Đặt component, cây, người, xe. |
| `create_section`, `update_section`, `create_key_board` | [Mặt cắt và hatch](Mat-cat-va-hatch). |
| `save_project`, `read_project` | [Hồ sơ dự án](An-toan-va-ho-so-du-an#hồ-sơ-dự-án). |
| `run_ruby` | Chạy script Ruby, tắt sẵn. Xem [An toàn](An-toan-va-ho-so-du-an#script-ruby). |

## Công cụ từ máy chủ

Khi đã lưu token ở **AI Connection**, danh sách có thêm `remote_status`, `check_assembly` và các công cụ lập phương án `plan_*`, ví dụ hộp, mái, cầu thang và phào. Các công cụ này trả về phương án; hình được dựng trong SketchUp bằng công cụ cục bộ và bạn vẫn duyệt như thường. `remote_status` cho biết số công cụ đang hiển thị.
