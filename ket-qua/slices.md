# Cắt lát — Nhóm 3115

Lệnh: `python local/analyze_slices.py`. Dùng cùng điều kiện lọc hộp nhãn ở v1/v2, BEV IoU ≥ 0,3, TP khi `lab_match >= 0`. Số điểm LiDAR lấy từ hộp nhãn (`src=label`). Các lát khác trục có thể chồng lấn; không cộng chúng lại.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Delta (pp) | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| Toàn bộ | Mọi hộp nhãn | 83,38% (5683/6816) | 79,78% (5438/6816) | -3,59 | Mức suy giảm gộp. |
| Khoảng cách 0–10 m | BEV, 0 ≤ d < 10 m | 92,31% (492/533) | 91,18% (486/533) | -1,13 | Suy giảm nhẹ. |
| Khoảng cách 10–20 m | BEV, 10 ≤ d < 20 m | 89,15% (1044/1171) | 80,79% (946/1171) | -8,37 | Giảm mạnh nhất trong các lát khoảng cách. |
| Khoảng cách 20–40 m | BEV, 20 ≤ d < 40 m | 83,98% (2234/2660) | 78,98% (2101/2660) | -5,00 | Giảm rõ. |
| Khoảng cách ≥40 m | BEV, d ≥ 40 m | 78,02% (1913/2452) | 77,69% (1905/2452) | -0,33 | Giảm nhẹ. |
| Điểm LiDAR 0–7 | n_points của hộp nhãn < 8 | 8,22% (73/888) | 8,00% (71/888) | -0,23 | Recall rất thấp ở cả hai bản. |
| Điểm LiDAR 8–19 | 8 ≤ n_points < 20 | 93,78% (1010/1077) | 91,46% (985/1077) | -2,32 | Giảm nhẹ. |
| Điểm LiDAR ≥20 | n_points ≥ 20 | 94,83% (4600/4851) | 90,33% (4382/4851) | -4,49 | Suy giảm ngay cả khi nhiều điểm. |
| Điểm LiDAR unknown | Không có n_points hợp lệ | N/A (0/0) | N/A (0/0) | N/A | Không có mẫu; N/A. |
| Đầu sequence | Frame 0–19 | 88,00% (2427/2758) | 83,76% (2310/2758) | -4,24 | Giảm nhiều nhất trong các lát thời gian. |
| Giữa sequence | Frame 20–39 | 83,16% (1808/2174) | 79,21% (1722/2174) | -3,96 | Giảm rõ. |
| Cuối sequence | Frame 40–59 | 76,86% (1448/1884) | 74,63% (1406/1884) | -2,23 | Recall thấp nhất trong các lát thời gian. |
| Gần gap | Trong phạm vi gần gap theo script (±1 frame quanh biên gap; nhóm xác nhận lại định nghĩa trong script) | 89,88% (968/1077) | 85,70% (923/1077) | -4,18 | Giảm; không đủ chứng cứ quy PRC. |
| Xa gap | Phần còn lại ngoài vùng gần gap | 82,16% (4715/5739) | 78,67% (4515/5739) | -3,48 | Vẫn suy giảm. |
| Class 1 | class_id nhãn = 1 | 82,84% (3808/4597) | 82,38% (3787/4597) | -0,46 | Giảm nhẹ. |
| Class 2 | class_id nhãn = 2 | 90,99% (202/222) | 90,99% (202/222) | +0,00 | Không đổi. |
| Class 3 | class_id nhãn = 3 | 80,65% (125/155) | 80,65% (125/155) | +0,00 | Không đổi. |
| Class 4 | class_id nhãn = 4 | 83,86% (1107/1320) | 82,80% (1093/1320) | -1,06 | Giảm nhẹ. |
| Class 5 | class_id nhãn = 5 | 84,48% (441/522) | 44,25% (231/522) | -40,23 | Suy giảm lớn nhất. |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5 giảm 40,23 pp, từ 84,48% (441/522) xuống 44,25% (231/522), chiếm 210/245 = 85,71% mức giảm TP ròng. Đây là ưu tiên điều tra; chưa xác định nguyên nhân gốc của toàn bộ mức giảm. Trong các lát khoảng cách, 10–20 m giảm 8,37 pp.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Nhóm 0–7 điểm LiDAR có Recall 8,22% và 8,00%, phù hợp giả thuyết hạn chế quan sát hoặc vấn đề nhãn; cần kiểm tra độc lập để xác định nguyên nhân. Nhóm ≥20 điểm vẫn giảm 4,49 pp. Nhóm xa gap cũng giảm 3,48 pp, nên chưa thể quy suy giảm cho cảm biến hay gián đoạn quy trình.

## Kiểm tra lỗi đồng thời theo thời gian

| Phiên bản | Số frame có ≥3 miss (gộp 5 sequence) | Tổng frame |
| --- | ---: | ---: |
| v1 | 132 | 300 |
| v2 | 171 | 300 |

V2 có thêm 39 frame có ít nhất 3 miss. Sự đồng thời là tín hiệu để kiểm tra nguyên nhân chung, không phải bằng chứng đủ để kết luận PRC.

## Recall có trọng số

Trọng số class nhãn 1–5 lần lượt là 1, 1, 1, 2, 2. Chọn để nhấn mạnh hai class ưu tiên theo phương án của lab, chưa phải trọng số an toàn được kiểm định độc lập.

| Bản | TP có trọng số | GT có trọng số | Weighted Recall |
| --- | ---: | ---: | ---: |
| v1 | 7231 | 8658 | 83,52% |
| v2 | 6762 | 8658 | 78,10% |

Weighted Recall giảm 5,42 pp, lớn hơn mức giảm Recall thường 3,59 pp. Không gộp IDSW vào Recall có trọng số.
