# Install

### Requirements & Dependencies

| Dependency                | Type        | Description                                                   |
| ------------------------- | ----------- | ------------------------------------------------------------- |
| `ox_inventory`            | Required    | Bakery ingredients, dough & packaging items                   |
| Framework                 | Auto        | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| `ox_target` / `qb-target` | Recommended | Ovens, prep counters & delivery points                        |

***

### Installation Steps

1. Place `ST_Cookiesjob` into your `resources` folder.
2. Add the resource to your `server.cfg`:

```cfg
ensure ox_inventory
ensure ST_Cookiesjob
```

3. Register the bakery ingredients, cookie variants, and packaging boxes in `ox_inventory/data/items.lua`.
4. Restart your server and verify the Cookies bakery stations.
