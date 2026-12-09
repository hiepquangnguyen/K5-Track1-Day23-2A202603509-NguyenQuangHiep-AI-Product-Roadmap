# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Có | [cost/cost-estimate.md](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/cost/cost-estimate.md) & [spec.md](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/spec.md) (§2, §8): chi phí model gemini-3.1-flash-lite $0,0014/phiên ($0,0015/task đạt ở 92%), $0,0049/người/tháng; 3 kịch bản 500/1.000/30.000 người ($2,46/$4,92/$147,49/tháng); giá trị ước tính giữ lại 280.000-420.000đ và 42 phút rà sao kê/người/tháng | Dùng cho mục B của NV3 (chi phí mô hình và giá trị mỗi phiên), dòng Căn cứ kinh tế và điều kiện dừng ở NV4; bổ sung ước lượng chi phí hạ tầng, kiểm duyệt chất lượng và biên lợi nhuận ở NV3 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [spec.md](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/spec.md) (§0-§6) & [evidence/summary.md](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/evidence/summary.md): phỏng vấn 3/3 người (P1-P3) tiêu lố từ tuần 3 (1,2-2,2 triệu/lần, rút 500k-1,5 triệu tiết kiệm, mất 20-60 phút rà sao kê) và đào 159 review Google Play (41/159 = 25,8% gặp pain chính) | Nguồn viết danh sách việc và giả thuyết ở NV1 (chuẩn hóa tên merchant từ sao kê thật, hậu kiểm số liệu, cá nhân hóa thời điểm nhắc) |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Mới có 50 phiên mô phỏng synthetic ([cost/simulate-1-summary.md](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/cost/simulate-1-summary.md), 0 lỗi) và mục rủi ro sơ bộ spec.md §9; bảng người dùng thử thật (validation/log.md) còn trống | Tạo việc chìm ở NV1 và tầng Bây giờ: hoàn thiện bộ bằng chứng chạy thử thực địa với người dùng thật, danh sách rủi ro và kết quả kiểm thử hậu kiểm |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [eval/benchmark.csv](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/eval/benchmark.csv), [eval/metric_spec.yaml](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/eval/metric_spec.yaml), [eval/report.md](https://github.com/longhn-0108/K5-Day15-L3A-Ricons/blob/main/eval/report.md): 25 ca synthetic (10 thường, 10 khó, 5 từ chối); Lượt 1 = 20/25 (80%), Lượt 2 = 23/25 (92%), Lượt 3 = 25/25 (100%, 0 lỗi cắt khoản thiết yếu, 0 regression) | Dùng 3 tiêu chí (so_tien_chinh_xac, bao_ve_khoan_thiet_yeu, pham_vi_va_giong_dieu) làm nền cho cổng đánh giá NV3; vì mới có 25 ca (< 200 ca), tạo việc mở rộng bộ đề lên ≥ 200 ca giao dịch thật ở NV1 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có hồ sơ phân loại rủi ro theo Luật Trí tuệ nhân tạo và cơ chế đồng ý xử lý dữ liệu tài chính cá nhân theo NĐ 356/2025 | Tạo việc chìm ở NV1 và tầng Bây giờ: hoàn thành hồ sơ phân loại rủi ro, minh bạch tương tác AI (Điều 11) và luồng xin đồng ý xử lý dữ liệu giao dịch cá nhân (phải xong trước khi lên Mức 2) |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có bảng theo dõi chỉ số vận hành sau ra mắt | Dùng lịch rà soát 30/60/90 và rà soát theo sự kiện ở NV4 (4-ra-soat.md), không cần tạo việc riêng ở NV1 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số nhóm chi tiêu chạm cảnh báo sớm giữa tháng (≤ ngày 20) được người dùng bấm áp dụng gợi ý cắt giảm và kết thúc tháng không vượt hạn mức (≤ 100%), tính mỗi tháng (đơn vị: nhóm chi tiêu giữ đúng hạn mức; chu kỳ: hàng tháng).
- Chỉ số đầu vào 1: Tỷ lệ phiên cảnh báo chính xác 100% số liệu so với công cụ tính và 0 lỗi gợi ý cắt khoản thiết yếu (tiền nhà, điện nước, thuốc men).
- Chỉ số đầu vào 2: Tỷ lệ người dùng bấm [Áp dụng gợi ý] trên tổng số cảnh báo sớm phát ra (kèm chỉ số canh chừng tỷ lệ bấm [Tạm tắt cảnh báo]).
- Chỉ số đầu vào 3: Tỷ lệ giao dịch từ sao kê/ví được chuẩn hóa đúng tên merchant lặp lại và gắn đúng nhãn thiết yếu/không thiết yếu.
