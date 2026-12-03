# CapCap – Robot hai chân MicroDuck (tiếng Việt)

[Cổng tài liệu Việt hóa](https://xulytiengviet.github.io/CapCap/) (cần bật GitHub Pages) | [English](README_EN.md) | [中文](README.md)

CapCap là bản Việt hóa tài liệu MicroDuck BoBoRedesign, bản phát triển lại robot hai chân MicroDuck của Pollen Robotics dựa trên học tăng cường (RL). Phần cơ khí được điều chỉnh để in 3D; hệ thống dùng servo, IMU, mạch điều khiển và firmware Rust. Phiên bản này chỉ Việt hóa tài liệu, không thay đổi chương trình điều khiển hay gói nhị phân.

## Cấu trúc và thông số

| Thư mục | Nội dung |
|---|---|
| [01-3DPrint](01-3DPrint/) | Hai bộ vỏ XL330-M288-T và HD-1910-C001 (không hoán đổi) |
| [02-PCB](02-PCB/) | IMU 6 trục, HAT Radxa ZERO 3W, Hub servo v2; dự án LCEDA Pro |
| [03-DuckCode](03-DuckCode/) | Firmware 0.15.1 · control.43 · API40, robotd, console R17 V167 (1.0.167) |
| [04-TrainCode](04-TrainCode/) | Training Studio R1.5.27, 14 nhóm động tác, 35 cấu hình nhiệm vụ |
| [05-BOM](05-BOM/) | Danh sách linh kiện và dụng cụ |
| [06-tools](06-tools/) | Công cụ Feetech, driver CH340 và tài liệu servo |

Theo README gốc, bản HD1910 đã được in/lắp; ảnh hệ thống BoBoMaker nhắm Orange Pi Zero 3W với 15 servo. HAT được mô tả cho Radxa ZERO 3W; kiểm tra sơ đồ chân, điện áp và mức logic trước khi ghép nối, không mặc định tương thích. Các thông số này chưa được kiểm chứng độc lập trong bản Việt hóa.

## Bắt đầu

1. Chọn loại servo và bộ vỏ tương ứng. Tham khảo BOM và hướng dẫn in 3D.
2. Mở PCB bằng LCEDA Pro, kiểm tra nguồn và bus; nạp IMU đúng biến thể.
3. Lắp ráp khi đã ngắt nguồn. Hiệu chuẩn ID, điểm 0, chiều quay, giới hạn từng khớp và IMU riêng cho mỗi robot.
4. Tải [ảnh hệ thống BoBoMaker R18](https://pan.baidu.com/s/1wVs9DvYbNtQNYwfujdzZhg?pwd=8arm) (mã 8arm). Giải nén XZ, ghi IMG bằng Win32 Disk Imager lên thẻ TF có ít nhất 29,1 GB dung lượng thực. Sao lưu dữ liệu trước khi ghi.
5. Khi chưa lưu Wi-Fi, theo tài liệu gốc robot phát hotspot Microduck / 12345678 tại http://10.42.0.1:8088. Đổi thông tin mặc định khi có thể, không mở dịch vụ điều khiển ra Internet.
6. Giải nén [console](03-DuckCode/microduck-hd1910/firmware/Microduck-BoBoMaker-Console.zip), chạy start.cmd (Windows) hoặc bash start.command; mở http://127.0.0.1:8090 trên máy chạy console, kết nối user@robot-ip. Dùng giá đỡ và kiểm tra dừng an toàn trước khi thử HOME → hold → walk.
7. Tùy chọn: giải nén [Training Studio](04-TrainCode/Microduck-Training-Studio.zip), chạy start-training.cmd hoặc bash start-training.command; mở http://127.0.0.1:8092. Giao diện cần Python 3.10+; huấn luyện cần GPU NVIDIA và Linux/WSL2 hoặc máy chủ SSH.

R18 là tên gói cài đặt bo mạch, không phải phiên bản mới của console. Tính năng BoBo cloud voice phụ thuộc dịch vụ đám mây. GitHub Pages chỉ hiển thị tài liệu, không chạy firmware hoặc điều khiển robot.

## Tài liệu chuyên sâu

- [Firmware (EN)](03-DuckCode/microduck-hd1910/README.en.md)
- [Training Studio (EN)](04-TrainCode/training-console/README.en.md)
- [README gốc tiếng Anh](README_EN.md)

## Ghi công và giấy phép

Kế thừa [Pollen Robotics/MicroDuck](https://github.com/pollen-robotics/microduck), [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy), [fanhao375/microduck-replica](https://github.com/fanhao375/microduck-replica), [BoBoMaker/MicroDuck-BoBoRedesign](https://github.com/AiBoBoMaker/MicroDuck-BoBoRedesign). Tham khảo [microduck_rl](https://github.com/pollen-robotics/microduck_rl).

Kho không có LICENSE chung ở gốc. Các thành phần giữ giấy phép gốc: Apache-2.0, giấy phép riêng phi thương mại của tác giả và giấy phép mô hình 3D theo nguồn. Xem [LICENSES](03-DuckCode/microduck-hd1910/LICENSES/) và điều khoản upstream. Bản Việt hóa không cấp lại giấy phép cho các thành phần này.

Đây không phải bản phát hành chính thức của Pollen Robotics. Trang tiếng Việt được bổ sung ngày 03/12/2026.
