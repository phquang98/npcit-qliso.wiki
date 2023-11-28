# Nhập liệu lịch kiểm tra

- 2 bảng `[Business_ISO].[dbo].[LichKiemTraISO]` và `[Business_ISO].[dbo].[NoiDungDanhGia]`

Cach nhap

- dau tien, khi nhap Lich phai biet truoc co tong cong bao nhieu phong ban/don vi bi danh gia
- lich kiem tra khong phai la 1 tai nguyen, chi la 1 cot Ma_LichKiemTra, co bao nhieu phong ban bi kiem tra co bay nhieu records with same Ma_LichKiemTra
- KetQuaDanhGia la 0 neu co diem can khac phuc, con lai ok thi la 1
- Diem so 1 = M, 2 = m, 3 = OFI
- lúc mới tạo, cần chỉnh startDate < today() thì mới có thể lựa chọn đánh giá ở cái cog được
- when done, change TrangThai to 5 to be Hoàn tất