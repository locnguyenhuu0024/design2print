# Design to Print

Repo lưu thiết kế 3D, thiết lập cắt lớp và ghi chú in cho **ChatGPT ⇄ SolidCraft 0.58.0 qua MCP → Creality Print → SparkX i7 REF**.

## Bắt đầu một mẫu in

Sao chép [mẫu dự án](projects/_template/README.md) thành một thư mục mới trong `projects/`. Ví dụ, chạy từ thư mục gốc của repo trong PowerShell. Đổi `ke-day-cap` thành tên mẫu của bạn và dùng một tên chưa tồn tại.

```powershell
Copy-Item -LiteralPath 'projects/_template' -Destination 'projects/ke-day-cap' -Recurse
```

| Thư mục trong mỗi dự án | Nội dung |
| --- | --- |
| `01-design/` | File nguồn SolidCraft `.sc` và các file CAD mà thiết kế liên kết tới. |
| `02-export/` | Mô hình `.3mf` hoặc `.stl` xuất từ SolidCraft để nhập vào Creality Print. |
| `03-slicer/` | Dự án `.3mf` lưu từ Creality Print, gồm bố trí bàn in và thiết lập cắt lớp. |
| `04-print/` | File đã cắt lớp, ví dụ `.gcode`, xuất từ Creality Print để đưa sang máy in. |
| `README.md` | Kích thước mục tiêu, phiên bản mẫu, cấu hình in và kết quả in thử. |

## Kết nối SolidCraft qua MCP

Trong ứng dụng MCP client trên máy Windows, đăng ký server với kiểu vận chuyển **stdio**. Dùng thông số sau nếu muốn theo dõi thao tác trong cửa sổ SolidCraft đang mở.

| Thông số | Giá trị |
| --- | --- |
| Tên server | `solidcraft` |
| Chương trình | `D:\solidcraft-0.58.0-windows-x64-portable\solidcraft-cli.exe` |
| Các đối số, theo thứ tự | `mcp`, `--connect`, `127.0.0.1:7878`, `--allow-path`, `D:\working\Ca Nhan\design2print\projects` |

Mở SolidCraft với cổng điều khiển tương ứng từ PowerShell.

```powershell
& 'D:\solidcraft-0.58.0-windows-x64-portable\solidcraft.exe' --control 7878
```

Để chạy một phiên CAD riêng không cần cửa sổ, thay `--connect` và `127.0.0.1:7878` bằng `--headless`. Khi lưu hoặc xuất qua MCP, dùng đường dẫn tuyệt đối bên trong `projects/`. [Hướng dẫn MCP của SolidCraft](https://docs.solidcraft.io/guide/mcp.html)

## Từ thiết kế đến file in

1. Gửi cho ChatGPT tên thư mục dự án, kích thước mục tiêu và yêu cầu lắp ghép. Khi server SolidCraft khả dụng trong phiên chat, ChatGPT dùng MCP để dựng hoặc sửa mẫu, kiểm tra kích thước và lưu file nguồn, ví dụ `01-design/ke-day-cap-r01.sc`.
2. Xuất chi tiết cần in từ SolidCraft qua MCP sang `02-export/ke-day-cap-r01.3mf` hoặc `.stl`. Khi nhập vào Creality Print, đối chiếu kích thước theo mm với bản thiết kế, nhất là khi dùng STL.
3. Trong Creality Print, chọn preset khớp với máy SparkX i7 đang dùng và đường kính đầu phun thực tế. Ghi lại tên preset hiển thị, vật liệu và phiên bản Creality Print trong README của dự án. `REF` là tên thiết bị bạn cung cấp. Đối chiếu tên preset trong Creality Print trước khi chọn.
4. Bố trí mẫu trên bàn in, chỉnh support và thông số vật liệu, rồi lưu dự án, ví dụ `03-slicer/ke-day-cap-r01.3mf`. Giữ cùng mã `r01` cho các file thuộc cùng một phiên bản hình học. Nếu thử nhiều cấu hình cho cùng hình học, thêm hậu tố vào tên dự án cắt lớp, ví dụ `ke-day-cap-r01-petg.3mf`.
5. Chạy **Slice**, xem **Preview** để kiểm tra lớp đầu, support và đường chạy. Xuất file in vào `04-print/` với cùng tên gốc của dự án cắt lớp. Khi sửa hình học, xuất mô hình mới, cập nhật dự án Creality Print và cắt lớp lại.

Git mặc định theo dõi file thiết kế, mô hình xuất, dự án Creality Print và ghi chú. File in trong `04-print/` được giữ cục bộ vì có thể tạo lại từ dự án cắt lớp.

## Tài liệu phần mềm

- Cách lưu thiết kế và xuất mô hình. [SolidCraft Import and Export](https://docs.solidcraft.io/guide/files.html)
- Tải Creality Print và hướng dẫn cho dòng SPARKX i7. [Creality SPARKX i7 Downloads](https://www.creality.com/download/sparkx-i7)
- Xem bản cắt lớp và xuất G-code. [Creality Wiki](https://wiki.creality.com/en/sparkx/replace-sd-card)
