# Install

## 📋 Requirements & Dependencies

| Resource       | Required    | Notes                                                         |
| -------------- | ----------- | ------------------------------------------------------------- |
| `ox_lib`       | **Yes**     | Required UI and utility library.                              |
| `oxmysql`      | **Yes**     | Database handler.                                             |
| Framework      | Recommended | `qbx_core`, `qb-core`, or `es_extended`.                      |
| `ox_inventory` | Recommended | Live player, trunk, and stash inventory inspection.           |
| Discord Bot    | Recommended | Sync staff permissions with Discord roles and slash commands. |

***

## 🚀 Installation Steps

1. Place `ST_admin` inside your server's `resources` folder.
2. In `server.cfg`, start the resource **after** its dependencies:

```cfg
ensure ox_lib
ensure oxmysql
ensure qbx_core        # or qb-core / es_extended
ensure ST_admin
```

3. Configure your Discord bot, guild ID, and owner identifiers in `server_config.lua` (see **Config**).
4. In the Discord Developer Portal (`discord.com/developers`), enable **Server Members Intent** under your bot's Privileged Gateway Intents.
5. Restart your server and press **`F10`** in-game to open the Admin Panel.

***

## 🎮 Controls & Features

* **`F10`**: Open the full NUI Admin Panel (player management, live inventories, chat-style reports, persistent bans, WebRTC screen monitoring, and web panel).
* **`F9`**: Open the keyboard-only Quick Menu.
