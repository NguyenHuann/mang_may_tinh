# ✅ Đáp án mẫu – Chương 4: Tầng Liên kết Dữ liệu

## Bài 4.1 – Phân tích khung Ethernet bằng Wireshark

**Hướng dẫn thực hiện (mẫu nộp):**

1. **Mở Wireshark** → chọn card mạng đang dùng → **Start**.
2. Mở 1 website bất kỳ (HTTP/HTTPS đều được).
3. Lọc nhanh các gói Ethernet: `eth` (hoặc bấm vào một gói bất kỳ và xem **Ethernet II** ở khung giữa).
4. Chọn 1 frame, mở rộng **Ethernet II** để ghi các trường:

**Bảng điền mẫu (ví dụ minh họa, không cố định):**

- **Destination** (MAC đích): `xx:xx:xx:xx:xx:xx`
- **Source** (MAC nguồn): `yy:yy:yy:yy:yy:yy`
- **Type (EtherType):**

  - `0x0800` = IPv4
  - `0x86DD` = IPv6
  - `0x0806` = ARP

- **Payload length:** hiển thị ở Layer trên (IP Total Length / TCP segment length…)
- **FCS:** đa số card **không** trả FCS lên hệ điều hành, nên **không thấy** trong capture là bình thường.

**Ý nghĩa:**

- MAC nguồn/đích dùng để **chuyển frame trong LAN**.
- EtherType xác định **giao thức tầng trên** (IP/ARP/IPv6…).

---

## Bài 4.2 – MAC Unicast/Broadcast/Multicast

**Nhận diện (mẫu câu trả lời):**

- **Unicast:** Bit I/G (LSB của octet đầu) = **0**. Ví dụ: `3c:97:0e:ab:cd:ef`
- **Broadcast:** `ff:ff:ff:ff:ff:ff` (gửi tới **mọi** thiết bị trong LAN).
- **Multicast:** Bit I/G = **1** (octet đầu lẻ). Ví dụ:

  - IPv4 multicast (MAP sang MAC): `01:00:5e:xx:xx:xx`
  - IPv6 multicast: `33:33:xx:xx:xx:xx`

**Ứng dụng:**

- **Unicast:** truyền 1–1 (hầu hết lưu lượng).
- **Broadcast:** ARP Request, DHCP Discover (trong cùng VLAN).
- **Multicast:** IPTV, OSPF/VRRP, mDNS, streaming trong LAN.

---

## Bài 4.3 – Cấu hình VLAN trên Switch Cisco (Packet Tracer/GNS3)

**Mục tiêu:**

- VLAN10: PC1, PC2
- VLAN20: PC3, PC4
- PC1 ping PC2 **OK**; PC1 ping PC3 **FAIL** (khác VLAN, không có L3 routing).

**Sơ đồ cổng (ví dụ):**

- PC1 → `Fa0/1` ; PC2 → `Fa0/2` ; PC3 → `Fa0/3` ; PC4 → `Fa0/4`

**Cấu hình (lệnh mẫu trên switch):**

```bash
enable
configure terminal

! Tạo VLAN
vlan 10
 name STAFF
vlan 20
 name GUEST
exit

! Gán cổng access vào VLAN tương ứng
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit

interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit

! (Tuỳ chọn) Kiểm tra
do show vlan brief
do show interfaces status
```

**Cấu hình IP trên PC (ví dụ):**

- **VLAN10**:

  - PC1: 192.168.10.11/24, GW (chưa cần, nếu không routing liên VLAN)
  - PC2: 192.168.10.12/24

- **VLAN20**:

  - PC3: 192.168.20.11/24
  - PC4: 192.168.20.12/24

**Kỳ vọng kiểm thử:**

- `PC1 ↔ PC2` ping **thành công**.
- `PC1 → PC3` ping **thất bại** (khác VLAN, chưa có router-on-a-stick/L3 switch).

**(Mở rộng – nếu muốn liên VLAN):**

- Trunk đến router hoặc L3 switch và tạo sub-interface:

```bash
! Trên switch (cổng Fa0/24 nối router)
interface fa0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20

! Trên router (router-on-a-stick)
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

- Đặt default gateway cho PC theo VLAN tương ứng, sau đó `PC1 → PC3` sẽ **ping OK**.

---

## Bài 4.4 – Bắt RTS/CTS (CSMA/CA) bằng Wireshark

**Hướng dẫn mẫu:**

1. Card Wi-Fi cần hỗ trợ **monitor mode** (trên Linux/Mac dễ hơn Windows).
2. Bật monitor: dùng `airmon-ng start wlan0` (Linux) hoặc chọn interface monitor trong Wireshark.
3. Bộ lọc hiển thị trong Wireshark:

   - Tất cả quản lý MAC 802.11: `wlan.fc.type == 1`
   - **RTS**: `wlan.fc.subtype == 11`
   - **CTS**: `wlan.fc.subtype == 12`

4. Kích tải (copy file, speedtest) để dễ thấy khung điều khiển.
5. **Kỳ vọng:** thấy chuỗi **RTS → CTS → DATA → ACK** chứng minh **tránh va chạm** (Collision Avoidance).

**Bài làm đạt yêu cầu** khi có ảnh chụp khung RTS/CTS kèm giải thích ý nghĩa từng khung.

---

# 🧪 Gợi ý chấm điểm (tham khảo)

| Hạng mục | Tiêu chí                                              | Điểm                                      |
| -------- | ----------------------------------------------------- | ----------------------------------------- |
| **3.1**  | Tính đúng 850 Mbps, nêu chuyển đổi bit/byte           | 1.0                                       |
| **3.2**  | Vẽ/diễn giải đúng NRZ & Manchester + so sánh ưu/nhược | 2.0                                       |
| **3.3**  | So sánh đầy đủ UTP vs Quang + khuyến nghị triển khai  | 1.5                                       |
| **3.4**  | Nhận diện chuẩn bấm, phân tích kết quả test dây       | 1.0                                       |
| **4.1**  | Ghi đúng MAC src/dst, EtherType, nhận xét FCS         | 1.5                                       |
| **4.2**  | Phân biệt Unicast/Broadcast/Multicast + ví dụ         | 1.0                                       |
| **4.3**  | Cấu hình VLAN đúng, kiểm thử ping đúng kỳ vọng        | 2.0                                       |
| **4.4**  | Bắt được RTS/CTS và giải thích chuỗi khung            | 1.0                                       |
| **Tổng** |                                                       | **11.0** (chuẩn hóa về 10.0 khi chấm)\*\* |

> _Lưu ý chấm_: Cho điểm phần trình bày rõ ràng, ảnh chụp màn hình hợp lệ, lệnh cấu hình/giải thích có logic. Có thể cộng thêm 0.5 cho phần mở rộng (router-on-a-stick, so sánh thêm Cat6/6A, Single-mode vs Multi-mode…).

---
