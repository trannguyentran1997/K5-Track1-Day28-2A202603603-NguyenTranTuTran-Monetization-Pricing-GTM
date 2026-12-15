# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price` (in bằng `py scripts/tom_tat.py`). Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ / hội thoại xong | cost, B40 |
| Giá sàn (3 ×) | 5.462đ / hội thoại xong | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ / hội thoại xong (12,6 triệu / tháng, theo nhân công) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500đ / hội thoại xong | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% containment | price, B34 |
| Eval hiện tại | 70% containment | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Bốn lớp một tháng (cost B32–B37): API 2.012.400đ (tính trên 3.000 cuộc thử, vì cuộc hỏng vẫn tốn tiền mô hình) · Retry 160.992đ (8%, ước tính) · Hạ tầng 1.200.000đ · HITL QA 450.000đ. Chia nhầm cho 3.000 cuộc thử sẽ ra 1.274đ, thấp hơn thực tế 30% (cost B41).

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm vẫn giữ tư vấn viên để chốt đăng ký nên 900 ca chuyển người/tháng do tư vấn viên của trung tâm xử lý, chỉ QA nội bộ (450.000đ) vào chi phí của mình; nếu nhận về (biến thể B) thì thêm 5.400.000đ/tháng (cost B36), tổng thành 9.223.392đ và biên ở giá 5.500đ tụt còn khoảng 20%.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9–12,6 triệu/tháng (50–70% của 18 triệu lương 2 tư vấn viên), theo giá trị ra 32,4–81 triệu/tháng (10–25% của 324 triệu học phí từ 54 đăng ký), chênh khoảng 6,4 lần; mình chọn nhân công vì giám đốc biết chính xác bảng lương nên tự kiểm được ngay, còn 324 triệu phụ thuộc tỷ lệ đăng ký mà họ sẽ không tin là nhờ chatbot.

Hệ quả: hành lang giá hẹp, sàn 5.462đ, trần 6.000đ. Giá 5.500đ chỉ cao hơn sàn 0,7%, nên mọi khoản chi phí bị sót sẽ đẩy giá xuống dưới sàn ngay. Đây là rủi ro mình ghi nhận, không giấu.

## Ngưỡng sống còn

- Một câu: Ở giá 5.500đ, biến thể A, chi phí tháng cố định 3.823.392đ, containment phải ≥ 57,9% (= 3.823.392 ÷ (5.500 × 3.000 × (1 − 60%))) để biên lãi gộp đạt 60%, eval hiện tại 70% nên còn dư 12,1 điểm; containment tụt về 60% thì biên còn 61,4%, về 50% thì còn 53,7%, nên việc đầu tiên khi tụt là tăng containment (bổ sung câu hỏi hay gặp vào bảng hướng dẫn), không đổi sang biến thể B.
