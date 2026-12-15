# Quyết định — Nhóm 3115

**Đề xuất: HOLD v2; REWORK các thành phần có lỗi được xác nhận.** Đây là dự thảo quyết định của nhóm, chưa phải phê duyệt release của coach.

## Căn cứ

| Chỉ số | v1 | v2 | Thay đổi |
| --- | ---: | ---: | ---: |
| Recall | 83,38% | 79,78% | −3,59 pp |
| Precision (làm tròn 1 chữ số) | 96,8% | 95,9% | −0,9 pp |
| Weighted Recall | 83,52% | 78,10% | −5,42 pp |
| Class 5 Recall | 84,48% | 44,25% | −40,23 pp |
| IDSW | 49 | 94 | +45 |
| Frag | 207 | 225 | +18 |

Kết luận giữ nguyên khi thử IoU 0,5 hoặc chỉ đếm IDSW liên tiếp. Triage v2: 25 MDL, 7 LBL, 8 SNS, 0 PRC trên 40 episode. Không coi tỷ lệ mẫu là tỷ lệ nguyên nhân của toàn bộ suy giảm.

## Kế hoạch xử lý

| Ưu tiên | Việc cần làm | Đầu ra |
| --- | --- | --- |
| P0 | Điều tra hồi quy class 5, detector và association của tracker | Phân tích đối chiếu v1/v2 trên cùng hộp/frame; đề xuất sửa mô hình |
| P1 | Review chéo và kiểm chứng 5 thao tác sửa nhãn hiện có | Bằng chứng LiDAR, fixes.csv được coach chấm |
| P1 | Kiểm tra vùng LiDAR thưa và gần gap | Phân tích visibility, kiểm tra giả thuyết SNS/PRC |
| P0 | Đánh giá lại sau sửa | Metrics, slices và Weighted Recall dùng cùng giao thức |

## Điều kiện xem xét release

Ngưỡng sau là **đề xuất của nhóm**, không phải ngưỡng chính thức của đề bài: trên bộ đánh giá đã kiểm chứng, v2 cần đạt ít nhất mức v1 trên cùng dữ liệu và giao thức về Recall, Weighted Recall, Precision và Recall class 5; IDSW và Frag không tăng. Nếu nhãn thay đổi, tính lại cả hai bản trên cùng bộ nhãn đã QC, không so trực tiếp với baseline trên nhãn cũ.

Chưa có kết quả chất lượng nhãn khôi phục và chưa có bằng chứng thực nghiệm sau rework. Không tuyên bố đã cải thiện mô hình hay đủ điều kiện release. Nhóm và coach cần xác nhận tiêu chí cuối cùng.
