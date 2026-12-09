# MeshAuto 1.34.5 — Firmware NR3053

Bản firmware **ImmortalWrt 25.12.2 tích hợp MeshAuto 1.34.5**, dành riêng cho router **Viettel NR3053**.

> [!CAUTION]
> **Khuyến nghị nạp qua trang cứu hộ U-Boot gốc của Viettel NR3053 bằng file `factory.bin`.** Chỉ áp dụng cho đúng model NR3053 và U-Boot gốc tương thích. Không nạp file này qua LuCI hoặc `sysupgrade`. Nạp sai model, sai loại file, mất điện hoặc gián đoạn trong khi ghi có thể làm router brick (không khởi động/không truy cập được), cần cứu hộ phần cứng hoặc không thể khôi phục. Hãy sao lưu dữ liệu và tự chịu trách nhiệm về rủi ro khi nạp firmware; tác giả không chịu trách nhiệm cho hư hỏng thiết bị, mất cấu hình hoặc dữ liệu phát sinh.

## Firmware

- `firmware/NR3053-ImmortalWrt25.12.2-MeshAuto1.34.5-factory.bin`: **phương thức được khuyến nghị** — nạp qua trang cứu hộ U-Boot gốc của NR3053.
- `firmware/NR3053-ImmortalWrt25.12.2-MeshAuto1.34.5-sysupgrade.bin`: chỉ dùng để nâng cấp từ LuCI hoặc bằng `sysupgrade` khi router đã chạy OpenWrt/ImmortalWrt tương thích; không dùng trong U-Boot.
- `firmware/danh-sach-goi.manifest`: danh sách gói được tích hợp trong firmware.

Trước khi nạp, xác nhận đúng model và đúng loại U-Boot, sao lưu cấu hình, bảo đảm nguồn điện ổn định và đối chiếu SHA-256 trong [`SHA256SUMS.txt`](SHA256SUMS.txt). Xem [`HUONG-DAN.txt`](HUONG-DAN.txt) để biết các bước chi tiết.

> Không thử nạp trên model khác hoặc U-Boot đã bị thay đổi nếu chưa xác minh tương thích. Dùng sai file hoặc để gián đoạn quá trình ghi có thể khiến router không khởi động được.

