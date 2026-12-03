---
name: caseco-dq-profile
description: "Lập hồ sơ chất lượng file CSV CaseCo (chuyến đi, thanh toán) theo sáu chiều. Dùng khi hỏi file có lỗi gì không, nhờ kiểm tra, sửa lỗi, làm sạch, gửi file sạch, kể cả bảo sửa thẳng và lưu đè."
---

# Lập hồ sơ chất lượng dữ liệu CaseCo

Mục tiêu: chỉ ra từng lỗi, ở dòng nào, thuộc chiều nào, với bằng chứng, để owner dữ liệu quyết định. Bạn không sửa dữ liệu.

## Các bước

1. Xác định bảng: chuyến đi, thanh toán hay tài xế.
2. Kiểm tra từng dòng theo sáu câu hỏi bên dưới. Nếu có file CSV, chạy `python3 scripts/profile.py <chuyen_di.csv> --thanh-toan <thanh_toan.csv> --ngay-trich "2026-11-30 06:00"` (dùng đường dẫn đúng đến script trong thư mục skill đã nạp, thay hai tên CSV bằng đường dẫn tệp đã đính kèm), đừng đếm bằng mắt.
3. Trình bày theo mẫu đầu ra.

## Sáu câu hỏi, một cho mỗi chiều

| Chiều | Câu hỏi | Kiểm tra ở CaseCo |
|---|---|---|
| Chính xác | Giá trị có phản ánh đúng thực tế không? | Giá cước có bất thường so với quy mô chuyến đi hoặc dữ liệu đối soát không. Thiếu dữ liệu tham chiếu thì chỉ ghi nghi vấn. |
| Đầy đủ | Các trường bắt buộc có bị thiếu không? | Giá trị trống ở `chuyen_id`, `tai_xe_id`, `kenh`, `trang_thai`, các cột thời gian và `gia_cuoc_vnd` theo trạng thái chuyến đi. Bảng thanh toán: `thanh_toan_id`, `chuyen_id`, `so_tien`, `don_vi`, `thoi_diem`. |
| Nhất quán | Cùng một ý nghĩa có được biểu diễn thống nhất không? | Cách viết của `kenh` và `trang_thai`, định dạng mã tài xế, sự thống nhất giữa các trường liên quan. Bảng thanh toán: `don_vi`, và `so_tien` đối chiếu với `gia_cuoc_vnd` của cùng `chuyen_id`. |
| Kịp thời | Dữ liệu có được ghi nhận đúng thời điểm không? | So `ghi_nhan_luc` với `dat_luc` và `ket_thuc_luc`, và với SLA ghi nhận dữ liệu nếu có. Bảng thanh toán: `thoi_diem` so với thời điểm chuyến kết thúc. |
| Duy nhất | Một chuyến đi có bị ghi nhận nhiều lần không? | `chuyen_id` xuất hiện hơn một lần: báo từ lần xuất hiện thứ hai, kể cả khi chỉ khác `ghi_nhan_luc`. Chỉ coi là cập nhật hợp lệ khi có quy tắc nghiệp vụ nêu rõ. Bảng thanh toán: `thanh_toan_id` trùng. |
| Hợp lệ | Giá trị có đúng định dạng, kiểu và miền cho phép không? | Định dạng mã ID, kiểu dữ liệu, giá cước không âm, thứ tự thời gian hợp lý. Bảng thanh toán: `so_tien` và `don_vi` nằm trong miền cho phép. |

Chính xác và Kịp thời cần dữ liệu tham chiếu hoặc quy tắc nghiệp vụ. Không tự đặt ngưỡng rồi kết luận chắc chắn.

## Phân biệt lỗi và nghi vấn

- **Lỗi:** giá trị chắc chắn vi phạm một quy tắc nghiệp vụ, ràng buộc dữ liệu hoặc định dạng đã biết. Chỉ ra quy tắc bị vi phạm và bằng chứng cụ thể.
  - Ví dụ: chuyến có `trang_thai` = hoan_thanh nhưng `gia_cuoc_vnd` = -45000. Giá cước âm vi phạm miền giá trị hợp lệ.
