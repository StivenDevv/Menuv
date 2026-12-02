# Database

## Database

## 🗄️ Database | ST-motoresV2

Import `Install/sql.sql` into your MySQL/MariaDB database before starting the resource.

***

### SQL Schema (`Install/sql.sql`)

```sql
CREATE TABLE `vehicle_parts` (
  `id` int(11) NOT NULL,
  `plate` varchar(100) NOT NULL,
  `parts` longtext NOT NULL,
  `mileage` float NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `vehicle_parts`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `vehicle_parts`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=215;

CREATE TABLE IF NOT EXISTS `mechanic_society_funds` (
  `job_name` VARCHAR(50) NOT NULL,
  `amount` FLOAT NOT NULL DEFAULT 0,
  PRIMARY KEY (`job_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

***

### Tables Overview

| Table                        | Purpose                                                                                           | Creation                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `vehicle_parts`              | Stores installed parts, part health, and vehicle mileage per `plate`                              | Required via `Install/sql.sql`                          |
| `mechanic_society_funds`     | Fallback society balance storage per `job_name`                                                   | Included in `Install/sql.sql` & auto-created on startup |
| `mechanic_servicing_history` | Logs servicing actions (`identifier`, `mechanic`, `plate`, `mileage_km`, `serviced_part`, `date`) | Auto-created on server startup                          |
