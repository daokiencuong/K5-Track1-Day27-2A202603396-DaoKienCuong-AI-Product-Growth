# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). Ngưỡng này được lập từ Khối 1 và benchmark trong deck; commit trước khi tô màu dashboard.

Đơn vị tiền: VND. Phép tính TỰ TÍNH giả định giá và chi phí AI bình quân mỗi người trả tiền ổn định theo tháng. Ước tính hoàn vốn cơ sở chưa cộng AI của người dùng miễn phí; chỉ số O2 sẽ đo phần chi phí đó để lập CAC đầy đủ. Đây là mô hình đơn vị để đặt ngưỡng, không phải dự báo chính xác.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân cohort từ D30 đến D60 | Chưa có mốc | Chưa có mốc | Chưa có mốc | TỰ ĐO: chưa có mốc, theo dõi 2 cohort hằng tuần từ 14/12/2026 qua D60, dự kiến có số ngày 19/02/2027 | Chưa có baseline theo cohort; cần đủ hai cohort trưởng thành trước khi đặt mức cảnh báo cho xu hướng giữ chân. |
| L2 | Hoàn thành việc có ích trong ngày đầu | Chưa có mốc | Chưa có mốc | Chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 cohort hằng tuần từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Chưa có baseline riêng của Keeply; đặt số sau hai cohort để không biến mốc gợi ý trong slide thành benchmark ngành. |
| L3 | Chi phí AI nhóm dùng nặng nhất / doanh thu mỗi người | ≤ 29,3% | > 29,3% đến 64,6% | > 64,6% | TỰ TÍNH: xem phép tính L3, từ giá và CAC bài A | Dưới 29,3% còn đạt hoàn vốn CAC trong 6 tháng; trên 64,6% thì thời gian hoàn vốn vượt 12 tháng theo giả định kinh tế đơn vị. |
| O1 | Chuyển dùng thử sang trả tiền | > 8,5% | 5,0% đến 8,5% | < 5,0% | NGÀNH: RevenueCat, State of Subscription Apps 2026; trung vị app AI 8,5%, slide ghi hơn 115.000 app · kiểm tra 14/12/2026 | 8,5% là mốc so sánh của nhóm app AI trong báo cáo; dưới 5% là vùng yếu mà slide dùng để bật cảnh báo. |
| O2 | Chi phí AI mỗi người dùng miễn phí mỗi tháng | Chưa có mốc | Chưa có mốc | Chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ tháng từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Chưa có ngưỡng chi phí miễn phí truy được từ mục tiêu CAC nếu chưa biết chi phí tích lũy và tỷ lệ chuyển đổi của cùng cohort. |
| O3 | Chi phí AI bình quân mỗi người trả tiền mỗi tháng | ≤ 29.000đ | > 29.000đ đến 64.000đ | > 64.000đ | TỰ TÍNH: xem phép tính O3, từ giá, chi phí AI và CAC bài A | Mức ≤ 29.000đ giữ lãi gộp tháng đủ để hoàn CAC trong 6 tháng; trên 64.000đ kéo thời gian hoàn vốn quá 12 tháng. |
| G1 | LTV/CAC | ≥ 3,0 lần | ≥ 1,0 và < 3,0 lần | < 1,0 lần | TỰ TÍNH: mục tiêu LTV/CAC ≥ 3 từ bài A; hòa vốn tại 1,0 lần | Xanh đạt mục tiêu công ty; đỏ nghĩa là lãi gộp vòng đời thấp hơn chi phí thu hút một người trả tiền. |
| G2 | Thời gian hoàn vốn CAC | ≤ 6 tháng | > 6 đến 12 tháng | > 12 tháng | TỰ TÍNH: mục tiêu ≤ 6 tháng từ bài A; kiểm chéo phép tính G2 | Quá 6 tháng trượt mục tiêu bài A; quá 12 tháng là chậm hơn cửa sổ retention 12 tháng trong slide. |

## Phép tính TỰ TÍNH

### L3

Lãi gộp tháng tối thiểu để hoàn CAC trong 6 tháng = 420.000đ ÷ 6 = 70.000đ.

Chi phí AI tối đa ở mức xanh = 99.000đ − 70.000đ = 29.000đ.

Tỷ lệ chi phí AI xanh = 29.000đ ÷ 99.000đ ≈ 29,3% doanh thu.

Lãi gộp tháng tại ranh giới hoàn vốn 12 tháng = 420.000đ ÷ 12 = 35.000đ.

Chi phí AI tại ranh giới đỏ = 99.000đ − 35.000đ = 64.000đ; tỷ lệ = 64.000đ ÷ 99.000đ ≈ 64,6%.

### O3

Trần chi phí AI để đạt mục tiêu hoàn vốn 6 tháng = 99.000đ − (420.000đ ÷ 6) = 29.000đ/người trả tiền/tháng.

Mốc chi phí AI khiến hoàn vốn chạm 12 tháng = 99.000đ − (420.000đ ÷ 12) = 64.000đ/người trả tiền/tháng.

### G1

Mục tiêu công ty trong bài A = LTV/CAC ≥ 3,0 lần.

Điểm hòa vốn = LTV/CAC 1,0 lần; dưới 1,0 lần thì LTV lãi gộp không bù CAC.

### G2

Lãi gộp tháng = 99.000đ − 28.000đ = 71.000đ.

Thời gian hoàn vốn ước tính trước khi phân bổ AI của người dùng miễn phí = 420.000đ ÷ 71.000đ ≈ 5,9 tháng.

Đây là ước tính sàn của kinh tế đơn vị, chưa phải thời gian hoàn vốn đủ chi phí hoặc quan sát từ cohort thực tế; cần đưa chi phí AI miễn phí vào CAC đầy đủ khi có dữ liệu O2.
