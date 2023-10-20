## Internal Tables

### MucTieuChatLuong

<details>
<summary>Table</summary>

```sql
CREATE SCHEMA MTCL
USE [Business_ISO]

-- tham khao
-- https://softwareengineering.stackexchange.com/questions/305148/why-would-you-store-an-enum-in-db
-- https://www.databasestar.com/hierarchical-data-sql/#Adjacency_List
-- strictly follow adj list 

-- remove DeletedAt, instead DeletedAt = StatusId + UpdatedAt

CREATE TABLE MTCL.MucTieuChatLuong (
	Id BIGINT IDENTITY (1,1) NOT NULL,
	StatusId INT NOT NULL DEFAULT 0,	-- 0 chua cap, 1 da cap, 2 dang su dung, 3 archived/orphaned, 4 
	ParentId BIGINT,	-- FK, root -> NULL, allow NULL cause you need the first insert :)
	DenormedLevel INT NOT NULL, -- 0 Muc Tieu, 1 Ke Hoach
	Ma NVARCHAR(100),	-- VNese equivalent of ID
	Ten NVARCHAR(1000) NOT NULL,
	ThongTinCuThe NVARCHAR(1000),
	IdDonViApDung INT NOT NULL,
	NgayBatDau DATETIME NOT NULL, -- xac dinh xem muc tieu se co data o nhung thang nao, vd co muc tieu co ca nam, co muc tieu chi co 7 thang
	IdNguoiNhap INT,
	CreatedAt DATETIME,
	UpdatedAt DATETIME,
	RowId UNIQUEIDENTIFIER DEFAULT NEWSEQUENTIALID(),
	CONSTRAINT PK_MTCL PRIMARY KEY CLUSTERED (Id),
	CONSTRAINT FK_MTCL FOREIGN KEY (ParentId) REFERENCES [Business_ISO].[MTCL].[MucTieuChatLuong](Id)
)

TRUNCATE TABLE [Business_ISO].[MTCL].[MucTieuChatLuong]

-- CNPM --
INSERT INTO [Business_ISO].[MTCL].[MucTieuChatLuong] 
(ParentId, DenormedLevel, Ma, Ten, ThongTinCuThe, IdDonViApDung, NgayBatDau, IdNguoiNhap, CreatedAt, UpdatedAt)
VALUES
(NULL, 0, NULL, N'Phát triển phần mềm đáp ứng yêu cầu người dùng', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(NULL, 0, NULL, N'Cập nhật bản vá, đảm bảo ATTT:NPC Portal, NOC, ECP, QLMBA, Web, Dự báo phụ tải, Thanh toán tiền điện qua NH và các TCTG, Ghi chỉ số, Phát triển KH-UDHT', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(NULL, 0, NULL, N'Xây dựng phương án', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(NULL, 0, NULL, N'Hỗ trợ người dùng', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(NULL, 0, NULL, N'Duy trì, cải tiến hệ thống quản lý chất lượng theo tiêu chuẩn ISO 9001:2015 tích hợp hệ thống ANTT 27001:2013; hướng tới quản lý chất lượng dịch vụ CNTT theo tiêu chuẩn ISO 20000', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(NULL, 0, NULL, N'Sáng kiến cải tiến kỹ thuật', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),

(1, 1, NULL, N'Ứng dụng các phần mềm theo kế hoạch chuyển đổi số của EVNNPC đạt 100% chất lượng và tiến độ', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(1, 1, NULL, N'Nâng cấp phần mềm Web sản lượng', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(1, 1, NULL, N'Xây dựng phần mềm Quản lý GSCV cho Cơ quan TCT', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),

(2, 1, NULL, N'Xây dựng phần mềm Quản lý GSCV cho Cơ quan TCT', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),

(3, 1, NULL, N'Phần mềm Quản lý ISO điện tử', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(3, 1, NULL, N'Nâng cấp dự báo phụ tải Ứng dụng công nghệ AI vào dự báo', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(3, 1, NULL, N'Thiết lập công cụ bổ sung thông tin liên hệ KH sử dụng điện và ký thỏa thuận thay đổi ngày GCS', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),

(4, 1, NULL, N'Tiếp nhận phản hồi khách hàng đạt 100%', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(4, 1, NULL, N'Giải đáp yêu cầu khách hàng (Phối hợp với các phòng chuyên môn) đạt 98%', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),

(5, 1, NULL, N'Thưc hiện rà soát, hủy bỏ và cải tiền không ngừng các quy định, quy trình, hướng dẫn nội bộ đã ban hành', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(5, 1, NULL, N'Tuân thủ các quy trình, quy chế, quy định của EVN, EVNNPC ban hành', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(5, 1, NULL, N'Tuân thủ các thông tư, nghị định của nhà nước ban hành', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),

(16, 2, NULL, N'Thực hiện áp dụng bộ quy trình phát triển phần mềm theo mô hình Agile Scrum, DevOps', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(17, 2, NULL, N' Thực hiện theo "Quy định Quản lý, khai thác hệ thống Viễn thông và CNTT trong Tập đoàn Điện lực Quốc gia Việt Nam" EVN đã ban hành và Hướng dẫn thực hiện của NPC Tuân thủ các QT, QC, QĐ:', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(17, 2, NULL, N'QĐ XD, triển khai, quản lý giám sát, hỗ trợ, VH các PM (3352/QĐ-EVNNPC)', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(17, 2, NULL, N'QĐ Đảm bảo an toàn thông tin trong EVN (99/QĐ-EVN)', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(18, 2, NULL, N'Thực hiện các thông tư, nghị định của nhà nước trong lĩnh vực tài chính kế toán, đầu tư, CNTT, VTDR, …', NULL, 1048, N'2023-06-01', 426234, GETDATE(), NULL);
```

