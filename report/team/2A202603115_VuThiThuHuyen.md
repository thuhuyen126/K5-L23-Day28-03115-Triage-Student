# Báo cáo cá nhân · Day 28

- MSSV: 2A202603115
- Họ và tên: Vũ Thị Thu Huyền
- Mã nhóm và vai trò: 3115 — P3 (Trưởng sửa nhãn), P4 (Trưởng báo cáo)

## Việc đã thực hiện

| Chặng | Công việc | Kết quả trong repo nhóm |
| --- | --- | --- |
| T4 | Rà soát lỗi theo frame và episode; phân loại episode 21–40, ghi nguyên nhân gốc và bằng chứng; review chéo theo phân công. | [triage.json](../../ket-qua/triage.json), [sample40.json](../../ket-qua/sample40.json) |
| T5 | Rà soát các trường hợp LBL và lập danh sách thao tác sửa nhãn trong ngân sách cho phép. | [fixes.csv](../../ket-qua/fixes.csv) |
| T6 | Tham gia tổng hợp kết quả đánh giá, phân loại nguyên nhân và đề xuất quyết định đối với v2. | [group_report.md](group_report.md), [decision.md](../../ket-qua/decision.md) |

## Kiểm chứng và điều đã học

- **Kết quả kiểm chứng:** Hồ sơ nhóm có đủ 40 episode, không trùng và khớp mẫu mã nhóm 3115; 40/40 bằng chứng chứa số. Review chéo đã hoàn thành theo xác nhận của nhóm. Phân bố nguyên nhân: MDL 25/40 (62,5%), LBL 7/40 (17,5%), SNS 8/40 (20%), PRC 0/40. Đây là kết quả trên mẫu v2, không phải tỷ lệ đóng góp vào mức suy giảm Recall toàn bộ dữ liệu.
- **Sửa nhãn:** Nhóm đã lập 5 thao tác trong `fixes.csv`, gồm 4 `set_size` và 1 `set_yaw`, sử dụng 5/30 thao tác cho phép. Kiểm tra số dòng và loại thao tác bằng PowerShell. Chưa có kết quả chấm từ coach để xác nhận mức độ khôi phục chất lượng nhãn.
- **Điều đã học:** Khi prediction khác nhãn, cần kiểm tra hình học, hướng, tính liên tục của ID và mức hỗ trợ từ LiDAR trước khi kết luận nguyên nhân. Chỉ sửa nhãn khi có căn cứ; không sao chép prediction làm nhãn chuẩn và không sửa cho đủ ngân sách. Đặc biệt, thao tác `set_size` ảnh hưởng toàn bộ track nên cần kiểm tra phạm vi tác động.

**Đề xuất cá nhân:** HOLD v2 vì Recall, Weighted Recall và độ ổn định tracking đều suy giảm; ưu tiên kiểm chứng các lỗi nhãn, phối hợp điều tra lỗi mô hình và đánh giá lại sau khi có kết quả chấm sửa nhãn.
