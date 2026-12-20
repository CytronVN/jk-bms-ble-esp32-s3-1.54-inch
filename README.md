# JK BMS BLE — ESP32-S3-LCD-1.54

Màn hình giám sát **JK-BMS qua Bluetooth** trên board Waveshare **ESP32-S3-LCD-1.54** (ST7789 240×240, không cảm ứng).

## Mục tiêu

1. **Giao diện trên thiết bị** — hiển thị SoC, điện áp, dòng, công suất, cell và nhiệt độ ngay trên LCD  
2. **Home Assistant** — ESPHome `api` đã bật, sẵn sàng thêm vào Home Assistant

Giao thức BMS: [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) (`jk_bms_ble`).

## Phần cứng

| Chức năng | Chân |
|-----------|------|
| LCD SPI | CLK38 MOSI39 CS21 DC45 RST40 BL46 |
| PLUS (trang sau) | GPIO4 |
| MINUS (trang trước) | GPIO0 |
| BAT_EN | GPIO2 |
| MCU | ESP32-S3R8, flash 16MB, PSRAM octal |

Kết nối BMS bằng BLE, không cần UART.

## Các trang giao diện (PLUS / MINUS)

| # | Trang | Nội dung |
|---|-------|----------|
| 1 | **Status** | Khung 2 cột: SoC + thanh pin / V / W / A; bên dưới là Delta Cell, Temp, Bal. Cur, BMS |
| 2 | **Cells** | Lưới C1…C16; cell cao nhất màu đỏ, thấp nhất màu xanh; header dV |
| 3 | **Temps** | T1 / T2 / MOS, dòng cân bằng, cảnh báo |
| 4 | **Info** | Model, phiên bản, số chu kỳ, dung lượng, WiFi |

## Cài đặt

Sao chép file secrets rồi điền thông tin thật:

```powershell
cd D:\Github\jk-bms-ble-1.54
copy secrets.yaml.example secrets.yaml
```

Sửa `secrets.yaml`:

- `wifi_ssid`, `wifi_password` — WiFi 2.4 GHz
- `ota_password`, `ap_password`
- `bms0_mac_address` — địa chỉ Bluetooth của BMS
- `api_encryption_key` — khóa API ESPHome, Home Assistant sẽ hỏi khi thêm thiết bị

### Lấy MAC của BMS bằng app JK BMS

1. Bật Bluetooth và Vị trí trên điện thoại.
2. Mở app **JK BMS**.
3. Chọn **Scan** / danh sách thiết bị.
4. Tìm BMS theo tên hoặc số serial. Địa chỉ Bluetooth hiện ngay cạnh thiết bị, dạng `AA:BB:CC:DD:EE:FF`.
5. Chép địa chỉ đó vào `bms0_mac_address` trong `secrets.yaml`.

Không ghép nối BMS trong phần Bluetooth của điện thoại. Hãy scan từ trong app JK BMS.  
Trên iPhone, app có thể hiện mã định danh thay cho MAC thật; khi đó dùng điện thoại Android hoặc app quét BLE như nRF Connect.

Đặt `protocol_version` trong YAML:

- `JK02_32S` — phần cứng ≥ 11.x (mặc định của project này)  
- `JK02_24S` — phần cứng từ 6.x đến dưới 11  
- `JK04` — phần cứng rất cũ, ≤ 3.x  

Chỉnh `cell_count` và các cảm biến `cell_voltage_N` cho đúng số cell (mặc định **16**).

## Nạp firmware bằng ESPHome trên máy tính

Cắm board bằng cáp USB có dữ liệu. Lần nạp đầu tiên cần USB; các lần sau có thể nạp OTA qua WiFi.

```powershell
cd D:\Github\jk-bms-ble-1.54
esphome run jk-bms-ble-lcd154.yaml
```

Nếu dùng bản ESPHome cài sẵn trên máy này:

```powershell
cd D:\Github\jk-bms-ble-1.54
D:\esphome\esphome.cmd run jk-bms-ble-lcd154.yaml --device COM3
```

Đổi `COM3` thành cổng COM thực tế của board.

## Thêm thiết bị bằng ESPHome trong Home Assistant

### 1. Cài ESPHome Device Builder

1. Vào **Cài đặt → Ứng dụng** (bản cũ gọi là **Add-ons**).
2. Tìm **ESPHome Device Builder**, chọn **Cài đặt**, rồi **Khởi động**.
3. Bật **Hiển thị trên thanh bên**.

### 2. Đưa cấu hình vào ESPHome

Thư mục cấu hình của add-on là `/config/esphome/`.

1. Mở ESPHome trên thanh bên Home Assistant.
2. Chọn **Tạo thiết bị** / **New device**.
3. Chọn **Nhập từ file** nếu có, hoặc tạo cấu hình trống rồi dán nội dung `jk-bms-ble-lcd154.yaml`.
4. Đặt tên thiết bị là `jk-bms-lcd154`.
5. Tạo hoặc sửa `/config/esphome/secrets.yaml` với cùng các khóa như `secrets.yaml.example`: WiFi, mật khẩu OTA/AP, và MAC BMS.
6. Lưu file YAML. Nếu dùng `!secret`, các khóa phải có trong `secrets.yaml` của thư mục ESPHome trên Home Assistant.

Có thể copy trực tiếp hai file sau vào `/config/esphome/`:

- `jk-bms-ble-lcd154.yaml`
- `secrets.yaml`

### 3. Biên dịch và nạp firmware

1. Trên thẻ thiết bị, chọn **Install**.
2. Lần đầu chọn một trong các cách:
   - **Plug into this computer** — board cắm USB vào máy đang mở trình duyệt (Chrome hoặc Edge, Home Assistant qua HTTPS)
   - **Plug into the computer running ESPHome Device Builder** — board cắm USB vào máy chủ Home Assistant
   - **Manual download** — tải file `.bin` rồi nạp bằng [ESPHome Web](https://web.esphome.io)
3. Lần biên dịch đầu thường mất vài phút; trên Raspberry Pi có thể lâu hơn.
4. Sau khi thiết bị vào WiFi, các lần cập nhật sau chọn **Wirelessly**.

### 4. Thêm thiết bị vào Home Assistant

Khi board đã vào WiFi, Home Assistant thường tự phát hiện thiết bị ESPHome.

1. Vào **Cài đặt → Thiết bị & dịch vụ**.
2. Nếu thấy thẻ ESPHome đã phát hiện, chọn **Cấu hình** rồi xác nhận.
3. Nếu không tự hiện, chọn **Thêm tích hợp**, tìm **ESPHome**, nhập host `jk-bms-lcd154.local` hoặc địa chỉ IP, cổng `6053`.
4. Khi Home Assistant hỏi encryption key, dán giá trị `api_encryption_key` trong `secrets.yaml`.

## Cấu trúc thư mục

```
jk-bms-ble-1.54/
  jk-bms-ble-lcd154.yaml   # cấu hình ESPHome
  secrets.yaml.example     # mẫu secrets, copy thành secrets.yaml
  README.md
```
