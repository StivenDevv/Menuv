# Install

## 📋 Requirements & Dependencies

| Dependency | Type     | Description                      |
| ---------- | -------- | -------------------------------- |
| `oxmysql`  | Required | Vehicle transactions & ownership |
| Framework  | Auto     | Qbox, QBCore, or ESX             |

***

## 🚀 Installation Guide

1. Place `ST-dealerships` inside your `resources` folder.
2. In `server.cfg`, start the resource **after** `oxmysql` and your framework:

```cfg
ensure oxmysql
ensure ST-dealerships
```

3. Configure your vehicle catalog, showroom categories, and test drive settings in `config.lua` (see **Config**).
