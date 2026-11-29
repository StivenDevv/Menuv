# Database

```sql
CREATE TABLE IF NOT EXISTS `prop_creator` (
    `id` VARCHAR(100) NOT NULL,
    `label` VARCHAR(100) NOT NULL,
    `model` VARCHAR(100) NOT NULL,
    `freeze` TINYINT(1) DEFAULT 1,
    `coords` TEXT NOT NULL,
    `rotation` TEXT NOT NULL,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
