# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề đạt ≥ 200 ca thật ẩn danh; chuẩn hóa merchant ≥ 95%; thu đủ ≥ 15 phiên thử thực địa; 0 lỗi cắt khoản thiết yếu | Cho phép chạy pilot Mức 0 có kiểm soát, hoặc giữ lại sửa bộ từ điển và quy tắc lọc | Trưởng sản phẩm |
| Ngày 60 | Hồ sơ phân loại rủi ro Luật AI và luồng đồng ý NĐ 356/2025 đạt 100%; chặn xem hộ = 100%; đủ ≥ 500 ca với QA sửa < 15% | Duyệt mở cổng lên Mức 1 (40% duyệt), hoặc lùi lại gia cố bảo mật và sửa prompt | Trưởng sản phẩm và Phụ trách tuân thủ |
| Ngày 90 | Đạt ≥ 1.000 ca ở Mức 1; đúng số liệu = 100%; Áp dụng ≥ 35%; Tạm tắt < 15%; 0 lỗi thiết yếu; biên kỳ vọng Mức 2 ≥ 60% | Đi tiếp lên Mức 2 và khởi động tầng Tiếp theo / sửa quy tắc / đổi hướng / dừng theo dòng 8 | Trưởng sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề ≥ 500 ca (tỷ lệ đạt ≥ 97%, 0 lỗi thiết yếu) và đo lại chi phí token/phiên so với cost/cost-estimate.md | Chuyển sang model mới nếu đạt chuẩn và giữ biên ≥ 60%, hoặc kích hoạt model dự phòng đã kiểm | Phụ trách kỹ thuật và Trưởng sản phẩm |
| Giá mô hình thay đổi | Chi phí model mỗi việc làm biên lợi nhuận Mức 2 giảm dưới 60% hoặc chi phí vượt $147,49/tháng ở mốc 30.000 người | Chuyển sang model nhẹ hơn cho tác vụ diễn đạt, tăng tỷ lệ chặn bằng code rule (hiện 7/25 ca) hoặc điều chỉnh giá gói | Trưởng sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tỷ lệ bấm Áp dụng gợi ý giảm dưới 25% và khảo sát cho thấy người dùng chuyển sang MoMo/Money Lover | Giữ ngách bảo vệ khoản thiết yếu và không phán xét, chuyển sang Mua cho việc chung và bỏ việc bị nuốt | Trưởng sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Rà soát văn bản hướng dẫn Luật AI (Điều 9, 11) hoặc NĐ 356/2025; tỷ lệ ca tuân thủ < 100% trước hạn hiệu lực 30 ngày | Dừng nâng mức tự động, đưa kiểm soát và bằng chứng bắt buộc thành việc hạn cứng ở tầng Bây giờ | Phụ trách tuân thủ và Trưởng sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Người dùng thấy cảnh báo phiền hoặc không tin gợi ý cắt giảm, dẫn tới tỷ lệ Tạm tắt > 25% và Áp dụng < 25% dù AI tính đúng | Điều kiện dừng | Dòng 8 (Điều kiện dừng), cột tầng Bây giờ trong 3-lo-trinh-ba-tang.md |
| 2 | Tên merchant ngoài sao kê thật quá lộn xộn khiến AI nhận sai khoản lặp lại, hoặc lọt câu hỏi xem hộ tài khoản người khác gây mất niềm tin | Việc tầng Bây giờ | Dòng 1 và dòng 6 (chuẩn hóa merchant, bộ đề ≥ 200 ca thật, khóa cứng user_id), tầng Bây giờ trong 3-lo-trinh-ba-tang.md |
| 3 | Ngân hàng và ví điện tử (MoMo, app ngân hàng) tung tính năng cảnh báo sớm và gợi ý cắt giảm miễn phí ngay trên luồng thanh toán | Rủi ro theo dõi | Dòng 6 (Đối thủ hoặc nền tảng lớn ra tính năng tương tự) trong bảng A của 4-ra-soat.md |
