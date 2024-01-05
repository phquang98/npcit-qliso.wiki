# Nhập liệu danh mục tài liệu quản lý nội bộ (file Excel xanh lá cây)

## Bảng tra cứu

- [Admin_ISO].[dbo].[DM_USER]
  - ID Khiêm: 1331
  - ID Huyen: 1255
  - ID Dinh: 1351
  - ID TA: 426234
  - ID Thuan: 1384
- create ban ISO on web, ID: 131036
- DonVi
  - 132 NPCIT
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

<details>
<summary>Them SD1 SD2</summary>

```sql
USE [Business_ISO]

INSERT INTO [Business_ISO].[dbo].[Log_TrangThaiISO]
(
[Id_ISO]
,[TrangThai]
,[ThaoTac]
,[NgayCapNhat]
,[NguoiThaoTac]
,[Ghi_Chu]
)
VALUES
(10, 11, 11, N'2022-11-10' , 1255, NULL),
(10, 11, 11, N'2023-10-06' , 1255, NULL),
(23, 11, 11, N'2021-04-27' , 1255, NULL),
(59, 11, 11, N'2023-09-08' , 1255, NULL),
(83, 11, 11, N'2023-08-09' , 1255, NULL),
(87, 11, 11, N'2023-08-14' , 1255, NULL),
(88, 11, 11, N'2023-08-11' , 1255, NULL)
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
(1, N'Quy định quản lý tài sản thông tin', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-27', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'211/QĐ-NPCIT ngày 27/3/2023'),
(2, N'Quy trình xác định bối cảnh và đánh giá rủi ro', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-27', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'210/QĐ-NPCIT ngày 27/3/2023'),
(3, N'Quy trình xây dựng chính sách và mục tiêu chất lượng', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, NULL, 11, NULL, 1331, NULL, N'2023-05-08', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'397/QĐ-NPCIT ngày 8/5/2023'),
(4, N'Quy trình đánh giá nội bộ ANTT, CL, 5S', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, NULL, 11, NULL, 1331, NULL, N'2018-03-05', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'99/QĐ-NPCIT ngày 05/03/2018'),
(5, N'Quy trình kiểm soát sự không phù hợp và khắc phục', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, NULL, 11, NULL, 1331, NULL, N'2018-03-05', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'98/QĐ-NPCIT ngày 05/03/2018'),
(6, N'Quy trình họp xem xét của lãnh đạo về hệ thống an ninh thông tin, chất lượng, 5S', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, NULL, 11, NULL, 1331, NULL, N'2018-03-05', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'97/QĐ-NPCIT ngày 05/03/2018'),
(7, N'Sổ tay chất lượng', N'NoiDung', 131036, NULL, 1, NULL, 1, 1255, NULL, 11, NULL, 1331, NULL, N'2023-05-18', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'429/QĐ-NPCIT ngày 18/5/2023'),
--
(8, N'Hướng dẫn trình tự,thủ tục thực hiện các dự án đầu tư trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1041, NULL, 1, NULL, 4, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-24', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'93/QĐ-NPCIT ngày 24/2/2023'),
(9, N'Hướng dẫn trình tự thực hiện công tác khảo sát, tư vấn thiết kế dự án trong phòng Tích hợp hệ thống và tự động hóa', N'NoiDung', 1044, NULL, 1, NULL, 4, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-22', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'87/QĐ-NPCIT ngày 22/02/2023'),
(10, N'Quy định chi tiêu nội bộ trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1015, NULL, 1, NULL, 5, 1255, NULL, 11, NULL, 1331, NULL, N'2022-08-12', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'352/QĐ-NPCIT ngày 12/8/2022'),
-- VP
(11, N'Quy định tổ chức, quản lý hoạt động Cổng thông tin Điện tử Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1028, NULL, 1, NULL, 6, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-23', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'88/QĐ-NPCIT ngày 23/2/2023'),
(12, N'Quy định quản lý xe ô tô trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1028, NULL, 1, NULL, 6, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-22', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'519/QĐ-NPCIT ngày 22/6/2023'),
(13, N'Quy trình vận hành máy phát điện diesel trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1028, NULL, 1, NULL, 6, 1255, NULL, 11, NULL, 1331, NULL, NULL, N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, NULL),
(14, N'Hướng dẫn bộ mẫu văn bản trong Công ty Công nghệ thông tin Điện lực miền Bắc ', N'NoiDung', 1028, NULL, 1, NULL, 6, 1255, NULL, 11, NULL, 1331, NULL, N'2022-08-19', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'386/QĐ-NPCIT ngày 19/08/2022'),
(15, N'Hướng dẫn vận hành hệ thống báo cháy và chữa cháy tự động bằng khí trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1028, NULL, 1, NULL, 6, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-26', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'524/QĐ-NPCIT ngày 26/6/2023'),
(16, N'Nội quy bảo vệ bí mật nhà nước trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1028, NULL, 1, NULL, 6, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-01', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'117/QĐ-NPCIT ngày 1/3/2023'),
-- TCNS
(17, N'Quy định phân phối tiền lương', N'NoiDung', 1026, NULL, 1, NULL, 7, 1255, NULL, 11, NULL, 1331, NULL, N'2023-07-14', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'576/QĐ-NPCIT ngày 14/7/2023'),
(18, N'Quy định chức năng – nhiệm vụ các phòng/đơn vị trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1026, NULL, 1, NULL, 7, 1255, NULL, 11, NULL, 1331, NULL, NULL, N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, NULL),
(19, N'Quy định Phân công nhiệm vụ, trách nhiệm của Ban giám đốc công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1026, NULL, 1, NULL, 7, 1255, NULL, 11, NULL, 1331, NULL, NULL, N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, NULL),
(20, N'Quy trình tuyển dụng lao động trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1026, NULL, 1, NULL, 7, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-03', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'104/QĐ-NPCIT ngày 3/3/2023'),
(21, N'Quy trình chấm dứt hợp đồng lao động trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1026, NULL, 1, NULL, 7, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-27', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'123/QĐ-NPCIT ngày 27/2/2023'),
(22, N'Quy trình thực hiện công tác thi đua khen thưởng', N'NoiDung', 1026, NULL, 1, NULL, 7, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-08', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'159/QĐ-NPCIT ngày 8/3/2023'),
(23, N'Hướng dẫn thực hiện công tác cán bộ', N'NoiDung', 1026, NULL, 1, NULL, 7, 1255, NULL, 11, NULL, 1331, NULL, N'2021-04-06', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'229/QĐ-NPCIT ngày 6/4/2021'),
-- KHVT
(24, N'Quy trình thực hiện các danh mục chi phí sử dụng nguồn vốn SXKD Điện', N'NoiDung', 1022, NULL, 1, NULL, 8, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-06', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'477/QĐ-NPCIT ngày 6/6/2023'),
(25, N'Quy trình sản xuất kinh doanh dịch vụ khác trong  Công  ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1022, NULL, 1, NULL, 8, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-09', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'165/QĐ-NPCIT ngày 9/3/2023'),
(26, N'Quy trình mua sắm sử dụng nguồn vốn SXKD Điện', N'NoiDung', 1022, NULL, 1, NULL, 8, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-13', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'495/QĐ-NPCIT ngày 13/6/2023'),
(27, N'Hướng dẫn lập kế hoạch sản xuất kinh doanh và đầu tư xây dựng trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1022, NULL, 1, NULL, 8, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-22', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'85/QĐ-NPCIT ngày 22/2/2023'),
-- QLDV
(28, N'Quy trình quản lý danh mục và cam kết chất lượng dịch vụ CNTT trong công ty CNTT Điện lực miền Bắc', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-16', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'74/QĐ-NPCIT ngày 16/2/2023'),
(29, N'Quy trình quản lý yêu cầu dịch vụ CNTT trong công ty CNTT Điện lực miền Bắc', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-16', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'78/QĐ-NPCIT ngày 16/2/2023'),
(30, N'Quy trình quản lý tri thức dịch vụ CNTT trong công ty CNTT Điện lực miền Bắc', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-17', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'80/QĐ-NPCIT ngày 17/2/2023'),
(31, N'Quy trình quản lý sự cố dịch vụ CNTT', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2023-05-17', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'424/QĐ-NPCIT ngày 17/5/2023'),
(32, N'Quy trình triển khai dịch vụ phần mềm trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2023-05-24', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'442/QĐ-NPCIT ngày 24/5/2023'),
(33, N'Quy trình quản lý thay đổi dịch vụ CNTT', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2021-08-23', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'596/QĐ-NPCIT ngày 23/8/2021'),
(34, N'Quy trình vận hành phối hợp đấu nối đường truyền hệ thống thanh toán tiền điện', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2020-12-16', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'918/QĐ-NPCIT ngày 16/12/2020'),
(35, N'Quy trình thực hiện công tác hỗ trợ trực tiếp và bảo trì trong hợp đồng cung cấp dịch vụ CNTT ký với các đơn vị thành viên EVNNPC trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1047, NULL, 1, NULL, 10, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'481/QĐ-NPCIT ngày 7/6/2023'),
-- CNPM
(36, N'Quy trình kiểm thử tính năng phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1048, NULL, 1, NULL, 9, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-24', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'97/QĐ-NPCIT ngày 24/2/2023'),
(37, N'Quy trình phát triển bản vá lỗi phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1048, NULL, 1, NULL, 9, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-24', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'98/QĐ-NPCIT ngày 24/2/2023'),
(38, N'Quy trình tiếp nhận và quản lý mã nguồn phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1048, NULL, 1, NULL, 9, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-24', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'101/QĐ-NPCIT ngày 24/2/2023'),
-- VHPM
-- 39 -> 73
(39, N'Quy định quản lý, giám sát vận hành các phần mềm', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'190/QĐ-NPCIT ngày 7/3/2023'),
(40, N'Quy trình sao lưu, phục hồi dữ liệu', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'158/QĐ-NPCIT ngày 7/3/2023'),
-- VHPM
(41, N'Hướng dẫn thực hiện vận hành phần mềm Web xác nhận sản lượng và tính giá trị thanh toán phục vụ TTĐ', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-05-10', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'404/QĐ-NPCIT ngày 10/5/2023'),
(42, N'Hướng dẫn thực hiện vận hành phần mềm Quản lý Máy biến áp của EVNNPC trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-02', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'471/QĐ-NPCIT ngày 2/6/2023'),
(43, N'Hướng dẫn thực hiện vận hành phần mềm VEEAM BACKUP', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-17', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'131/QĐ-NPCIT ngày 17/3/2023'),
-- VHPM
(44, N'Hướng dẫn thực hiện vận hành CSDL DBTG SCADA', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'134/QĐ-NPCIT ngày 7/3/2023'),
(45, N'Hướng dãn thực hiện vận hành phần mềm IMIS 2', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'132/QĐ-NPCIT ngày 7/3/2023'),
(46, N'Hướng dẫn thực hiện vận hành CSDL DBTG BI', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'133/QĐ-NPCIT ngày 7/3/2023'),
(47, N'Hướng dẫn Vận hành DBTG DODEM', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'135/QĐ-NPCIT ngày 7/3/2023'),
(48, N'Hướng dẫn thực hiện vận hành CSDL DBTG KPI', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'136/QĐ-NPCIT ngày 7/3/2023'),
(49, N'Hướng dẫn thực hiện vận hành CSDL DBTG CMIS3-DR', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'137/QĐ-NPCIT ngày 7/3/2023'),
(50, N'Hướng dẫn thực hiện vận hành CSDL CMIS3-DBTG CSKH', N'NoiDung', 1046, NULL, 1, NULL, 12, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'138/QĐ-NPCIT ngày 7/3/2023'),
--
(51, N'Hướng dẫn thực hiện vận hành phần mềm CMIS', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'139/QĐ-NPCIT ngày 7/3/2023'),
(52, N'Hướng dẫn thực hiện vận hành phần mềm DOFFICE, LICHTUAN', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'130/QĐ-NPCIT ngày 7/3/2023'),
(53, N'Hướng dẫn thực hiện vận hành phần mềm ECP', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'127/QĐ-NPCIT ngày 7/3/2023'),
(54, N'Hướng dẫn thực hiện vận hành phần mềm ELNVOICE trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'128/QĐ-NPCIT ngày 7/3/2023'),
(55, N'Hướng dẫn thực hiện vận hành phần mềm ERP trong công ty CNTT Điện lực miền Bắc', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'140/QĐ-NPCIT ngày 7/3/2023'),
(56, N'Hướng dẫn thực hiện vận hành phần mềm EVNCA trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'129/QĐ-NPCIT ngày 7/3/2023'),
(57, N'Hướng dẫn thực hiện vận hành phần mềm GCS-UDHTNPC  trong Công ty CNTT Điện lực miền Bắc', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'141/QĐ-NPCIT ngày 7/3/2023'),
(58, N'Hướng dẫn thực hiện vận hành phần mềm HRMS', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'142/QĐ-NPCIT ngày 7/3/2023'),
(59, N'Hướng dẫn thực hiện vận hành phần mềm KHONO', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'155/QĐ-NPCIT ngày 7/3/2023'),
(60, N'Hướng dẫn thực hiện vận hành phần mềm KPI', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'156/QĐ-NPCIT ngày 7/3/2023'),
(61, N'Hướng dẫn thực hiện vận hành phần mềm MDMS', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'154/QĐ-NPCIT ngày 7/3/2023'),
(62, N'Hướng dẫn thực hiện vận hành phần mềm OMS', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'153/QĐ-NPCIT ngày 7/3/2023'),
(63, N'Hướng dẫn thực hiện vận hành phần mềm OTP', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'143/QĐ-NPCIT ngày 7/3/2023'),
(64, N'Hướng dẫn thực hiện vận hành phần mềm PMIS', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'144/QĐ-NPCIT ngày 7/3/2023'),
(65, N'Hướng dẫn thực hiện vận hành phần mềm PORTAL-INTERNET', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'145/QĐ-NPCIT ngày 7/3/2023'),
(66, N'Hướng dẫn thực hiện vận hành phần mềm SHQT', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'152/QĐ-NPCIT ngày 7/3/2023'),
(67, N'Hướng dẫn thực hiện vận hành phần mềm SLEARNING', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'146/QĐ-NPCIT ngày 7/3/2023'),
(68, N'Hướng dẫn thực hiện vận hành phần mềm SMARTEVN', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'157/QĐ-NPCIT ngày 7/3/2023'),
(69, N'Hướng dẫn thực hiện vận hành phần mềm TRACNGHIEM-NANGBAC', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'147/QĐ-NPCIT ngày 7/3/2023'),
(70, N'Hướng dẫn thực hiện vận hành phần mềm TTNB', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'148/QĐ-NPCIT ngày 7/3/2023'),
(71, N'Hướng dẫn thực hiện vận hành phần mềm TTHT', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'149/QĐ-NPCIT ngày 7/3/2023'),
(72, N'Hướng dẫn thực hiện vận hành phần mềm UDHT-KTGS', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'151/QĐ-NPCIT ngày 7/3/2023'),
(73, N'Hướng dẫn thực hiện vận hành phần mềm VHDN', N'NoiDung', 1046, NULL, 1, NULL, 11, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-07', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'150/QĐ-NPCIT ngày 7/3/2023'),
-- VHHT
(74, N'Quy định trực vận hành hạ tầng kỹ thuật VT&CNTT', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-23', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'90/QĐ-NPCIT ngày 23/02/2023'),
(75, N'Quy định bảo trì hạ tầng kỹ thuật viễn thông và công nghệ thông tin', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-01', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'115/QĐ-NPCIT ngày 1/3/2023'),
(76, N'Quy trình điều hành xử lý sự cố hạ tầng kỹ thuật VT&CNTT', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-23', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'91/QĐ-NPCIT ngày 23/02/2023'),
(77, N'Hướng dẫn thực hiện bảo trì thiết bị truyền dẫn SDH/DWDM', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-04-24', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'355/QĐ-NPCIT ngày 24/4/2023'),
(78, N'Hướng dẫn bảo trì thiết bị Switch, Router', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-21', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'198/QĐ-NPCIT ngày 21/3/2023'),
(79, N'Hướng dẫn bảo trì thiết bị máy chủ và lưu trữ', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-28', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'221/QĐ-NPCIT ngày 28/3/2023'),
(80, N'Hướng dẫn bảo trì thiết bị bảo mật', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-28', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'226QĐ-NPCIT ngày 28/3/2023'),
(81, N'Hướng dẫn bảo trì hệ thống hội nghị truyền hình', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-05-05', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'390/QĐ-NPCIT ngày 5/5/2023'),
(82, N'Hướng dẫn bảo trì hạ tầng kỹ thuật phòng máy', N'NoiDung', 1045, NULL, 1, NULL, 13, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-31', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'254/QĐ-NPCIT ngày 31/3/2023'),
-- CNHN
(83, N'Hướng dẫn quản lý vận hành và xử lý sự cố hệ thống cáp quang trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1029, NULL, 1, NULL, 14, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-10', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'54/QĐ-NPCIT ngày 10/2/2023'),
(84, N'Hướng dẫn bảo trì, bảo dưỡng máy hàn, máy đo cáp quang trong Công ty Công nghệ thông tin Điện lực miền Bắc', N'NoiDung', 1029, NULL, 1, NULL, 14, 1255, NULL, 11, NULL, 1331, NULL, N'2023-02-01', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'28/QĐ-NPCIT ngày 01/2/2023'),
-- CNHN
(85, N'Hướng dẫn quản lý, vận hành các hệ thống phần mềm thu thập dữ liệu công tơ điện tử 3 pha', N'NoiDung', 1029, NULL, 1, NULL, 15, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-10', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503', NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'170/QĐ-NPCIT ngày 10/3/2023'),
(86, N'Hướng dẫn lắp đặt, kiểm tra xử lý tại hiện trường cho công tác triển khai, vận hành các điểm đo thu thập dữ liệu công tơ điện tử', N'NoiDung', 1029, NULL, 1, NULL, 15, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-10', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'171/QĐ-NPCIT ngày 10/3/2023'),
-- ATTT
(87, N'Quy định tổ chức an ninh nội bộ', N'NoiDung', 1042, NULL, 1, NULL, 16, 1255, NULL, 11, NULL, 1331, NULL, N'2023-04-21', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'351/QĐ-NPCIT ngày 21/4/2023'),
(88, N'Quy trình vận hành hệ thống tài khoản đặc quyền', N'NoiDung', 1042, NULL, 1, NULL, 16, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-14', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'175/QĐ-NPCIT ngày 14/3/2023'),
(89, N'Quy trình phối hợp khắc phục lỗ hổng bảo mật', N'NoiDung', 1042, NULL, 1, NULL, 16, 1255, NULL, 11, NULL, 1331, NULL, N'2023-03-14', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'176/QĐ-NPCIT ngày 14/3/2023'),
(90, N'Quy trình phối hợp giám sát an toàn thông tin trong NPCIT', N'NoiDung', 1042, NULL, 1, NULL, 16, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-20', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'511/QĐ-NPCIT ngày 20/6/2023'),
(91, N'Quy trình phối hợp Xử lý an toàn thông tin trong NPCIT', N'NoiDung', 1042, NULL, 1, NULL, 16, 1255, NULL, 11, NULL, 1331, NULL, N'2023-06-19', N'132,1029,1041,1022,1026,1028,1047,1048,1046,1042,1015,1045,1044,131035,130503'
, NULL, NULL, NULL, 7, NULL, NULL, NULL, 0, NULL, NULL, N'510/QĐ-NPCIT ngày 19/6/2023')
```

