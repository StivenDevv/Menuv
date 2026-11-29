# Database

```sql
CREATE TABLE IF NOT EXISTS `multijobs` (
  `identifier` varchar(60) NOT NULL,
  `jobs` longtext NOT NULL,
  PRIMARY KEY (`identifier`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
