# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Time-to-First-Value (TTFV) | ≤ 14 ngày | 15–30 ngày | > 30 ngày | NGÀNH: Bộ chỉ số B2B (deck Day 27) · kiểm tra 14/12/2026 | Khách B2B không thấy biên bản họp thật đầu tiên trong 30 ngày sẽ mất động lực triển khai và kéo tỷ lệ dùng ghế xuống thấp. |
| L2 | Tỷ lệ ghế kích hoạt tuần đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Chưa có benchmark riêng cho app biên bản họp B2B tuần đầu sau go-live nên cần đo 2 chu kỳ khách mới để lập mốc thực tế. |
| L3 | Chi phí AI mỗi ghế đang dùng / tháng | ≤ 30.000đ | 30.001–42.000đ | > 42.000đ | TỰ TÍNH: xem phép tính L3 | Vượt 42.000đ/ghế làm lãi gộp giảm dưới 65% và đẩy thời gian hoàn vốn vượt 15 tháng theo kinh tế đơn vị Khối 1. |
| O1 | Tỷ lệ ghế dùng đều hằng tuần | ≥ 60% | 40%–59,9% | < 40% | NGÀNH: Bộ chỉ số B2B / ICONIQ (deck Day 27) · kiểm tra 14/12/2026 | Dưới 40% ghế dùng đều nghĩa là phần lớn ghế bị bỏ không (shelfware), doanh nghiệp sẽ cắt ghế hoặc không gia hạn hợp đồng năm. |
| O2 | Công triển khai mỗi khách mới (giờ kỹ sư) | ≤ 16 giờ | 17–24 giờ | > 24 giờ | TỰ TÍNH: xem phép tính O2 | Với CAC 35 triệu và lãi gộp 3,6 triệu/tháng, vượt 24 giờ (12 triệu) khiến thời gian hoàn vốn vượt 13,1 tháng, không đạt mục tiêu ≤ 12 tháng. |
| O3 | Độ dài chu kỳ bán trung bình | ≤ 12 tuần | 13–16 tuần | > 16 tuần | TỰ TÍNH: xem phép tính O3 | Với runway 9 tháng (~39 tuần), chu kỳ bán vượt 16 tuần khiến công ty không kịp xoay đủ vòng chốt đơn để nuôi dòng tiền. |
| G1 | Thời gian hoàn vốn (CAC + triển khai) | ≤ 12 tháng | 12,1–14 tháng | > 14 tháng | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty ở Khối 1 là hoàn vốn ≤ 12 tháng; vượt 14 tháng làm mỗi khách mới rút cạn runway 9 tháng trước khi kịp hoàn vốn. |
| G2 | Lãi gộp sản phẩm (Gross Margin) | ≥ 75% | 65%–74,9% | < 65% | TỰ TÍNH: xem phép tính G2 | Mức cơ sở Khối 1 là 75%; tụt dưới 65% tương ứng chi phí AI vượt 42.000đ/ghế và phá vỡ mục tiêu hoàn vốn. |

## Phép tính TỰ TÍNH

### L3

- Giá ghế theo Khối 1 = `120.000đ/ghế/tháng`; chi phí AI cơ sở = `30.000đ/ghế/tháng` (25% doanh thu).
- Lãi gộp cơ sở mỗi ghế = `120.000 − 30.000 = 90.000đ/ghế/tháng`; với 40 ghế = `40 × 90.000 = 3.600.000đ/tháng`.
- Nếu chi phí AI tăng lên `42.000đ/ghế/tháng` (35% doanh thu): lãi gộp mỗi ghế = `120.000 − 42.000 = 78.000đ/ghế/tháng`.
- Lãi gộp 40 ghế khi đó = `40 × 78.000 = 3.120.000đ/tháng`.
- Thời gian hoàn vốn = `(35.000.000 + 12.000.000) ÷ 3.120.000 = 47.000.000 ÷ 3.120.000 ≈ 15,06 tháng` (> 14 tháng, chạm mức đỏ G1).
- Chốt ngưỡng L3: Xanh `≤ 30.000đ`, Vàng `30.001–42.000đ`, Đỏ `> 42.000đ`.

### O2

- Theo Khối 1: công triển khai 24 giờ kỹ sư = `12.000.000đ` → đơn giá kỹ sư = `12.000.000 ÷ 24 = 500.000đ/giờ`.
- Lãi gộp tối đa mỗi khách (40 ghế) = `40 × (120.000 − 30.000) = 3.600.000đ/tháng`.
- Để đạt mục tiêu hoàn vốn ≤ 12 tháng, tổng (CAC + triển khai) tối đa = `3.600.000 × 12 = 43.200.000đ`.
- Với CAC = `35.000.000đ`, chi phí triển khai tối đa = `43.200.000 − 35.000.000 = 8.200.000đ`.
- Số giờ kỹ sư tối đa để đạt Xanh = `8.200.000 ÷ 500.000 = 16,4 giờ` → chốt Xanh `≤ 16 giờ`.
- Ở mức 24 giờ (12 triệu), payback = `47.000.000 ÷ 3.600.000 ≈ 13,06 tháng`; vượt 24 giờ làm payback tiếp tục rời xa mục tiêu 12 tháng → chốt Đỏ `> 24 giờ`.

### O3

- Runway theo Khối 1 = `9 tháng × 4,33 tuần ≈ 39 tuần`.
- Để kịp hoàn thành ít nhất 3 vòng bán hàng trước khi hết runway: `39 ÷ 3 = 13 tuần`, trừ 1 tuần biên an toàn → chốt Xanh `≤ 12 tuần`.
- Nếu chu kỳ bán vượt `16 tuần` (~3,7 tháng), số vòng chốt đơn tối đa trong 9 tháng runway = `39 ÷ 16 ≈ 2,4 vòng`, không đủ tạo dòng tiền kịp trước khi cạn quỹ → chốt Đỏ `> 16 tuần`.

### G1

- Tổng chi phí thu hút và triển khai theo Khối 1 = `35.000.000 + 12.000.000 = 47.000.000đ/khách`.
- Lãi gộp tháng mỗi khách (40 ghế, chi phí AI 30.000đ/ghế) = `40 × (120.000 − 30.000) = 3.600.000đ/tháng`.
- Payback hiện tại theo Khối 1 = `47.000.000 ÷ 3.600.000 ≈ 13,06 tháng`.
- Mục tiêu Khối 1 là `≤ 12 tháng` → chốt Xanh `≤ 12 tháng`, Vàng `12,1–14 tháng`, Đỏ `> 14 tháng`.

### G2

- Doanh thu tháng mỗi khách (40 ghế) = `40 × 120.000 = 4.800.000đ`.
- Chi phí AI cơ sở = `40 × 30.000 = 1.200.000đ` → Lãi gộp cơ sở = `(4.800.000 − 1.200.000) ÷ 4.800.000 = 75%` → chốt Xanh `≥ 75%`.
- Khi chi phí AI chạm ngưỡng đỏ `42.000đ/ghế`: Lãi gộp = `(120.000 − 42.000) ÷ 120.000 = 78.000 ÷ 120.000 = 65%` → chốt Đỏ `< 65%`.
