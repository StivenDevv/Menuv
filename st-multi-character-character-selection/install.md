# Install

### Requirements & Dependencies

| Dependency | Type     | Description                                                   |
| ---------- | -------- | ------------------------------------------------------------- |
| `oxmysql`  | Required | Character loading & database queries                          |
| Framework  | Auto     | Qbox (`qbx_core`), QBCore (`qb-core`), or ESX (`es_extended`) |
| Appearance | Auto     | `illenium-appearance` or `fivem-appearance`                   |

***

### Installation Steps

1. Place `ST_multicharacter` into your `resources` folder.
2. Ensure `ST_multicharacter` runs **before** player spawn scripts in `server.cfg`:

```cfg
ensure oxmysql
ensure ST_multicharacter
```

3. Restart your server and verify character creation and selection on join.
