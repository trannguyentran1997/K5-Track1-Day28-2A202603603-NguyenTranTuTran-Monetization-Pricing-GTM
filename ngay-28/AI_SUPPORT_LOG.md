# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra đều đã đối chiếu lại bằng công thức trong Sheet. Công cụ: Claude Code (Claude Opus 5.5), làm ngày 15/12/2026. Claude đọc đề, đề xuất công thức và nội dung nháp; các lựa chọn bên dưới là của người làm bài.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Value metric (prompt Trạm 2) | "Attribution trung bình, autonomy trung bình: ma trận gợi ý usage hoặc hybrid; nên đếm theo hội thoại tự xong" | Chấp nhận | Khớp log: cờ chuyển người đo được hội thoại xong, không đo được đăng ký là nhờ AI |
| Value metric (prompt Trạm 2) | "Có thể bán theo lịch học thử đặt được, vì đó là kết quả giám đốc quan tâm nhất" | Từ chối | Lịch học thử còn phụ thuộc quảng cáo và tư vấn viên; tính tiền theo đó sẽ tranh cãi attribution. Giữ làm số trong báo cáo tháng, không làm đơn vị tính tiền |
| Tra giá sản phẩm thật | Đọc trang giá: Intercom Fin 0,99 USD/outcome; Zendesk 1,50 USD (cam kết) / 2,00 USD (trả theo lượng dùng) mỗi automated resolution | Một phần | Ghi cả hai vào Trạm 2; giá Zendesk có thể chỉ áp cho nền tảng cũ trước 18/05/2026 nên chỉ dùng để so đơn vị đếm, không làm mốc giá |
| CFO stress test (prompt Trạm 3): mẫu số | "Phải chia 3.823.392đ cho 2.100 cuộc xong, không phải 3.000 cuộc thử: 1.821đ chứ không phải 1.274đ" | Chấp nhận | Đúng, file đã chia cho cost!B8; ô tự kiểm B51 báo Đạt; chia nhầm sẽ thấp hơn 30% |
| CFO stress test: token math | "Có cache: 4.000 × 1,25 + 7 × 4.000 × 0,10 + 8 × 1.000 × 1,00 + 8 × 250 × 5 = 25.800 / 1 triệu = 0,0258 USD; không cache 0,05 USD; tiết kiệm 48,4%" | Chấp nhận | Đối chiếu bằng công thức cost!B19, B20, B21: khớp từng số |
| CFO stress test: chi phí bị sót | "Nên thêm phí Zalo OA (gói nâng cao, tin ZNS) và chi phí chạy eval định kỳ vào hạ tầng" | Một phần | Ghi nhận là rủi ro: với hành lang giá 5.462–6.000đ, thêm 500.000đ/tháng sẽ đẩy sàn lên khoảng 6.176đ, vượt trần. Chưa đưa vào file vì đề A đã gộp kết nối Zalo OA trong 1.200.000đ hạ tầng; sẽ đo phí thật ở tháng 1 |
| CFO stress test: hành lang giá hẹp | "Giá 5.500đ chỉ cao hơn sàn 5.462đ có 0,7%; nên thêm phí nền cố định (hybrid) để che hạ tầng 1,2 triệu" | Từ chối | Trung tâm cỡ vừa có khoảng 3.000 cuộc/tháng nên chi phí cố định đã nằm trong giá; thêm phí nền làm khó so với 2 sản phẩm thật đếm thuần theo resolution. Ghi rủi ro, xét phí nền cho trung tâm nhỏ sau tháng 3 |
| CFO stress test: ngưỡng sống còn | "Containment tối thiểu = 3.823.392 ÷ (5.500 × 3.000 × 0,4) = 57,9%; ở 60% containment biên 61,4%, ở 50% còn 53,7%" | Chấp nhận | Khớp ô price!B34 và phép tính lại ở vùng nháp; viết vào Trạm 3 |
| Kênh (prompt Trạm 4) | "Ở 444 USD/tháng nên chọn partner-led qua EduManager để thoát vùng chết" | Từ chối | Chia 30% kéo biên xuống 52,7% (channel!B18), dưới 60%; ngân sách CAC vẫn gấp 3,7 lần chi phí chốt nên founder tự bán được trong 90 ngày. Để EduManager cho tháng 4 trở đi |
| Trust (prompt Trạm 5) | "Câu trả lời 'AI có bịa không' yếu nhất vì chưa có số đo tỷ lệ trả lời sai trong 70% tự xong" | Chấp nhận | Đúng; ghi thẳng là chưa có số đo, nêu QA 5% làm cách đo và thêm luật dừng (deadline 29/12/2026) |
