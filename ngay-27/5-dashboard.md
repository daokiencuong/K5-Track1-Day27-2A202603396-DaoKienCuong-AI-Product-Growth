# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân có ngừng rơi từ D30 đến D60 · hiện chưa tính được vì chưa có D60 · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân D30→D60 | XÁM · Khối 2 mới có đến W7; thiếu D60/W8 | Chưa có mốc / Chưa có mốc / Chưa có mốc | TỰ ĐO · cần 2 cohort trưởng thành | G1 · LTV/CAC | XÁM |
| BÁO SỚM | L2 | Hoàn thành việc có ích ngày đầu | 34% = 4.080 ÷ 12.000 | Chưa có mốc / Chưa có mốc / Chưa có mốc | TỰ ĐO · Khối 2 có số ban đầu; threshold chưa có baseline | O1 · trial→paid, trễ đến hết kỳ thử | XÁM |
| BÁO SỚM | L3 | Chi phí AI top 10% / doanh thu mỗi payer | 85.000đ ÷ 99.000đ = 85,9% | ≤ 29,3% / > 29,3%–64,6% / > 64,6% | TỰ TÍNH · Khối 1 | G2 · payback CAC · trễ 1 tháng | ĐỎ |
| VẬN HÀNH | O1 | Trial→paid | 5,1% | > 8,5% / 5,0%–8,5% / < 5,0% | NGÀNH · RevenueCat 03/2026 | G1 · LTV/CAC | VÀNG |
| VẬN HÀNH | O2 | Chi phí AI mỗi free user mỗi tháng | 2.500đ/người/tháng | Chưa có mốc / Chưa có mốc / Chưa có mốc | TỰ ĐO · Khối 1 cho giá vốn đầu vào | G1 · LTV/CAC sau phân bổ CAC đầy đủ | XÁM |
| VẬN HÀNH | O3 | Chi phí AI bình quân mỗi payer mỗi tháng | 28.000đ/tháng | ≤ 29.000đ / > 29.000đ–64.000đ / > 64.000đ | TỰ TÍNH · Khối 1 | G2 · payback CAC · trễ 1 tháng | XANH |
| KẾT QUẢ | G1 | LTV/CAC | XÁM · chưa có LTV thực tế theo cohort trưởng thành | ≥ 3,0 lần / ≥ 1,0 và < 3,0 lần / < 1,0 lần | TỰ TÍNH · mục tiêu Khối 1; cần retention để ra giá trị thực | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC đầy đủ | ≈ 6,4 tháng: [420.000 + (9.000×2.500÷610)] ÷ (99.000−28.000) | ≤ 6 tháng / > 6–12 tháng / > 12 tháng | TỰ TÍNH · ước tính tháng đầu; phân bổ AI free theo giả định cùng kỳ | — | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 thấp hơn 100% baseline đã khóa TRONG 2 cohort D30→D60 liên tiếp VÀ mỗi cohort ≥200 tài khoản THÌ dừng tăng paid acquisition 3 tuần và phỏng vấn 10 người rời KHÔNG THÌ không tăng ads để bù churn.
2. ⏹ NẾU L2 thấp hơn 100% baseline đã khóa TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥200 tài khoản THÌ tạm dừng mở rộng paid acquisition 2 tuần và kiểm thử luồng biên bản đầu tiên với 10 người KHÔNG THÌ không mở rộng tệp ads để che activation yếu.
3. ⏹ NẾU L3 >64,6% TRONG 1 tháng VÀ top 10% có ≥20 payer THÌ dừng model inference đắt cho nhóm dùng nặng và giới hạn usage để đưa L3 về ≤64,6% KHÔNG THÌ không tăng ads để bù chi phí AI.
4. ⏹ NẾU O1 <5,0% TRONG 2 cohort trial liên tiếp VÀ mỗi cohort ≥200 tài khoản đến hạn THÌ dừng paid acquisition diện rộng 3 tuần và sửa một bước onboarding/paywall KHÔNG THÌ không giảm giá đại trà để cứu conversion.
5. ⏹ NẾU G1 <1,0 lần HOẶC G2 >12 tháng TRONG 2 lần cập nhật tháng VÀ mỗi cohort có ≥100 payer THÌ dừng kênh paid acquisition economics âm và chuyển ngân sách sang retention KHÔNG THÌ không đổ thêm tiền để thu hồi CAC đã mất.

- GUARDRAIL: Khi giới hạn AI để hạ L3/O3, O1 phải giữ ≥5,0% trong 2 cohort trial liên tiếp; nếu thấp hơn thì thu hẹp giới hạn về nhóm dùng nặng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 3, vì L3 = 85,9% > ngưỡng đỏ 64,6% trong tháng và nhóm top 10% có khoảng 61 payer (≥20).

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 13/01/2027 | L2 · hoàn thành việc có ích ngày đầu | Tính được L2 cho 2 cohort tuần liên tiếp; mỗi cohort ≥200 tài khoản; xác nhận sự kiện tạo biên bản | Báo cáo analytics có denominator và log sự kiện đã khử trùng lặp | FIX · sửa tracking một lần; chưa kết luận về doanh thu |
| Ngày 60 · 12/02/2027 | O1 · trial→paid | >8,5% trên 2 cohort liên tiếp; mỗi cohort ≥200 trial hết hạn | Báo cáo cohort billing và danh sách thanh toán thành công | PIVOT · đổi thông điệp/paywall hoặc phân khúc; không lặp FIX tracking |
| Ngày 90 · 14/03/2027 | G2 · payback CAC đầy đủ | ≤6 tháng trên 2 cohort payer; phân bổ chi phí AI free theo cohort | Bảng economics có CAC quảng cáo, inference free, biên lãi payer và phép tính payback | PIVOT · dừng mở rộng paid và chuyển sang retention/referral; áp dụng KILL nếu chạm kill criteria |

- KILL CRITERIA: Đến 14/03/2027, nếu payback CAC đầy đủ >12 tháng trong 2 cohort liên tiếp có ít nhất 100 payer/cohort thì dừng paid acquisition của Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · giữ chân D30→D60 | D60/W8 cho ít nhất 2 cohort và baseline retention đã khóa | 19/02/2027 |
| L2 · threshold activation | Hai cohort tuần để lập baseline riêng; hiện có giá trị đầu kỳ nhưng chưa có threshold | 28/12/2026 |
| O2 · chi phí AI free user | Hai chu kỳ chi phí theo cohort, không chỉ giá vốn đầu vào của đề | 14/02/2027 |
| G1 · LTV/CAC thực tế | Retention trả phí trưởng thành và CAC đầy đủ gồm AI free phân bổ theo cohort | 14/12/2027 |