</details>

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

--DECLARE @IdISO INT = 1
--DECLARE @IdISO INT = 2
--DECLARE @IdISO INT = 3
--DECLARE @IdISO INT = 4
--DECLARE @IdISO INT = 5
--DECLARE @IdISO INT = 8
--DECLARE @IdISO INT = 9
--DECLARE @IdISO INT = 10
--DECLARE @IdISO INT = 11
--DECLARE @IdISO INT = 12
--DECLARE @IdISO INT = 14
--DECLARE @IdISO INT = 16
--
--DECLARE @IdISO INT = 17
--DECLARE @IdISO INT = 20
--DECLARE @IdISO INT = 21
--DECLARE @IdISO INT = 22
--DECLARE @IdISO INT = 23
--
--DECLARE @IdISO INT = 27
--
--DECLARE @IdISO INT = 28
--DECLARE @IdISO INT = 29
--DECLARE @IdISO INT = 30
--DECLARE @IdISO INT = 31
--DECLARE @IdISO INT = 32
--DECLARE @IdISO INT = 33
--
--DECLARE @IdISO INT = 39
--DECLARE @IdISO INT = 40
-- VHHT
--DECLARE @IdISO INT = 75
--DECLARE @IdISO INT = 76
--DECLARE @IdISO INT = 74
--DECLARE @IdISO INT = 79
--DECLARE @IdISO INT = 80
--
--DECLARE @IdISO INT = 83
--DECLARE @IdISO INT = 85
--
--DECLARE @IdISO INT = 87
--DECLARE @IdISO INT = 88
--DECLARE @IdISO INT = 89
--DECLARE @IdISO INT = 90
DECLARE @IdISO INT = 91







