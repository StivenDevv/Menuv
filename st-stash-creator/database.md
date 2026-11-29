# Database

## 🗄️ Database Setup (SQL)

`ST_stashcreator` uses **`oxmysql`** to persistently store all created stashes in your database, including:

* Stash identifiers, labels, weights, and slot capacities
* Coordinates, headings, and spawned 3D prop models
* Job/grade access rules and password protection hashes

***

## 📋 Database Requirements

| Requirement | Details                                                               |
| ----------- | --------------------------------------------------------------------- |
| `oxmysql`   | Required and must start **before** `ST_stashcreator` in `server.cfg`. |
| Engine      | MySQL 8.0+ / MariaDB 10.5+ recommended.                               |
