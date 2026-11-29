# ST Crafting V2 (Advanced Workbench)

Modular crafting table system with level progression, success rates, weapon crafting, and customizable blueprint requirements.

***

### 📋 Requirements & Dependencies

| Dependency     | Type     | Description               |
| -------------- | -------- | ------------------------- |
| `ox_inventory` | Required | Item consumption & output |
| Framework      | Auto     | Qbox, QBCore, or ESX      |

***

### 🚀 Installation Guide

1. Place `ST_craftingv2` into your `resources` folder.
2. In `server.cfg`:

```cfg
ensure ST_craftingv2
```

3. Define recipes, craft duration, and workbench coordinates in `config.lua`.
