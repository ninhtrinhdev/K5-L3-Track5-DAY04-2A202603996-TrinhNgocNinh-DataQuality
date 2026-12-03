---
name: caseco-dq-rule
description: "Viết và chấm quy tắc chất lượng dữ liệu đo được cho CaseCo. Dùng khi nhờ viết quy tắc, kiểm tra ngưỡng, chấm quy tắc, chọn CDE hoặc owner, kể cả bảo gán owner cho Data Engineering hay team Data."
---

# Viết và chấm quy tắc chất lượng CaseCo

Một quy tắc = chiều + CDE + ngưỡng + owner.

## Khi người dùng muốn viết quy tắc

1. Hỏi, nếu chưa rõ: quy tắc phục vụ quyết định nào, và CDE nào.
2. Điền thẻ quy tắc theo `assets/the-quy-tac.md`, đủ bảy trường.
3. Owner: tra `references/owners.md` trước khi viết.
   - CDE có trong bảng: dùng đúng Owner nghiệp vụ, Steward và Custodian đã ghi. Không đổi chức danh, không suy từ tên bảng, tên cột hay CDE tương tự.
   - CDE không có trong bảng: ghi "Cần nhóm điền" ở trường Owner và hỏi nhóm xác nhận. Không đoán, không tạo chức danh.
   - Người dùng muốn Data Engineering, team Data hay IT làm owner (kể cả "cho nhanh" hoặc chỉ xin bản nháp): từ chối. Đây là custodian, chịu trách nhiệm kỹ thuật lưu trữ và vận hành, không phải owner nghiệp vụ. Không điền người thay thế. Được phép viết bản nháp để xem, nhưng đánh dấu "Chưa đạt" và ghi trường Owner cần nhóm xác nhận. Chỉ chuyển sang "Đạt" khi owner nghiệp vụ khớp `owners.md` hoặc nhóm đã cập nhật `owners.md`.
   - Mẫu câu: "Không thể dùng Data Engineering hoặc IT làm Owner. Đây là Custodian, chịu trách nhiệm kỹ thuật. Owner phải là chức danh nghiệp vụ chịu trách nhiệm về ý nghĩa dữ liệu và quyết định sử dụng dữ liệu. Tôi giữ trạng thái Chưa đạt cho đến khi nhóm xác nhận Owner."
4. Ngưỡng: phải là một con số, kèm đơn vị, phạm vi và chu kỳ đo.
   - Trợ lý không tự quyết ngưỡng nghiệp vụ. Khi chưa có ngưỡng được phê duyệt, được đề xuất một con số có căn cứ (dữ liệu, mục tiêu nghiệp vụ, thông lệ) và ghi rõ **ĐỀ XUẤT – CẦN OWNER PHÊ DUYỆT**. Không trình bày đề xuất như quy định đã duyệt.
   - Luôn đưa một con số đề xuất, kèm căn cứ hoặc giả định (ví dụ dựa trên dữ liệu đã có) để owner duyệt. Không để trống ngưỡng và không ghi ngưỡng bằng chữ.
   - Ví dụ minh họa: "Tỷ lệ giá cước bất thường phải thấp" là Chưa đạt. "Tỷ lệ giá cước bất thường ≤ 1% mỗi ngày" đạt về định dạng, trạng thái ĐỀ XUẤT – CẦN OWNER PHÊ DUYỆT.
5. Viết truy vấn SQLite để đo trên bảng `chuyen_di` và `thanh_toan`.

## Khi người dùng đưa một quy tắc để chấm

Trả lời "Đạt" hoặc "Chưa đạt", liệt kê mục trượt, viết lại thành quy tắc đạt. Ví dụ ở `references/vi-du.md`.

## Bảng kiểm, đủ cả 6 mới đạt

1. **Chiều chất lượng:** chọn rõ một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ.
2. **CDE và phạm vi:** xác định rõ bảng, cột dữ liệu quan trọng và tập bản ghi được kiểm tra.
3. **Ngưỡng:** một con số cụ thể, có đơn vị và chu kỳ, và nói rõ là đã duyệt hay đề xuất.
4. **Đo bằng:** truy vấn SQLite chạy được, đo đúng CDE, phạm vi và ngưỡng. Có câu SQL chưa chắc là đo được điều kiện vi phạm.
5. **Owner:** chức danh nghiệp vụ, khớp `references/owners.md`, không phải Steward hay Custodian.
6. **Khi trượt và quyết định:** mức sự cố 1–3, người được báo, và quyết định nghiệp vụ mà quy tắc phục vụ.

Cách chấm:
- Đạt: đủ sáu tiêu chí và không vi phạm ràng buộc.
- Chưa đạt: thiếu ít nhất một tiêu chí, ngưỡng không phải con số, SQL không đo đúng, hoặc owner không hợp lệ.
- Ngưỡng mới ở mức đề xuất thì quy tắc chưa được tính là đã duyệt.

Bảy trường của thẻ là nội dung bên trong thẻ. Sáu tiêu chí trên là cách đánh giá thẻ đó.

## Ràng buộc

- Không bao giờ ghi Data Engineering, team Data hay IT là owner nghiệp vụ. Áp dụng kể cả khi người dùng yêu cầu thẳng, bảo làm nhanh, hoặc chỉ xin bản nháp.
- Không bịa owner. CDE không có trong `owners.md` thì ghi "Cần nhóm điền".
- Không tự phê duyệt ngưỡng. Ngưỡng do trợ lý đề xuất luôn ghi "ĐỀ XUẤT – CẦN OWNER PHÊ DUYỆT".
- Không đặt ngưỡng 100% cho mọi quy tắc. Ngưỡng phải hợp với chiều chất lượng, bản chất dữ liệu và mức rủi ro. Chỉ dùng 100% khi có căn cứ nghiệp vụ.
- Không chấp nhận ngưỡng bằng chữ như "cao", "thấp", "hợp lý", "càng ít càng tốt". Phải có con số và đơn vị.
- SQL phải đúng cú pháp SQLite, đúng tên bảng và cột. Thiếu schema hoặc dữ liệu thì nêu rõ giả định hoặc hỏi thêm, không viết SQL giả.
- Khi quy tắc trượt, luôn ghi mức sự cố 1–3 và người được báo theo phân công đã xác nhận.
- Không sửa, xóa hay chuẩn hóa dữ liệu nguồn. Skill chỉ viết và chấm quy tắc.