-- tao enum giu id phong ban cua cac phong
DECLARE @EnumIdPhongBan TABLE (Id INT IDENTITY (1,1) NOT NULL,IdPhongBan INT)
INSERT INTO @EnumIdPhongBan (IdPhongBan)
-- order same as excel file
VALUES 
--(1028), (1026), (1022), (1041), (1015), (1044), (1042), (1047), (1048), (1046), (1045), (1029)
-- map theo cot excel (max 116), ngu loz danh so tt sai deo dung duoc
-- 11->17, 23 first
-- 20 
 --(1022), (1015), (1044), (1042), (1047), (1048), (1046), (1045), (1029)
-- 21 
 --(1022), (1041), (1015)
-- 25->27, 30 
 --(1026), (1022), (1041), (1015), (1044), (1042), (1047), (1048), (1046), (1045), (1029)
-- 34->38 
 --(1028), (1022), (1041), (1015), (1044), (1042), (1047), (1048), (1046), (1045), (1029)
-- 43 
 --(1028), (1026), (1041), (1015), (1044), (1042), (1047), (1048), (1046), (1045), (1029)
-- 46->51  
 --(1042), (1048), (1046), (1045), (1029)
-- 59,87 
 --(1045), (1029)
-- 96
 --(1046), (1045), (1029)
