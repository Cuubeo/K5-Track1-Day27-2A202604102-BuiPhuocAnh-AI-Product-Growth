# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Ngưỡng lấy từ [3-thresholds.md](3-thresholds.md).

## Luật 1 · L2 ⏹
- NẾU: L2 > 16,9%, tức sau D30 người dùng vẫn rơi nhanh
- TRONG: 2 đợt đăng ký liên tiếp đã đủ 60 ngày
- VÀ: mỗi đợt còn ≥ 500 người ở D30
- THÌ: dừng toàn bộ quảng cáo trong 3 tuần, và gọi 10 người đã bỏ trong khoảng ngày 30–60 để hỏi lý do
- KHÔNG THÌ: không đổ thêm quảng cáo để lấy người mới bù người rơi, không gửi thông báo dồn dập để kéo số D60 lên

## Luật 2 · L3 ⏹
- NẾU: L3 > 75.000đ/người/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 200 người trả tiền, tức nhóm nặng ≥ 20 người
- THÌ: dừng bán gói 99.000đ không giới hạn cho người đăng ký mới, đặt trần chi phí AI 75.000đ/người/tháng, và mở gói Pro cho người cần dùng quá trần
- KHÔNG THÌ: không tăng giá cho cả 90% người dùng bình thường, không hạ chất lượng biên bản của họ để bù cho nhóm nặng

## Luật 3 · O1 ⏹
- NẾU: O1 > 29.000đ/người/tháng
- TRONG: 2 tuần liên tiếp
- THÌ: dừng phát hành tính năng AI mới, và chuyển bước tóm tắt sang mô hình rẻ hơn cho 10% cuộc họp để so chất lượng trong 1 tuần
- KHÔNG THÌ: không chạy thêm quảng cáo để "pha loãng" chi phí, vì mỗi người mới cũng mang theo chi phí AI của họ

## Luật 4 · O3
- NẾU: O3 > 8,4%/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: đầu tháng có ≥ 500 người trả tiền
- THÌ: gọi 15 người vừa huỷ trong 5 ngày làm việc, và sửa lý do huỷ đứng đầu ngay trong đợt phát triển kế tiếp
- KHÔNG THÌ: không giảm giá hay tặng tháng để níu người; giảm 20% là hoàn vốn kéo từ 5,9 lên 8,2 tháng

## Luật 5 · O2
- NẾU: O2 < 1,2%
- TRONG: 2 đợt cài đặt liên tiếp đã đủ 35 ngày
- VÀ: mỗi đợt có ≥ 1.500 lượt cài
- THÌ: chuyển lời mời trả tiền tới ngay sau biên bản thứ hai, và giới hạn gói miễn phí còn 2 cuộc họp mỗi tháng cho một nửa số người cài mới để so kết quả
- KHÔNG THÌ: không nới gói miễn phí, không mua thêm lượt cài để tăng số người trả tiền tuyệt đối

## Guardrail

- Khi hạ L3 hoặc O1 (đặt trần, đổi mô hình rẻ hơn), O3 không được vượt 8,4%/tháng; vượt thì thay đổi đó không tính là thắng và phải hoàn tác.
- Khi đẩy O2 lên, O3 cũng không được vượt 8,4%/tháng; bán được nhiều hơn cho người sẽ huỷ ngay không tính là thắng.
