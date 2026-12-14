# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). File này được commit trước khi mở Khối 2 và không sửa sau khi đã thấy số tháng đầu.

Mọi số đầu vào lấy từ Khối 1 bài A: giá 99.000đ/tháng; chi phí AI trung bình 28.000đ/người trả tiền/tháng; nhóm 10% dùng nặng 85.000đ; người miễn phí 2.500đ; CAC 420.000đ; mục tiêu LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 21/12/2026, dự kiến có mốc ngày 10/01/2027 | Deck ghi rõ chỉ số này không có chuẩn ngành, và Khối 1 không có số nào nối kích hoạt với tiền, nên đặt một con số lúc này là đoán. |
| L2 | Mức rơi từ D30 tới D60 | ≤ 5,6% | > 5,6% đến 16,9% | > 16,9% | TỰ TÍNH: xem phép tính L2 | Sau D30 mà mỗi tháng vẫn mất trên 16,9% số người còn lại thì LTV không bù nổi CAC; vùng vàng rộng vì đợt này gồm cả người miễn phí, vốn rơi nhanh hơn người trả tiền. |
| L3 | Chi phí AI của nhóm 10% dùng nặng | ≤ 51.000đ/người/tháng | > 51.000đ đến 75.000đ | > 75.000đ | TỰ TÍNH: xem phép tính L3 | Trên 75.000đ thì một người dùng nặng không trả lại nổi CAC của chính họ trong suốt thời gian họ ở lại. |
| O1 | Chi phí AI mỗi người trả tiền | ≤ 28.000đ/tháng | > 28.000đ đến 29.000đ/tháng | > 29.000đ/tháng | TỰ TÍNH: xem phép tính O1 | Quá 29.000đ thì hoàn vốn vượt 6 tháng; vùng vàng chỉ rộng 1.000đ vì mô hình thật sự chỉ còn dư chừng đó. |
| O2 | Chuyển đổi cài đặt sang trả tiền trong 35 ngày | ≥ 2,1% | 1,2% đến dưới 2,1% | < 1,2% | Xanh NGÀNH: RevenueCat State of Subscription Apps 2026, trung vị app freemium ngày 35 · kiểm tra 14/12/2026. Đỏ TỰ TÍNH: xem phép tính O2 | Dưới trung vị ngành là dấu hiệu gói miễn phí bán kém; dưới 1,2% thì tiền AI nuôi người miễn phí làm LTV chỉ còn gấp 2 lần chi phí có được khách. |
| O3 | Tỷ lệ rời bỏ hằng tháng | ≤ 5,6% | > 5,6% đến 8,4% | > 8,4% | TỰ TÍNH: xem phép tính O3 | 5,6% là mức cao nhất còn giữ LTV/CAC ≥ 3; quá 8,4% thì LTV/CAC về tới khoảng 2, phần lãi sau CAC chỉ còn một nửa mục tiêu. |
| G1 | LTV/CAC | ≥ 3 | 2 đến dưới 3 | < 2 | TỰ TÍNH: xem phép tính G1 | 3 là mục tiêu công ty ở Khối 1; dưới 2 thì lãi còn lại sau CAC chưa tới một nửa mức mục tiêu. |
| G2 | Số tháng hoàn vốn CAC | ≤ 6,0 tháng | > 6,0 đến 8,9 tháng | > 8,9 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty; quá 8,9 tháng thì ngay cả khi rời bỏ ở mức xanh, LTV/CAC cũng dưới 2. |

## Phép tính TỰ TÍNH

Lãi gộp dùng chung: 99.000 − 28.000 = 71.000đ/người/tháng. Tính trên lãi gộp, không tính trên giá bán. Phép tính chưa gồm phí cổng thanh toán và phí kho ứng dụng vì Khối 1 không cho số; nếu có, mọi ngưỡng phải chặt hơn.

### G1

- LTV = lãi gộp ÷ rời bỏ mỗi tháng, nên LTV/CAC = 71.000 ÷ O3 ÷ 420.000
- Mục tiêu 3: LTV = 3 × 420.000 = 1.260.000đ, lãi sau CAC = 1.260.000 − 420.000 = 840.000đ
- Mốc đỏ 2: LTV = 2 × 420.000 = 840.000đ, lãi sau CAC = 840.000 − 420.000 = 420.000đ, đúng một nửa mục tiêu

### O3

