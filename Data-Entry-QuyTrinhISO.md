# Nhập liệu data

- tạo ban ISO

## Bảng tra cứu

- [Admin_ISO].[dbo].[DM_USER]
  - ID Khiêm: 1331
  - ID Huyen: 1255
  - ID Dinh: 1351
  - ID TA: 426234
  - ID Thuan: 1384
- create ban ISO on web, ID: 131036
- DonVi
  - 1029 CNHN
  - 1041 QLDA
  - 1022 KHVT
  - 1026 TCNS
  - 1028 VP
  - 1047 QLDV
  - 1048 CNPM
  - 1046 VHPM
  - 1042 ATTT
  - 1015 TCKT
  - 1045 VHHT
  - 1044 THHT
  - 131036 ISONPCIT

## Supplement queries

<details>
<summary>Find ID phong ban</summary>

```sql
USE [Business_ISO]

-- search dept NPCIT
SELECT *
FROM [Admin_ISO].[dbo].[DM_DVQLY]
WHERE 
ParentId = 132 AND
(
MA_DVIQLY LIKE N'%ISO%' 
OR MA_DVIQLY LIKE N'QLDA'
OR MA_DVIQLY LIKE N'THHT'
OR MA_DVIQLY LIKE N'TCKT'
OR MA_DVIQLY LIKE N'VP'
OR MA_DVIQLY LIKE N'TCNS'
OR MA_DVIQLY LIKE N'KHVT'
OR MA_DVIQLY LIKE N'QLDV'
OR MA_DVIQLY LIKE N'CNPM'
OR MA_DVIQLY LIKE N'VHPM'
OR MA_DVIQLY LIKE N'VHHT'
OR MA_DVIQLY LIKE N'CNHN'
OR MA_DVIQLY LIKE N'ATTT'
)
```

</details>

## Core queries in [Business_ISO].[dbo].[QuyTrinh_ISO]

<details>
<summary>Query</summary>

```sql
USE [Business_ISO]

INSERT INTO [Business_ISO].[dbo].[QuyTrinh_ISO]
(
[Ma_QuyTrinh]
,[Ten_QuyTrinh]
,[NoiDung]
,[DonViBanHanh]
,[NgayHetHieuLuc]
,[FileDinhKem]
,[TCVN_ApDung]
,[LinhVuc]
,[NguoiTao]
,[NgayTao]
,[TrangThai]
,[NgayPheDuyet]
,[NguoiPheDuyet]
,[NgayHieuLuc]
,[NgayBanHanh]
,[DonViGopY]
,[LyDoKhongBanHanh]
,[CapTrinhDuyet]
,[HieuLucSauBanHanh]
,[NgayGopY]
,[NDHieuChinhByPheDuyet]
,[LyDoKhongPheDuyet]
,[NgayTrinhDuyet]
,[isUpdateFile]
,[DonViThamTra]
,[Id_LogThamTra]
,[VanBanBanHanh]
)
VALUES
(1, N'Quy định quản lý tài sản thông tin', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, 1331, NULL, N'2023-03-27', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'211/QĐ-NPCIT ngày 27/3/2023'),

(2, N'Quy trình xác định bối cảnh và đánh giá rủi ro', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, 1331, NULL, N'2023-03-27', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'210/QĐ-NPCIT ngày 27/3/2023'),

(3, N'Quy trình xây dựng chính sách và mục tiêu chất lượng', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, 1331, NULL, N'2023-05-08', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'397/QĐ-NPCIT ngày 8/5/2023'),

(4, N'Quy trình đánh giá nội bộ ANTT, CL, 5S', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, 1331, NULL, N'2023-05-08', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'99/QĐ-NPCIT ngày 05/03/2018'),

(5, N'Quy trình kiểm soát sự không phù hợp và khắc phục', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, 1331, NULL, N'2023-05-08', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'98/QĐ-NPCIT ngày 05/03/2018'),

(6, N'Quy trình họp xem xét của lãnh đạo về hệ thống an ninh thông tin, chất lượng, 5S', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, 1331, NULL, N'2023-05-08', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'97/QĐ-NPCIT ngày 05/03/2018'),

(7, N'Sổ tay chất lượng', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, 1331, NULL, N'2023-05-18', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'429/QĐ-NPCIT ngày 18/5/2023')


```

</details>

Sketch

