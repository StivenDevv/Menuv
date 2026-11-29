# Install

## 📋 Requirements & Dependencies

| Resource  | Required | Notes                                                          |
| --------- | -------- | -------------------------------------------------------------- |
| `oxmysql` | **Yes**  | Database handler.                                              |
| Framework | Auto     | `qbx_core` (QBox), `qb-core` (QBCore), or `es_extended` (ESX). |

***

## 🚀 Installation Steps

1. Place `ST_Propplacer` inside your server's `resources` directory.
2. In `server.cfg`, start the resource **after** `oxmysql` and your framework:

```cfg
ensure oxmysql
ensure qbx_core        # or qb-core / es_extended
ensure ST_Propplacer
```

3. Restart your server and use `/createprops` in-game (admin-only) to open the Prop Creator.