-- 97
 --(1042), (1047), (1048), (1046), (1029)
-- 98
 --(1044), (1042), (1047), (1048), (1046), (1029)
-- 101
 --(1047), (1048), (1046), (1029)
-- 102
 --(1042)
-- 106
 --(1022), (1015), (1045)
-- 109
 --(1046), (1045)
-- 112,113,115,116
 (1047), (1048), (1046), (1045), (1029)
-- 114
 --(1022), (1041), (1015), (1044), (1047), (1048), (1046), (1045), (1029)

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

```sql
-- cach thong minh hon
USE [Business_ISO]

-- liet ke bang ox cko
-- commend/uncommend tung dong de chay
DECLARE @IdISO INT = 6969, @PhamViApDungThucHien NVARCHAR(250) = N'1028, 1026, 1022, 1041, 1015, 1044, 1042, 1047, 1048, 1046, 1045, 1029'

-- voi moi dong, tao bang tmp chua 2 col, col 1 luon fix - chua cai id cua QuyTrinhISO, col 2 la tat ca phong ban co chu TH hoac PH
DECLARE @PhamViApDungByRow TABLE (Id_ISO INT, Id_DonVi INT)
INSERT INTO @PhamViApDungByRow (Id_ISO, Id_DonVi)
SELECT @IdISO AS Id, value FROM string_split(@PhamViApDungThucHien, N',')

--SELECT * FROM @PhamViApDungByRow

--SELECT * FROM [Business_ISO].[dbo].[DonVi_ApDung_ISO]
--WHERE Id_ISO = 6969

-- insert vao bang chinh
INSERT INTO [Business_ISO].[dbo].[DonVi_ApDung_ISO] 
(Id_ISO, Id_DonVi, NgayApDung, NguoiThaoTac)
SELECT Id_ISO, Id_DonVi, NULL AS NgayApDung, NULL AS NguoiThaoTac
FROM @PhamViApDungByRow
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
    --TRUNCATE TABLE [Business_ISO].[dbo].[QuyTrinh_ISO]
```

