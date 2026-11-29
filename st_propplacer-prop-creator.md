# ST\_Propplacer (Prop Creator)

An advanced in-game prop creator and manager featuring an interactive online catalog (+234 props from Plebmasters Forge) and precise placement controls.

***

### Requirements

| Resource  | Required | Notes                                                          |
| --------- | -------- | -------------------------------------------------------------- |
| `oxmysql` | **Yes**  | Database handler.                                              |
| Framework | Auto     | `qbx_core` (QBox), `qb-core` (QBCore), or `es_extended` (ESX). |

***

### Installation

1. Place `ST_Propplacer` inside your server's `resources` directory.
2. In your `server.cfg`, start the resource after `oxmysql` and your framework:

```cfg
ensure oxmysql
ensure qbx_core        # or qb-core / es_extended
ensure ST_Propplacer
```

3. **Database (SQL):** No manual SQL import is required; the `prop_creator` table is generated automatically on startup.

***

### Controls & Usage

* `/createprops`: Open the Prop Creator (admin-only command).

#### Placement HUD Controls

* **Arrow Keys**: Move prop
* **Q / E** or **Mouse Wheel**: Rotate on Z-axis
* **PgUp / PgDn**: Raise / lower on Z-axis
* **ENTER**: Save prop
* **BACKSPACE / X**: Cancel placement
