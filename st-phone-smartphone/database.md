# Database

#### 🗄️ Automatic Database Setup (SQL)

**No manual SQL execution is required.**

All `ST_phone_*` database tables are created automatically by `oxmysql` on first server startup, including:

* Registered phone devices & IMEI/SIM records
* Assigned phone numbers & eSIM QR profiles
* Contacts, call logs, SMS threads, and app data

***

#### 📋 Database Requirements

| Requirement | Details                                                        |
| ----------- | -------------------------------------------------------------- |
| `oxmysql`   | Required and must start **before** `ST_phone` in `server.cfg`. |
| Engine      | MySQL 8.0+ / MariaDB 10.5+ recommended.                        |

> **Tip:** To reset a player's phone state without editing SQL tables manually, use the in-game `/phonewipe` command or `/phoneadmin` panel.
