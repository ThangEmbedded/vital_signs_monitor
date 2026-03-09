# Vital Signs Monitoring System

## 1. Giới thiệu

Hệ thống **Vital Signs Monitoring System** được thiết kế để thu thập và theo dõi các chỉ số sinh tồn của con người theo thời gian thực.  
Thiết bị đo các chỉ số sinh lý cơ bản của bệnh nhân và truyền dữ liệu lên **server/cloud** để phục vụ việc theo dõi, phân tích và cảnh báo.

**Ứng dụng:**
- Theo dõi sức khỏe tại nhà
- Theo dõi bệnh nhân từ xa (Remote Patient Monitoring)
- Hệ thống hỗ trợ bệnh viện
- Ứng dụng chăm sóc người già

---

## 2. Mục tiêu hệ thống

Hệ thống cần đáp ứng các mục tiêu sau:
- Đo **5 chỉ số sinh tồn cơ bản**
- Truyền dữ liệu lên **server/cloud**
- Hỗ trợ **2 mô hình kết nối mạng**:
  - Thông qua **Gateway**
  - **Thiết bị kết nối trực tiếp internet**
- Thiết bị hoạt động **tiết kiệm năng lượng**
- Hỗ trợ **cập nhật firmware từ xa (OTA)**

---

## 3. Các chỉ số sinh tồn cần đo

| Chỉ số            | Ý nghĩa                    |
|-------------------|---------------------------|
| Heart Rate        | Nhịp tim                   |
| SpO2              | Nồng độ oxy trong máu      |
| Body Temperature  | Nhiệt độ cơ thể            |
| Blood Pressure    | Huyết áp                   |
| Respiratory Rate  | Nhịp thở                   |

---

## 4. Kiến trúc tổng thể hệ thống

Hệ thống gồm 3 thành phần chính:
1. **Thiết bị đo sinh tồn (Vital Device)**
2. **Gateway (tùy chọn)**
3. **Cloud Server**

```text
+---------------------+
|     Vital Device    |
|                     |
|     Sensors         |
|     MCU             |
|     Communication   |
+----------+----------+
           |
           | BLE / WiFi / Cellular
           v
+---------------------+
|   Gateway (Optional)|
|                     |
| BLE/Zigbee/Thread   |
| WiFi/Ethernet/LTE   |
+----------+----------+
           |
           v
+---------------------+
|     Cloud Server    |
|                     |
|   MQTT Broker       |
|   Database          |
|   Data Processing   |
|   Dashboard/Mobile  |
+---------------------+
```

---

## 5. Kiến trúc thiết bị (Vital Device)

Thiết bị có nhiệm vụ:
- Đo các chỉ số sinh tồn
- Xử lý dữ liệu
- Truyền dữ liệu lên server

### Block Diagram

```text
+----------------------+
|   Vital Sensors      |
|                      |
| HR / SpO2 Sensor     |
| Temperature Sensor   |
| Pressure Sensor      |
+----------+-----------+
           |
           | I2C / SPI
           |
     +-----v-----+
     | MCU / SoC |
     |           |
     | Signal    |
     | Proc      |
     | Vital Algo|
     +-----+-----+
           |
   +-------+-------+
   |               |
+--v--+         +--v--+
| BLE |         | WiFi|
+-----+         +-----+
           |
      +----v----+
      | Battery |
      +---------+
```

---

## 6. Các phương thức kết nối

### 6.1 Kết nối qua Gateway

Trong mô hình này, thiết bị không kết nối trực tiếp internet mà truyền dữ liệu tới gateway.

**Device → Gateway → Cloud**

#### Công nghệ sử dụng

| Link               | Technology              |
|--------------------|------------------------|
| Device → Gateway   | BLE / Zigbee / Thread  |
| Gateway → Internet | WiFi / Ethernet / LTE  |

#### Ưu điểm
- Tiết kiệm năng lượng thiết bị
- Phù hợp hệ thống nhiều thiết bị
- Giảm chi phí module mạng

