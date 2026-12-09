# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phản biện rủi ro bị nuốt (NV1-NV2) | Chỉ ra các việc dễ bị mô hình miễn phí hoặc ví điện tử làm thay (OCR sao kê, chatbot kiến thức tài chính) | Liệt kê 7 việc từ spec.md và eval/report.md của Ricons, đối chiếu tính năng có sẵn của MoMo/Money Lover và chấm điểm ưu tiên | Đồng ý xếp rủi ro bị nuốt cao cho OCR (0,8, chọn Mua) và Chatbot tài chính (0,9, chọn Không làm); giữ các việc gắn quy tắc code và chuẩn hóa merchant riêng ở mức thấp (0,1-0,2) |
| Kiểm tra cỡ mẫu cổng và chi phí (NV3) | Rà soát cỡ mẫu theo quy tắc 3 (3/n), gợi ý % kiểm mẫu Mức 3 là 2% và đối chiếu công thức từ cost/cost-estimate.md | Thiết kế 4 mức tự động, quy đổi chi phí model (38đ/phiên) và ước lượng hạ tầng, giờ QA, doanh thu gói | Không dùng mức 2% AI gợi ý mà điều chỉnh % kiểm mẫu Mức 3 lên 4% để an toàn hơn cho dữ liệu tài chính (chi phí 698đ, biên 86%), rồi chạy tinh_diem.py --ghi kiểm lại |
| Phản biện điều kiện dừng và bảng 3 tầng (NV4) | Gợi ý tránh chỉ số khó đo ở quy mô thử 90 ngày và nhắc không ghi ngày cụ thể ở cột Sau này | Viết bảng 3 tầng, chốt điều kiện dừng NẾU - VÀO - THÌ và lập 7 dòng lịch rà soát, 3 lý do khám nghiệm trước | Giữ góp ý bỏ ngày cụ thể khỏi cột Sau này, chốt ngưỡng dừng Áp dụng < 25% hoặc Tạm tắt > 25% vào ngày 90 để đo được trên ≥ 200 phiên thử |
| Rút gọn chữ và trình bày slide (NV5) | Hỗ trợ rút gọn 5 ô xuống dưới 60 chữ và chuyển bố cục 5 ô sang định dạng PDF 16:9 | Soạn nội dung 5 ô theo nguyên tắc kết luận trước và viết câu trả lời hai câu hỏi lãnh đạo | Đối chiếu từng con số trên slide (90 ngày, 35%, 200 ca, biên 81%/86%, 38đ/phiên) khớp với bảng ba tầng và chạy kiem_nop_bai.py kiểm tra |
