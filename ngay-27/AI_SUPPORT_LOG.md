# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Đọc đề, lập kế hoạch | AI (Claude Code) làm | AI đọc hết docs trừ Khối 2, lập kế hoạch theo RUBRIC và CHECKPOINTS. Tôi xem kế hoạch rồi mới cho làm tiếp |
| Chọn bài A · Keeply | AI gợi ý, tôi quyết | Tôi chọn A sau khi xem AI so sánh bốn bài: A đủ số ở Khối 1 để tự tính ngưỡng và có benchmark RevenueCat |
| Nháp câu chốt loại, 8 thẻ đèn, ngưỡng, 5 luật, cổng | AI viết nháp toàn bộ, tôi đọc và duyệt | Tôi đọc lại trước khi khoá ngưỡng và không đổi ngưỡng nào. AI chạy `kiem_nop_bai.py` để kiểm hình thức |
| Phép tính L2, L3, O1, O2, O3, G1, G2 | AI tính bằng Python, tôi kiểm | Tôi đọc lại và tính lại các phép tính trước khi commit ngưỡng |
| Tra benchmark RevenueCat (2,1%; 6,1%) ngày 14/12/2026 | AI tra | AI đọc trang gốc của RevenueCat, không lấy theo bài báo, vì các bài báo ghi số theo tháng và theo tuần lệch nhau. Tôi tự mở link RevenueCat để xem lại |
| Đọc deck Day 27 trên LMS, sửa nháp theo bộ chỉ số B2C | Tôi mở LMS, AI đọc qua Chrome của tôi | AI so chữ trích từ deck với ảnh chụp slide 31, rồi đổi đèn bật trước và chuyển chi phí nhóm dùng nặng lên tầng báo sớm. Tôi tự xem lại slide 31 |
| Gợi ý bị loại: dùng mức 5–8,5% của deck cho O2 | AI đề xuất loại, tôi duyệt | Mức đó đo người dùng thử, còn Keeply có gói miễn phí. Điểm yếu: Khối 2 lại gọi nhóm này là "dùng thử", theo mức deck thì 5,1% là vàng. Giữ ngưỡng đã commit |
| Gợi ý bị loại: mức mẫu 0,3 / 0,6 của deck cho L3 | AI đề xuất loại, tôi duyệt | Thay bằng 51.000đ và 75.000đ tính từ CAC và giá ở Khối 1, vì truy được nguồn |
| Bản nháp bị bỏ: L2 so chênh 4,4 điểm % giữa hai đợt | AI tự bỏ bản nháp của mình | Cách đó không bắt được giữ chân thấp đều từ đầu; thay bằng mức rơi D30 tới D60 theo deck |
| Tô màu dashboard, chọn luật chạy đầu tiên, nháp 3 dòng trả lời sếp | AI làm, sau commit ngưỡng 9938b95 | Tôi tự so màu với bảng ngưỡng. AI tính lại màu của 8 chỉ số bằng script theo ngưỡng đã commit, khớp cả 8. Khi soát lại, AI sửa hai chỗ mình ghi sai về kích hoạt ngày đầu và "dùng thử" |
| Duyệt 7 quyết định: bài A, L1 để XÁM, L2, L3, O2, O3, Luật 2 chạy đầu tiên | AI nêu lý do và điểm yếu từng mục, tôi quyết | Tôi đồng ý cả 7, biết các điểm yếu: L3 lỏng hơn deck, O2 theo deck là vàng, O3 khó hơn ngành nhiều, 85.000đ là trung bình cả tháng chứ không phải 2 số đo tuần |