- `(10, N'Ten_QuyTrinh', N'NoiDung', 99, N'NgayHetHieuLuc', 1, N'TCVN_ApDung', 1, 1255, N'NgayTao', 11, N'NgayPheDuyet', NULL, N'NgayHieuLuc', N'NgayBanHanh', N'DonViGopY'
, NULL, NULL, NULL, 7, NULL, NULL, N'NgayTrinhDuyet', 0, NULL, NULL, N'VanBanBanHanh'),`
- `(1, N'dsa', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, N'2023-05-08', 11, NULL, NULL, NULL, N'', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'VanBanBanHanh'),`

## Queries for KyMaHieu

<details>
<summary>Pham vi ap dung query</summary>

Cach dung script nay:

- chi chay duoc chieu ngang, chua chay duoc chieu doc
- muonchay chieu doc
  - xac dinh cac don vi nao ap dung -> tao EnumIdPhongBan tuong ung
  - thay doi @IdISO tuong ung

```sql
USE [Business_ISO]

DECLARE @IdISO INT = 1

-- tao enum giu id phong ban cua cac phong
DECLARE @EnumIdPhongBan TABLE (Id INT IDENTITY (1,1) NOT NULL,IdPhongBan INT)
INSERT INTO @EnumIdPhongBan (IdPhongBan)
-- order same as excel file
VALUES (1028), (1026), (1022), (1041), (1015), (1044), (1042), (1047), (1048), (1046), (1045), (1029)

-- SELECT * FROM @EnumIdPhongBan
-- run loop insert
DECLARE @counter INT = 1

WHILE @counter <= (SELECT COUNT(*) FROM @EnumIdPhongBan)
BEGIN
 DECLARE @tmp INT
 SET @tmp = (SELECT IdPhongBan FROM @EnumIdPhongBan WHERE Id = @counter)

 INSERT INTO [Business_ISO].[dbo].[DonVi_ApDung_ISO]
 (
 Id_ISO, Id_DonVi, NgayApDung, NguoiThaoTac
 )
 VALUES
 (
 @IdISO, @tmp, NULL, NULL
 )

 SET @counter = @counter + 1
END
```

</details>

<details>
<summary>View QuyTrinhISO with Ma</summary>

```sql
SELECT TOP (1000) a.[Id]
      ,b.ComputedMaHieu
      ,a.[Ten_QuyTrinh]
      ,a.[NoiDung]
      ,a.[DonViBanHanh]
      ,a.[NgayHetHieuLuc]
      ,a.[FileDinhKem]
      ,a.[TCVN_ApDung]
      ,a.[LinhVuc]
      ,a.[NguoiTao]
      ,a.[NgayTao]
      ,a.[TrangThai]
      ,a.[NgayPheDuyet]
      ,a.[NguoiPheDuyet]
      ,a.[NgayHieuLuc]
      ,a.[NgayBanHanh]
      ,a.[DonViGopY]
      ,a.[LyDoKhongBanHanh]
      ,a.[CapTrinhDuyet]
      ,a.[HieuLucSauBanHanh]
      ,a.[NgayGopY]
      ,a.[NDHieuChinhByPheDuyet]
      ,a.[LyDoKhongPheDuyet]
      ,a.[NgayTrinhDuyet]
      ,a.[isUpdateFile]
      ,a.[DonViThamTra]
      ,a.[Id_LogThamTra]
      ,a.[VanBanBanHanh]
  FROM [Business_ISO].[dbo].[QuyTrinh_ISO] a
  INNER JOIN [Business_ISO].[dbo].[DanhMucKyMaHieu] b ON b.Id = a.Ma_QuyTrinh
```

</details>

<details>
<summary>Query</summary>

