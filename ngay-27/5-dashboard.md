# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Time-to-First-Value (TTFV) · hiện 41 ngày (trung vị 5 khách P1–P5; P6 đã 46 ngày chưa có) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Time-to-First-Value (TTFV) | 41 ngày (trung vị 18, 25, 41, 52, 67; P6 46 ngày chưa có) | ≤ 14 / 15–30 / > 30 ngày | NGÀNH | O1, G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ ghế kích hoạt tuần đầu | Chưa có số tách riêng tuần đầu sau go-live | chưa có mốc | TỰ ĐO | O1, G1 | XÁM |
| BÁO SỚM | L3 | Chi phí AI mỗi ghế đang dùng / tháng | Chưa có hoá đơn API tháng đầu (Khối 1 ước tính 30.000đ) | ≤ 30.000đ / 30.001–42.000đ / > 42.000đ | TỰ TÍNH | G2, G1 | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ ghế dùng đều hằng tuần | 44,2% (TB 6 khách: (71+64+55+38+22+15) ÷ 6; 3 khách gần nhất < 40%) | ≥ 60% / 40%–59,9% / < 40% | NGÀNH | G1 | VÀNG |
| VẬN HÀNH | O2 | Công triển khai mỗi khách mới (giờ kỹ sư) | Chưa có log giờ kỹ sư của P1–P6 (Khối 1 ước tính 24 giờ) | ≤ 16 / 17–24 / > 24 giờ | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O3 | Độ dài chu kỳ bán trung bình | Chưa có số tuần chốt của K1, K2 (Khối 1 ước tính 14 tuần) | ≤ 12 / 13–16 / > 16 tuần | TỰ TÍNH | G1 | XÁM |
| KẾT QUẢ | G1 | Thời gian hoàn vốn (CAC + triển khai) | Chưa đủ CAC và giờ triển khai thực tế của K1 (120 ghế), K2 (40 ghế) | ≤ 12 / 12,1–14 / > 14 tháng | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Lãi gộp sản phẩm (Gross Margin) | Chưa có hoá đơn chi phí AI thực tế của K1, K2 | ≥ 75% / 65%–74,9% / < 65% | TỰ TÍNH | | XÁM |

## 5 luật (⏹ = luật ngừng)

1. Luật 1 · L1 ⏹: NẾU L1 > 30 ngày TRONG 3 khách triển khai liên tiếp VÀ mỗi khách ≥ 20 ghế THÌ dừng nhận pilot mới 2 tuần để chuẩn hoá checklist kết nối tự phục vụ KHÔNG THÌ giảm giá hoặc gia hạn chạy thử miễn phí.
2. Luật 2 · O1 ⏹: NẾU O1 < 40% TRONG 2 tuần liên tiếp VÀ có ≥ 3 khách đã go-live ≥ 30 ngày THÌ dừng upsell ghế mới và đào tạo trực tiếp trưởng nhóm phòng ban có ghế bỏ không KHÔNG THÌ giảm đơn giá hoặc tặng thêm ghế miễn phí.
3. Luật 3 · L3: NẾU L3 > 42.000đ/ghế/tháng TRONG 2 tuần liên tiếp VÀ có ≥ 50 ghế dùng thật trong tuần THÌ chuyển họp > 60 phút sang mô hình rẻ hơn và bật nén âm thanh ASR KHÔNG THÌ gồng lỗ AI hoặc tăng giá giữa kỳ hợp đồng.
4. Luật 4 · O2 ⏹: NẾU O2 > 24 giờ kỹ sư/khách TRONG 2 khách hoàn tất liên tiếp THÌ đóng băng mọi yêu cầu tuỳ biến tích hợp riêng và chỉ dùng bộ kết nối chuẩn KHÔNG THÌ tuyển thêm kỹ sư để làm thủ công.
5. Luật 5 · O3: NẾU O3 > 16 tuần TRONG 2 tháng liên tiếp VÀ mỗi tháng ≥ 3 cơ hội qua demo đầu THÌ gửi bộ hồ sơ bảo mật và hợp đồng chuẩn ngay sau demo đầu tiên KHÔNG THÌ giảm giá 20%–30% để ép ký nhanh.

- GUARDRAIL: Khi rút ngắn L1 và cắt giảm O2, tỷ lệ ghế dùng đều hằng tuần (O1) không được giảm xuống dưới 50%; nếu O1 < 50% thì thay đổi triển khai không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì trong Khối 2 có 4 khách liên tiếp vượt ngưỡng đỏ L1 > 30 ngày (P3 = 41 ngày, P4 = 52 ngày, P5 = 67 ngày, P6 = 46 ngày chưa có biên bản đầu tiên).

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | Time-to-First-Value (L1) của 3 khách triển khai mới nhất | ≤ 14 ngày | Báo cáo log ngày ký CRM và ngày tạo biên bản thật đầu tiên xuất từ hệ thống sản phẩm | FIX: viết lại quy trình kết nối tự phục vụ và bỏ bước cài đặt thủ công của kỹ sư (chỉ FIX một lần) |
| Ngày 60 | Tỷ lệ ghế dùng đều hằng tuần (O1) của nhóm khách đã go-live ≥ 30 ngày | ≥ 55% | Bảng xuất sự kiện sử dụng ghế hằng tuần theo từng công ty từ kho dữ liệu sản phẩm | PIVOT: đổi gói bán từ hợp đồng toàn công ty theo số ghế sang gói theo phòng ban có tần suất họp cao |
| Ngày 90 | Số hợp đồng năm mới ký mới trong quý có công triển khai ≤ 16 giờ | ≥ 3 hợp đồng | Bản sao hợp đồng đã ký trên CRM kèm bảng chấm công giờ kỹ sư triển khai từng khách | KILL: dừng mở rộng đội bán hàng B2B enterprise và chuyển sang mô hình tự phục vụ cho nhóm nhỏ |

- KILL CRITERIA: Nếu tới ngày 14/03/2027 (sau 90 ngày) trung vị L1 vẫn > 30 ngày hoặc có dưới 2 hợp đồng năm mới ký trong quý khi runway chỉ còn 6 tháng, dừng bán Harbor Docs bản doanh nghiệp theo ghế để bảo toàn tiền mặt.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ ghế kích hoạt tuần đầu | Gắn mốc ngày go-live cho từng khách và đếm số ghế tạo/đọc biên bản thật trong 7 ngày đầu qua 2 chu kỳ | 11/01/2027 |
| L3 · Chi phí AI mỗi ghế đang dùng / tháng | Gắn mã khách hàng (tenant_id) vào log gọi API ASR + LLM và đối chiếu hoá đơn nhà cung cấp mô hình | 28/12/2026 |
| O2 · Công triển khai mỗi khách mới (giờ kỹ sư) | Bắt buộc đội kỹ sư ghi giờ làm việc theo mã khách hàng trên ticket triển khai (Jira/Linear) | 28/12/2026 |
| O3 · Độ dài chu kỳ bán trung bình | Chuẩn hoá ngày hoàn tất demo đầu tiên và ngày ký hợp đồng trên CRM cho mọi cơ hội đang chạy | 14/01/2027 |
| G1 · Thời gian hoàn vốn (CAC + triển khai) | Tổng hợp chi phí bán hàng (CAC), log giờ triển khai (O2) và chi phí AI thực tế (L3) của K1, K2 và khách mới | 14/01/2027 |
| G2 · Lãi gộp sản phẩm (Gross Margin) | Đối chiếu doanh thu ghi nhận hằng tháng với hoá đơn chi phí AI thực tế (L3) theo từng khách trả tiền | 28/12/2026 |
