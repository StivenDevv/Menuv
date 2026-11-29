# Install

### Requirements & Dependencies

| Dependency                | Type        | Description                                                   |
| ------------------------- | ----------- | ------------------------------------------------------------- |
| `ox_inventory`            | Required    | Boba tea, dessert & cafe ingredients                          |
| Framework                 | Auto        | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| `ox_target` / `qb-target` | Recommended | Boba stations, dessert displays & POS registers               |

***

### Installation Steps

1. Place `ST_uwucafe` into your `resources` folder.
2. Add the resource to your `server.cfg`:

```cfg
ensure ox_inventory
ensure ST_uwucafe
```

3. Add the cafe menu items and ingredients to `ox_inventory/data/items.lua`.
4. Restart your server and verify the UwU Cafe stations in-game.
