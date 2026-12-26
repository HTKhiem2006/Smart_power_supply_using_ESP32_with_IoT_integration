# Mô tả dự án
Tính toán và thiết kế một bộ nguồn cung cấp điện áp có khả năng điều chỉnh điện áp từ 0-12V có khả năng điều khiển điện áp và theo dõi thông số trên điện thoại.

quan sát sản phẩm:

## Linh kiện sử dụng
- OLED SPI/ I2C: dùng để hiển thị thông số trên màn hình lớn
- ESP32-WROOM-32D: Vi điều khiển
- LM2596: hạ áp xuống 5V
- XL4016: hạ áp và điều chỉnh được 0-12V
- ACS712-5B: cảm biến đo dòng 5A
- MCP41010: biến trở số để ESP32 giao tiếp với XL4016 thông qua chân FB
- Các nút nhấn và công tắc để tương tác với hệ thống
- Còi bíp và LED để báo hiệu

## Những kỹ năng đã thực hiện:
 - Tra cứu datasheet linh kiện, từ đó tính toán các thông số phù hợp
 - Lập trình và kiểm thử một số chức năng quan trọng trên Proteus bằng ArduinoIDE (giai đoạn đầu)
 - Lập trình thanh ghi với ESP-IDF (giai đoạn sau)
 - Thiết kế mạch in PCB 2 lớp trên Altium
 - Thiết kế phần thư viện linh kiện 3D chưa có sẵn trên mạng bằng FreeCAD
 - Thiết kế phần vỏ 3D trên phần mềm FreeCAD
 - Viết báo cáo kĩ thuật đơn giản

## Những vấn đề gặp phải và các khắc phục
1. Khó khăn trong vấn đề mô phỏng trước khi chạy thực tế
2. Khó khăn với cơ chế chuyển đổi khả năng điều khiển
3. 







