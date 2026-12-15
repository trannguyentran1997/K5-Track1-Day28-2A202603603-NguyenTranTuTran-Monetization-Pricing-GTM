# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Người đau ở đây có hai: phụ huynh (nhắn tin không ai trả lời) và giám đốc trung tâm (người trả tiền, thấy khách mất). Pain moment dưới đây là của phụ huynh, vì đó là lúc sản phẩm phải có mặt; giám đốc cảm nhận nó lúc 8h sáng hôm sau khi mở hộp thư Zalo OA thấy tin tồn.

| Phần | Của bạn |
|---|---|
| Mấy giờ | 21h30 tối ngày thường (45% hội thoại rơi vào 18h–23h và cuối tuần) |
| Khách đang làm gì | Phụ huynh vừa cho con đi ngủ, lướt điện thoại thấy quảng cáo khóa tiếng Anh thiếu nhi, nhắn hỏi học phí và lịch khai giảng; tư vấn viên đã hết ca, phụ huynh nhắn tiếp sang 2 trung tâm khác |
| Đang nhìn vào app, kênh nào | Zalo OA của trung tâm (hoặc Messenger của fanpage), trên điện thoại |

## Điểm nhúng

- Sản phẩm nằm ở: ngay trong Zalo OA và hộp thư Messenger fanpage của chính trung tâm (kết nối qua API Zalo OA và Facebook Page), trả lời dưới tên trung tâm; không phải website hay app riêng, vì phụ huynh nhắn đúng vào hai chỗ đó lúc 21h30.

## Tiền nuôi kênh

Chép từ tab `channel`.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 11.550.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 444,2 USD | channel, B14 |
| Ngân sách CAC | 92.719.296đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 3,7 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 52,7% | channel, B18 |

- Kết luận vùng chết: Doanh thu 444 USD/tháng một trung tâm nằm trong vùng chết 50–1.000 USD. Phép tính 12 tháng vẫn cho ngân sách CAC 92,7 triệu, gấp 3,7 lần 25 triệu chi phí chốt, hoàn vốn sau khoảng 3,2 tháng (25 triệu ÷ 7,73 triệu lãi gộp/tháng). Nhưng con số đó chỉ đúng nếu trung tâm ở lại ít nhất 4 tháng. Nghĩa là: đủ tiền cho founder tự đi bán, chưa đủ để thuê đội sales chuyên trách đi chào từng trung tâm. Muốn nhân rộng phải giảm 25 triệu chi phí chốt (giới thiệu từ khách cũ, đối tác) chứ không thuê thêm người bán.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Sales-led (founder tự đi bán, giới hạn một thành phố)
- Lý do bằng số: Ngân sách CAC 92,7 triệu gấp 3,7 lần chi phí chốt 25 triệu một trung tâm, và giữ được biên 66,9%. Partner-led qua EduManager (tên giả trong đề) với 30% chia doanh thu kéo biên xuống 52,7%, dưới mục tiêu 60%. Pain moment nằm ở Zalo OA của từng trung tâm, nên tháng 1 phải ngồi cạnh giám đốc nối OA và đọc log thật, việc này đối tác không làm thay được.
- Tên công ty đối tác: Không áp dụng
- Đối tác được gì ngoài hoa hồng: Không áp dụng
- Nếu họ bỏ mình ngày mai, họ mất gì: Không áp dụng

Ghi chú: EduManager là ứng viên cho tháng 4 trở đi, khi đã có số chứng minh. Đàm phán mức chia 20% thì biên còn khoảng 58,6%, vẫn dưới 60%. Muốn đi kênh đối tác thì phải tăng containment hoặc tăng giá trước.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | Gặp 15 trung tâm, chạy thử miễn phí 2 tuần với 5 trung tâm, ký trả tiền 3 trung tâm | Founder phụ trách kinh doanh tự đi gặp; founder kỹ thuật nối Zalo OA và đọc log hằng ngày | Thu containment thật từng trung tâm (so với eval 70%), số tin đến 18h–23h, câu hỏi khiến AI chuyển người, lý do trung tâm từ chối |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Thêm 7 trung tâm, tổng 10 trung tâm trả tiền; chi phí chốt ≤ 20 triệu/trung tâm | Founder phụ trách kinh doanh; 1 người hỗ trợ triển khai bán thời gian | Kịch bản demo bằng log thật của 3 trung tâm đầu, xin giới thiệu từ khách cũ; đèn báo sớm Day 27: containment tuần ≥ 65%, tin tối được trả lời trong 1 phút ≥ 95%, không trung tâm nào ngừng |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Chỉ mở rộng khi đạt ≥ 10 trung tâm, giữ chân ≥ 90% sau 3 tháng, containment trung bình ≥ 65% | Founder phụ trách kinh doanh + CEO | Điều kiện đủ thì mới đàm phán EduManager (mục tiêu chia ≤ 20%) hoặc sang thành phố thứ hai; chưa đủ thì ở lại ngách trung tâm tiếng Anh thiếu nhi một thành phố |
