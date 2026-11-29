# ST Housing (Real Estate System)

Complete player housing system with dynamic furniture placement, real estate agent job, door locks, persistent storage stashes, and wardrobe integration.

***

### 📋 Requirements & Dependencies

| Dependency                | Type     | Description                  |
| ------------------------- | -------- | ---------------------------- |
| `oxmysql`                 | Required | Property database            |
| `ox_inventory`            | Required | House stashes & wardrobes    |
| `ox_target` / `qb-target` | Required | Door & furniture interaction |
| Framework                 | Auto     | Qbox, QBCore, or ESX         |

***

### 🚀 Installation Guide

1. Place `ST_housing` and `ST_housing_assets` into your `resources` folder.
2. In `server.cfg`:

```cfg
ensure oxmysql
ensure ox_lib
ensure ST_housing_assets
ensure ST_housing
```

3. Admin / Realtor Command: `/createhouse` to set entrance, garage, and price.
