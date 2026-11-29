# Config

```lua
Config = {}

Config.Locale = 'en' -- 'en' | 'es' | 'fr' | 'pt' | 'de'
Config.DefaultGrade = 0
Config.MaxJobs = 3

Config.PlayerSlots = {
    -- ["license:example"] = { slots = 5 },
}

Config.Commands = {
    OpenMenu = {
        name = 'multijob',
        description = 'Open multijob menu',
        enabled = true
    },
    AddJob = {
        name = 'addjob',
        description = 'Add job to player',
        enabled = true,
        permission = 'admin'
    },
    RemoveJob = {
        name = 'removejob',
        description = 'Remove job from player',
        enabled = true,
        permission = 'admin'
    }
}

Config.Keybinds = {
    OpenMenu = {
        key = 'F5',
        description = 'Open multijob menu',
        enabled = true
    }
}

Config.InitialJobs = {}

Config.FallbackJob = {
    name = 'unemployed',
    label = 'Unemployed',
    grade = 0
}

Config.UnemployedOnJoin = true
```
