# Install

## 📋 Requirements & Dependencies

| Dependency | Type     | Description            |
| ---------- | -------- | ---------------------- |
| `oxmysql`  | Required | Saves player job slots |
| `ox_lib`   | Required | UI / context menus     |
| Framework  | Auto     | Qbox, QBCore, or ESX   |

***

## 🚀 Installation Guide

1. Place `ST_Multijobs` inside your server `resources` folder.
2. Add the start commands to `server.cfg`:

```cfg
ensure ox_lib
ensure oxmysql
ensure ST_Multijobs
```

3. Restart your server and use `/multijob` or the configured keybind in-game.
