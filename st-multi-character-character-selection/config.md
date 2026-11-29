# Config

```lua
Config = Config or {}
Config.Framework = 'auto' -- 'auto', 'qbox', 'qbcore', 'esx'
Config.Locale = 'en'
Config.Slots = 2
Config.Prefix = 'char'
Config.CanDelete = true
Config.Relog = true

Config.EnableStartCutScene = true
Config.CutSceneData = {
    welcomeTextHeader = "ST SCRIPTS",
    welcomeTextDesc = "Welcome to the server!"
}

Config.Music = {
    default = 'https://youtu.be/rzRqEWJYwX4',
    volume = 0.15,
}

Config.NewCharacterCoords = {
    x = -763.3376,
    y = 329.4693,
    z = 198.4861,
    heading = 183.4883
}

Config.NewCharacterCam = {
    coords = { x = -763.20, y = 326.80, z = 199.80 },
    lookAt = { x = -763.3376, y = 329.4693, z = 199.60 },
    fov = 50.0
}

Config.DefaultSpawn = {
    x = -1038.0762,     
    y = -2738.1077,
    z = 20.1693,
    heading = 149.3060
}

Config.WeatherAndTimeForce = {
    enable = true,
    weather = 'CLEAR',
    hour = 12,
    minute = 0,
}
```
