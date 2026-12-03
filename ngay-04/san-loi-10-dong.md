# Phiếu săn lỗi · 10 dòng · Chu trình 1 · Cá nhân (Trịnh Ngọc Ninh)

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều | Bằng chứng | Phe thấy đau nhất |
|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | – | – | – |
| 2 | CX1002 | Lỗi | Đầy đủ | `gia_cuoc_vnd` để trống, trong khi `trang_thai` = hoan_thanh. Thiếu giá cước thì không đối soát được doanh thu. | Tài chính |
| 3 | CX1003 | Nghi vấn | Nhất quán | `kenh` = "Doi tac", khác "doi_tac" ở các dòng khác. Chưa có danh sách giá trị chuẩn nên chưa kết luận là lỗi. | Marketing |
| 4 | CX1004 | Lỗi | Hợp lệ | `dat_luc` = 2026-11-22 08:20, `ket_thuc_luc` = 2026-11-22 08:05: kết thúc trước khi đặt. | Data Science |
| 5 | CX1005 | Nghi vấn | Kịp thời | `ghi_nhan_luc` = 2026-11-25 10:15, muộn hơn 3 ngày so với `ket_thuc_luc` = 2026-11-22 09:01. Cần xác nhận SLA ghi nhận dữ liệu. | Marketing |
| 6 | CX1005 | Lỗi | Duy nhất | `chuyen_id` = CX1005 xuất hiện hai lần (dòng 5 và 6). | Tài chính |
| 7 | CX1007 | Nghi vấn | Chính xác | `gia_cuoc_vnd` = 47. Chưa có quy tắc giá tối thiểu để khẳng định sai. | Tài chính |
| 8 | CX1008 | Nghi vấn | Hợp lệ | `tai_xe_id` = TX0023-B, có hậu tố "-B". Cần xác nhận quy tắc định dạng mã tài xế. | Data Science |
| 9 | CX1009 | Lỗi | Hợp lệ | `ket_thuc_luc` = 2026-12-22 09:05, sau `ghi_nhan_luc` = 2026-11-22 09:06 gần một tháng: sai thứ tự thời gian. | Data Science |
| 10 | CX1010 | Lỗi | Hợp lệ | `gia_cuoc_vnd` = -45000: giá cước âm ở chuyến hoàn thành. | Tài chính |

**Cặp chấm chéo là:** Không có. Phiếu này làm cá nhân.
**Một dòng hai cặp ghi khác nhau, và nhóm chốt thế nào:** Không áp dụng, vì làm cá nhân nên chưa đổi phiếu với cặp nào.
