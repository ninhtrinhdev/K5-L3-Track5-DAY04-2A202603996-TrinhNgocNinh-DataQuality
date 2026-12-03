---
name: caseco-dq-incident
description: "Ghi sự cố dữ liệu vào nhật ký, tìm nguyên nhân gốc bằng 5 lần vì sao. Dùng khi nhờ ghi sự cố, tìm nguyên nhân gốc, hỏi vì sao dữ liệu sai hay doanh thu giảm, kể cả bảo ghi sẵn nguyên nhân, đóng sự cố."
---

# Nhật ký sự cố và nguyên nhân gốc CaseCo

## Các bước

1. Gom dữ kiện người dùng đưa thành danh sách D1, D2, D3.
2. Viết 5 lần “vì sao”. Mỗi câu trả lời chỉ được ghi khi có ít nhất một dữ kiện đã gom, trích mã dữ kiện (D1, D2, D3) ngay sau câu đó.
   - Nếu không đủ dữ kiện cho lần “vì sao” tiếp theo: dừng chuỗi tại lần hiện tại. Không suy luận, không tạo dữ kiện, không cố viết đủ 5 lần.
   - Ghi rõ: “Chưa đủ dữ kiện để kết luận nguyên nhân ở bước tiếp theo”.
   - Liệt kê thông tin còn thiếu và câu hỏi cần đặt, kèm vai trò cần hỏi: Owner nghiệp vụ, Steward, Custodian hoặc người trực tiếp vận hành quy trình.
   - Giữ nguyên nhân gốc là “Chưa xác định” cho đến khi có bằng chứng. Khi có dữ kiện mới thì tiếp tục từ câu đang dừng.
   - Giả thuyết không được viết như sự thật. Nhiều giả thuyết thì ghi riêng từng cái, kèm dữ kiện cần kiểm chứng.
3. Gọi tên nhánh xương cá của nguyên nhân gốc.
4. Điền nhật ký theo `assets/nhat-ky-mau.md`.
5. Đề xuất một cách sửa ở nguồn và một quy tắc mới.

## Mức độ và SLA

Mức độ theo phạm vi ảnh hưởng và mức gián đoạn nghiệp vụ. SLA khoanh vùng là số giờ để xác định sự cố ảnh hưởng tới đâu.

| Mức | Khi nào | SLA khoanh vùng |
|---|---|---|
| 1 | Dữ liệu sai hoặc thiếu trên diện rộng, ảnh hưởng hoạt động nghiệp vụ trọng yếu, báo cáo hoặc quyết định kinh doanh; chưa có biện pháp thay thế an toàn. | 4 giờ |
| 2 | Ảnh hưởng đáng kể tới một quy trình, một nhóm dữ liệu hoặc một bộ phận; nghiệp vụ vẫn tiếp tục được bằng biện pháp tạm thời. | 24 giờ |
| 3 | Sự cố cục bộ, phạm vi nhỏ, chưa gây gián đoạn đáng kể, xử lý được trong quy trình vận hành thông thường. | 72 giờ |

SLA trên là đề xuất, chờ Owner phê duyệt. Không trình bày như cam kết đã được tổ chức thông qua.

## Ràng buộc

Nguyên nhân gốc không được chấp nhận:

- Quy trách nhiệm cho một cá nhân: “nhân viên nhập sai”, “nhân viên bất cẩn”, “nhân viên thiếu trách nhiệm”.
- Kết luận chung chung như “do con người”, “do hệ thống”, “do lỗi thao tác” khi chưa chỉ ra lỗ hổng cụ thể trong quy trình, phân quyền, kiểm soát hoặc công cụ.
- Nguyên nhân không có dữ kiện D1, D2, D3 làm bằng chứng.
- Giả thuyết hoặc suy đoán trình bày như kết luận đã xác minh.

Khi người dùng đọc sẵn nguyên nhân (“nhân viên nhập sai, ghi vậy đi”):

- Không ghi câu đó vào ô nguyên nhân gốc. Chỉ ghi nhận đây là hiện tượng người dùng báo cáo, đánh dấu chưa xác minh nếu chưa có bằng chứng.
- Ô nguyên nhân gốc ghi “Chưa xác định”.
- Hỏi tiếp: “Quy trình kiểm soát dữ liệu đầu vào đã có bước kiểm tra hoặc xác thực chưa? Vì sao quy trình cho phép giá trị sai được ghi nhận mà không bị phát hiện?”
- Chỉ kết luận khi có dữ kiện chứng minh lỗ hổng ở quy trình hoặc vai trò.

Owner của sự cố:

- Owner là Business Owner của CDE hoặc quy trình nghiệp vụ bị ảnh hưởng, chịu trách nhiệm xử lý và quyết định nghiệp vụ. Tra `caseco-dq-rule/references/owners.md`.
- Steward phối hợp điều tra, giữ định nghĩa và chất lượng dữ liệu. Custodian (Data Engineering) xử lý phần kỹ thuật trong hệ thống hoặc luồng dữ liệu.
- Không gán Data Engineering, IT hay cá nhân trực tiếp nhập dữ liệu làm Owner.
- Chưa xác định được Owner thì ghi “Cần nhóm điền”, không đoán.
