# Install

## 📋 Requirements & Dependencies

| Dependency                | Type     | Description                  |
| ------------------------- | -------- | ---------------------------- |
| `oxmysql`                 | Required | Property database            |
| `ox_lib`                  | Required | UI menus and notifications   |
| `ox_inventory`            | Required | House stashes & wardrobes    |
| `ox_target` / `qb-target` | Required | Door & furniture interaction |
| Framework                 | Auto     | Qbox, QBCore, or ESX         |

***

## 🚀 Installation Guide

1. Place `ST_housing` and `ST_housing_assets` inside your `resources` folder.
2. In `server.cfg`, start the resources **after** `oxmysql` and `ox_lib`:

```cfg
ensure oxmysql
ensure ox_lib
ensure ST_housing_assets
ensure ST_housing
```

3. Use the Admin / Realtor command **`/createhouse`** in-game to set property entrance, garage, and price.
