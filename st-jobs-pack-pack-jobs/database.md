# Database

## 🗄️ Database Setup (SQL)

`ST-PackJobs` uses **`oxmysql`** to store each player's job XP, unlocked levels, and completed job statistics persistently across restarts.

***

## 📋 Database Requirements

| Requirement | Details                                                           |
| ----------- | ----------------------------------------------------------------- |
| `oxmysql`   | Required and must start **before** `ST-PackJobs` in `server.cfg`. |
| Engine      | MySQL 8.0+ / MariaDB 10.5+ recommended.                           |
