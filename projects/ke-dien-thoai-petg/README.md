# Kệ dựng điện thoại PETG · r01

Kệ để bàn một mảnh, đặt điện thoại dọc hoặc ngang. Hai gờ giữ mép máy và để hở giữa để cắm dây sạc. Khoang rỗng xuyên hai bên giảm lượng vật liệu.

![Phối cảnh kệ dựng điện thoại](01-design/ke-dien-thoai-r01.png)

## Kích thước và độ vừa

| Hạng mục | Kích thước |
| --- | --- |
| Kệ, rộng × sâu × cao | 92 × 96 × 94 mm |
| Góc tựa so với mặt bàn | 65° |
| Độ sâu lòng đặt máy, đo vuông góc mặt tựa | 20 mm |
| Độ dày điện thoại tại mép đặt, tính cả ốp | Tối đa 18 mm theo thiết kế |
| Bề rộng mép máy tì lên hai gờ | Từ 50 mm, đặt cân giữa |
| Khe mở phía trước cho đầu dây sạc | Rộng 20 mm, nằm chính giữa |

Mục tiêu là điện thoại đến 7,8 inch. Đo độ dày kèm ốp và bề rộng mép sẽ đặt lên kệ, vì đường chéo màn hình không xác định độ vừa cơ khí. Với điện thoại gập, đo ở đúng trạng thái gập hoặc mở khi dùng. Nếu cổng sạc lệch tâm, kiểm tra đầu cắm nằm lọt trong khe khi máy vẫn tì lên cả hai gờ.

## Tệp

- [Thiết kế SolidCraft](01-design/ke-dien-thoai-r01.sc) có các tham số `StandWidth`, `BackAngle`, `SeatDepth` và `CableWidth`.
- [Mô hình 3MF](02-export/ke-dien-thoai-r01.3mf) và [STL](02-export/ke-dien-thoai-r01.stl) đều đặt đáy tại Z = 0. Nhập STL theo milimét.

## Cấu hình in thử

Trong Creality Print, chọn preset SPARKX i7 khớp đầu phun thực tế, rồi chọn preset PETG phù hợp cuộn nhựa. Dùng nhiệt độ theo khuyến nghị của hãng filament. [Hướng dẫn in PETG](https://help.prusa3d.com/article/petg_2059)

| Hạng mục | Thiết lập khởi điểm |
| --- | --- |
| Hướng in | Đặt mặt đáy lớn nằm phẳng trên bàn |
| Giả định đường kính đầu phun | 0,4 mm |
| Chiều cao lớp | 0,20 mm |
| Số vách | 4 |
| Lớp đặc trên và dưới | 5 lớp mỗi mặt |
| Infill | 20% gyroid |
| Support | Tắt ở lần cắt lớp đầu, xem Preview quanh gờ giữ máy và đỉnh khoang rỗng |

## Kiểm tra

SolidCraft xác nhận một khối kín. Tệp xuất được kiểm tra kích thước, hướng đặt và tính liên thông của lưới. Chưa cắt lớp trong Creality Print hoặc in thử, nên độ vừa và độ ổn định khi thao tác trên điện thoại vẫn cần kiểm tra thực tế.
