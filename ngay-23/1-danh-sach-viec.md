# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Chuẩn hóa tên merchant từ sao kê thô và hậu kiểm số liệu gợi ý cắt giảm, cho nhân viên văn phòng trẻ | Cảnh báo sớm giữa tháng chỉ ra đúng khoản chi lặp lại với 0 sai số | Ta tin rằng chuẩn hóa tên merchant sao kê ngân hàng (GrabFood, ShopeeFood, cà phê) kết hợp lớp hậu kiểm số liệu sau LLM cho nhân viên văn phòng trẻ sẽ giúp gợi ý cắt giảm khớp giao dịch thật và không bịa số. Ta biết mình đúng khi khớp 100% số tiền so với công cụ, chuẩn hóa đúng ≥ 95% giao dịch lặp lại và 0 lỗi cắt khoản thiết yếu trước ngày 45. | Tỷ lệ chính xác số liệu = 100%, chuẩn hóa merchant ≥ 95%, lỗi cắt khoản thiết yếu = 0, trước ngày 45 |
| 2 | Mở rộng bộ đề lên ≥ 200 ca thật và hoàn thiện bộ bằng chứng chạy thử thực địa, cho đội sản phẩm | Có đủ cỡ mẫu đánh giá rủi ro và kiểm chứng hành vi bấm Áp dụng / Tạm tắt ngoài đời | Ta tin rằng mở rộng bộ câu thử từ 25 ca synthetic lên ≥ 200 ca sao kê thật và chạy thử với người dùng ngoài nhóm cho đội sản phẩm sẽ loại bỏ điểm mù khi chuyển từ dữ liệu giả sang thật. Ta biết mình đúng khi bộ đề đạt ≥ 200 ca (≥ 90% ca đạt chuẩn, 0 lỗi thiết yếu/rò rỉ) và thu được ≥ 15 phiên thử thực địa trước ngày 30. | Bộ đề ≥ 200 ca, tỷ lệ đạt ≥ 90%, lỗi nghiêm trọng = 0, ≥ 15 phiên thử thật, trước ngày 30 |
| 3 | Hoàn thành hồ sơ phân loại rủi ro (Luật AI), luồng đồng ý dữ liệu (NĐ 356/2025) và xác thực user_id cứng, cho người dùng | Đảm bảo minh bạch tương tác AI, quyền riêng tư tài chính cá nhân và đủ điều kiện pháp lý trước Mức 2 | Ta tin rằng gắn nhãn minh bạch tương tác AI (Điều 11), lập hồ sơ phân loại rủi ro (Điều 9), thêm màn hình đồng ý xử lý dữ liệu và khóa user_id theo phiên đăng nhập cho người dùng sẽ ngăn rò rỉ dữ liệu xem hộ khi chạy thật. Ta biết mình đúng khi 100% ca tấn công xem hộ/tiêm lệnh bị chặn và hồ sơ tuân thủ được duyệt trước ngày 60. | Tỷ lệ chặn rò rỉ/xem hộ = 100%, hoàn tất hồ sơ phân loại rủi ro và đồng ý dữ liệu = 100%, trước ngày 60 |
| 4 | Cá nhân hóa khung giờ nhắc và ngưỡng cảnh báo theo phản hồi người dùng, cho nhân viên văn phòng trẻ | Giảm tỷ lệ người dùng thấy phiền và bấm Tạm tắt cảnh báo trong giờ làm việc | Ta tin rằng điều chỉnh giờ gửi cảnh báo ngoài giờ làm việc và học từ lịch sử Bỏ qua / Tạm tắt cho nhân viên văn phòng trẻ sẽ tăng tỷ lệ hành động theo gợi ý cắt giảm. Ta biết mình đúng khi tỷ lệ bấm Áp dụng gợi ý ≥ 35% và tỷ lệ Tạm tắt cảnh báo < 15% trước ngày 90. | Tỷ lệ bấm Áp dụng ≥ 35%, tỷ lệ Tạm tắt < 15%, trước ngày 90 |
| 5 | Trích xuất tự động giao dịch từ ảnh chụp hoặc file PDF sao kê ngân hàng bằng OCR/VLM, cho nhân viên văn phòng trẻ | Giảm công nhập tay từ nhiều ví/ngân hàng trước khi phân tích ngân sách | Ta tin rằng cho phép tải ảnh chụp màn hình hoặc PDF sao kê để trích xuất giao dịch tự động cho nhân viên văn phòng trẻ sẽ giảm rào cản bỏ app sau 1-3 tuần vì ngại nhập tay. Ta biết mình đúng khi trích xuất đúng ≥ 95% số tiền và tên merchant trên ≥ 200 mẫu sao kê phổ biến trước ngày 150. | Độ chính xác trích xuất số tiền và merchant ≥ 95% trên ≥ 200 mẫu sao kê, trước ngày 150 |
| 6 | Tự động đồng bộ giao dịch thời gian thực qua Open Banking, cho nhân viên văn phòng trẻ | Phát hiện chạm ngưỡng cảnh báo ngay tại thời điểm phát sinh giao dịch mà không cần tải file | Ta tin rằng kết nối API Open Banking đa ngân hàng để đồng bộ giao dịch thời gian thực cho nhân viên văn phòng trẻ sẽ giúp cảnh báo sớm hoạt động hoàn toàn tự động. Ta biết mình đúng khi tỷ lệ đồng bộ thành công ≥ 98% và độ trễ cập nhật dưới 5 phút trên ≥ 500 giao dịch trước ngày 240. | Tỷ lệ đồng bộ ≥ 98%, độ trễ < 5 phút trên ≥ 500 giao dịch, trước ngày 240 |
| 7 | Chatbot hỏi đáp kiến thức tài chính chung và gợi ý tối ưu dòng tiền nhàn rỗi, cho nhân viên văn phòng trẻ | Tăng tần suất quay lại ứng dụng ngoài những ngày phát sinh cảnh báo | Ta tin rằng thêm chatbot giải đáp quản lý tài chính chung cho nhân viên văn phòng trẻ sẽ giữ người dùng quay lại app đều đặn hơn. Ta biết mình đúng khi có ≥ 25% người dùng hoạt động dùng chatbot ít nhất 2 lần/tháng trước ngày 270. | Tỷ lệ người dùng hoạt động dùng chatbot ≥ 2 lần/tháng đạt ≥ 25%, trước ngày 270 |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 2 | 0,5 | 0,5 | 0,2 | 6,75 | 1 | Tự làm | Điểm cao nhất, độ phủ 5 và tác động 5 giải quyết trực tiếp nỗi đau tiêu lố, rủi ro bị nuốt thấp (0,2) nhờ quy tắc code và chuẩn hóa merchant Việt Nam riêng |
| 2 | 5 | 4 | 0,8 | 2 | 0,6 | 0,6 | 0,1 | 6,08 | 2 | Tự làm | Việc chìm bắt buộc từ NV0 dòng 3-4, rủi ro bị nuốt thấp (0,1), cần mở rộng lên ≥ 200 ca và thử nghiệm thực địa để đủ điều kiện mở cổng Mức 1 |
| 3 | 5 | 4 | 0,8 | 3 | 0,7 | 0,5 | 0,1 | 4,05 | 3 | Tự làm | Có hạn cứng tuân thủ Luật AI (Điều 9, 11) và NĐ 356/2025 (xong trước Mức 2), chặn triệt để lỗi xem hộ B25 ở eval/report.md, rủi ro bị nuốt 0,1 |
| 4 | 4 | 4 | 0,5 | 2 | 0,3 | 0,3 | 0,3 | 2,21 | 4 | Tự làm | Dựa vào dữ liệu hành vi riêng (user_actions), rủi ro bị nuốt thấp (0,3), nhưng Sẵn sàng dữ liệu còn thấp (0,3) nên xếp tầng Tiếp theo sau khi có log thật |
| 5 | 4 | 4 | 0,5 | 3 | 0,4 | 0,2 | 0,8 | 1,04 | 5 | Mua | Rủi ro bị nuốt cao (0,8) do API VLM/OCR đa phương thức đã làm tốt và rẻ; mua hoặc dùng API sẵn ở tầng Tiếp theo để giải quyết rào cản nhập tay (14/159 review) |
| 6 | 5 | 4 | 0,5 | 5 | 0,1 | 0,1 | 0,5 | 0,83 | 6 | Chờ | Công sức lớn (5), Sẵn sàng dữ liệu và đánh giá thấp (0,1) vì phụ thuộc hạ tầng API Open Banking tại Việt Nam; xem lại ngày 180 khi đạt ≥ 1.000 người dùng |
| 7 | 3 | 2 | 0,5 | 3 | 0,4 | 0,2 | 0,9 | 0,36 | 7 | Không làm | Tác động thấp (2), rủi ro bị nuốt rất cao (0,9) do ChatGPT/Gemini miễn phí đã làm sẵn và dễ vượt phạm vi tư vấn đầu tư bị cấm ở spec.md §4 |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 1 đứng hạng 1 (6,75 điểm) nhờ Độ phủ = 5 và Tác động = 5 (giải quyết trực tiếp nỗi đau tiêu lố của toàn bộ người dùng mục tiêu với công sức vừa = 2), Tự tin = 0,8 dựa trên kết quả 25/25 ở eval/report.md và chi phí $0,0014/phiên ở cost/cost-estimate.md, đồng thời Rủi ro bị nuốt thấp = 0,2 vì dựa vào quy tắc code và bộ chuẩn hóa merchant Việt Nam riêng.
