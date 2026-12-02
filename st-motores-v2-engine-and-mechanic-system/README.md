# ST Motores V2 (Engine & Mechanic System)

Advanced realistic engine sound swap, vehicle part wear & servicing, stancer, nitro, and mechanic tablet system with billing and boss menu support for **ESX**, **QBCore**, and **QBox**.

***

## 📋 Requirements & Dependencies

| Dependency                                                              | Type        | Description                                                                                                                                                   |
| ----------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Framework`                                                             | Required    | `es_extended` (ESX), `qb-core` (QBCore), or `qbx_core` (QBox)                                                                                                 |
| `Custom Engine Sounds`                                                  | Recommended | <p>C<a href="https://mega.nz/folder/NC9FDKpB#TEALkH6M3GdIFMrKDqvLRQ">ustom Engine Sound Add-on Pack (MEGA)</a></p><p> (for realistic custom engine audio)</p> |
| `oxmysql`                                                               | Required    | Database driver (supports `mysql-async` bridge via `@mysql-async/lib/MySQL.lua`)                                                                              |
| `ox_inventory` / Framework Inventory                                    | Required    | Inventory system (`ox_inventory`, `qb-inventory`, or `core_inventory` on ESX)                                                                                 |
| `ox_lib` / `mythic_progbar`                                             | Optional    | Progress bar integration (auto-detected; falls back to QBCore/native bar)                                                                                     |
| `esx_addonaccount` / `qb-management` / `qb-banking` / `Renewed-Banking` | Optional    | Society funds integration (auto-detected; falls back to built-in `mechanic_society_funds` table)                                                              |
| `t1ger_mechanic`                                                        | Optional    | CarJack & Lift integration when `Config.UseT1gerMechanic = true`                                                                                              |

***



### 📚 Documentation Sections





**Install** — Folder setup, server.cfg load order, custom engine sounds pack, and inventory items.



**Config** — Complete reference for shared/config.lua and shared/config.servicing.lua.



**Database** — SQL schema for vehicle\_parts, mechanic\_society\_funds, and mechanic\_servicing\_history.