#### Nhược điểm
- Cần gateway

---

### 6.2 Kết nối trực tiếp Internet

Thiết bị gửi dữ liệu trực tiếp lên server.

**Device → Internet → Cloud**

#### Công nghệ

| Technology        | Use case           |
|-------------------|-------------------|
| WiFi              | Sử dụng trong nhà |
| LTE-M / NB-IoT    | Giám sát từ xa    |
| 4G                | Thiết bị di động  |

---

## 7. Giao thức truyền dữ liệu

Thiết bị có thể sử dụng các giao thức:

### MQTT
Giao thức phổ biến trong IoT.

**Topic:**
```
vital/device/<device_id>/data
```

**Payload:**
```json
{
  "heart_rate": 72,
  "spo2": 98,
  "temperature": 36.5,
  "respiration_rate": 16,
  "blood_pressure": "120/80",
  "timestamp": 1710000000
}
```

### HTTP REST API
**POST** `/api/v1/vital-data`

---

## 8. Firmware Architecture

Firmware của thiết bị được chia thành các layer:

```text
Application Layer
   |
   |-- Vital Measurement
   |-- Data Processing
   |-- Communication Manager
   |-- Device Management
   |
Middleware
   |
   |-- Sensor Drivers
   |-- Communication Stack
   |
RTOS
   |
Hardware Abstraction Layer
```

---

## 9. Power Management

Thiết bị cần tối ưu tiêu thụ năng lượng để kéo dài thời gian sử dụng pin.

**Các chế độ năng lượng:**

| Mode        | Description             |
|-------------|------------------------|
| Active      | Đo và gửi dữ liệu       |
| Sleep       | Chờ chu kỳ đo          |
| Deep Sleep  | Tiết kiệm năng lượng   |

**Nguồn điện:**
- Pin Li-ion / LiPo
- Dung lượng 500–2000 mAh

---

## 10. Bảo mật hệ thống

Các cơ chế bảo mật cần triển khai:

**Device Security**
- Secure Boot
- Firmware signing

**Communication Security**
- TLS encryption
- MQTT over TLS

**Device Identity**
- Device certificate
- Secure provisioning

---

## 11. OTA Firmware Update

Thiết bị cần hỗ trợ cập nhật firmware từ xa.

**Yêu cầu:**
- OTA qua WiFi / Gateway
- Hỗ trợ rollback khi update lỗi

---

## 12. Backend System

Hệ thống server xử lý dữ liệu từ thiết bị.

```text
Device
   |
MQTT Broker
   |
Data Processor
   |
Database
   |
Dashboard / Mobile App
```

**Chức năng:**
- Lưu trữ dữ liệu
- Hiển thị dashboard
- Phát hiện cảnh báo
- Quản lý thiết bị

---

## 13. Lộ trình phát triển

**Phase 1 – Prototype**
- Đo HR + SpO2
- BLE communication
- Mobile demo

**Phase 2 – Hardware Prototype**
- Tích hợp đủ sensor
- Thiết kế PCB
- Power optimization

**Phase 3 – Cloud Integration**
- MQTT server
- Database
- Dashboard

**Phase 4 – Productization**
- OTA
- Security
- Certification

---

## 14. Rủi ro kỹ thuật

| Risk                  | Solution                        |
|-----------------------|---------------------------------|
| Nhiễu tín hiệu PPG    | Filtering + signal processing   |
| Pin không đủ lâu      | Tối ưu power                    |
| Mất kết nối mạng      | Buffer + retry                  |
| Độ chính xác sensor   | Calibration                     |

---

Nếu bạn muốn, tôi có thể **nâng cấp file này thành bản chuẩn cho dự án thật** (thường dùng trong embedded project), bao gồm thêm:
- **System Requirement Specification (SRS)**
- **Hardware Architecture chi tiết**
- **Firmware module architecture**
- **Gateway architecture**
- **BOM sensor cho thiết bị y tế**

→ Cái này sẽ thành **document 20–30 trang chuẩn R&D / startup hardware**.