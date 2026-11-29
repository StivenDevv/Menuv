# Install

### Requirements & Dependencies

| Dependency     | Type        | Description                                                   |
| -------------- | ----------- | ------------------------------------------------------------- |
| `oxmysql`      | Required    | Tracks claimed starter packs per player                       |
| Framework      | Auto        | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| `ox_inventory` | Recommended | Item & starter kit delivery                                   |

***

### Installation Steps

1. Place `ST_startpackV2` into your `resources` folder.
2. Add the resource to your `server.cfg`:

```cfg
ensure oxmysql
ensure ST_startpackV2
```

3. Restart your server and verify the starter pack NPC / command in-game.
