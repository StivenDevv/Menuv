# Install

### Requirements & Dependencies

| Dependency                | Type        | Description                                                   |
| ------------------------- | ----------- | ------------------------------------------------------------- |
| `ox_inventory`            | Required    | Ingredients, food items & kitchen storage                     |
| Framework                 | Auto        | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| `ox_target` / `qb-target` | Recommended | Interactive cooking stations & cash registers                 |

***

### Installation Steps

1. Place `ST_restaurantes` into your `resources` folder.
2. Add the resource to your `server.cfg`:

```cfg
ensure ox_inventory
ensure ST_restaurantes
```

3. Add all restaurant food and ingredient items into `ox_inventory/data/items.lua`.
4. Restart your server and verify restaurant stations and registers in-game.





#### 💼 QBCore / Qbox Job Configuration (qb-core/shared/jobs.lua or qbx\_core/shared/jobs.lua)



```lua
// Some code
```
