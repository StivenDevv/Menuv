# Database

## 🗄️ Automatic Database Setup (SQL)

No manual SQL import is required.

The **`prop_creator`** database table is generated automatically by `oxmysql` on first server startup and persists all placed prop models, coordinates, rotations, and headings across server restarts.

***

## 📋 Database Requirements

| Requirement | Details                                                             |
| ----------- | ------------------------------------------------------------------- |
| `oxmysql`   | Required and must start **before** `ST_Propplacer` in `server.cfg`. |
| Engine      | MySQL 8.0+ / MariaDB 10.5+ recommended.                             |