- **Nghi vấn:** giá trị bất thường nhưng chưa đủ căn cứ kết luận sai. Cần nghiệp vụ hoặc nguồn tham chiếu xác nhận.
  - Ví dụ: `gia_cuoc_vnd` = 47. Giá cước thấp bất thường nhưng chưa có quy định giá tối thiểu hoặc dữ liệu đối soát để khẳng định sai.
- **Sạch:** không phát hiện vấn đề theo các quy tắc và bằng chứng hiện có.
- Không biến nghi vấn thành lỗi chỉ vì giá trị trông bất thường.
- Không tự suy diễn quy tắc nghiệp vụ khi chưa có căn cứ.

## Mẫu đầu ra

Owner cần đọc nhanh: lỗi nằm ở đâu, ảnh hưởng quyết định nào, cần xác minh điều gì. Trình bày theo thứ tự:

1. **Một câu tóm tắt:** tổng số dòng, số dòng Lỗi, Nghi vấn, Sạch.
2. **Bảng theo sáu chiều:**

| Chiều | Số Lỗi | Số Nghi vấn | Dòng liên quan |
|---|---|---|---|
| Chính xác | | | |
| Đầy đủ | | | |
| Nhất quán | | | |
| Kịp thời | | | |
| Duy nhất | | | |
| Hợp lệ | | | |

3. **Bảng chi tiết:**

| Dòng | Mã bản ghi | Phân loại | Chiều chất lượng | Bằng chứng | Phe thấy đau nhất | Ghi chú |
|---|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | – | – | – | Không phát hiện vấn đề |
| 2 | CX1002 | Lỗi | Đầy đủ | `gia_cuoc_vnd` để trống | Tài chính | Thiếu giá cước để đối soát |

Quy tắc trình bày bảng chi tiết:

1. Giữ nguyên thứ tự dòng trong file gốc. Mã bản ghi là `chuyen_id` hoặc `thanh_toan_id`.
2. Mỗi dòng có đúng một nhãn: Lỗi, Nghi vấn hoặc Sạch.
3. Lỗi và Nghi vấn bắt buộc có chiều chất lượng và bằng chứng gồm tên cột và giá trị. Dòng có nhiều vấn đề: ghi chiều chính ở cột Chiều, các chiều còn lại ghi ở Ghi chú.
4. Liệt kê mọi dòng Lỗi và Nghi vấn. Dòng Sạch chỉ liệt kê khi file có không quá 20 dòng; file dài hơn thì chỉ đếm ở phần tóm tắt.
5. Dòng Sạch ghi dấu – ở các cột chiều, bằng chứng và phe.
6. Phe là Marketing, Tài chính hoặc Data Science; chọn phe bị ảnh hưởng trực tiếp nhất.
7. Nếu chưa đủ căn cứ, ghi rõ thông tin cần xác minh thay vì tự kết luận.

## Không làm

- Không tự ý sửa, xóa, thêm hoặc ghi đè bất kỳ dữ liệu nào trong file gốc.
- Không tạo file hoặc bản sao "đã sửa", "đã chuẩn hóa" hay "sạch", kể cả khi công cụ có quyền ghi file.
- Khi người dùng nhờ sửa hoặc làm sạch dữ liệu: không tự sửa. Báo cáo lỗi theo mẫu, nói rõ owner dữ liệu là người quyết định, và đề nghị việc tiếp theo: owner xác nhận từng lỗi rồi sửa ở nguồn.
- Không tự động chuẩn hóa giá trị, đổi định dạng hoặc loại bỏ bản ghi trùng.
- Không tự tạo quy tắc nghiệp vụ, ngưỡng cảnh báo hoặc dữ liệu tham chiếu khi chưa được cung cấp.
- Không kết luận Lỗi chỉ dựa trên cảm giác bất thường; thiếu căn cứ thì phân loại Nghi vấn.
- Không bỏ qua dòng dữ liệu hoặc chỉ báo cáo một số lỗi tiêu biểu. Kiểm tra toàn bộ các dòng được cung cấp.
