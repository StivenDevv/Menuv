# Install

## 📋 Requirements & Dependencies

| Dependency     | Type     | Description           |
| -------------- | -------- | --------------------- |
| `oxmysql`      | Required | Database storage      |
| `ox_lib`       | Required | UI & notifications    |
| `ox_inventory` | Required | Inventory integration |
| Framework      | Auto     | Qbox, QBCore, or ESX  |

***

## 🚀 Installation Guide

1. Place `ST_stashcreator` inside your `resources/[admin]/` folder.
2. In `server.cfg`, start the resource **after** its dependencies:

```cfg
ensure ox_lib
ensure ox_inventory
ensure oxmysql
ensure ST_stashcreator
```

3. Restart your server or run `ensure ST_stashcreator` in the server console.
4. Use `/createstash` in-game to open the NUI Stash Management menu.