- Số tháng ở lại cần có = 1.260.000 ÷ 71.000 ≈ 17,7 tháng
- Rời bỏ tối đa (xanh) = 71.000 ÷ 1.260.000 ≈ 5,6%/tháng
- Mốc đỏ, LTV/CAC = 2: 71.000 ÷ 840.000 ≈ 8,45%, làm tròn xuống 8,4%
- So với ngành: RevenueCat ghi app AI giữ 6,1% người đăng ký gói tháng sau 12 tháng (kiểm tra 14/12/2026), tương đương rời bỏ 1 − 0,061^(1/12) ≈ 20,8%/tháng. Ngưỡng 5,6% khó hơn ngành rất nhiều. Vẫn giữ, vì đây là mức mô hình cần để sống, không phải mức dễ đạt.

### L2

- Mức rơi = 1 − (giữ chân D60 ÷ giữ chân D30) của cùng một đợt, tức phần đã ở lại tới D30 mà mất thêm sau khoảng 1 tháng
- Đường giữ chân coi là phẳng khi mức rơi không quá rời bỏ tối đa của O3: 71.000 ÷ 1.260.000 ≈ 5,6%
- Mốc đỏ, LTV = CAC: 71.000 ÷ 420.000 ≈ 16,9%
- Deck Day 27 chỉ nói "ngừng rơi từ D30" là xanh và "tới D60 vẫn rơi" là đỏ; hai con số trên biến câu đó thành thứ đo được.

### L3

- Lãi gộp của một người dùng nặng theo Khối 1 = 99.000 − 85.000 = 14.000đ, hoàn vốn mất 420.000 ÷ 14.000 = 30 tháng, dài hơn 17,7 tháng
- Mốc đỏ, người dùng nặng chỉ vừa trả lại CAC của mình: 99.000 − 420.000 ÷ 17,75 ≈ 75.300đ, làm tròn xuống 75.000đ
- Mốc xanh, LTV/CAC của riêng nhóm này = 2: 99.000 − 840.000 ÷ 17,75 ≈ 51.700đ, làm tròn xuống 51.000đ
- Không đòi nhóm này đạt 3 vì khi đó chi phí AI phải bằng mức trung bình 28.000đ, tức không còn là nhóm dùng nặng
- So với deck Day 27: mức mẫu là < 0,3 / 0,3–0,6 / > 0,6 doanh thu mỗi người. Hai mốc trên là 51.000 ÷ 99.000 ≈ 0,52 và 75.000 ÷ 99.000 ≈ 0,76, lỏng hơn deck. Giữ số tự tính vì nó truy được về Khối 1.

### O1

- Lãi gộp tối thiểu để hoàn vốn 6 tháng = 420.000 ÷ 6 = 70.000đ
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ/người/tháng
- Khoảng dư so với Khối 1 = 29.000 − 28.000 = 1.000đ, tức 1.000 ÷ 28.000 ≈ 3,6%
- Ở mức này G2 mới chuyển vàng, còn O1 đã đỏ. Cố ý như vậy: đèn vận hành phải báo trước đèn kết quả.

### O2

- Một người trả tiền phải gánh (1 ÷ tỷ lệ chuyển đổi − 1) người miễn phí, mỗi người tốn 2.500đ/tháng. Giả định mỗi người miễn phí chỉ dùng 1 tháng.
- Ở 2,1%: (1 ÷ 0,021 − 1) × 2.500 ≈ 116.500đ, nên chi phí có được một khách thực ra là 420.000 + 116.500 = 536.500đ và hoàn vốn mất 536.500 ÷ 71.000 ≈ 7,6 tháng
- Mốc đỏ: tổng chi phí tối đa để LTV còn gấp 2 lần = 1.260.000 ÷ 2 = 630.000đ, còn 630.000 − 420.000 = 210.000đ cho người miễn phí
- 210.000 ÷ 2.500 = 84 người miễn phí cho mỗi người trả tiền, tức 1 ÷ 85 ≈ 1,2%
- Nguồn NGÀNH: [RevenueCat, State of Subscription Apps 2026](https://www.revenuecat.com/state-of-subscription-apps/), freemium 2,1%. Số toàn cầu, không riêng Việt Nam.
- Không dùng mức 5–8,5% trong deck vì mức đó đo người dùng thử (trial). Keeply có gói miễn phí không hạn ngày, không có dùng thử.

### G2

- Theo Khối 1: 420.000 ÷ 71.000 ≈ 5,9 tháng, đạt mục tiêu 6 tháng nhưng rất sát
- CAC tối đa để hoàn vốn 6 tháng = 6 × 71.000 = 426.000đ, chỉ dư 6.000đ
- Mốc đỏ: LTV/CAC = số tháng ở lại ÷ số tháng hoàn vốn, nên LTV/CAC = 2 khi hoàn vốn mất 17,7 ÷ 2 ≈ 8,9 tháng
