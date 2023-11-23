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