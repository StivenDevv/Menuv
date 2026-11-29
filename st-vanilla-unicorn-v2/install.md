# Install

### Requirements & Dependencies

| Dependency                | Type        | Description                                                   |
| ------------------------- | ----------- | ------------------------------------------------------------- |
| `ox_inventory`            | Required    | Drinks, alcohol & bar storage                                 |
| Framework                 | Auto        | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| `ox_target` / `qb-target` | Recommended | VIP booths, bars, DJ booth & admission gates                  |

***

### Installation Steps

1. Place `ST_unicornV2` into your `resources` folder.
2. Add the resource to your `server.cfg`:

```cfg
ensure ox_inventory
ensure ST_unicornV2
```

3. Add all bar drinks and alcohol items into `ox_inventory/data/items.lua`.
4. Restart your server and verify the club stations in-game.
