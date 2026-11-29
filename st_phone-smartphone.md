# ST\_phone (Smartphone)

A full smartphone for FiveM with two complete operating systems in one resource:

* **PearOS 27** (iOS style) on the PearPhone 18 Pro Max and PearPhone Fold
* **Nova UI 8.5** (Android style) on the NOVA S26 Ultra and NOVA Fold8

Shared apps, accounts, numbers, calls and messages between both systems. Includes AirBuds/Slate Buds props, eSIM cards with QR activation, 3D in-game shop, and in-game admin panel (`/phoneadmin`).

***

## Requirements

| Resource       | Required | Notes                                                         |
| -------------- | -------- | ------------------------------------------------------------- |
| `oxmysql`      | **Yes**  | Hard dependency.                                              |
| Framework      | Auto     | `qbx_core` (QBox), `qb-core` (QBCore) or `es_extended` (ESX). |
| Voice          | Optional | `pma-voice` (Recommended), `saltychat` or `mumble-voip`.      |
| `ox_inventory` | Optional | Recommended for device items and shop metadata.               |
| `ox_target`    | Optional | Phone shop 3D interaction.                                    |

***

## Installation

1. Place `ST_phone` and `ST_phone_props` in your server's `resources` directory.
2. In your `server.cfg`, start them **after** oxmysql, your framework, and voice resource:

```cfg
ensure oxmysql
ensure qbx_core        # or qb-core / es_extended
ensure pma-voice
ensure ST_phone_props
ensure ST_phone
```

3. Stop any conflicting phone resources (`qb-phone`, `esx_phone`, etc.).
4. **Database (SQL):** No manual SQL execution required. All `ST_phone_*` tables are automatically created on first server startup.
5. Add items to your inventory (see below).
6. Assign admin permissions:

```cfg
add_ace group.admin ST_phone.admin allow
```

***

## Inventory Items (ox\_inventory)

Add the devices to `ox_inventory/data/items.lua`:

```lua
['pear_phone_18'] = {
    label = 'PearPhone 18 Pro Max',
    weight = 190,
    stack = false,
    close = true,
    description = 'Flagship PearOS smartphone.',
    client = {
        image = 'nui://ST_phone/inventory_images/pear_phone_18.png'
    }
},
['nova_s26'] = {
    label = 'NOVA S26 Ultra',
    weight = 200,
    stack = false,
    close = true,
    description = 'Flagship Nova UI smartphone.',
    client = {
        image = 'nui://ST_phone/inventory_images/nova_s26.png'
    }
},
['airbuds'] = {
    label = 'AirBuds',
    weight = 40,
    stack = false,
    close = true,
    client = {
        image = 'nui://ST_phone/inventory_images/airbuds.png'
    }
}
```

***

## Controls & Commands

* **Open / Close Phone:** Default key `F1` (`Config.OpenKey`) or use phone item in inventory.
* `/phoneadmin`: In-game admin panel (manage apps, store, webhooks, settings).
* `/phonegive [id] [item]`: Give a phone item to a player.
* `/phonewipe`: Wipe all phone data with backup and confirmation code.
* `/phonenumber [id] [new]`: View or change a player's phone number.
