# Tái lập số liệu — Nhóm 3115

Lệnh đã chạy:

```powershell
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --v1 --iou 0.5
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 pp | 5683/6816 | Khớp ở độ chính xác công bố |
| Recall | v2 | 79,8% | 79,8% | 0 pp | 5438/6816 | Khớp ở độ chính xác công bố |
| Precision | v1 | 96,8% | 96,8% | 0 pp | 5683/5869 | Khớp |
| Precision | v2 | 95,9% | 95,9% | 0 pp | 5438/5673 | Khớp |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện | Khớp |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện | Khớp |
| Frag | v1 | 207 | 207 | 0 | 207 sự kiện | Khớp |
| Frag | v2 | 225 | 225 | 0 | 225 sự kiện | Khớp |

Recall = TP / tổng số hộp nhãn; Precision = TP / tổng số hộp dự đoán. IDSW đếm sự kiện đổi ID khớp, mặc định so với lần khớp trước đó của track nhãn (có thể qua frame không khớp); Frag đếm sự gián đoạn của track nhãn đã được theo dõi và được khớp lại, theo giao thức evalkit. Không chia trung bình tỷ lệ giữa các sequence.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức đã kiểm

- Ngưỡng chính: BEV IoU ≥ 0,3.
- Cách khớp: greedy one-to-one theo IoU trong từng frame; mỗi hộp chỉ được khớp tối đa một lần.
- Không xét class khi khớp; vì vậy Recall theo class dưới đây là Recall phát hiện trên nhóm class nhãn, không phải tỷ lệ phân loại đúng class.
- Gộp số đếm TP, GT, Pred, IDSW, Frag của 5 sequence; tính Recall và Precision từ tổng số đếm.
- Kết quả mặc định khớp toàn bộ số công bố. Hai phép thử thay đổi giao thức:

| Giao thức | Bản | TP | Recall | Precision | IDSW | Frag |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| IoU ≥ 0,5 | v1 | 5598 | 82,1% | 95,4% | 48 | 221 |
| IoU ≥ 0,5 | v2 | 5359 | 78,6% | 94,5% | 92 | 233 |
| IoU ≥ 0,3, consecutive IDSW | v1 | 5683 | 83,4% | 96,8% | 27 | 207 |
| IoU ≥ 0,3, consecutive IDSW | v2 | 5438 | 79,8% | 95,9% | 51 | 225 |

Ngưỡng IoU chặt hơn làm giảm Recall và Precision ở cả hai bản. Giới hạn IDSW ở các lần khớp liên tiếp làm số IDSW giảm nhưng không đổi Recall hay Precision. V2 vẫn kém v1 trong hai phép thử; không thể giải thích toàn bộ suy giảm chỉ bằng thay đổi giao thức.
