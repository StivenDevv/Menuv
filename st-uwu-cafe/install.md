# Install

Requirements & Dependencies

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





#### 💼 QBCore / Qbox Job Configuration (qb-core/shared/jobs.lua or qbx\_core/shared/jobs.lua)

```lua
['uwu'] = {
    label = 'Uwu Cafe',
    defaultDuty = true,
    offDutyPay = false,
    grades = {
        ['0'] = { name = 'Recruit', payment = 50 },
        ['1'] = { name = 'Novice', payment = 75 },
        ['2'] = { name = 'Experienced', payment = 100 },
        ['3'] = { name = 'Advanced', payment = 125 },
        ['4'] = { name = 'Manager', payment = 150 },
        ['5'] = { name = 'Boss', isboss = true, payment = 200 },
    },
},

```
