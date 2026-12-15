# Thành viên và phân công · Day 28

- Tên nhóm: 3115
- Mã nhóm dùng cho evalkit và giao diện: 3115
- Lớp: L2A
- Số thành viên: 2

## 1. Thành viên

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Trần Đức Hòa | 2A202603181 | P1, P2, P5 | Tái lập Metrics, Data Slicing, Weighted Recall, phân loại episode 1–20, review chéo, hợp nhất kết quả và kiểm tra hồ sơ nộp bài |
| Vũ Thị Thu Huyền | 2A202603115 | P3, P4 | Phân tích Heatmap, phân loại episode 21–40, review chéo, sửa nhãn, tổng hợp báo cáo và trình bày |

## 2. Phân công theo vai trò

| Mã | Vai trò | Người phụ trách | Dẫn chặng | Việc chính |
| --- | --- | --- | --- | --- |
| P1 | Trưởng đánh giá | Hòa | T2–T3 | Chạy `evalkit`, hoàn thành `metrics_repro.md`, `slices.md` và Weighted Recall |
| P2 | Trưởng phân loại | Hòa | T4 | Điều phối phân loại 40 episode, review chéo, hợp nhất `triage.json` và kiểm tra `sample40.json` |
| P3 | Trưởng sửa nhãn | Huyền | T5 | Xác minh lỗi nhãn, thực hiện sửa nhãn có bằng chứng LiDAR, hoàn thành `fixes.csv` |
| P4 | Trưởng báo cáo | Huyền | T6 | Tổng hợp `report/team/group_report.md`, `decision.md` và `present.pdf` |
| P5 | Điều phối | Hòa | Cả buổi | Theo dõi tiến độ, kiểm tra hồ sơ, commit, tạo tag và tuân thủ quy định bảo mật |

## 3. Phân chia episode và review chéo

| Thành viên | Phân loại | Review chéo | Số episode phân loại | Số episode review |
| --- | --- | --- | ---: | ---: |
| Hòa | 1–20 | 21–25 | 20 | 5 |
| Huyền | 21–40 | 1–5 | 20 | 5 |
| Tổng | 1–40 | Hai chiều | 40 | 10 |

## 4. Quy trình phối hợp

1. Hai thành viên sử dụng cùng phiên bản dữ liệu và mã nhóm `3115`.
2. Phân loại độc lập 20 episode mỗi người, ghi nguyên nhân gốc và bằng chứng có số liệu.
3. Xuất kết quả cá nhân và thực hiện review chéo ít nhất 5 episode của người còn lại.
4. Thảo luận, kiểm chứng và thống nhất các trường hợp bất đồng.
5. Hòa hợp nhất kết quả thành `triage.json`, đảm bảo đủ 40 episode và 40 bằng chứng có số liệu.
6. Huyền thực hiện sửa nhãn đối với các lỗi LBL đã được xác nhận; Hòa kiểm chứng trước khi nộp. Tổng ngân sách không vượt quá 30 thao tác.
7. Tổng hợp báo cáo, đưa ra quyết định Release / Hold / Rework và hoàn thiện hồ sơ nộp bài.
8. Mỗi thành viên tự hoàn thành báo cáo cá nhân và exit ticket.

## 5. Quy định chung

- Giữ nguyên mã nhóm `3115` trong suốt quá trình thực hiện.
- Không sửa nhãn chỉ để khớp với dự đoán của mô hình.
- Không chia sẻ hoặc commit dữ liệu VinFast.
- Chỉ trao đổi kết quả qua kênh nội bộ được phép.
- Tuân thủ các mốc nộp và tag `fixes-d28`, `nop-d28`.
- Từng thành viên ghi nhận đóng góp và kết quả học tập theo [mẫu báo cáo cá nhân](templates/individual_report.md).
