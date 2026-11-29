# Database

## 🗄️ Database Setup (SQL)

`ST_housing` uses **`oxmysql`** to persistently store all real estate data across restarts, including:

* Owned and listed properties, prices, entrances, and garage coordinates
* Keyholders, tenants, and door lock states
* Dynamic placed furniture coordinates and rotations
* Persistent house stashes and wardrobe storage

***

## 📋 Database Requirements

| Requirement | Details                                                          |
| ----------- | ---------------------------------------------------------------- |
| `oxmysql`   | Required and must start **before** `ST_housing` in `server.cfg`. |
| Engine      | MySQL 8.0+ / MariaDB 10.5+ recommended.                          |
