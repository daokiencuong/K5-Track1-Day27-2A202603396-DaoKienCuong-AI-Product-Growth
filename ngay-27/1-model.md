# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự đăng ký và thanh toán gói tháng Keeply (99.000đ/tháng).
- Ai dùng: Chính cá nhân trả tiền dùng Keeply để ghi âm cuộc họp và tạo biên bản; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có bên trung gian; Keeply tiếp xúc trực tiếp với người dùng qua ứng dụng.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì cá nhân tự trả 99.000đ mỗi tháng, chính cá nhân đó dùng ứng dụng để ghi biên bản, và Keeply tiếp xúc trực tiếp với họ không qua bên trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Đường giữ chân có ngừng giảm từ ngày 30 đến ngày 60 không? | Chưa đo được, làm được trong 2 tuần | Cần báo cáo cohort theo ngày đăng ký, đo cùng một hành vi có ích ở ngày 30 và ngày 60; cần đủ hai mốc quan sát. |
| Tỷ lệ người mới làm xong một việc có ích ngay ngày đầu | Đo được hôm nay | Sự kiện đăng ký và tạo biên bản trong analytics của ứng dụng; số tổng hợp thuộc Khối 2 của đề. |
| Chi phí AI nhóm dùng nặng nhất chia doanh thu mỗi người | Đo được hôm nay | Chi phí AI theo người dùng trong hóa đơn/log inference; giá gói và chi phí nhóm 10% dùng nặng nhất có trong Khối 1. |
| Tỷ lệ người dùng thử chuyển sang trả tiền | Đo được hôm nay | Sự kiện dùng thử và thanh toán thành công trong analytics/cổng thanh toán; Khối 2 có số tổng hợp, còn benchmark nằm trong slide Day 27. |
| Tỷ lệ người trả tiền còn trả sau 12 tháng | Chưa đo được, làm được trong 2 tuần | Cần lập báo cáo cohort thuê bao từ hệ thống thanh toán; có thể cài báo cáo trong 2 tuần nhưng phải chờ cohort đủ 12 tháng mới có kết quả. |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | CAC và lãi gộp mỗi tháng có trong Khối 1; cần dữ liệu giữ chân theo cohort để ước lượng LTV, rồi cập nhật khi cohort trưởng thành. |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Ước tính kinh tế đơn vị từ CAC, giá gói và chi phí AI bình quân trong Khối 1; cần phân biệt ước tính với thời gian hoàn vốn quan sát thực tế. |

> Đã đối chiếu bộ B2C trong slide Day 27. Ở Trạm 2 chỉ chọn một tập con phù hợp để theo dõi; không bắt buộc đưa mọi chỉ số kết quả trong slide lên dashboard hằng tuần.
