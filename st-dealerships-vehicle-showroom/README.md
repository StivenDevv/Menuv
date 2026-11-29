# ST Dealerships (Vehicle Showroom)

Modern vehicle showroom with category filtering, live 3D test drives, color pickers, financing plans, and direct garage delivery.

***

### 📋 Requirements & Dependencies

| Dependency | Type     | Description                      |
| ---------- | -------- | -------------------------------- |
| `oxmysql`  | Required | Vehicle transactions & ownership |
| Framework  | Auto     | Qbox, QBCore, or ESX             |

***

### 🚀 Installation Guide

1. Place `ST-dealerships` into your `resources` folder.
2. In `server.cfg`:

```cfg
ensure oxmysql
ensure ST-dealerships
```

3. Configure vehicle catalog, categories, and test drive timers in `config.lua`.
