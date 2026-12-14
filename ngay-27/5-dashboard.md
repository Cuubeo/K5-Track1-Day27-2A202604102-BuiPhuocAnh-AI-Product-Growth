# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Mức rơi từ D30 tới D60 · hiện 35% ở đợt 3, dù mới tới W6 · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt tuần đầu | Chưa có mốc. Khối 2 chỉ có số ngày đầu: 4.080 ÷ 12.000 = 34%, khác định nghĩa 7 ngày | Chưa có mốc · TỰ ĐO, có mốc 10/01/2027 | TỰ ĐO | O2 · trễ 4–5 tuần; L2 · trễ 8 tuần | XÁM |
| BÁO SỚM | L2 | Mức rơi từ D30 tới D60 | Đợt 3: 1 − 13 ÷ 20 = 35% (W4 tới W6). Đợt 1: 1 − 35 ÷ 37 ≈ 5,4%; đợt 2: 1 − 32 ÷ 34 ≈ 5,9% (W4 tới W7). Lấy W4 thay D30; chưa đợt nào đủ D60 nhưng đợt 3 đã vượt mốc đỏ | Xanh ≤ 5,6% · Vàng > 5,6–16,9% · Đỏ > 16,9% | TỰ TÍNH | O3 · trễ 4–8 tuần | ĐỎ |
| BÁO SỚM | L3 | Chi phí AI của nhóm 10% dùng nặng | 85.000đ (Khối 1; Khối 2 không có số mới) | Xanh ≤ 51.000đ · Vàng > 51.000–75.000đ · Đỏ > 75.000đ | TỰ TÍNH | O1 · trễ 1–2 tuần; G2 · trễ 4–6 tuần | ĐỎ |
| VẬN HÀNH | O1 | Chi phí AI mỗi người trả tiền | 28.000đ (Khối 1; Khối 2 không có số mới) | Xanh ≤ 28.000đ · Vàng > 28.000–29.000đ · Đỏ > 29.000đ | TỰ TÍNH | G2 · trễ 4 tuần | XANH |
| VẬN HÀNH | O2 | Chuyển đổi cài đặt sang trả tiền trong 35 ngày | 610 ÷ 12.000 ≈ 5,1%, tính trên đăng ký vì chưa có số lượt cài; còn xanh nếu ≥ 42% lượt cài có đăng ký. Theo mức mẫu của deck cho người dùng thử (5–8,5%) thì là vàng; tô theo ngưỡng đã commit | Xanh ≥ 2,1% · Vàng 1,2% đến < 2,1% · Đỏ < 1,2% | NGÀNH + TỰ TÍNH | G2 · trễ 4 tuần | XANH |
| VẬN HÀNH | O3 | Tỷ lệ rời bỏ hằng tháng | Chưa có: Khối 2 không cho số người huỷ | Xanh ≤ 5,6% · Vàng > 5,6–8,4% · Đỏ > 8,4% | TỰ TÍNH | G1 · trễ 4 tuần | XÁM |
| KẾT QUẢ | G1 | LTV/CAC | Chưa tính được vì thiếu O3 | Xanh ≥ 3 · Vàng 2 đến < 3 · Đỏ < 2 | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Số tháng hoàn vốn CAC | 420.000 ÷ 71.000 ≈ 5,9 tháng (Khối 1) | Xanh ≤ 6,0 tháng · Vàng > 6,0–8,9 tháng · Đỏ > 8,9 tháng | TỰ TÍNH | — | XANH |

