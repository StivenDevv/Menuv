# Install

### Requirements & Dependencies

| Dependency | Type        | Description                                                   |
| ---------- | ----------- | ------------------------------------------------------------- |
| Framework  | Auto        | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| `ox_lib`   | Recommended | Progress bars & notifications                                 |
| `oxmysql`  | Optional    | Cooldown & contract completion tracking                       |

***

### Installation Steps

1. Place `ST_missions` into your `resources` folder.
2. Add the resource to your `server.cfg`:

```cfg
ensure ST_missions
```

3. Restart your server and visit the contract NPC or mission trigger configured in `config.lua`.
