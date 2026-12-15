# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Hội thoại tự xong thì đo được chắc chắn nhờ AI: log ghi rõ không có cờ chuyển người (containment 70% theo eval và chạy thử). Nhưng đăng ký khóa học (30% của 180 lịch học thử) thì không quy được cho AI, vì tư vấn viên và buổi học thử mới là phần chốt |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | 70% cuộc AI tự làm đến cuối; 30% (900 cuộc/tháng) vẫn cần tư vấn viên; chốt đăng ký, giảm giá luôn để người |

## Hai sản phẩm thật để so

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | AI tự trả lời tin nhắn hỗ trợ khách, ca khó chuyển người | Outcome (resolution): khách xác nhận xong hoặc không hỏi thêm sau câu trả lời cuối của Fin; ca chuyển người không tính tiền | 0,99 USD / outcome (khoảng 25.700đ theo tỷ giá 26.000) | https://www.intercom.com/pricing | 15/12/2026 |
| Zendesk AI agents | AI trả lời tin nhắn, email; ca không xong thì chuyển nhân viên | Automated resolution: hội thoại không bị chuyển, có câu trả lời, qua kiểm tra bằng LLM | 1,50 USD / resolution (cam kết trước) · 2,00 USD (trả theo mức dùng) | https://www.zendesk.com/pricing/ | 15/12/2026 |

Ghi chú: giá Zendesk trên trang giá có thể chỉ áp cho nền tảng tính tiền cũ (trước 18/05/2026), vì Zendesk đang chuyển sang "resolution tiers". Mình ghi để so đơn vị đếm, không dùng làm mốc giá. Cả hai giá đều neo vào thị trường Mỹ; giá của mình là 5.500đ/hội thoại, khoảng 0,21 USD.

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo job hoàn thành, tức tính 5.500đ cho mỗi hội thoại trợ lý tự xử lý xong (không chuyển người, không hỏi lại trong 24 giờ); ca chuyển tư vấn viên không tính tiền, giống cách Intercom và Zendesk đếm resolution.
2. Attribution và autonomy, bằng chứng: Attribution ở mức trung bình (đo chắc được hội thoại tự xong qua cờ chuyển người trong log, không đo được đăng ký khóa học là nhờ AI) và autonomy ở mức trung bình (containment 70% theo eval, 30% cần người), nên đếm theo hội thoại xong là mức cao nhất mình chứng minh được.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Ma trận ở mức trung bình gợi ý usage hoặc hybrid, và mình chọn usage thuần mà không thêm phí nền, vì trung tâm vừa và nhỏ quen trả theo mức dùng (như BIVA bán theo phút), hai sản phẩm thật cùng đếm theo resolution, còn bán theo lịch học thử hay đăng ký thì sẽ cãi nhau "đăng ký là nhờ tư vấn viên hay nhờ chatbot".

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Chi phí cố định của mình (hạ tầng 1.200.000đ + QA 450.000đ) đã nằm trong giá 5.500đ khi trung tâm có khoảng 3.000 cuộc/tháng; trung tâm nhỏ hơn nhiều sẽ xét phí nền sau tháng 3.
