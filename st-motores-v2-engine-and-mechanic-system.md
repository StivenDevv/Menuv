# ST Motores V2 (Engine & Mechanic System)

Advanced realistic engine sound swap, vehicle part wear & servicing, stancer, nitro, and mechanic tablet system with billing and boss menu support for **ESX**, **QBCore**, and **QBox**.

***

## 📋 Requirements & Dependencies

| Dependency                                                              | Type     | Description                                                                                      |
| ----------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------ |
| `Framework`                                                             | Required | `es_extended` (ESX), `qb-core` (QBCore), or `qbx_core` (QBox)                                    |
| `oxmysql`                                                               | Required | Database driver (supports `mysql-async` bridge via `@mysql-async/lib/MySQL.lua`)                 |
| `ox_inventory` / Framework Inventory                                    | Required | Inventory system (`ox_inventory`, `qb-inventory`, or `core_inventory` on ESX)                    |
| `ox_lib` / `mythic_progbar`                                             | Optional | Progress bar integration (auto-detected; falls back to QBCore/native bar)                        |
| `esx_addonaccount` / `qb-management` / `qb-banking` / `Renewed-Banking` | Optional | Society funds integration (auto-detected; falls back to built-in `mechanic_society_funds` table) |
| `t1ger_mechanic`                                                        | Optional | CarJack & Lift integration when `Config.UseT1gerMechanic = true`                                 |

***

## 🚀 Installation Guide

### 1. Download & Place the Resource

1. Extract the **`ST-motoresV2`** folder into your server's `resources/` directory (for example, `resources/[st]/ST-motoresV2`).
2. Keep the folder name as `ST-motoresV2` (do not rename it if your server relies on default event/resource naming).

### 2. Import the Database SQL

Import `Install/sql.sql` into your MySQL/MariaDB database:

```sql
CREATE TABLE `vehicle_parts` (
  `id` int(11) NOT NULL,
  `plate` varchar(100) NOT NULL,
  `parts` longtext NOT NULL,
  `mileage` float NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `vehicle_parts`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `vehicle_parts`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=215;

CREATE TABLE IF NOT EXISTS `mechanic_society_funds` (
  `job_name` VARCHAR(50) NOT NULL,
  `amount` FLOAT NOT NULL DEFAULT 0,
  PRIMARY KEY (`job_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

_(Note: `mechanic_servicing_history` is created automatically on server startup.)_

### 3. Add Required Inventory Items

Add the tool, repair, and vehicle part items defined in `shared/config.lua` and `shared/config.servicing.lua` to your inventory (`ox_inventory`, `qb-core/shared/items.lua`, or database `items` table):

* **Usable Mechanic Tools**:
  * `toolbox` — Portable toolbox (`ToolBoxAccess`: oil, nitro, tires, sparkplugs)
  * `mechanic_tools` — Mechanic tools (`MechanicToolsAccess`: restricted to `Config.WhitelistedJobs`)
  * `mechanic_tablet` — Opens the mechanic tablet (diagnostics, servicing, invoices, boss menu)
* **Repair & Servicing Materials**:
  * `repair_kit` (or `repairkit` fallback) — Used for vehicle servicing in `shared/config.servicing.lua`
  * `iron`, `aluminum`, `rubber`, `piston` — Materials used to repair installed parts
* **Vehicle Parts** _(see `shared/config.lua` for the full list of item names)_:
  * Engines (`Config.Engines`), Turbos (`Config.Turbos`), Nitros (`nos`, `nox`), Transmissions (`Config.Transmissions`), Suspensions (`Config.Suspensions`), Stancer (`race_stancer`), Oils (`Config.Oils`), Tires (`Config.Tires`), Brakes (`Config.Brakes`), and Spark Plugs (`Config.SparkPlugs`).

### 4. Configure `server.cfg`

Ensure `ST-motoresV2` starts **after** your database driver, framework, and inventory:

```cfg
ensure oxmysql
ensure qb-core # or qbx_core / es_extended
ensure ox_inventory # if using ox_inventory
ensure ST-motoresV2
```

### 5. Configuration (`shared/config.lua` & `shared/config.servicing.lua`)

1. Open `shared/config.lua` and adjust the main settings:
   * `Locale`: `'en'` or `'es'`
   * `Framework`: `'auto'` (recommended), `'ESX'`, `'QBCore'`, or `'QBox'` (`NewESX = true` for modern ESX)
   * `WhitelistedJobs`: Mechanic job names allowed to use `mechanic_tools` (default: `{ 'mechanic' }`)
   * `WorkshopLabel`: Custom workshop name shown on the tablet lock screen (leave `''` to use the framework job label)
   * `BossGrades`: Job grade levels allowed to access the Boss Menu (default: `{3, 4}`)
   * `BearHandsAccessCommand` (default `'inspect'`) and `StanceCommand` (default `'stance'`)
2. Open `shared/config.servicing.lua` to customize part wear lifespans (`lifespanInKm`) and required servicing items (`itemName`, `itemQuantity`).
