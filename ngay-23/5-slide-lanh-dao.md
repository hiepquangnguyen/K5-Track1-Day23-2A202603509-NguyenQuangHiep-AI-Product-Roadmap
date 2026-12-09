# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Triển khai Ricons (cảnh báo sớm ngân sách và gợi ý cắt giảm) cho nhân viên văn phòng trẻ từ Mức 0 lên Mức 1 (40% duyệt) trong 90 ngày; mục tiêu ≥ 35% bấm Áp dụng, 0 lỗi thiết yếu, quyết định mở rộng Mức 2 vào ngày 90. |
| 2. Ba việc chính | Bây giờ (giao ngày 90): chuẩn hóa merchant, hậu kiểm số liệu, bộ đề ≥ 200 ca, tuân thủ Luật AI, khóa user_id (Mức 0 lên 1). Tiếp theo (quyết định ngày 90): cá nhân hóa giờ nhắc, mua OCR/VLM (Mức 1 lên 2, biên 81%). Sau này: Open Banking khi đạt ≥ 1.000 người dùng (biên 86%). |
| 3. Cần gì | Nhân lực: 1 kỹ sư sản phẩm, 1 QA nội bộ (80.000đ/giờ, 3 phút/ca duyệt) và cố vấn pháp chế duyệt hồ sơ Điều 9. Chi phí 90 ngày đầu: hạ tầng ~1,5 triệu/tháng và model 38đ/phiên (~$4,92/tháng ở mốc 1.000 người). Dữ liệu: ≥ 200 ca sao kê ẩn danh. |
| 4. Rủi ro lớn nhất | Người dùng tắt cảnh báo vì thấy phiền hoặc AI chuẩn hóa sai merchant sao kê thật. Kiểm chứng sớm: thử thực địa ≥ 15 người (ngày 30), cổng ≥ 500 ca (0 lỗi thiết yếu, QA sửa < 15%, ngày 60) và điều kiện dừng ngày 90 (Áp dụng < 25% hoặc Tạm tắt > 25%). |
| 5. Khi nào xem lại | Rà soát định kỳ tại Ngày 30 (bộ đề 200 ca), Ngày 60 (mở cổng Mức 1 và hồ sơ rủi ro), Ngày 90 (quyết định lên Mức 2 hoặc dừng); rà soát đột xuất khi có model mới, giá đổi, đối thủ ra tính năng hoặc luật AI mới. |

## B · Slide

- Link hoặc file slide: [Slide lộ trình lãnh đạo](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ (chuẩn hóa merchant, hậu kiểm 100% số liệu, bộ đề ≥ 200 ca, tuân thủ Luật AI và lên Mức 1) cam kết ngày giao là ngày 90 (bộ đề ngày 30, chuẩn hóa ngày 45, tuân thủ ngày 60). Tầng Tiếp theo (cá nhân hóa giờ nhắc và mua API OCR/VLM lên Mức 2, biên 81%) cam kết ngày ra quyết định là ngày 90 dựa trên cổng Mức 1, chưa hứa ngày giao. Tầng Sau này (Open Banking lên Mức 3, biên 86%) không hứa ngày; chỉ mở lại khi đạt điều kiện ≥ 1.000 người dùng hoạt động và có đối tác Open Banking đạt chuẩn. |
| Nếu sai thì sao? | Có điều kiện dừng đo được: NẾU vào ngày 90 tỷ lệ Áp dụng < 25%, hoặc Tạm tắt > 25%, hoặc có ≥ 1 lỗi cắt khoản thiết yếu hay lộ dữ liệu xem hộ THÌ dừng mở rộng Mức 2, lùi về Mức 0 và đổi hướng sửa quy tắc và cơ chế nhắc. Có mốc cảnh báo sớm ở Ngày 30 và Ngày 60 cùng công tắc lùi mức ngay. Mức lỗ tối đa trong 90 ngày thử nghiệm được giới hạn dưới ~7 triệu đồng (~4,5 triệu hạ tầng, ~$15 chi phí model ở quy mô 1.000 người và ~0,8-2 triệu giờ QA duyệt 200-500 ca). |