Ngoài bảng: 9.000 người miễn phí × 2.500đ = 22,5 triệu đồng mỗi tháng, bằng khoảng 52% lãi gộp của 610 người trả tiền (610 × 71.000 ≈ 43,3 triệu đồng). O1 và G2 xanh vì chưa gồm khoản này.

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. ⏹ NẾU L2 > 16,9% TRONG 2 đợt liên tiếp đã đủ 60 ngày VÀ mỗi đợt còn ≥ 500 người ở D30 THÌ dừng toàn bộ quảng cáo 3 tuần, gọi 10 người đã bỏ; KHÔNG THÌ: không đổ thêm quảng cáo bù người rơi.
2. ⏹ NẾU L3 > 75.000đ TRONG 2 tuần liên tiếp VÀ ≥ 200 người trả tiền THÌ dừng bán gói không giới hạn cho người mới, đặt trần 75.000đ, mở gói Pro; KHÔNG THÌ: không tăng giá cho 90% còn lại.
3. ⏹ NẾU O1 > 29.000đ TRONG 2 tuần liên tiếp THÌ dừng phát hành tính năng AI mới, thử mô hình rẻ hơn trên 10% cuộc họp; KHÔNG THÌ: không chạy thêm quảng cáo để pha loãng chi phí.
4. NẾU O3 > 8,4% TRONG 2 tháng liên tiếp VÀ ≥ 500 người trả tiền THÌ gọi 15 người vừa huỷ, sửa lý do đứng đầu; KHÔNG THÌ: không giảm giá để níu người.
5. NẾU O2 < 1,2% TRONG 2 đợt đã đủ 35 ngày VÀ mỗi đợt ≥ 1.500 lượt cài THÌ chuyển lời mời trả tiền tới sau biên bản thứ hai, thử gói miễn phí 2 cuộc họp; KHÔNG THÌ: không nới gói miễn phí, không mua thêm lượt cài.

- GUARDRAIL: Khi hạ L3, O1 hoặc đẩy O2 lên, O3 không được vượt 8,4%/tháng; vượt thì hoàn tác thay đổi đó.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2, vì L3 = 85.000đ vượt 75.000đ, là mức trung bình cả tháng nên dài hơn khung 2 tuần, và có 610 người trả tiền, quá mức 200. Luật 1 chưa chạy: L2 đỏ mới ở 1 đợt (đợt 3), luật cần 2 đợt liên tiếp.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L1 | Học: biết phần trăm kích hoạt thật với sai số ≤ 5 điểm %, cần 2 đợt tuần, mỗi đợt ≥ 385 tài khoản | File xuất sự kiện kích hoạt theo tài khoản của 2 đợt 21/12–27/12 và 28/12–03/01 | FIX (một lần): sửa phần gắn sự kiện, đo lại 2 đợt kế tiếp |
| Ngày 60 (12/02/2027) | L3 | ≤ 75.000đ/người/tháng | Báo cáo chi phí AI theo tài khoản, đối chiếu hoá đơn nhà cung cấp mô hình | PIVOT: bỏ gói một giá không giới hạn, chuyển sang tính tiền theo số giờ ghi |
| Ngày 90 (14/03/2027) | O3 | ≤ 8,4% trong tháng 02/2027 | Báo cáo gói hiệu lực đầu và cuối tháng từ cổng thanh toán | PIVOT: dừng bán cho mọi cá nhân, thu hẹp về một nghề họp hằng tuần; chạm mức kill thì KILL |

- KILL CRITERIA: Nếu tới 14/03/2027 O3 vẫn > 16,9% trong cả tháng 01 và tháng 02/2027 (71.000 ÷ 420.000, tức LTV thấp hơn CAC) thì dừng bán gói cá nhân và ngừng toàn bộ quảng cáo.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt tuần đầu | Sự kiện 'ghi xong cuộc họp ≥ 10 phút' và 'mở biên bản' theo tài khoản, đủ 2 đợt tuần | 10/01/2027 |
| L2 · số đủ D60 của đợt 3 | Chờ đợt 3 chạy hết W8; hiện mới tới W6 | 28/12/2026 |
| O2 · tính trên lượt cài | Báo cáo lượt cài từ kho ứng dụng, ghép với bảng thanh toán | 31/12/2026 |
| O3 · Tỷ lệ rời bỏ hằng tháng | Danh sách gói hiệu lực đầu tháng và cuối tháng từ cổng thanh toán | 31/12/2026 |
| G1 · LTV/CAC | Có O3 của tháng vừa đóng là tính được | 31/12/2026 |
| Khách đến từ giới thiệu truyền miệng | Câu hỏi 'bạn biết Keeply từ đâu' lúc đăng ký; chỉ cho số tự khai | 10/01/2027 |