```sql
USE [Business_ISO]

INSERT INTO Business_ISO.dbo.DanhMucKyMaHieu
(     
CumMa, IdLoaiMa, SoMa, ComputedMaHieu, StatusId, IdNguoiTao, MucDichSuDung, DenormedDonViSuDung, CreatedAt, IdLinhVuc
)
VALUES
(N'NPCIT.ISO/QyĐ.', 1, N'01', N'NPCIT.ISO/QyĐ.01', 3, 1255, N'Quy định quản lý tài sản thông tin ', 131036, N'2023-11-01', 1),
(N'NPCIT.ISO/QT.', 2, N'01', N'NPCIT.ISO/QT.01', 3, 1255, N'Quy trình xác định bối cảnh và đánh giá rủi ro', 131036, N'2023-11-01', 1),
(N'NPCIT.ISO/QT.', 2, N'02', N'NPCIT.ISO/QT.02', 3, 1255, N'Quy trình xây dựng chính sách và mục tiêu chất lượng', 131036, N'2023-11-01', 1),
(N'NPCIT.ISO/QT.', 2, N'03', N'NPCIT.ISO/QT.03', 3, 1255, N'Quy trình đánh giá nội bộ ANTT, CL, 5S', 131036, N'2023-11-01', 1),
(N'NPCIT.ISO/QT.', 2, N'04', N'NPCIT.ISO/QT.04', 3, 1255, N'Quy trình kiểm soát sự không phù hợp và khắc phục', 131036, N'2023-11-01', 1),
(N'NPCIT.ISO/QT.', 2, N'05', N'NPCIT.ISO/QT.05', 3, 1255, N'Quy trình họp xem xét của lãnh đạo về hệ thống an ninh thông tin, chất lượng, 5S', 131036, N'2023-11-01', 1),
(N'NPCIT.ISO/ST', 6, N'01', N'NPCIT.ISO/ST', 3, 1255, N'Sổ tay chất lượng', 131036, N'2023-11-01', 1),
--
(N'NPCIT.QLDA/HD.', 3, N'01', N'NPCIT.QLDA/HD.01', 3, 1255, N'Hướng dẫn trình tự, thủ tục thực hiện các dự án đầu tư trong Công ty Công nghệ thông tin Điện lực miền Bắc', 131036, N'2023-11-01', 1),
(N'NPCIT.THHT/HD.', 3, N'01', N'NPCIT.THHT/HD.01', 3, 1255, N'Hướng dẫn trình tự thực hiện công tác khảo sát, tư vấn thiết kế dự án trong phòng Tích hợp hệ thống và tự động hóa', 1044, N'2023-11-01', 1),
(N'NPCIT.TCKT/QyĐ.', 1, N'01', N'NPCIT.TCKT/QyĐ.01', 3, 1255, N'Quy định chi tiêu nội bộ trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1015, N'2023-11-01', 1),
--
(N'NPCIT.VP/QyĐ.', 1, N'01', N'NPCIT.VP/QyĐ.01', 3, 1255, N'Quy định tổ chức, quản lý hoạt động Cổng thông tin Điện tử Công ty Công nghệ thông tin Điện lực miền Bắc', 1028, N'2023-11-01', 1),
(N'NPCIT.VP/QyĐ.', 1, N'02', N'NPCIT.VP/QyĐ.02', 3, 1255, N'Quy định quản lý xe ô tô trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1028, N'2023-11-01', 1),
(N'NPCIT.VP/QT.', 2, N'01', N'NPCIT.VP/QT.01', 3, 1255, N'Quy trình vận hành máy phát điện diesel trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1028, N'2023-11-01', 1),
(N'NPCIT.VP/HD.', 3, N'01', N'NPCIT.VP/HD.01', 3, 1255, N'Hướng dẫn bộ mẫu văn bản trong Công ty Công nghệ thông tin Điện lực miền Bắc ', 1028, N'2023-11-01', 1),
(N'NPCIT.VP/HD.', 3, N'02', N'NPCIT.VP/HD.02', 3, 1255, N'Hướng dẫn vận hành hệ thống báo cháy và chữa cháy tự động bằng khí trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1028, N'2023-11-01', 1),
(N'NPCIT.VP/NQy.', 5, N'01', N'NPCIT.VP/NQy.01', 3, 1255, N'Nội quy bảo vệ bí mật nhà nước trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1028, N'2023-11-01', 1),
--
(N'NPCIT.TCNS/QyĐ.', 1, N'01', N'NPCIT.TCNS/QyĐ.01', 3, 1255, N'Quy định phân phối tiền lương', 1026, N'2023-11-01', 1),
(N'NPCIT.TCNS/QyĐ.', 1, N'02', N'NPCIT.TCNS/QyĐ.02', 3, 1255, N'Quy định chức năng – nhiệm vụ các phòng/đơn vị trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1026, N'2023-11-01', 1),
(N'NPCIT.TCNS/QyĐ.', 1, N'03', N'NPCIT.TCNS/QyĐ.03', 3, 1255, N'Quy định Phân công nhiệm vụ, trách nhiệm của Ban giám đốc công ty Công nghệ thông tin Điện lực miền Bắc', 1026, N'2023-11-01', 1),
(N'NPCIT.TCNS/QT.', 2, N'01', N'NPCIT.TCNS/QT.01', 3, 1255, N'Quy trình tuyển dụng lao động trong Công ty CNTT Điện lực miền Bắc', 1026, N'2023-11-01', 1),
(N'NPCIT.TCNS/QT.', 2, N'02', N'NPCIT.TCNS/QT.02', 3, 1255, N'Quy trình chấm dứt hợp đồng lao động trong Công ty CNTT Điện lực miền Bắc', 1026, N'2023-11-01', 1),
(N'NPCIT.TCNS/QT.', 2, N'03', N'NPCIT.TCNS/QT.03', 3, 1255, N'Quy trình thực hiện công tác thi đua khen thưởng', 1026, N'2023-11-01', 1),
(N'NPCIT.TCNS/HD.', 3, N'01', N'NPCIT.TCNS/HD.01', 3, 1255, N'Hướng dẫn thực hiện công tác cán bộ', 1026, N'2023-11-01', 1),
--
(N'NPCIT.KHVT/QT.', 2, N'01', N'NPCIT.KHVT/QT.01', 3, 1255, N'Quy trình thực hiện các danh mục chi phí sử dụng nguồn vốn SXKD Điện', 1022, N'2023-11-01', 1),
(N'NPCIT.KHVT/QT.', 2, N'02', N'NPCIT.KHVT/QT.02', 3, 1255, N'Quy trình sản xuất kinh doanh dịch vụ khác trong  Công  ty Công nghệ thông tin Điện lực miền Bắc', 1022, N'2023-11-01', 1),
(N'NPCIT.KHVT/QT.', 2, N'03', N'NPCIT.KHVT/QT.03', 3, 1255, N'Quy trình mua sắm sử dụng nguồn vốn SXKD Điện', 1022, N'2023-11-01', 1),
(N'NPCIT.KHVT/HD.', 3, N'01', N'NPCIT.KHVT/HD.01', 3, 1255, N'Hướng dẫn lập kế hoạch sản xuất kinh doanh và đầu tư xây dựng trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1022, N'2023-11-01', 1),
--
(N'NPCIT.QLDV/QT.', 2, N'01', N'NPCIT.QLDV/QT.01', 3, 1255, N'Quy trình quản lý danh mục và cam kết chất lượng dịch vụ CNTT trong công ty CNTT Điện lực miền Bắc', 1047, N'2023-11-01', 1),
(N'NPCIT.QLDV/QT.', 2, N'02', N'NPCIT.QLDV/QT.02', 3, 1255, N'Quy trình quản lý yêu cầu dịch vụ CNTT trong công ty CNTT Điện lực miền Bắc', 1047, N'2023-11-01', 1),
(N'NPCIT.QLDV/QT.', 2, N'03', N'NPCIT.QLDV/QT.03', 3, 1255, N'Quy trình quản lý tri thức dịch vụ CNTT trong công ty CNTT Điện lực miền Bắc', 1047, N'2023-11-01', 1),
(N'NPCIT.QLDV/QT.', 2, N'04', N'NPCIT.QLDV/QT.04', 3, 1255, N'Quy trình quản lý sự cố dịch vụ CNTT', 1047, N'2023-11-01', 1),
(N'NPCIT.QLDV/QT.', 2, N'05', N'NPCIT.QLDV/QT.05', 3, 1255, N'Quy trình triển khai dịch vụ phần mềm trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1047, N'2023-11-01', 1),
(N'NPCIT.QLDV/QT.', 2, N'06', N'NPCIT.QLDV/QT.06', 3, 1255, N'MucDichSuDung', 1047, N'2023-11-01', 1),
(N'NPCIT.QLDV/QT.', 2, N'09', N'NPCIT.QLDV/QT.09', 3, 1255, N'Quy trình vận hành phối hợp đấu nối đường truyền hệ thống thanh toán tiền điện', 1047, N'2023-11-01', 1),
-- 1 dong nhap sai dang cho phan hoi
--
(N'NPCIT.CNPM/QT.', 2, N'01', N'NPCIT.CNPM/QT.01', 3, 1255, N'Quy trình kiểm thử tính năng phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', 1048, N'2023-11-01', 1),
(N'NPCIT.CNPM/QT.', 2, N'02', N'NPCIT.CNPM/QT.02', 3, 1255, N'Quy trình phát triển bản vá lỗi phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', 1048, N'2023-11-01', 1),
(N'NPCIT.CNPM/QT.', 2, N'03', N'NPCIT.CNPM/QT.03', 3, 1255, N'Quy trình tiếp nhận và quản lý mã nguồn phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', 1048, N'2023-11-01', 1),
--
-- VHPM de lam cuoi
--
(N'NPCIT.VHHT/QyĐ.', 1, N'01', N'NPCIT.VHHT/QyĐ.01', 3, 1255, N'Quy định trực vận hành hạ tầng kỹ thuật VT&CNTT', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/QyĐ.', 1, N'02', N'NPCIT.VHHT/QyĐ.02', 3, 1255, N'Quy định bảo trì hạ tầng kỹ thuật viễn thông và công nghệ thông tin', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/QT.', 2, N'01', N'NPCIT.VHHT/QT.01', 3, 1255, N'Quy trình điều hành xử lý sự cố hạ tầng kỹ thuật VT&CNTT', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/HD.', 3, N'01', N'NPCIT.VHHT/HD.01', 3, 1255, N'Hướng dẫn thực hiện bảo trì thiết bị truyền dẫn SDH/DWDM', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/HD.', 3, N'02', N'NPCIT.VHHT/HD.02', 3, 1255, N'Hướng dẫn bảo trì thiết bị Switch, Router', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/HD.', 3, N'03', N'NPCIT.VHHT/HD.03', 3, 1255, N'Hướng dẫn bảo trì thiết bị máy chủ và lưu trữ', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/HD.', 3, N'04', N'NPCIT.VHHT/HD.04', 3, 1255, N'Hướng dẫn bảo trì thiết bị bảo mật', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/HD.', 3, N'05', N'NPCIT.VHHT/HD.05', 3, 1255, N'Hướng dẫn bảo trì hệ thống hội nghị truyền hình', 1045, N'2023-11-01', 1),
(N'NPCIT.VHHT/HD.', 3, N'06', N'NPCIT.VHHT/HD.06', 3, 1255, N'Hướng dẫn bảo trì hạ tầng kỹ thuật phòng máy', 1045, N'2023-11-01', 1),
--
(N'NPCIT.CNHN/HD.', 3, N'01', N'NPCIT.CNHN/HD.01', 3, 1255, N'Hướng dẫn quản lý vận hành và xử lý sự cố hệ thống cáp quang trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1029, N'2023-11-01', 1),
(N'NPCIT.CNHN/HD.', 3, N'02', N'NPCIT.CNHN/HD.02', 3, 1255, N'Hướng dẫn bảo trì, bảo dưỡng máy hàn, máy đo cáp quang trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1029, N'2023-11-01', 1),
(N'NPCIT.CNHN/HD.', 3, N'03', N'NPCIT.CNHN/HD.03', 3, 1255, N'Hướng dẫn quản lý, vận hành các hệ thống phần mềm thu thập dữ liệu công tơ điện tử 3 pha', 1029, N'2023-11-01', 1),
(N'NPCIT.CNHN/HD.', 3, N'04', N'NPCIT.CNHN/HD.04', 3, 1255, N'Hướng dẫn lắp đặt, kiểm tra xử lý tại hiện trường cho công tác triển khai, vận hành các điểm đo thu thập dữ liệu công tơ điện tử', 1029, N'2023-11-01', 1),
--
(N'NPCIT.ATTT/QyĐ.', 1, N'01', N'NPCIT.ATTT/QyĐ.01', 3, 1255, N'Quy định tổ chức an ninh nội bộ', 1042, N'2023-11-01', 1),
(N'NPCIT.ATTT/QT.', 2, N'01', N'NPCIT.ATTT/QT.01', 3, 1255, N'Quy trình vận hành hệ thống tài khoản đặc quyền', 1042, N'2023-11-01', 1),
(N'NPCIT.ATTT/QT.', 2, N'02', N'NPCIT.ATTT/QT.02', 3, 1255, N'Quy trình phối hợp khắc phục lỗ hổng bảo mật', 1042, N'2023-11-01', 1),
(N'NPCIT.ATTT/QT.', 2, N'03', N'NPCIT.ATTT/QT.03', 3, 1255, N'Quy trình phối hợp giám sát an toàn thông tin trong NPCIT', 1042, N'2023-11-01', 1)
-- 1 dong nhap sai dang cho phan hoi ??
```

</details>
