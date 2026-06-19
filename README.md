BÁO CÁO KIỂM THỬ HIỆU NĂNG (PERFORMANCE TEST REPORT)

Hệ thống mục tiêu: Trang chủ Phenikaa University (https://phenikaa-uni.edu.vn/vi)
Công cụ kiểm thử: Apache JMeter 5.6.3

1. Kịch bản kiểm thử (Test Scenario)
Số lượng người dùng ảo (Threads): 100

Thời gian đưa toàn bộ user vào hệ thống (Ramp-up): 10 giây

Phương thức gọi: HTTP GET

2. Tổng quan kết quả (Aggregate Metrics)
Hệ thống thể hiện sự thiếu ổn định và có dấu hiệu quá tải rõ rệt ngay ở mức 100 người dùng truy cập đồng thời.

Tổng số yêu cầu (Samples): 100

Tỷ lệ lỗi (Error Rate): 50.00%

Thông lượng (Throughput): 5.0 yêu cầu/giây
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8e58d6c2-a46b-4c0a-bad6-63030cef369b" />


Thời gian phản hồi trung bình (Average): 7,780 ms (~7.78 giây)

Thời gian phản hồi trung vị (Median): 10,031 ms (~10 giây)

Thời gian phản hồi lâu nhất (Max): 10,447 ms

3. Phân tích chi tiết và Căn nguyên lỗi (Root Cause Analysis)
   <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ffa5fb49-4518-4092-a7ca-c339d80a5b06" />

Trải nghiệm người dùng đang bị ảnh hưởng nghiêm trọng khi hệ thống mất trung bình từ 8 đến 10 giây để tải xong một trang, vượt xa mức tiêu chuẩn lý tưởng (dưới 2 giây).

Đáng chú ý nhất là tỷ lệ thất bại chạm mốc 50% với mã lỗi HTTP 500 (Internal Server Error). Mã lỗi này chỉ ra rằng máy chủ đã nhận được yêu cầu kết nối, nhưng quá trình xử lý logic ở tầng backend đã bị sập (crash) hoặc không thể hoàn thành tác vụ.

Trong quá trình phát triển và vận hành các hệ thống backend, hiện tượng trả về mã 500 khi chịu tải cao thường xuất phát từ các nút thắt cổ chai sau:

Cạn kiệt Connection Pool của Cơ sở dữ liệu: Khi 100 luồng dữ liệu đẩy vào cùng lúc, số lượng kết nối tối đa cho phép tới Database đã bị vượt quá giới hạn. Các yêu cầu phía sau không lấy được kết nối sẽ bị treo (time-out) và văng ra lỗi 500.

Tràn bộ nhớ (CPU/RAM) ở máy chủ ứng dụng: Mã nguồn xử lý chưa được tối ưu, hoặc việc khởi tạo quá nhiều đối tượng dữ liệu cùng lúc khiến máy chủ cạn kiệt tài nguyên (Out of Memory).

Xử lý ngoại lệ (Exception Handling) kém: Thay vì cấu hình các cơ chế giới hạn truy cập (Rate Limiting) và trả về mã 429 (Too Many Requests) để yêu cầu client chậm lại, hệ thống lại để lỗi vượt quá tầm kiểm soát và sập tiến trình bên trong.

4. Đề xuất giải pháp (Recommendations)
Để hệ thống đáp ứng được tải trọng thực tế, đội ngũ phát triển cần thực hiện các bước tối ưu hóa sau:

Kiểm tra Log và Tối ưu mã nguồn: Truy xuất lại log lỗi trên máy chủ tại thời điểm test để xác định chính xác dòng code hoặc câu lệnh SQL nào gây ra tình trạng nghẽn.

Mở rộng Connection Pool: Cấu hình lại các thông số quản lý kết nối cơ sở dữ liệu (ví dụ như tăng kích thước pool trong HikariCP đối với các hệ thống Java) để cho phép xử lý đồng thời nhiều truy vấn hơn.

Áp dụng bộ nhớ đệm (Caching): Thiết lập các cơ chế Cache (như Redis) để lưu trữ sẵn các dữ liệu tĩnh hoặc dữ liệu ít thay đổi trên trang chủ, giảm tải việc phải gọi trực tiếp xuống Database liên tục.

Triển khai Load Balancing: Nếu phần cứng của một máy chủ hiện tại đã đạt tới giới hạn vật lý, cần cân nhắc sử dụng nhiều máy chủ kết hợp với bộ cân bằng tải để phân tán lượng truy cập.
