# 07 - Schema Design

## Internal Tables

### MucTieuChatLuong

<details>
<summary>Table</summary>

```sql
USE [Business_ISO]

-- tham khao
-- https://softwareengineering.stackexchange.com/questions/305148/why-would-you-store-an-enum-in-db
-- https://www.databasestar.com/hierarchical-data-sql/#Adjacency_List
-- strictly follow adj list 

-- remove DeletedAt, instead DeletedAt = StatusId + UpdatedAt
-- remove HasChildren and Level, lets see if this bites my ass

CREATE TABLE MTCL.MucTieuChatLuong (
	Id BIGINT IDENTITY (1,1) NOT NULL,
	StatusId INT NOT NULL DEFAULT 0,	-- 0 chua cap, 1 da cap, 2 dang su dung, 3 archived/orphaned, 4 
	ParentId INT NOT NULL,	-- FK instead, root -> 0
	Ma NVARCHAR(100),	-- VNese equivalent of ID
	Ten NVARCHAR(500) NOT NULL,
	Nam INT NOT NULL,
	IdDonViApDung INT NOT NULL,
	NgayBatDau DATETIME NOT NULL, -- xac dinh xem muc tieu se co data o nhung thang nao, vd co muc tieu co ca nam, co muc tieu chi co 7 thang
	IdNguoiNhap INT,
	CreatedAt DATETIME,
	UpdatedAt DATETIME,
	RowId UNIQUEIDENTIFIER DEFAULT NEWSEQUENTIALID(),
	CONSTRAINT PK_MTCL PRIMARY KEY CLUSTERED (Id),
)

TRUNCATE TABLE [Business_ISO].[MTCL].[MucTieuChatLuong]

-- CNPM --
INSERT INTO [Business_ISO].[MTCL].[MucTieuChatLuong] 
(ParentId, Ma, Ten, Nam, IdDonViApDung, NgayBatDau, IdNguoiNhap, CreatedAt, UpdatedAt)
VALUES
(0, NULL, N'Phát triển phần mềm đáp ứng yêu cầu người dùng', 2023, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(0, NULL, N'Cập nhật bản vá, đảm bảo ATTT:NPC Portal, NOC, ECP, QLMBA, Web, Dự báo phụ tải, Thanh toán tiền điện qua NH và các TCTG, Ghi chỉ số, Phát triển KH-UDHT', 2023, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(0, NULL, N'Xây dựng phương án', 2023, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(0, NULL, N'Hỗ trợ người dùng', 2023, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(0, NULL, N'Duy trì, cải tiến hệ thống quản lý chất lượng theo tiêu chuẩn ISO 9001:2015 tích hợp hệ thống ANTT 27001:2013; hướng tới quản lý chất lượng dịch vụ CNTT theo tiêu chuẩn ISO 20000', 2023, 1048, N'2023-06-01', 426234, GETDATE(), NULL),
(0, NULL, N'Sáng kiến cải tiến kỹ thuật', 2023, 1048, N'2023-06-01', 426234, GETDATE(), NULL);
```

</details>


### Table 2