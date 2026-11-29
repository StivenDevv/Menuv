# Config



```lua
Config = {}

-- Framework Detection: 'auto', 'qb', 'qbx', 'esx', 'standalone'
Config.Framework = 'auto'

-- Default language for new accounts:
-- 'en', 'es', 'fr', 'de', 'pt', 'it', 'zh-Hans', 'ja'
Config.DefaultLanguage = 'en'

-- Phone interaction settings
Config.OpenKey = 'F1'
Config.Command = 'phone'
Config.RequireItem = true
Config.AllowWalking = true
Config.BlockWhenDead = true

-- Display scaling & offset
Config.Scale = 0.95
Config.Offset = { x = 0, y = 0 }

-- Audio & Voice integration: 'auto', 'pma-voice', 'saltychat', 'mumble-voip'
Config.Voice = 'auto'

-- SIM Card & Number Format
Config.NumberFormat = '555-####'
Config.SyncNumberToCharInfo = true
Config.Sim = {
    MaxLinesPerPhone = 3,
    AllowEsim = true
}

-- Devices configuration
Config.Devices = {
    ['pear_phone_18'] = {
        label = 'PearPhone 18 Pro Max',
        os = 'pearos',
        model = 'prop_phone_ing_03'
    },
    ['nova_s26'] = {
        label = 'NOVA S26 Ultra',
        os = 'nova',
        model = 'prop_phone_ing_02'
    }
}
```
