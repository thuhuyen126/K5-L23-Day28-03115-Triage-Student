# Báo cáo gửi đội mô hình — Nhóm 3115

## Kết luận ngắn (2 câu)

Đề xuất HOLD v2: Recall, Precision và tính liên tục tracking đều suy giảm, nổi bật nhất là class 5. Ưu tiên điều tra class 5 và tracker, đồng thời kiểm chứng nhãn và các tình huống LiDAR thưa trước khi đánh giá lại.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,38% (5683/6816), v2 = 79,78% (5438/6816); chênh lệch −3,59 điểm phần trăm (tính từ tỷ lệ chưa làm tròn).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số | Tỷ lệ |
| --- | ---: | ---: | ---: |
| MDL | 25 | 40 | 62,5% |
| LBL | 7 | 40 | 17,5% |
| SNS | 8 | 40 | 20,0% |
| PRC | 0 | 40 | 0% |

Mẫu có đủ 40 episode duy nhất và 40 evidence có số. Đây là phân bố trong mẫu v2 được chọn theo giao thức lab, không phải phân bố của mọi lỗi hay phần đóng góp vào chênh lệch Recall. Chưa đủ chứng cứ để quy phần chênh lệch theo nguyên nhân.

## Căn cứ sửa nhãn

Đã lập `fixes.csv` gồm 5/30 thao tác: 4 `set_size`, 1 `set_yaw`. Mục tiêu là hiệu chỉnh kích thước và hướng nhãn khi có căn cứ độc lập từ LiDAR, không ép nhãn khớp prediction.


## Phát hiện

| # | Nguyên nhân gốc / giả thuyết | Bằng chứng tổng hợp | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL (giả thuyết cần kiểm chứng) | Class 5 giảm 40,23 pp; IDSW 49 → 94; 25/40 episode được phân loại MDL | Audit class 5, detection và liên kết ID; đối chiếu nhãn | P0 |
| 2 | LBL (theo triage) | 7/40 episode; 5 thao tác sửa dự kiến | Review nhãn độc lập, xác nhận phép sửa; không sao chép prediction | P1 |
| 3 | SNS (giả thuyết quan sát) | 8/40 episode; nhóm 0–7 điểm chỉ đạt 8,22% → 8,00% | Kiểm tra visibility, che khuất và mật độ điểm; đánh giá lại trên nhãn đã QC | P1 |

## Recall có trọng số theo class

Trọng số class 1–5: 1, 1, 1, 2, 2; ưu tiên class 4–5 theo phương án của lab, dùng nhất quán cho cả hai bản.

| Bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | 7231 | 8658 | 83,52% |
| v2 | 6762 | 8658 | 78,10% |

Weighted Recall giảm 5,42 pp, so với Recall thường giảm 3,59 pp. IDSW báo riêng: 49 → 94; Frag: 207 → 225.

## Quyết định: HOLD v2

Chỉ xem xét release sau khi kiểm chứng nhãn, điều tra class 5 và tracking, rồi tái đánh giá cùng giao thức. Chi tiết: `ket-qua/decision.md`.
