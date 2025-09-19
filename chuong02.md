# **Chương 2. Mô hình tham chiếu OSI và TCP/IP**

---

## 2.1. Giới thiệu mô hình OSI (7 tầng)

- **OSI (Open Systems Interconnection)** do ISO đưa ra năm 1984.
- Mục đích: chuẩn hóa việc thiết kế hệ thống mạng, giúp các thiết bị khác nhau **giao tiếp được với nhau**.
- OSI gồm **7 tầng**, mỗi tầng có chức năng riêng, liên kết với tầng trên và tầng dưới.

👉 (Hình minh họa: mô hình OSI dạng cột 7 tầng, từ Physical → Application)

---

## 2.2. Chức năng từng tầng trong mô hình OSI

1. **Tầng Vật lý (Physical Layer)**

   - Truyền các **bit 0, 1** trên đường truyền.
   - Định nghĩa cáp, đầu nối, tín hiệu điện, sóng vô tuyến.
   - Thiết bị: Hub, repeater, modem.

2. **Tầng Liên kết dữ liệu (Data Link Layer)**

   - Đóng gói dữ liệu thành **frame (khung)**.
   - Địa chỉ vật lý (MAC).
   - Phát hiện lỗi (CRC).
   - Thiết bị: Switch, bridge.

3. **Tầng Mạng (Network Layer)**

   - Định tuyến, chọn đường đi cho gói tin.
   - Địa chỉ logic (IP).
   - Giao thức: IPv4, IPv6, ICMP.
   - Thiết bị: Router.

4. **Tầng Giao vận (Transport Layer)**

   - Đảm bảo dữ liệu được **truyền tin cậy** từ đầu cuối này sang đầu cuối khác.
   - Giao thức: TCP (tin cậy), UDP (nhanh).
   - Chia nhỏ dữ liệu thành **segment**.

5. **Tầng Phiên (Session Layer)**

   - Quản lý các **phiên làm việc** (session) giữa hai ứng dụng.
   - Thiết lập, duy trì, kết thúc phiên giao tiếp.
   - Ví dụ: đăng nhập từ xa qua SSH.

6. **Tầng Trình diễn (Presentation Layer)**

   - Chuyển đổi **định dạng dữ liệu** giữa các hệ thống.
   - Mã hóa/giải mã, nén/giải nén.
   - Ví dụ: SSL/TLS, JPEG, MPEG.

7. **Tầng Ứng dụng (Application Layer)**

   - Giao tiếp trực tiếp với người dùng.
   - Giao thức: HTTP, FTP, SMTP, DNS.
   - Ví dụ: trình duyệt web, ứng dụng email.

👉 (Hình minh họa: bảng tóm tắt 7 tầng OSI + ví dụ giao thức/thiết bị ở mỗi tầng)

---

## 2.3. Mô hình TCP/IP (4 tầng)

- Phát triển song song với OSI, dựa trên bộ giao thức **TCP/IP** (ra đời trước OSI).
- Là mô hình thực tế, áp dụng cho **Internet**.
- Chia thành **4 tầng**:

1. **Tầng Liên kết (Network Access Layer)**

   - Kết nối phần cứng, Ethernet, Wi-Fi.

2. **Tầng Mạng (Internet Layer)**

   - Định tuyến và địa chỉ IP.
   - Giao thức: IP, ICMP, ARP.

3. **Tầng Giao vận (Transport Layer)**

   - TCP, UDP.

4. **Tầng Ứng dụng (Application Layer)**

   - HTTP, FTP, SMTP, DNS.

👉 (Hình minh họa: 4 tầng TCP/IP kèm giao thức tiêu biểu)

---

## 2.4. So sánh mô hình OSI và TCP/IP

| **Tiêu chí**               | **OSI (7 tầng)**                                 | **TCP/IP (4 tầng)**                   |
| -------------------------- | ------------------------------------------------ | ------------------------------------- |
| **Cấu trúc**               | 7 tầng (chi tiết, lý thuyết)                     | 4 tầng (thực tiễn, đơn giản)          |
| **Tính phổ biến**          | Chủ yếu dùng để giảng dạy, nghiên cứu            | Được triển khai thực tế trên Internet |
| **Nguồn gốc**              | ISO đề xuất năm 1984                             | Bộ Quốc phòng Mỹ (DARPA), từ 1970s    |
| **Tầng ứng dụng**          | 3 tầng riêng: Application, Presentation, Session | Gom thành 1 tầng Application          |
| **Tầng liên kết & vật lý** | Tách riêng 2 tầng                                | Gom thành 1 tầng Network Access       |
| **Giao thức chính**        | Đa dạng, ít áp dụng trực tiếp                    | TCP, IP, HTTP, FTP, SMTP, DNS...      |

👉 Nhận xét:

- OSI: chuẩn mực lý thuyết, chi tiết để học tập.
- TCP/IP: mô hình thực tế, dùng cho Internet.

---

## 2.5. Quá trình truyền dữ liệu qua các tầng

- Khi **máy A gửi dữ liệu cho máy B**:

  1. Ứng dụng ở tầng **Application** tạo dữ liệu.
  2. Tầng **Presentation** mã hóa/nén dữ liệu.
  3. Tầng **Session** thiết lập kết nối.
  4. Tầng **Transport** chia dữ liệu thành **segment**, gắn số thứ tự.
  5. Tầng **Network** gắn địa chỉ IP.
  6. Tầng **Data Link** gắn địa chỉ MAC, đóng gói thành **frame**.
  7. Tầng **Physical** biến thành tín hiệu điện/ánh sáng/sóng để truyền đi.

- Khi đến **máy B**: các tầng thực hiện **quá trình ngược lại** để tái tạo dữ liệu gốc cho ứng dụng.

👉 (Hình minh họa: dữ liệu được “đóng gói” đi xuống 7 tầng OSI và “mở gói” đi lên)

---

## 🎯 Tóm tắt cuối chương

- Mô hình OSI có **7 tầng**, mô hình TCP/IP có **4 tầng**.
- OSI thiên về lý thuyết, TCP/IP thiên về thực tiễn.
- Chức năng mỗi tầng giúp dữ liệu truyền **có tổ chức, dễ quản lý**.
- Hiểu quá trình đóng gói/mở gói dữ liệu là nền tảng quan trọng trong học mạng.

---
