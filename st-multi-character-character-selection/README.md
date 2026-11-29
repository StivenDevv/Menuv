# ST Multi Character (Character Selection)

Sleek, responsive multi-character selector screen with custom camera angles, ped preview, outfit loading, and seamless spawn selector integration.

***

### 📋 Requirements & Dependencies

| Dependency | Type | Description                                 |
| ---------- | ---- | ------------------------------------------- |
| Framework  | Auto | Qbox, QBCore, or ESX                        |
| Appearance | Auto | `illenium-appearance` or `fivem-appearance` |

***

### 🚀 Installation Guide

1. Place `ST_multicharacter` into your `resources` folder.
2. In `server.cfg` ensure it runs **before** player spawn scripts:

```cfg
ensure ST_multicharacter
```

3. Configure starting character slots and VIP slot bonuses in `config.lua`.