</details>

<details>
<summary>Create KyMaHieu Query (dups fixed)</summary>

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
(N'NPCIT.QLDV/QT.', 2, N'06', N'NPCIT.QLDV/QT.06', 3, 1255, N'Quy trình quản lý thay đổi dịch vụ CNTT', 1047, N'2023-11-01', 1),
(N'NPCIT.QLDV/QT.', 2, N'09', N'NPCIT.QLDV/QT.09', 3, 1255, N'Quy trình vận hành phối hợp đấu nối đường truyền hệ thống thanh toán tiền điện', 1047, N'2023-11-01', 1),
-- dong duoi da sua theo feedback 20231109 Huyen
(N'NPCIT.QLDV/QT.', 2, N'13', N'NPCIT.QLDV/QT.13', 3, 1255, N'Quy trình thực hiện công tác hỗ trợ trực tiếp và bảo trì trong hợp đồng cung cấp dịch vụ CNTT ký với các đơn vị thành viên EVNNPC trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1047, N'2023-11-01', 1),
--
(N'NPCIT.CNPM/QT.', 2, N'01', N'NPCIT.CNPM/QT.01', 3, 1255, N'Quy trình kiểm thử tính năng phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', 1048, N'2023-11-01', 1),
(N'NPCIT.CNPM/QT.', 2, N'02', N'NPCIT.CNPM/QT.02', 3, 1255, N'Quy trình phát triển bản vá lỗi phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', 1048, N'2023-11-01', 1),
(N'NPCIT.CNPM/QT.', 2, N'03', N'NPCIT.CNPM/QT.03', 3, 1255, N'Quy trình tiếp nhận và quản lý mã nguồn phần mềm của phòng CNPM trong Công ty CNTT Điện lực miền Bắc', 1048, N'2023-11-01', 1),
-- 
-- VHPM
(N'NPCIT.VHPM/QyĐ.', 1, N'01', N'NPCIT.VHPM/QyĐ.01', 3, 1255, N'Quy định quản lý, giám sát vận hành các phần mềm', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/QT.', 2, N'02', N'NPCIT.VHPM/QT.02', 3, 1255, N'Quy trình sao lưu, phục hồi dữ liệu', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'01', N'NPCIT.VHPM/HD.01', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm Web xác nhận sản lượng và tính giá trị thanh toán phục vụ TTĐ', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'02', N'NPCIT.VHPM/HD.02', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm Quản lý Máy biến áp của EVNNPC trong Công ty Công nghệ thông tin Điện lực miền Bắc', 1046, N'2023-11-01', 1),
-- khong co 03
(N'NPCIT.VHPM/HD.', 3, N'04', N'NPCIT.VHPM/HD.04', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm VEEAM BACKUP', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'05', N'NPCIT.VHPM/HD.05', 3, 1255, N'Hướng dẫn thực hiện vận hành CSDL DBTG SCADA', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'06', N'NPCIT.VHPM/HD.06', 3, 1255, N'Hướng dãn thực hiện vận hành phần mềm IMIS 2', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'07', N'NPCIT.VHPM/HD.07', 3, 1255, N'Hướng dẫn thực hiện vận hành CSDL DBTG BI', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'08', N'NPCIT.VHPM/HD.08', 3, 1255, N'Hướng dẫn Vận hành DBTG DODEM', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'09', N'NPCIT.VHPM/HD.09', 3, 1255, N'Hướng dẫn thực hiện vận hành CSDL DBTG KPI', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'10', N'NPCIT.VHPM/HD.10', 3, 1255, N'Hướng dẫn thực hiện vận hành CSDL DBTG CMIS3-DR', 1046, N'2023-11-01', 1),
--
(N'NPCIT.VHPM/HD.', 3, N'11', N'NPCIT.VHPM/HD.11', 3, 1255, N'Hướng dẫn thực hiện vận hành CSDL CMIS3-DBTG CSKH', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'12', N'NPCIT.VHPM/HD.12', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm CMIS', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'13', N'NPCIT.VHPM/HD.13', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm DOFFICE, LICHTUAN', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'14', N'NPCIT.VHPM/HD.14', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm ECP', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'15', N'NPCIT.VHPM/HD.15', 3, 1255, N' Hướng dẫn thực hiện vận hành phần mềm ELNVOICE  trong Công ty CNTT Điện lực miền Bắc', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'16', N'NPCIT.VHPM/HD.16', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm ERP trong công ty CNTT Điện lực miền Bắc', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'17', N'NPCIT.VHPM/HD.17', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm EVNCA trong Công ty CNTT Điện lực miền Bắc', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'18', N'NPCIT.VHPM/HD.18', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm GCS-UDHTNPC  trong Công ty CNTT Điện lực miền Bắc', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'19', N'NPCIT.VHPM/HD.19', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm HRMS', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'20', N'NPCIT.VHPM/HD.20', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm KHONO', 1046, N'2023-11-01', 1),
--
(N'NPCIT.VHPM/HD.', 3, N'21', N'NPCIT.VHPM/HD.21', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm KPI', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'22', N'NPCIT.VHPM/HD.22', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm MDMS', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'23', N'NPCIT.VHPM/HD.23', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm OMS', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'24', N'NPCIT.VHPM/HD.24', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm OTP', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'25', N'NPCIT.VHPM/HD.25', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm PMIS', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'26', N'NPCIT.VHPM/HD.26', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm PORTAL-INTERNET', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'27', N'NPCIT.VHPM/HD.27', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm SHQT', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'28', N'NPCIT.VHPM/HD.28', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm SLEARNING', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'29', N'NPCIT.VHPM/HD.29', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm SMARTEVN', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'30', N'NPCIT.VHPM/HD.30', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm TRACNGHIEM-NANGBAC', 1046, N'2023-11-01', 1),
--
(N'NPCIT.VHPM/HD.', 3, N'31', N'NPCIT.VHPM/HD.31', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm TTNB', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'32', N'NPCIT.VHPM/HD.32', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm TTHT', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'33', N'NPCIT.VHPM/HD.33', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm UDHT-KTGS', 1046, N'2023-11-01', 1),
(N'NPCIT.VHPM/HD.', 3, N'34', N'NPCIT.VHPM/HD.34', 3, 1255, N'Hướng dẫn thực hiện vận hành phần mềm VHDN', 1046, N'2023-11-01', 1),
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
(N'NPCIT.ATTT/QT.', 2, N'03', N'NPCIT.ATTT/QT.03', 3, 1255, N'Quy trình phối hợp giám sát an toàn thông tin trong NPCIT', 1042, N'2023-11-01', 1),
-- dong duoi da sua theo feedback 20231109 Huyen
(N'NPCIT.ATTT/QT.', 2, N'04', N'NPCIT.ATTT/QT.04', 3, 1255, N'Quy trình phối hợp Xử lý an toàn thông tin trong NPCIT', 1042, N'2023-11-01', 1)
```

</details>
