# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Chạy check_alert_rules, find_cut_candidates và soạn nháp cảnh báo kèm 2-3 gợi ý cắt giảm | QA đối chiếu số tiền và tên merchant, duyệt tay 100% trước khi gửi; người dùng tự chọn Áp dụng, Bỏ qua hoặc Tạm tắt | Không cần: điểm xuất phát | Dữ liệu: 25 ca synthetic và 120 giao dịch mẫu (eval/benchmark.csv). Hạ tầng: web demo và log trace từng lượt. Tuân thủ: nhãn tương tác AI (Điều 11 Luật AI), chưa dùng sao kê thật chưa ẩn danh. Con người: 1 chuyên viên QA duyệt tay 100% ca thử kín | 100% | Chuyên viên QA nội bộ |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi cảnh báo cho giao dịch thuộc từ điển merchant chuẩn và qua lớp hậu kiểm số liệu; giữ lại ca merchant lạ hoặc sát biên để duyệt | QA duyệt toàn bộ ca merchant lạ hoặc nghi ngờ và kiểm tra mẫu ngẫu nhiên; người dùng vẫn tự chọn Áp dụng, Bỏ qua hoặc Tạm tắt | Trên ≥ 500 ca (bộ đề và chạy thử), tỷ lệ đúng số liệu ≥ 99% (nền 25/25 ở eval/report.md), 0 lỗi gợi ý cắt khoản thiết yếu và 0 ca lộ dữ liệu xem hộ trên ≥ 500 ca (chứng minh lỗi thật < 0,6%), tỷ lệ QA phải sửa < 15%; Trưởng sản phẩm xác nhận | Dữ liệu: mở rộng bộ đề ≥ 200 ca sao kê thật ẩn danh và từ điển merchant VN. Hạ tầng: hàng chờ duyệt ca merchant lạ và lớp hậu kiểm số liệu sau LLM. Tuân thủ: màn hình đồng ý xử lý dữ liệu (NĐ 356/2025) và khóa cứng user_id. Con người: QA trực hàng chờ, cài sẵn 5% ca sai mẫu chống duyệt cho có | 40% | Chuyên viên QA nội bộ |
| Mức 2 · Tự động một phần | Tự chuẩn hóa merchant, tự phát cảnh báo sớm và cá nhân hóa giờ nhắc cho phần lớn người dùng; tự chuyển hàng chờ khi gặp merchant mới, số tiền bất thường hoặc ca nhạy cảm (y tế, vay nợ) | QA chỉ xử lý các ca hệ thống chuyển lên và kiểm tra ngẫu nhiên định kỳ, không duyệt từng cảnh báo thường lệ | Trên ≥ 1.000 ca vận hành thực tế ở Mức 1, tỷ lệ đúng số liệu = 100% sau hậu kiểm, tỷ lệ ca đạt chuẩn ≥ 97% (vượt mốc 92% Lượt 2 ở eval/report.md), 0 lỗi gợi ý cắt khoản thiết yếu trên ≥ 1.000 ca (chứng minh lỗi thật < 0,3%), tỷ lệ bấm Áp dụng ≥ 35%, Tạm tắt < 15%; Trưởng sản phẩm và Phụ trách tuân thủ xác nhận | Dữ liệu: bộ đề hồi quy ≥ 500 ca cập nhật merchant mới hằng tháng. Hạ tầng: bảng giám sát thời gian thực và công tắc lùi nhanh về Mức 1. Tuân thủ: hoàn tất và duyệt hồ sơ phân loại rủi ro (Điều 9 Luật AI) và kiểm định phân tách user_id. Con người: quy trình trực ca ngoại lệ và lịch giữ kỹ năng cho QA | 10% | Chuyên viên QA và Phụ trách vận hành |
| Mức 3 · Tự động có giám sát | Vận hành trọn luồng cảnh báo sớm, tự cập nhật quy tắc chuẩn hóa merchant và điều chỉnh ngưỡng nhắc trong phạm vi không thiết yếu | Đội vận hành theo dõi bảng chỉ số sức khỏe, kiểm tra mẫu ngẫu nhiên 4% và xử lý khiếu nại hoặc ngoại lệ | Trên ≥ 3.000 ca vận hành liên tục ≥ 60 ngày ở Mức 2, tỷ lệ đạt chuẩn ≥ 98%, 0 lỗi gợi ý cắt khoản thiết yếu và 0 sự cố lộ dữ liệu trên ≥ 3.000 ca (chứng minh lỗi thật < 0,1%), tỷ lệ khiếu nại < 0,5%, Tạm tắt < 10%; Trưởng sản phẩm, Phụ trách kỹ thuật và Phụ trách tuân thủ xác nhận | Dữ liệu: tập kiểm thử tự động ≥ 1.000 ca và quy trình phản hồi báo lỗi. Hạ tầng: cảnh báo trôi chất lượng (drift) và kiểm toán tự động 100% phép tính. Tuân thủ: kiểm toán định kỳ 6 tháng theo Luật AI và NĐ 356/2025. Con người: trực xử lý sự cố và kiểm thử chéo chống thiên lệch tự động | 4% | Phụ trách vận hành |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 38
- Chi phí hạ tầng, công cụ khác mỗi việc: 500
- Số phút mỗi lần duyệt: 3
- Chi phí một giờ của người duyệt: 80.000
- Doanh thu hoặc giá trị mỗi việc: 5.000
- Nguồn các số trên: Chi phí mô hình 38đ quy đổi từ $0,0015/task thành công (tỷ lệ đạt 92% Lượt 2, model gemini-3.1-flash-lite, tỷ giá 25.500đ/USD) trong cost/cost-estimate.md; chi phí hạ tầng 500đ (ước lượng cá nhân: 1,5 triệu/tháng cho hosting, DB và logging chia cho 3.025 phiên/tháng ở kịch bản cơ sở 1.000 người dùng theo spec.md §2, §8); thời gian duyệt 3 phút và lương QA 80.000đ/giờ là ước lượng cá nhân; doanh thu 5.000đ/phiên là ước lượng cá nhân từ gói thuê bao 15.000đ/tháng chia 3,025 phiên/tháng (rất nhỏ so với giá trị giữ lại ước tính 280.000-420.000đ và 42 phút/tháng ở spec.md §2).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 4.538 | 9% |
| Mức 1 | 40% | 2.138 | 57% |
| Mức 2 | 10% | 938 | 81% |
| Mức 3 | 4% | 698 | 86% |

- Kết luận từ bảng C: Biên lợi nhuận đạt ngưỡng cần thiết ≥ 60% từ Mức 2 (81%, chi phí 938đ/phiên) và tối ưu ở Mức 3 (86%, chi phí 698đ/phiên); Mức 0 (biên 9%) phải giữ thật ngắn cho thử nghiệm kín và Mức 1 (biên 57%) là bước đệm tích lũy 1.000 ca thật, vì vậy Mức 2 là đích thương mại hóa chính.
