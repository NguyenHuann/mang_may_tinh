# **Chương 3. Tầng Vật lý (Physical Layer)**

---

## 3.1. Chức năng của tầng vật lý

- Tầng Vật lý là **tầng thấp nhất** trong mô hình OSI.
- Chức năng chính:

  - **Truyền các bit (0, 1)** dưới dạng tín hiệu điện, ánh sáng, hoặc sóng vô tuyến qua môi trường truyền dẫn.
  - Xác định các đặc tính **cơ học, điện học, thủ tục** của kết nối vật lý.
  - Quy định loại đầu nối, cáp, điện áp, tần số, khoảng cách.

👉 **Ví dụ:** Khi bạn gửi một file qua mạng LAN, tầng vật lý sẽ quyết định cách mà các bit dữ liệu biến thành **tín hiệu điện chạy trên dây cáp**.

---

## 3.2. Các loại tín hiệu: Tương tự và Số

- **Tín hiệu tương tự (Analog Signal):**

  - Biểu diễn dữ liệu bằng **dạng sóng liên tục** (hình sin).
  - Thường dùng trong **truyền thanh, truyền hình**.
  - Nhược điểm: dễ bị nhiễu, khó tái tạo chính xác.

- **Tín hiệu số (Digital Signal):**

  - Biểu diễn dữ liệu bằng **xung vuông** (0 và 1).
  - Được dùng trong máy tính và mạng hiện đại.
  - Ưu điểm: ít nhiễu, dễ xử lý, dễ nén và mã hóa.

👉 (Hình minh họa: so sánh sóng analog hình sin và tín hiệu digital dạng xung vuông)

---

## 3.3. Băng thông và tốc độ truyền

- **Băng thông (Bandwidth):**

  - Khả năng kênh truyền dẫn được bao nhiêu dữ liệu trong 1 giây.
  - Đơn vị: Hz (với tín hiệu analog) hoặc bps (bits per second, với tín hiệu số).
  - Băng thông càng lớn → dữ liệu truyền càng nhanh.

- **Tốc độ truyền (Data Rate / Throughput):**

  - Lượng dữ liệu thực sự truyền được qua kênh trong một khoảng thời gian.
  - Đơn vị: bps, Kbps, Mbps, Gbps.

👉 **Ví dụ:**

- Một đường truyền cáp quang có băng thông 1 Gbps.
- Nhưng do nhiễu và tắc nghẽn, tốc độ thực tế chỉ đạt 800 Mbps.

---

## 3.4. Các phương tiện truyền dẫn

Tầng vật lý sử dụng nhiều loại môi trường để truyền tín hiệu:

### a) **Cáp đồng xoắn (Twisted Pair Cable)**

- Hai dây đồng xoắn lại để giảm nhiễu.
- Phổ biến: **UTP (Unshielded Twisted Pair)**, **STP (Shielded Twisted Pair)**.
- Ứng dụng: Ethernet, điện thoại.
- Tốc độ: từ 10 Mbps đến 10 Gbps (CAT5e, CAT6, CAT7).

### b) **Cáp đồng trục (Coaxial Cable)**

- Lõi đồng + lớp cách điện + lớp kim loại chắn nhiễu.
- Ít dùng trong LAN hiện nay, chủ yếu trong truyền hình cáp.

### c) **Cáp quang (Fiber Optic Cable)**

- Truyền tín hiệu bằng **ánh sáng** thay vì điện.
- Ưu điểm: tốc độ rất cao, khoảng cách xa, chống nhiễu tốt.
- Nhược điểm: chi phí cao, khó lắp đặt.
- Tốc độ: hàng trăm Gbps – Tbps.

### d) **Sóng vô tuyến (Wireless Transmission)**

- Không dây: Wi-Fi, Bluetooth, 4G/5G.
- Tín hiệu truyền bằng sóng radio, vi ba, hồng ngoại.
- Ưu điểm: tiện lợi, linh hoạt.
- Nhược điểm: dễ bị nhiễu, khoảng cách hạn chế.

👉 (Hình minh họa: so sánh cáp xoắn đôi, cáp đồng trục, cáp quang, sóng không dây)

---

## 3.5. Mã hóa và điều chế tín hiệu

- Để truyền dữ liệu số (0,1) qua môi trường, cần **biến đổi** thành tín hiệu phù hợp.

### a) **Mã hóa đường truyền (Line Coding)**

- Biến bit thành dạng tín hiệu điện/ánh sáng.
- Các kỹ thuật:

  - NRZ (Non-Return-to-Zero).
  - Manchester (0 = tín hiệu cao → thấp, 1 = thấp → cao).
  - NRZI (Non-Return-to-Zero Inverted).

👉 (Hình minh họa: tín hiệu Manchester so với NRZ)

### b) **Điều chế tín hiệu (Modulation)**

- Dùng trong truyền thông không dây.
- Dữ liệu số điều chế lên sóng mang analog.
- Các kỹ thuật:

  - ASK (Amplitude Shift Keying – thay đổi biên độ).
  - FSK (Frequency Shift Keying – thay đổi tần số).
  - PSK (Phase Shift Keying – thay đổi pha).
  - QAM (Quadrature Amplitude Modulation – kết hợp biên độ + pha).

👉 **Ví dụ:** Wi-Fi và 4G/5G thường dùng QAM để tăng tốc độ truyền.

---

## 🎯 Tóm tắt cuối chương

- Tầng vật lý chịu trách nhiệm **chuyển bit thành tín hiệu và truyền đi**.
- Có 2 loại tín hiệu: **Analog** và **Digital**.
- **Băng thông** quyết định khả năng truyền dữ liệu, tốc độ thực tế còn phụ thuộc môi trường.
- Phương tiện truyền dẫn gồm: **cáp xoắn đôi, cáp đồng trục, cáp quang, sóng không dây**.
- Dữ liệu số cần được **mã hóa và điều chế** để có thể truyền trên kênh vật lý.

---
