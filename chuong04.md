Rõ rồi 👍. Mình sẽ soạn chi tiết **Chương 4 – Tầng Liên kết dữ liệu (Data Link Layer)** như một phần giáo trình, gồm lý thuyết, ví dụ, sơ đồ minh họa (bạn có thể chèn hình vào khi biên soạn), và phần tóm tắt cuối chương.

---

# **Chương 4. Tầng Liên kết dữ liệu (Data Link Layer)**

---

## 4.1. Chức năng của tầng liên kết dữ liệu

- Nằm **ngay trên tầng Vật lý** trong mô hình OSI.
- Chức năng chính:

  - **Đóng gói dữ liệu** từ tầng Mạng thành **khung (frame)** để truyền qua đường truyền vật lý.
  - **Địa chỉ hóa vật lý** bằng địa chỉ MAC.
  - **Phát hiện và sửa lỗi đơn giản** (sử dụng CRC – Cyclic Redundancy Check).
  - **Điều khiển truy cập môi trường truyền** khi nhiều thiết bị dùng chung.
  - Tách biệt các luồng dữ liệu khác nhau trên cùng một đường truyền.

👉 **Ví dụ:** Khi máy A gửi dữ liệu đến máy B trong LAN, tầng Liên kết dữ liệu sẽ gắn **địa chỉ MAC** của A và B vào gói tin trước khi truyền.

---

## 4.2. Khung (Frame) và địa chỉ MAC

### a) **Khung (Frame)**

- Là đơn vị dữ liệu của tầng Liên kết dữ liệu.
- Cấu trúc chung gồm:

  1. **Preamble** – chuỗi đồng bộ.
  2. **Địa chỉ đích (Destination MAC)**.
  3. **Địa chỉ nguồn (Source MAC)**.
  4. **Loại/EtherType** – xác định giao thức tầng trên (IPv4, IPv6…).
  5. **Payload** – dữ liệu từ tầng Mạng.
  6. **FCS (Frame Check Sequence)** – dùng CRC để phát hiện lỗi.

👉 (Hình minh họa: cấu trúc khung Ethernet)

### b) **Địa chỉ MAC (Media Access Control)**

- Là **địa chỉ vật lý duy nhất** của mỗi card mạng (NIC).
- Dài **48 bit (6 byte)**, thường viết dạng: `00:1A:2B:3C:4D:5E`.
- Được nhà sản xuất “ghi cứng” vào thiết bị.
- MAC dùng trong LAN để định danh thiết bị.

---

## 4.3. Điều khiển truy cập môi trường

Khi nhiều thiết bị cùng chia sẻ đường truyền, cần cơ chế để tránh xung đột.

### a) **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)**

- Dùng trong Ethernet truyền thống (cáp đồng trục).
- Nguyên tắc:

  1. Máy **nghe đường truyền** trước khi gửi (Carrier Sense).
  2. Nhiều máy có thể cùng “nghe” (Multiple Access).
  3. Nếu xảy ra **va chạm (collision)**, máy phát hiện và **ngừng gửi**, sau đó gửi lại sau một khoảng thời gian ngẫu nhiên.

👉 Hiện nay ít dùng vì Ethernet hiện đại chạy qua **Switch**, tránh va chạm.

### b) **CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)**

- Dùng trong mạng **Wi-Fi**.
- Nguyên tắc:

  - Trước khi gửi, thiết bị phát tín hiệu yêu cầu (RTS – Request To Send).
  - Điểm truy cập (AP) trả lời bằng CTS (Clear To Send).
  - Sau khi nhận CTS, thiết bị mới gửi dữ liệu, tránh va chạm.

👉 (Hình minh họa: so sánh CSMA/CD và CSMA/CA)

---

## 4.4. Giao thức Ethernet và Wi-Fi

### a) **Ethernet**

- Chuẩn phổ biến nhất trong LAN có dây.
- Ban đầu dùng **cáp đồng trục** và CSMA/CD.
- Hiện nay chủ yếu dùng **cáp xoắn đôi (UTP/STP)** và **Switch**, tốc độ từ 10 Mbps đến 100 Gbps.
- Chuẩn: IEEE 802.3.

### b) **Wi-Fi**

