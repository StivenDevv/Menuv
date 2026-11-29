# Config

```lua
Config = {}

-- ====================================================================
--                         GLOBAL CONFIGURATION
-- ====================================================================
Config.Locale = 'en'            -- Language: 'es' (Spanish), 'en' (English), 'fr' (French), 'pt' (Portuguese), 'de' (German), 'it' (Italian)
Config.Framework = 'auto'       -- 'auto' (auto-detects ESX, QBCore, QBX), 'esx', 'qbcore', 'qbx'
Config.Target = 'auto'          -- 'auto' (auto-detects ox_target, qb-target), 'ox_target', 'qb-target'
Config.Inventory = 'auto'       -- 'auto' (auto-detects ox_inventory, qb-inventory, esx), 'ox_inventory', 'qb-inventory', 'esx'
Config.Clothing = 'auto'        -- 'auto', 'illenium-appearance', 'fivem-appearance', 'skinchanger', 'qb-clothing'
Config.BossMenu = 'auto'        -- 'auto', 'qbx_management', 'qb-management', 'qb-bossmenu', 'esx_society'
Config.Billing = 'auto'         -- 'auto', 'esx_billing', 'okokBilling', 'qb-phone', 'custom'

Config.EnableDebug = false      -- Enable target poly and debug markers
Config.BillingKey = 'F6'        -- Default keybind to open restaurant billing menu for employees
Config.Webhook = ""             -- Global Discord Webhook URL for logs (leave empty to disable)

-- ====================================================================
--                         RESTAURANTS SETUP
-- ====================================================================
-- Individual restaurants are loaded separately from the 'shared/' folder:
-- shared/config-bahamas.lua
-- shared/config-burgershot.lua
-- shared/config-fogonburger.lua
-- shared/config-hookah.lua
-- shared/config-hookies.lua
-- shared/config-pizza.lua
-- shared/config-tacos.lua
Config.Restaurants = Config.Restaurants or {}
```
