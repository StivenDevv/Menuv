# Install

### Requirements & Dependencies

| Dependency     | Type     | Description                                                   |
| -------------- | -------- | ------------------------------------------------------------- |
| `ox_inventory` | Required | Item consumption & crafted item output                        |
| Framework      | Auto     | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| `oxmysql`      | Optional | Persistent player crafting XP & blueprint unlocks             |

***

### Installation Steps

1. Place `ST_craftingv2` into your `resources` folder.
2. Add the resource to your `server.cfg`:

```cfg
ensure ox_inventory
ensure ST_craftingv2
```

3. Add any custom blueprint items to `ox_inventory/data/items.lua` if enabled in your recipes.
4. Restart your server and approach a configured crafting workbench.
