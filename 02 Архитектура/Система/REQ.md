```dataview
TABLE 
  file.link AS "Файл",
  id AS "ID",
  title AS "Название",
  type AS "Тип",
  priority AS "Приоритет",
  status AS "Статус"
FROM #req
SORT priority ASC
```
