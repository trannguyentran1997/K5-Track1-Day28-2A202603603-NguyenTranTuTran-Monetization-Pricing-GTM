# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI trả lời tin nhắn tư vấn trên Zalo OA và fanpage cho trung tâm tiếng Anh | Phần mềm (ngân sách công cụ marketing, CRM) | Quản lý marketing, thường phải xin giám đốc vì là khoản "thêm" | Chatbot kịch bản giá vài trăm nghìn/tháng, ManyChat, ChatGPT 20 USD |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần: trả lời học phí, lịch khai giảng, đặt lịch học thử 18h–23h, ca khó chuyển tư vấn viên sáng hôm sau | Nhân sự (quỹ lương ca tối, cuối tuần) | Giám đốc trung tâm (người ký lương tư vấn viên) | 2 tư vấn viên ca tối, 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B rơi vào túi nhân sự, nơi giám đốc trung tâm đang chi sẵn 18.000.000đ/tháng cho 2 tư vấn viên ca tối, nên khoản 11.550.000đ/tháng của mình được so với lương người (rẻ hơn khoảng 36%) chứ không so với chatbot 20 USD; còn câu A rơi vào túi phần mềm, phải xin khoản chi mới và bị ép giá theo công cụ.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn (học phí, lịch khai giảng, kiểm tra trình độ) và đặt lịch học thử, chủ yếu 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | 2 tư vấn viên ca tối và cuối tuần của trung tâm |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng lương (2 × 9.000.000đ); 45% của 3.000 cuộc/tháng (khoảng 1.350 cuộc) rơi vào 18h–23h và cuối tuần, tin đến sau giờ trực phải chờ sáng hôm sau, phụ huynh nhắn song song trung tâm khác |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm (chủ trung tâm ở trung tâm cỡ vừa), người duyệt quỹ lương tư vấn |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi học phí, lịch khai giảng, địa chỉ, giáo viên | Sản phẩm nhận | Lấy từ bảng học phí, lịch học trung tâm cập nhật (phần cache) |
| Đặt lịch học thử, gửi xác nhận | Sản phẩm nhận | 180 lịch/tháng theo đề |
| Hướng dẫn làm bài kiểm tra trình độ đầu vào | Sản phẩm nhận | Gửi link bài kiểm tra, nhắc lịch |
| Thương lượng giảm học phí, ưu đãi riêng | Vẫn để người | Chính sách giá là quyết định của trung tâm |
| Phụ huynh muốn gặp người, khiếu nại, ca khó | Vẫn để người | 30% số cuộc (900 cuộc/tháng) chuyển tư vấn viên |
| Chốt đăng ký, thu tiền khóa học | Vẫn để người | Tư vấn viên gọi lại sau buổi học thử |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn mà trợ lý trả lời đến câu cuối, không chuyển cho tư vấn viên, và phụ huynh không nhắn hỏi lại trong 24 giờ sau câu trả lời cuối.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: mỗi job là một phụ huynh được trả lời xong mà tư vấn viên không phải đụng tay, đúng phần việc giám đốc đang trả lương ca tối |
| Đếm tự động được không? Đếm bằng gì? | Được: log hội thoại trên Zalo OA/fanpage có cờ "chuyển người" và mốc tin nhắn; job = hội thoại không có cờ chuyển và không có tin mới trong 24 giờ |
| Viết thành câu chặt được không? | Được: "sau câu trả lời cuối của trợ lý, không có yêu cầu gặp người và phụ huynh không nhắn thêm trong 24 giờ", giống cách Intercom đếm resolution |
