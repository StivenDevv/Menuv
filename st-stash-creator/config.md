# Config

Config = {}\
\
Config.Locale = 'en'\
Config.Framework = 'auto'\
Config.Command = 'createstash'\
Config.Inventory = 'ox\_inventory'\
Config.Debug = false\
\
Config.AdminGroup = 'admin'\
Config.QBCore = {\
&#x20;   UseAcePermissions = true,\
&#x20;   AcePermission = 'command',\
&#x20;   FallbackPermission = 'admin'\
}\
\
Config.InteractionType = 'target'\
\
Config.Target = {\
&#x20;   System = 'auto',\
&#x20;   Distance = 2.5,\
&#x20;   IconJob = 'fas fa-box-open',\
&#x20;   IconPersonal = 'fas fa-lock'\
}\
\
Config.TextUI = {\
&#x20;   System = 'auto',\
&#x20;   Position = 'left-center',\
&#x20;   InteractionKey = 38\
}\
\
Config.UI = {\
&#x20;   UseOxLib = true\
}\
\
Config.Prop = {\
&#x20;   Enabled = true,\
&#x20;   Model = 'prop\_ld\_int\_safe\_01'\
}\
\
Config.Marker = {\
&#x20;   Type = 2,\
&#x20;   Distance = 10.0,\
&#x20;   InteractionDistance = 2.0,\
&#x20;   DrawDistance = 10.0,\
&#x20;   Scale = { x = 0.3, y = 0.3, z = 0.2 },\
&#x20;   Color = { r = 0, g = 189, b = 255, a = 200 },\
&#x20;   ColorHex = '#00bdff',\
&#x20;   Rotate = true,\
&#x20;   RotationSpeed = 0.1\
}\
\
Config.Database = {\
&#x20;   Table = 'ox\_inventory',\
&#x20;   OwnerColumn = 'owner',\
&#x20;   NameColumn = 'name',\
&#x20;   DataColumn = 'data'\
}



```lua
Config = {}

Config.Locale = 'en'
Config.Framework = 'auto'
Config.Command = 'createstash'
Config.Inventory = 'ox_inventory'
Config.Debug = false

Config.AdminGroup = 'admin'
Config.QBCore = {
    UseAcePermissions = true,
    AcePermission = 'command',
    FallbackPermission = 'admin'
}

Config.InteractionType = 'target'

Config.Target = {
    System = 'auto',
    Distance = 2.5,
    IconJob = 'fas fa-box-open',
    IconPersonal = 'fas fa-lock'
}

Config.TextUI = {
    System = 'auto',
    Position = 'left-center',
    InteractionKey = 38
}

Config.UI = {
    UseOxLib = true
}

Config.Prop = {
    Enabled = true,
    Model = 'prop_ld_int_safe_01'
}

Config.Marker = {
    Type = 2,
    Distance = 10.0,
    InteractionDistance = 2.0,
    DrawDistance = 10.0,
    Scale = { x = 0.3, y = 0.3, z = 0.2 },
    Color = { r = 0, g = 189, b = 255, a = 200 },
    ColorHex = '#00bdff',
    Rotate = true,
    RotationSpeed = 0.1
}

Config.Database = {
    Table = 'ox_inventory',
    OwnerColumn = 'owner',
    NameColumn = 'name',
    DataColumn = 'data'
}
```
