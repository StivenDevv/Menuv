# Install

#### 📋 Requirements

| Resource       | Required | Notes                                                         |
| -------------- | -------- | ------------------------------------------------------------- |
| `oxmysql`      | **Yes**  | Hard dependency.                                              |
| Framework      | Auto     | `qbx_core` (QBox), `qb-core` (QBCore) or `es_extended` (ESX). |
| Voice          | Optional | `pma-voice` (Recommended), `saltychat` or `mumble-voip`.      |
| `ox_inventory` | Optional | Recommended for device items and shop metadata.               |
| `ox_target`    | Optional | Phone shop 3D interaction.                                    |

***

#### 🚀 Installation Steps

1. Place `ST_phone` and `ST_phone_props` inside your server's `resources` directory.
2. Stop any conflicting phone resources (`qb-phone`, `esx_phone`, etc.).
3. In `server.cfg`, start the resources after `oxmysql`, your framework, and your voice system:

```cfg
ensure oxmysql
ensure qbx_core        # or qb-core / es_extended
ensure pma-voice
ensure ST_phone_props
ensure ST_phone
```

4. Add the device items to `ox_inventory/data/items.lua` (see **Config**).
5. Grant admin ACE permissions (see **Config**).

***

#### 🛠 Admin Commands

* `/phoneadmin` — Open the in-game admin management panel.
* `/phonegive` — Give a phone or accessory item to a player.
* `/phonewipe` — Wipe phone data for a target number or player.
* `/phonenumber` — Manage or reassign phone numbers.
