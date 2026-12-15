# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ trả lời học phí, lịch khai giảng, ưu đãi bằng bảng dữ liệu do trung tâm cung cấp (phần hướng dẫn 4.000 token được cache). Câu nào không có trong bảng, hoặc phụ huynh hỏi giảm giá, khiếu nại, muốn gặp người, thì trợ lý không đoán mà chuyển tư vấn viên, kèm câu "tư vấn viên sẽ gọi lại trước 9h sáng mai". Theo eval và chạy thử, 70% cuộc tự xong, 30% chuyển người. Chúng tôi chưa có số đo riêng cho tỷ lệ trả lời sai trong 70% đó; QA nội bộ đọc lại 5% hội thoại mỗi tháng (khoảng 150 cuộc) để đo. Nếu trợ lý báo sai học phí, trung tâm áp dụng mức giá đúng trong bảng giá và chúng tôi không tính tiền hội thoại đó; trung tâm có nút tắt trợ lý ngay trên trang quản trị.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu gồm tin nhắn Zalo OA/fanpage, tên và số điện thoại phụ huynh, tuổi và trình độ của trẻ. Chúng tôi không dùng dữ liệu này để huấn luyện mô hình nào. Gọi API mô hình theo gói doanh nghiệp, nhà cung cấp cam kết không dùng dữ liệu gửi qua API để huấn luyện (bản cam kết đính kèm hợp đồng). Log hội thoại lưu 12 tháng để QA và đo containment, số điện thoại được che khi QA đọc lại. Dữ liệu chỉ thuộc về trung tâm; chúng tôi không gộp dữ liệu giữa các trung tâm.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Lịch sử tin nhắn gốc vẫn nằm trong Zalo OA và fanpage của trung tâm, vì chúng tôi chỉ kết nối qua API, không chuyển kênh. Lịch học thử và danh sách phụ huynh xuất được ra Excel bất cứ lúc nào từ trang quản trị. Hợp đồng cam kết báo trước 60 ngày nếu ngừng dịch vụ, gửi file xuất toàn bộ dữ liệu, rồi xoá dữ liệu trên máy chủ của chúng tôi trong 30 ngày sau đó, có biên bản xác nhận xoá. Trung tâm chỉ cần gỡ kết nối API là tư vấn viên tiếp tục trả lời như trước.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Containment 70% trên bộ eval + chạy thử: 2.100/3.000 cuộc tự xong, 900 chuyển người; danh sách loại câu bị chuyển (giảm giá, khiếu nại, muốn gặp người) |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder phụ trách sản phẩm viết bản 1 trang (sai học phí thì ai chịu, nút tắt trợ lý), deadline 22/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Founder kỹ thuật viết luật dừng (containment tuần < 60% hoặc 3 lỗi báo sai giá trong tuần thì tắt trợ lý ở trung tâm đó), deadline 29/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File 3-cost-price.xlsx: chi phí 1.821đ/hội thoại xong, giá 5.500đ, biên 66,9%, ngưỡng containment 57,9% so với 70% hiện tại |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Founder kỹ thuật dựng bảng theo dõi containment tuần, thời gian trả lời tin tối, số ca chuyển, deadline 12/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Chưa có | Founder phụ trách kinh doanh làm mẫu báo cáo tháng theo bảng dưới, gửi trung tâm chạy thử đầu tiên, deadline 31/01/2027 |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Tin nhắn ngoài giờ được trả lời trong 1 phút | 1.350 tin (18h–23h và cuối tuần) | Đây là số phụ huynh trước đây phải chờ đến sáng và có thể đã sang trung tâm khác |
| Lịch học thử đặt qua trợ lý | 180 lịch → ước khoảng 54 đăng ký, 324 triệu học phí | Nói bằng tiền học phí, thứ giám đốc dùng để tính doanh thu |
| Tiền trả cho trợ lý so với chi phí ca tối | 11,55 triệu so với 18 triệu lương 2 tư vấn viên | So trực tiếp với khoản đang trả trong túi nhân sự |
| Ca chuyển cho tư vấn viên | 900 ca, đã ghi sẵn nhu cầu và số điện thoại | Tư vấn viên chỉ gọi lại ca nóng, không phải đọc lại cả hộp thư |
