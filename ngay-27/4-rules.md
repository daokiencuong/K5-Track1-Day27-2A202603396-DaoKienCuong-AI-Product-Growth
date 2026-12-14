# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Luật dùng đúng ngưỡng đã ghi ở [3-thresholds.md](3-thresholds.md). Hai luật dựa trên TỰ ĐO chỉ có hiệu lực sau khi baseline của chỉ số được lập và ghi nhận; chưa có baseline thì chưa kích hoạt.

## Luật 1 · L1 ⏹
- NẾU: L1 thấp hơn 100% baseline retention D30→D60 đã khóa sau hai cohort đầu.
- TRONG: 2 cohort D30→D60 liên tiếp.
- VÀ: Mỗi cohort có ít nhất 200 tài khoản đăng ký.
- THÌ: Dừng tăng paid acquisition trong 3 tuần và phỏng vấn 10 người đã ngừng tạo biên bản để sửa một điểm rơi trong luồng giữ chân.
- KHÔNG THÌ: Không bù người rời đi bằng cách tăng ngân sách quảng cáo.

## Luật 2 · L2 ⏹
- NẾU: L2 thấp hơn 100% baseline hoàn thành việc có ích ngày đầu đã khóa sau hai cohort đầu.
- TRONG: 2 cohort đăng ký hằng tuần liên tiếp.
- VÀ: Mỗi cohort có ít nhất 200 tài khoản mới.
- THÌ: Tạm dừng mở rộng paid acquisition trong 2 tuần và kiểm thử luồng tạo biên bản đầu tiên với 10 người mới.
- KHÔNG THÌ: Không mở rộng đối tượng quảng cáo để che tỷ lệ kích hoạt thấp.

## Luật 3 · L3 ⏹
- NẾU: L3 > 64,6% doanh thu mỗi người trả tiền.
- TRONG: 1 tháng trọn vẹn.
- VÀ: Nhóm 10% dùng nặng có ít nhất 20 người trả tiền.
- THÌ: Dừng model inference đắt cho nhóm dùng nặng và giới hạn usage để đưa L3 về ≤ 64,6%; tách gói sử dụng cao nếu nhóm đó cần thêm lượt.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo để bù phần lãi gộp AI đang ăn mất.

## Luật 4 · O1 ⏹
- NẾU: O1 < 5,0% chuyển dùng thử sang trả tiền.
- TRONG: 2 cohort dùng thử liên tiếp.
- VÀ: Mỗi cohort có ít nhất 200 tài khoản đến hạn chuyển đổi.
- THÌ: Dừng paid acquisition diện rộng trong 3 tuần và sửa một bước trong onboarding hoặc paywall dựa trên 10 cuộc phỏng vấn người không chuyển đổi.
- KHÔNG THÌ: Không giảm giá đại trà để che vấn đề chuyển đổi.

## Luật 5 · G1 / G2 ⏹
- NẾU: G1 < 1,0 lần hoặc G2 > 12 tháng.
- TRONG: 2 lần cập nhật tháng liên tiếp trên cohort trả tiền đã đủ dữ liệu.
- VÀ: Mỗi lần tính có ít nhất 100 người trả tiền và đã phân bổ chi phí AI miễn phí của cohort.
- THÌ: Dừng paid acquisition ở kênh có economics âm và chuyển ngân sách sang giữ chân người trả tiền hiện hữu.
- KHÔNG THÌ: Không tiếp tục chi tiền để thu hồi CAC đã mất hoặc kéo dài cổng chỉ vì đã đầu tư nhiều.

## Guardrail

- Khi giới hạn AI để hạ L3 hoặc O3, O1 không được xuống dưới 5,0% trong 2 cohort dùng thử liên tiếp; nếu xuống dưới mức này thì thu hẹp giới hạn về nhóm dùng nặng trước khi áp dụng rộng.
