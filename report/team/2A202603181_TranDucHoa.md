# Báo cáo cá nhân · Day 28

- MSSV: 2A202603181
- Họ và tên: Trần Đức Hòa
- Mã nhóm và vai trò: 3115 — P1 (Trưởng đánh giá), P2 (Trưởng phân loại), P5 (Điều phối)

## Việc đã thực hiện

| Chặng | Công việc | Kết quả trong repo nhóm |
| --- | --- | --- |
| T1 | Thống nhất mã nhóm, phân công và quy trình phối hợp cho hai thành viên. | [TEAM.md](../../TEAM.md) |
| T2 | Chạy evalkit cho v1 và v2 trên 5 sequence; đối chiếu kết quả công bố; kiểm tra độ nhạy khi đổi ngưỡng IoU và cách đếm IDSW. | [metrics_repro.md](../../ket-qua/metrics_repro.md) |
| T3 | Tính Recall theo khoảng cách, số điểm LiDAR, class, vị trí thời gian và khoảng đứt dữ liệu; tính Weighted Recall. | [slices.md](../../ket-qua/slices.md) |
| T4 | Phân loại episode 1–20, review chéo theo phân công; hợp nhất kết quả hai thành viên và kiểm tra tính đầy đủ của hồ sơ. | [sample40.json](../../ket-qua/sample40.json), [triage.json](../../ket-qua/triage.json) |

## Kiểm chứng và điều đã học

- **Kết quả kiểm chứng:** Với BEV IoU ≥ 0,3, Recall gộp giảm từ 83,38% ở v1 xuống 79,78% ở v2 (giảm 3,59 điểm phần trăm, tính từ số liệu chưa làm tròn); IDSW tăng từ 49 lên 94. Kết quả tái lập khớp số công bố ở độ chính xác báo cáo. Khi dùng IoU ≥ 0,5, Recall lần lượt là 82,1% và 78,6%; khi chỉ đếm IDSW giữa các frame liên tiếp, số lần đổi ID là 27 và 51. Kết luận v2 suy giảm vẫn giữ nguyên.
- **Cắt lát:** Class 5 giảm Recall từ 84,48% xuống 44,25%. Với trọng số class 1–3 bằng 1 và class 4–5 bằng 2, Weighted Recall giảm từ 83,52% xuống 78,10%. Kết quả cho thấy cần ưu tiên điều tra class 5 thay vì chỉ nhìn Recall gộp.
- **Kiểm tra hồ sơ:** Dùng PowerShell so sánh danh sách episode trong hai file, xác nhận mã nhóm 3115, đủ 40 episode duy nhất và 40 bằng chứng chứa số, không có khác biệt về danh sách episode. Review chéo đã hoàn thành theo xác nhận của nhóm.
- **Điều đã học:** Số liệu đánh giá phụ thuộc giao thức matching và cách đếm sự kiện. Cần tách lỗi mô hình, lỗi nhãn, hạn chế cảm biến và lỗi quy trình bằng bằng chứng, không mặc định mọi sai khác so với nhãn đều là lỗi mô hình. Kiểm tra cấu trúc hồ sơ không thay thế kiểm chứng chất lượng phân loại.

**Đề xuất cá nhân:** HOLD v2, ưu tiên điều tra hồi quy class 5 và tính liên tục của tracking; đánh giá lại sau khi kiểm chứng nguyên nhân và nhận kết quả sửa nhãn từ coach.