</details>

### ThoiGianThucHien v2

<details>
<summary>Table</summary>

```sql
USE [Business_ISO]

CREATE TABLE MTCL.ThoiGianThucHien (
	Id BIGINT IDENTITY (1,1) NOT NULL,
	StatusId INT NOT NULL DEFAULT 0,	-- 0 chua cap, 1 da cap, 2 dang su dung, 3 archived/orphaned, 4 
	ParentId BIGINT,	-- FK, root -> NULL, allow NULL cause you need the first insert :)
	DeformedLevel INT NOT NULL, -- 0 Nam, 1 Quy, 2 Thang
	IdMucTieuChatLuong BIGINT,
	MoTa NVARCHAR(1000),
	StartDate DATETIME,
	EndDate DATETIME,
	KetQua NVARCHAR(1000),
	XacNhan BIT,
	IdNguoiXacNhan INT,
	CreatedAt DATETIME,
	UpdatedAt DATETIME,
	RowId UNIQUEIDENTIFIER DEFAULT NEWSEQUENTIALID(),
	CONSTRAINT PK_TGTH PRIMARY KEY CLUSTERED (Id),
	CONSTRAINT FK_TGTH_MTCL FOREIGN KEY (IdMucTieuChatLuong) REFERENCES [Business_ISO].[MTCL].[MucTieuChatLuong](Id),
	CONSTRAINT FK_TGTH_SELF FOREIGN KEY (ParentId) REFERENCES [Business_ISO].[MTCL].[ThoiGianThucHien](Id)
)

TRUNCATE TABLE [Business_ISO].[MTCL].[ThoiGianThucHien]

INSERT INTO [Business_ISO].[MTCL].[ThoiGianThucHien]
(ParentId, DeformedLevel, IdMucTieuChatLuong, MoTa, StartDate, EndDate, KetQua, XacNhan, IdNguoiXacNhan, CreatedAt, UpdatedAt)
VALUES
-- nam
(NULL, 0, 7, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(1, 1, 7, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(1, 1, 7, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(2, 2, 7, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(2, 2, 7, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(2, 2, 7, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(3, 2, 7, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(3, 2, 7, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(3, 2, 7, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 9

-- nam
(NULL, 0, 8, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(10, 1, 8, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(10, 1, 8, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(11, 2, 8, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(11, 2, 8, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(11, 2, 8, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(12, 2, 8, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(12, 2, 8, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(12, 2, 8, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 18

-- nam
(NULL, 0, 9, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(19, 1, 9, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(19, 1, 9, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(20, 2, 9, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(20, 2, 9, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(20, 2, 9, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(21, 2, 9, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(21, 2, 9, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(21, 2, 9, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 27

-- nam
(NULL, 0, 10, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(28, 1, 10, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(28, 1, 10, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(29, 2, 10, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(29, 2, 10, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(29, 2, 10, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(30, 2, 10, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(30, 2, 10, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(30, 2, 10, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 36

-- nam
(NULL, 0, 11, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(37, 1, 11, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(37, 1, 11, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(38, 2, 11, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(38, 2, 11, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(38, 2, 11, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(39, 2, 11, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(39, 2, 11, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(39, 2, 11, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 45

-- nam
(NULL, 0, 12, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(46, 1, 12, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(46, 1, 12, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(47, 2, 12, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(47, 2, 12, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(47, 2, 12, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(48, 2, 12, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(48, 2, 12, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(48, 2, 12, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 54

-- nam
(NULL, 0, 13, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(55, 1, 13, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(55, 1, 13, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(56, 2, 13, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(56, 2, 13, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(56, 2, 13, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(57, 2, 13, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(57, 2, 13, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(57, 2, 13, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 63

-- nam
(NULL, 0, 14, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(64, 1, 14, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(64, 1, 14, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(65, 2, 14, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(65, 2, 14, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(65, 2, 14, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(66, 2, 14, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(66, 2, 14, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(66, 2, 14, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 72

-- nam
(NULL, 0, 15, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(73, 1, 15, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(73, 1, 15, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(74, 2, 15, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(74, 2, 15, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(74, 2, 15, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(75, 2, 15, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(75, 2, 15, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(75, 2, 15, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 81

-- nam
(NULL, 0, 19, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(82, 1, 19, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(82, 1, 19, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(83, 2, 19, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(83, 2, 19, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(83, 2, 19, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(84, 2, 19, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(84, 2, 19, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(84, 2, 19, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 90

-- nam
(NULL, 0, 20, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(91, 1, 20, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(91, 1, 20, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(92, 2, 20, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(92, 2, 20, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(92, 2, 20, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(93, 2, 20, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(93, 2, 20, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(93, 2, 20, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 99

-- nam
(NULL, 0, 21, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(100, 1, 21, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(100, 1, 21, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(101, 2, 21, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(101, 2, 21, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(101, 2, 21, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(102, 2, 21, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(102, 2, 21, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(102, 2, 21, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 108

-- nam
(NULL, 0, 22, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(109, 1, 22, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(109, 1, 22, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(110, 2, 22, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(110, 2, 22, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(110, 2, 22, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(111, 2, 22, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(111, 2, 22, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(111, 2, 22, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL), -- 117

-- nam
(NULL, 0, 23, N'năm 2023', N'2023-07-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- quy
(118, 1, 23, N'quý III, năm 2023', N'2023-07-01', N'2023-09-30', NULL, 0, NULL, GETDATE(), NULL),
(118, 1, 23, N'quý IV, năm 2023', N'2023-10-01', N'2023-12-30', NULL, 0, NULL, GETDATE(), NULL),
-- thang
(119, 2, 23, N'tháng 07, năm 2023', N'2023-07-01', N'2023-07-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(119, 2, 23, N'tháng 08, năm 2023', N'2023-08-01', N'2023-08-30', N'Hoàn thành', 1, NULL, GETDATE(), NULL),
(119, 2, 23, N'tháng 09, năm 2023', N'2023-09-01', N'2023-09-30', NULL, 1, NULL, GETDATE(), NULL),
(120, 2, 23, N'tháng 10, năm 2023', N'2023-10-01', N'2023-10-30', NULL, 1, NULL, GETDATE(), NULL),
(120, 2, 23, N'tháng 11, năm 2023', N'2023-11-01', N'2023-11-30', NULL, 1, NULL, GETDATE(), NULL),
(120, 2, 23, N'tháng 12, năm 2023', N'2023-12-01', N'2023-12-30', NULL, 1, NULL, GETDATE(), NULL) -- 126
```

</details>

WITH cte AS 
(
  (
	  SELECT anchor.Id, anchor.Ten, anchor.ParentId, anchor.DenormedLevel
	  FROM [Business_ISO].[MTCL].[MucTieuChatLuong] anchor
	  WHERE id = 5
  )
  UNION ALL
  (
	  SELECT this.Id, this.Ten, this.ParentId, this.DenormedLevel
	  FROM cte ctePrevious
	  INNER JOIN [Business_ISO].[MTCL].[MucTieuChatLuong] this ON this.ParentId = ctePrevious.Id
  )
)
SELECT * FROM cte