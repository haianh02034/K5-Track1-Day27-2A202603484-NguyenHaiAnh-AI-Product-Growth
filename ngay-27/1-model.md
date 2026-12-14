# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp (quản lý hoặc bộ phận mua sắm) ký hợp đồng năm theo số ghế và thanh toán trực tiếp cho Harbor Docs.
- Ai dùng: Nhân viên của doanh nghiệp mở Harbor Docs hằng tuần để ghi âm cuộc họp và đọc biên bản AI; người dùng không phải người ký séc.
- Chạm người dùng cuối: Không có trung gian bán lại hay chia doanh thu; Harbor Docs bán trực tiếp cho doanh nghiệp và nhân viên sử dụng trực tiếp sản phẩm Harbor Docs.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ doanh nghiệp ký hợp đồng năm theo số ghế, người dùng thật là nhân viên trong doanh nghiệp đó (người mua khác người dùng), và không có bên trung gian nào đứng giữa Harbor Docs và khách hàng doanh nghiệp.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Time-to-First-Value (TTFV · ngày tới biên bản họp thật đầu tiên) | Đo được hôm nay | Log sự kiện ứng dụng (ngày ký hợp đồng trên CRM đến ngày tạo biên bản họp thật đầu tiên) |
| Tỷ lệ ghế đang dùng (Seat Utilization) | Đo được hôm nay | Bảng sự kiện sản phẩm (số ghế tạo/đọc biên bản thật trong tuần ÷ tổng số ghế đã ký trên hợp đồng) |
| Độ dài chu kỳ bán (Sales Cycle) | Đo được hôm nay | CRM bán hàng (ngày tạo cơ hội đến ngày ký hợp đồng) và Khối 1 (trung bình 14 tuần) |
| Tỷ lệ chuyển đổi từ chạy thử (Pilot) sang hợp đồng | Chưa đo được, làm được trong 2 tuần | Cần chuẩn hoá trạng thái Pilot → Closed-Won/Lost trên CRM và gắn ngày kết thúc chạy thử |
| Chi phí AI mỗi ghế đang dùng / tháng | Đo được hôm nay | Hoá đơn nhà cung cấp mô hình AI (ASR + LLM) chia cho số ghế đang dùng trong tháng; Khối 1 ghi 30.000đ/ghế |
| Công triển khai mỗi khách (giờ kỹ sư) | Đo được hôm nay | Bảng chấm công / ticket triển khai của đội kỹ sư; Khối 1 ghi ~24 giờ (12 triệu đồng/khách) |
| Thời gian hoàn vốn (CAC + triển khai Payback) | Đo được hôm nay | Tính từ Khối 1 (CAC 35 triệu + triển khai 12 triệu) chia lãi gộp hằng tháng trên hệ thống kế toán |
| Tỷ lệ giữ chân doanh thu ròng (NRR) & Gia hạn năm | Chưa đo được, làm được trong 2 tuần | Chưa đủ chu kỳ hợp đồng 12 tháng để đo gia hạn thật; cần chờ hết năm đầu tiên của nhóm khách đầu |
| Lãi gộp (Gross Margin) | Đo được hôm nay | Báo cáo kế toán: (doanh thu hợp đồng ghi nhận tháng − chi phí AI) ÷ doanh thu |
| Giá trị tiết kiệm thời gian họp quy ra tiền cho từng phòng ban | Chưa biết cách đo | Khách hàng không chia sẻ mức lương nội bộ hay thời gian họp trước khi dùng Harbor Docs, nên chưa có cách định lượng đáng tin |
