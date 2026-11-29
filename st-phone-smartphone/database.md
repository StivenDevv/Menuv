# Database



```sql
CREATE TABLE IF NOT EXISTS `ST_phone_accounts` (
  `citizenid` VARCHAR(64) NOT NULL,
  `account_id` VARCHAR(32) NOT NULL,
  `username` VARCHAR(32) NOT NULL,
  `phone` VARCHAR(20) NOT NULL DEFAULT '',
  `pin` VARCHAR(10) NULL,
  `pin_len` TINYINT NOT NULL DEFAULT 0,
  `avatar` INT NOT NULL DEFAULT 1,
  `avatar_photo` LONGTEXT NULL,
  `device_id` VARCHAR(32) NOT NULL DEFAULT 'IP18PM-000001',
  `sim_id` VARCHAR(32) NOT NULL DEFAULT 'SIM-00000001',
  `settings` LONGTEXT NULL,
  `layout` LONGTEXT NULL,
  `face` LONGTEXT NULL,
  `last_seen` BIGINT NULL,
  `created` BIGINT NOT NULL,
  PRIMARY KEY (`citizenid`),
  KEY `phone` (`phone`),
  KEY `username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `ST_phone_contacts` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `owner` VARCHAR(64) NOT NULL,
  `name` VARCHAR(64) NOT NULL,
  `number` VARCHAR(20) NOT NULL,
  `avatar` VARCHAR(255) NULL,
  `avatar_photo` LONGTEXT NULL,
  `notes` TEXT NULL,
  `favorite` TINYINT NOT NULL DEFAULT 0,
  KEY `owner` (`owner`),
  KEY `number` (`number`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `ST_phone_calls` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `owner` VARCHAR(64) NOT NULL,
  `number` VARCHAR(20) NOT NULL,
  `name` VARCHAR(64) NULL,
  `outgoing` TINYINT NOT NULL DEFAULT 1,
  `answered` TINYINT NOT NULL DEFAULT 0,
  `video` TINYINT NOT NULL DEFAULT 0,
  `duration` INT NOT NULL DEFAULT 0,
  `status` VARCHAR(20) NULL,
  `created` BIGINT NOT NULL,
  KEY `owner` (`owner`),
  KEY `created` (`created`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `ST_phone_messages` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `app` VARCHAR(32) NOT NULL DEFAULT 'sms',
  `sender` VARCHAR(64) NOT NULL,
  `receiver` VARCHAR(64) NULL,
  `conversation_id` INT NULL,
  `type` VARCHAR(32) NOT NULL DEFAULT 'text',
  `content` TEXT NULL,
  `payload` LONGTEXT NULL,
  `read` TINYINT NOT NULL DEFAULT 0,
  `created` BIGINT NOT NULL,
  PRIMARY KEY (`id`),
  KEY `sender` (`sender`),
  KEY `receiver` (`receiver`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
