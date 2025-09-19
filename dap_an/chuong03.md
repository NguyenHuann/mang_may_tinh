# ✅ Đáp án mẫu – Chương 3: Tầng Vật lý

## Bài 3.1 – Tính băng thông & thông lượng

**Đề:** Bandwidth lý thuyết = 1 Gbps, hiệu suất = 85%. Tính **Throughput**.

**Lời giải:**

- Công thức: `Throughput = Bandwidth × Hiệu suất`
- Đổi đơn vị: 1 Gbps = **1,000 Mbps**
- Tính: `Throughput = 1,000 Mbps × 0.85 = 850 Mbps`
- **Đáp án:** \~ **850 Mbps** (≈ 106.25 MB/s nếu lấy 1 byte = 8 bit).

**Nhận xét:** Throughput thực tế thường < tốc độ danh nghĩa do overhead, nhiễu, trễ hàng đợi, CSMA/CA…

---

## Bài 3.2 – NRZ vs Manchester cho chuỗi `1011001`

**Yêu cầu:** Vẽ và so sánh.

**Quy ước tín hiệu (chuẩn, có thể chọn quy ước khác miễn nhất quán):**

- **NRZ-L**: bit 1 = mức cao; bit 0 = mức thấp; **không** buộc chuyển mức ở biên bit.
- **Manchester** (IEEE 802.3): trong **mỗi bit** có **chuyển mức giữa bit**; 0 = cao→thấp, 1 = thấp→cao (giữa chu kỳ bit).

**Mô tả dạng sóng (không bắt buộc vẽ đúng tỷ lệ, chấm theo logic):**

- **NRZ-L (1011001)**:
  1 (cao), 0 (thấp), 1 (cao), 1 (cao), 0 (thấp), 0 (thấp), 1 (cao).
  → Chỉ chuyển mức khi bit thay đổi (1↔0).
- **Manchester (1011001)**:

  - Bit 1: **thấp→cao** ở giữa bit
  - Bit 0: **cao→thấp** ở giữa bit
    → Bắt buộc có 1 lần chuyển mức **giữa** mỗi bit (đồng bộ nội tại).

**Ưu/nhược:**

- **NRZ:**

  - - Băng thông thấp, đơn giản.
  - − Dãy nhiều bit giống nhau gây khó đồng bộ (clock recovery kém), không phát hiện lỗi đồng bộ tốt.

- **Manchester:**

  - - Có đồng bộ nội tại (mỗi bit có 1 biên), chống trôi đồng hồ tốt.
  - − Cần **gấp đôi băng thông** so với NRZ cho cùng tốc độ bit.

---

## Bài 3.3 – So sánh UTP vs Cáp quang

**Đề:** UTP Cat5e = 1 Gbps @ 100 m; Quang multimode = 10 Gbps @ 2 km. Phân tích & khuyến nghị.

**Đáp án tham khảo:**

- **UTP (Cat5e/6/6A)**

  - - Giá rẻ, thi công dễ, thiết bị phổ biến.
  - − Khoảng cách ngắn (≤100 m), dễ nhiễu EMI, băng thông hữu hạn (1–10 Gbps tùy cat).
  - **Dùng khi:** mạng văn phòng, tòa nhà nhỏ–vừa, kết nối máy–switch trong phòng/ tầng.

- **Quang (MM/SM)**

  - - Băng thông **rất cao**, khoảng cách **rất xa**, **ít nhiễu**.
  - − Giá cao hơn, yêu cầu kỹ năng thi công (hàn, connector), thiết bị quang (SFP/GBIC).
  - **Dùng khi:** trục **backbone** giữa tủ MDF/IDF, liên tòa nhà, campus, DC, đường dài.

- **Kết luận:** Văn phòng 1 tầng → **UTP**; trục giữa tầng/tòa nhà/campus → **Quang**.

---

## Bài 3.4 – Quan sát test dây

**Đáp án:**

- **T568A**: Pinout (1→8): G/W, G, O/W, Bl, Bl/W, O, Br/W, Br.
- **T568B**: Pinout (1→8): O/W, O, G/W, Bl, Bl/W, G, Br/W, Br.
- **Cáp thẳng (straight-through):** 2 đầu **cùng chuẩn** (A–A hoặc B–B).
- **Cáp chéo (cũ):** 1 đầu A, 1 đầu B (giờ đa số thiết bị hỗ trợ auto MDI/MDIX).
- Ghi nhận chiều dài đo, pair map phải **PASS**; nếu **OPEN/SHORT/SPLIT** → lỗi đấu dây/đứt.

---
