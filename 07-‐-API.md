# 07 - API


## Select Node and Related Children

```sql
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
```

