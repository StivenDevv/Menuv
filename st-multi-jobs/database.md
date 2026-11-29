# Database

## 🗄️ Database Setup (SQL)

`ST_Multijobs` uses **`oxmysql`** to persistently store each player's unlocked jobs, job grades, and permissions without losing progress when switching jobs.

***

## 📋 Database Requirements

| Requirement | Details                                                            |
| ----------- | ------------------------------------------------------------------ |
| `oxmysql`   | Required and must start **before** `ST_Multijobs` in `server.cfg`. |
| Engine      | MySQL 8.0+ / MariaDB 10.5+ recommended.                            |
