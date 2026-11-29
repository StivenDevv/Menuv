# Database

## 🗄️ Automatic Database Setup (SQL)

No manual SQL import is required.

All **`lgadmin_*`** database tables are generated automatically by `oxmysql` on first server startup, storing:

* Persistent player bans, warns, and moderation history
* Staff ranks and permission mappings
* Admin reports, action logs, and web panel records

***

## 📋 Database Requirements

| Requirement | Details                                                        |
| ----------- | -------------------------------------------------------------- |
| `oxmysql`   | Required and must start **before** `ST_admin` in `server.cfg`. |
| Engine      | MySQL 8.0+ / MariaDB 10.5+ recommended.                        |
