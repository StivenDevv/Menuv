# ST Multi Jobs

Feature-packed multiple jobs management script with modern UI allowing players to switch between their unlocked jobs without losing grades or permissions.

***

#### 📋 Requirements & Dependencies

| Dependency | Type     | Description            |
| ---------- | -------- | ---------------------- |
| `oxmysql`  | Required | Saves player job slots |
| `ox_lib`   | Required | UI / context menus     |
| Framework  | Auto     | Qbox, QBCore, or ESX   |

***

#### 🚀 Installation Guide

1. Place `ST_Multijobs` in your server `resources` folder.
2. Add the start command to `server.cfg`:

```cfg
ensure ox_lib
ensure oxmysql
ensure ST_Multijobs
```

3. Default keybind and command are configured in `config.lua` (`Config.Command = 'multijob'`).

***

#### ⚙️ Features & Commands

* `/multijob` or assigned keybind opens the job switcher menu.
* Maximum job slots configurable per player or VIP status.
* Automatic duty toggling and paycheck synchronization.