- Chuẩn mạng không dây IEEE 802.11.
- Sử dụng cơ chế CSMA/CA để tránh xung đột.
- Các chuẩn phổ biến:

  - 802.11b (11 Mbps),
  - 802.11g (54 Mbps),
  - 802.11n (600 Mbps),
  - 802.11ac (1 Gbps+),
  - 802.11ax (Wi-Fi 6 – tốc độ nhiều Gbps).

👉 **So sánh nhanh:**

- Ethernet: tốc độ cao, ổn định, ít nhiễu → dùng trong văn phòng, trung tâm dữ liệu.
- Wi-Fi: linh hoạt, tiện lợi, nhưng dễ nhiễu → dùng cho thiết bị di động, gia đình.

---

## 4.5. Thiết bị lớp 2: Switch và Bridge

- **Bridge (cầu nối):**

  - Kết nối 2 mạng LAN nhỏ thành một mạng lớn.
  - Hoạt động ở **tầng Liên kết dữ liệu** (sử dụng MAC).
  - Ít dùng ngày nay, dần thay thế bằng Switch.

- **Switch:**

  - Là thiết bị trung tâm của LAN.
  - Dùng **bảng MAC** để chuyển frame đến đúng cổng chứa thiết bị đích.
  - Giúp **giảm va chạm** so với hub.
  - Hỗ trợ VLAN (Virtual LAN) để phân chia mạng logic.

👉 (Hình minh họa: mạng LAN dùng Switch, mỗi máy kết nối đến switch thay vì tất cả nối chung như hub)

---

## 🎯 Tóm tắt cuối chương

- Tầng Liên kết dữ liệu đảm bảo **truyền dữ liệu tin cậy** qua liên kết vật lý.
- **Khung (frame)** là đơn vị dữ liệu, sử dụng **địa chỉ MAC** để định danh thiết bị.
- Cơ chế điều khiển truy cập môi trường: **CSMA/CD** (Ethernet cũ), **CSMA/CA** (Wi-Fi).
- Giao thức tiêu biểu: **Ethernet (IEEE 802.3)** và **Wi-Fi (IEEE 802.11)**.
- Thiết bị lớp 2: **Switch** (phổ biến), **Bridge** (ít dùng).

---

## 🎓 **Bài tập thực hành Chương 4 – Tầng Liên kết Dữ liệu**

### **Bài tập 4.1: Phân tích khung Ethernet bằng Wireshark**

1. Cài đặt **Wireshark** trên máy tính.
2. Bắt gói tin khi truy cập một trang web.
3. Chọn một gói **Ethernet II**, ghi lại:

   - Địa chỉ MAC nguồn.
   - Địa chỉ MAC đích.
   - EtherType.
   - Payload.
     👉 Sinh viên nộp ảnh chụp màn hình và phân tích ý nghĩa từng trường.

---

### **Bài tập 4.2: Phân biệt MAC Unicast, Broadcast và Multicast**

- Hãy quan sát địa chỉ MAC trong Wireshark và xác định:

  1. Địa chỉ Unicast (gửi 1-1).
  2. Địa chỉ Broadcast (FF\:FF\:FF\:FF\:FF\:FF).
  3. Địa chỉ Multicast (ví dụ: 01:00:5E\:xx\:xx\:xx trong IPv4).
     👉 Nêu ứng dụng thực tế của từng loại.

---

### **Bài tập 4.3: Cấu hình VLAN trên Switch Cisco (Packet Tracer/GNS3)**

1. Mở **Cisco Packet Tracer**.
2. Tạo một Switch, kết nối 4 PC.
3. Cấu hình VLAN:

   - VLAN10: PC1, PC2.
   - VLAN20: PC3, PC4.

4. Kiểm tra kết nối:

   - PC1 ping PC2 thành công.
   - PC1 ping PC3 thất bại.
     👉 Ghi lại lệnh cấu hình và kết quả kiểm thử.

---

### **Bài tập 4.4: Thử nghiệm CSMA/CA trong Wi-Fi**

- Sử dụng Wireshark để bắt gói **RTS/CTS** khi hai máy tính cùng kết nối Wi-Fi.
- Xác định cơ chế tránh va chạm.

---

[Đáp án](./dap_an/chuong04.md)
