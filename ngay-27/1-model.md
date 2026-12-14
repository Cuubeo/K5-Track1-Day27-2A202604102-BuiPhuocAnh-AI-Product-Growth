# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân người đi họp tự trả 99.000đ/tháng qua app; không có doanh nghiệp nào ký hợp đồng.
- Ai dùng: Chính người trả tiền, dùng khi có cuộc họp cần biên bản, nhịp tự nhiên khoảng hằng tuần. Cũng có người dùng miễn phí, tối đa 3 cuộc họp mỗi tháng.
- Chạm người dùng cuối: Không có trung gian. Người dùng tự cài app, ghi âm và đọc biên bản ngay trong Keeply, nên công ty có trực tiếp tài khoản và lịch sử dùng của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ từng cá nhân tự trả 99.000đ/tháng, người trả cũng chính là người dùng, và chúng tôi chạm họ trực tiếp qua app mà không qua doanh nghiệp hay đối tác nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

Sáu dòng đầu là bộ chỉ số B2C trong deck Day 27; các dòng sau là chỉ số thêm cho Keeply.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa (★ đèn bật trước) | Chưa đo được, làm được trong 2 tuần | Truy vấn bảng cuộc họp theo tháng đăng ký; chỉ tính được cho đợt đã đủ 60 ngày |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Khối 2: 4.080 ÷ 12.000 = 34% ghi xong một biên bản trong ngày đầu (cập nhật sau khi mở Khối 2). Bản 7 ngày của L1 thì chưa đo được, cần gắn sự kiện 'ghi xong cuộc họp ≥ 10 phút' và 'mở biên bản' |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1: 85.000 ÷ 99.000 ≈ 0,86; nguồn gốc là log gọi mô hình theo tài khoản |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Khối 2 ghi "Dùng thử → trả tiền" 5,1%, đúng bằng 610 ÷ 12.000 đăng ký, nên "dùng thử" ở đây là người dùng gói miễn phí. O2 đo bằng lượt cài có thanh toán trong 35 ngày, ghép bảng lượt cài với cổng thanh toán |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Phải chờ đợt đầu đủ 12 tháng, không có cách rút ngắn; tạm lái bằng rời bỏ hằng tháng |
| LTV/CAC · thời gian hoàn vốn | Đo được hôm nay | Hoàn vốn từ Khối 1: 420.000 ÷ (99.000 − 28.000) ≈ 5,9 tháng; LTV/CAC cần thêm rời bỏ của tháng vừa đóng |
| Tỷ lệ rời bỏ hằng tháng | Đo được hôm nay | Cổng thanh toán: gói hiệu lực đầu tháng và cuối tháng |
| Chi phí AI mỗi người trả tiền | Đo được hôm nay | Khối 1: 28.000đ/tháng; nguồn gốc là hoá đơn nhà cung cấp mô hình |
| Khách đến từ giới thiệu truyền miệng | Chưa biết cách đo | Người dùng chia sẻ biên bản ngoài app nên không biết ai cài vì được giới thiệu; hỏi lúc đăng ký chỉ cho số tự khai |
