# Schema Design

Query tạo bảng và các câu query cơ bản

Tham khảo ở đây: [Link](https://docs.evn.com.vn/pages/viewpage.action?pageId=40899616)

Bảng 1: Bảng lưu trữ tài nguyên lĩnh vực

## Main Tables

<details open>
<summary>Main table</summary>



```sql
USE [Business_ISO]

CREATE TABLE DanhMucLinhVuc (
  ID INT IDENTITY (1,1) NOT NULL,
  MaLinhVuc NVARCHAR (50) NOT NULL,
  TenLinhVuc NVARCHAR (250),
  MoTa NVARCHAR (500),
  IdDonViQuanLy INT NOT NULL,
  CONSTRAINT PK_DMLV PRIMARY KEY CLUSTERED (ID),
  -- CONSTRAINT UC_MaLinhVuc UNIQUE (MaLinhVuc),
);

TRUNCATE TABLE [Business_ISO].[dbo].[DanhMucLinhVuc]

---

USE [Business_ISO]

INSERT INTO [Business_ISO].[dbo].[DanhMucLinhVuc] (MaLinhVuc, TenLinhVuc, MoTa, IdDonViQuanLy, DonViBanHanh, Id_LinhVucCha)
VALUES
-- based on http://homenpcit.npc.com.vn/Pages/danh-sach-tai-lieu-iso.aspx?alias=tin-noi-bo
-- general
(N'ISO', N'Tài liệu ISO', N'Tài liệu ISO', 132, N'NPCIT', 0),
(N'QTNV', N'Quy trình nghiệp vụ', N'Quy trình nghiệp vụ', 132, N'NPCIT', 0),
(N'TLVH', N'Tài liệu vận hành', N'Tài liệu vận hành', 132, N'NPCIT', 0),
-- specialized
(N'ĐTXD', N'Lĩnh vực ĐTXD', N'Lĩnh vực đầu tư xây dựng', 132, NULL, 2),
(N'TCKT', N'Lĩnh vực TCKT', N'Lĩnh vực tài chính kế toán', 132, NULL, 2),
(N'VP', N'Lĩnh vực văn phòng', N'Lĩnh vực văn phòng', 132, NULL, 2),
(N'TCNS', N'Lĩnh vực TCNS', N'Lĩnh vực tổ chức nhân sự', 132, NULL, 2),
(N'KHVT', N'Lĩnh vực KHVT', N'Lĩnh vực kế hoạch vật tư', 132, NULL, 2),
(N'PTPM', N'Phát triển phần mềm', N'Phát triển phần mềm', 132, NULL, 3),
(N'QLDV', N'Quản lý dịch vụ', N'Quản lý dịch vụ', 132, NULL, 3),
(N'VHPM', N'Vận hành phần mềm', N'Vận hành phần mềm', 132, NULL, 3),
(N'VHCSDL', N'Vận hành CSDL', N'Vận hành cơ sở dữ liệu', 132, NULL, 3),
(N'VHHT', N'Vận hành hạ tầng VT&CNTT', N'Vận hành hạ tầng Viễn thông & Công nghệ thông tin', 132, NULL, 3),
(N'VHCQ', N'Vận hành cáp quang', N'Vận hành cáp quang', 132, NULL, 3),
(N'VHHTĐX', N'Vận hành hệ thống đo xa', N'Vận hành hệ thống đo xa', 132, NULL, 3),
(N'ATTT', N'Quy trình ATTT', N'Quy trình an toàn thông tin', 132, NULL, 3),
(N'EVN', N'EVN', N'Tài liệu bên ngoài do EVN ban hành', 132, NULL, 0),
(N'EVNNPC', N'Tài liệu EVNNPC ban hành', N'Tài liệu EVNNPC Ban hành', 132, N'EVNNPC', 0)

```

</details>

## Aux Tables