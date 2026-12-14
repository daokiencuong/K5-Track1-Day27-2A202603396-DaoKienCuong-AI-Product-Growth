# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt loại mô hình Keeply | AI soạn nháp từ đề; tôi xác nhận B2C theo người trả tiền, người dùng và kênh tiếp xúc | Đối chiếu mô tả bài A trong đề: cá nhân trả tiền, dùng ứng dụng trực tiếp, không qua trung gian. |
| Trích bộ B2C và đề xuất nháp metrics | AI trích slide và dựng nháp; tôi cần rà soát trước khi chốt | Đối chiếu tên/tầng với slide B2C; kiểm tra định nghĩa, công thức và quan hệ `predicts` trước khi đặt ngưỡng. Chưa dùng số tháng đầu để đặt ngưỡng. |
| Điều chỉnh tín hiệu giữ chân và tô màu tháng đầu | AI ban đầu gợi ý retention tuần 1; tôi loại gợi ý đó làm đèn chính sau khi đối chiếu slide B2C, vì slide chọn retention D30→D60. AI tính màu theo dữ liệu đề | Đối chiếu slide; giữ L1 XÁM vì thiếu D60; tính lại L3 = 85.000÷99.000 = 85,9%. Payback G2 ≈6,4 tháng là ước tính vì free/payer chưa ghép cohort; tôi cần rà soát giả định trước khi nộp. |
