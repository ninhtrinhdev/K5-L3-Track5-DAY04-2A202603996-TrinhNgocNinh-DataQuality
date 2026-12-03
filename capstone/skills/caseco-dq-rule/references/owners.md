# Owner theo CDE · điền từ RACI Ngày 2 và catalog Ngày 3 của nhóm

| CDE | Owner nghiệp vụ | Steward | Custodian |
|---|---|---|---|
| chuyen_di.gia_cuoc_vnd | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Data Engineering |
| thanh_toan.so_tien, thanh_toan.don_vi | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Data Engineering |
| chuyen_di.trang_thai | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Data Engineering |
| chuyen_di.tai_xe_id | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Data Engineering |
| chuyen_di.kenh | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Data Engineering |

Ghi chú:

- Nguồn: bảng `chuyen_di` và `thanh_toan` ở catalog Ngày 3 (`capstone/catalog/README.md`, dòng 17 và 18).
- `chuyen_di.tai_xe_id` thuộc bảng `chuyen_di`, nên owner là Trưởng khối Vận hành. Hồ sơ tài xế (`tai_xe_ho_so`) là miền dữ liệu riêng của Trưởng nhóm Quản lý tài xế.
- `thanh_toan.don_vi` theo tên cột trong CSV tuần 48. Catalog Ngày 3 ghi là `don_vi_tien`; cần xác minh hai tên này là một cột.
