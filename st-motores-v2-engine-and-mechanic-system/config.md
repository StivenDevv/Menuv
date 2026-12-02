# Config

## Config

## ⚙️ Configuration | ST-motoresV2

All configuration files are located in the `shared/` directory and are unencrypted (`escrow_ignore`).

***

### 1. Main Settings (`shared/config.lua`)

#### Framework & Locale

```lua
Locale = 'en', -- 'es' or 'en'
Framework = 'auto', -- 'auto', 'ESX', 'QBCore', or 'QBox'
NewESX = true, -- true = es_extended export, false = esx:getSharedObject event
```

#### Jobs, Tablet & Permissions

```lua
WhitelistedJobs = {
    'mechanic',
    -- 'fastcustoms',
},
WorkshopLabel = '', -- Custom name on tablet lock screen ('' uses job label)
BossGrades = {3, 4}, -- Job grades allowed to access the Boss Menu
```

#### Gameplay, Wear & Integrations

```lua
UsingCoreInventory = false, -- Enables part removal with saved health (ESX + core_inventory only)
WearRate = 200000, -- Higher value = slower part wear
UseMiles = false, -- false = kilometers, true = miles
UseRelativeValues = true, -- Stock parts won't alter base vehicle performance
UseT1gerMechanic = false, -- Require t1ger_mechanic CarJack and Lift
DetectDistance = 3.0, -- Vehicle detection radius
OnlyOwnedVehicles = false, -- Restrict to owned vehicles only
```

#### Keybinds & Commands

| Setting                  | Default       | Description                                                   |
| ------------------------ | ------------- | ------------------------------------------------------------- |
| `ShiftUp`                | `'LEFTSHIFT'` | Manual transmission shift up                                  |
| `ShiftDown`              | `'LEFTCTRL'`  | Manual transmission shift down                                |
| `NitroKey`               | `'LEFTSHIFT'` | Activate nitro boost                                          |
| `BearHandsAccessCommand` | `'inspect'`   | Command (`/inspect`) for bare-hands inspection                |
| `StanceCommand`          | `'stance'`    | Command (`/stance`) to open the stancer menu inside a vehicle |

#### Access Levels

Control which parts can be accessed by each tool/level in `shared/config.lua`:

* `BearHandsAccess`: `oil`
* `ToolBoxAccess`: `oil`, `nitro`, `tires`, `sparkplugs`
* `MechanicToolsAccess`: `oil`, `nitro`, `tires`, `brakes`, `suspension`, `sparkplugs`, `stancer`
* `MechanicWorkshopAccess`: all parts (`oil`, `nitro`, `tires`, `brakes`, `suspension`, `engine`, `transmission`, `turbo`, `sparkplugs`, `stancer`)

***

### 2. Vehicle Servicing (`shared/config.servicing.lua`)

Configure part lifespan in kilometers and required repair items for the tablet servicing menu:

```lua
Config.Servicing = {
  oil          = { enableDamage = true, lifespanInKm = 100,  itemName = "repair_kit", itemQuantity = 1 },
  tires        = { enableDamage = true, lifespanInKm = 250,  itemName = "repair_kit", itemQuantity = 1 },
  brakes       = { enableDamage = true, lifespanInKm = 500,  itemName = "repair_kit", itemQuantity = 1 },
  suspension   = { enableDamage = true, lifespanInKm = 1000, itemName = "repair_kit", itemQuantity = 1 },
  engine       = { enableDamage = true, lifespanInKm = 800,  itemName = "repair_kit", itemQuantity = 1 },
  transmission = { enableDamage = true, lifespanInKm = 600,  itemName = "repair_kit", itemQuantity = 1 },
  sparkplugs   = { enableDamage = true, lifespanInKm = 150,  itemName = "repair_kit", itemQuantity = 1 },
}
```
