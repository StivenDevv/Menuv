# Database

`ST_multicharacter` uses `oxmysql` and integrates directly with your framework's core character tables.

### Database Notes

* **Qbox / QBCore**: Reads and manages records in the `players` table using `citizenid` and `license`.
* **ESX**: Reads and manages records in the `users` table using character slot identifiers.
* **VIP Slots**: Any custom slot limit overrides are persisted automatically if enabled in `config.lua`.
