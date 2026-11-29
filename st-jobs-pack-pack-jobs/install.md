# Install

## 📋 Requirements & Dependencies

| Dependency | Type     | Description          |
| ---------- | -------- | -------------------- |
| `oxmysql`  | Required | Job XP and stats     |
| Framework  | Auto     | Qbox, QBCore, or ESX |

***

## 🚀 Installation Guide

1. Place `ST-PackJobs` inside your `resources` folder.
2. In `server.cfg`, start the resource **after** `oxmysql` and your framework:

```cfg
ensure oxmysql
ensure ST-PackJobs
```

3. Configure job payouts, vehicle rental deposits, and progression XP in `config.lua` (see **Config**).
