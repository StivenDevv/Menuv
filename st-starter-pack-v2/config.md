# Config

```lua
Config = {}

Config.Debug = false
Config.Framework = "auto"
Config.Locales = "en"
Config.SpawnGarage = "pillboxgarage"
Config.DiscordWebhook = ""

Config.UseTarget = false
Config.TargetSystem = "auto"
Config.TargetDistance = 2.5
Config.TextUIDistance = 2.5
Config.DrawText = "ST-textui"
Config.VehicleKeys = "auto"
Config.FuelSystem = "auto"
Config.SpawnFuel = 100.0

Config.Packs = {
    male = {
        label = "Male",
        charImage = "img/perso.png",
        cash = 20000,
        items = {
            { name = "pear18_black", count = 1 },
            { name = "water", count = 5 },
            { name = "lockpick", count = 5 },
            { name = "burger", count = 5 },
        },
        vehicles = {
            {
                id = 1,
                model = "comet6",
                label = "Comet 6",
                description = "High-performance sports vehicle"
            }
        }
    }
}
```
