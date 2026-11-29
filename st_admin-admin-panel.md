# ST\_admin (Admin Panel)

A comprehensive administration system featuring a full NUI admin panel (`F10`), a keyboard-only Quick Menu (`F9`), staff ranks synced with Discord roles, live screen monitoring (WebRTC), real-time inventory management, persistent bans, and Discord slash commands.

***

### Requirements

| Resource       | Required    | Notes                                                         |
| -------------- | ----------- | ------------------------------------------------------------- |
| `ox_lib`       | **Yes**     | Required UI and utility library.                              |
| `oxmysql`      | **Yes**     | Database handler.                                             |
| Framework      | Recommended | `qbx_core`, `qb-core`, or `es_extended`.                      |
| `ox_inventory` | Recommended | Live player, trunk, and stash inventory inspection.           |
| Discord Bot    | Recommended | Sync staff permissions with Discord roles and slash commands. |

***

### Installation

1. Place `ST_admin` inside your `resources` folder.
2. In `server.cfg`, start the resource after its dependencies:

```cfg
ensure ox_lib
ensure oxmysql
ensure qbx_core        # or qb-core / es_extended
ensure ST_admin
```

3. **Database (SQL):** Tables (`lgadmin_*`) are generated automatically on startup.
4. Configure Discord bot & owners in `server_config.lua`:

```lua
ServerConfig.Owners = {
    'discord:YOUR_DISCORD_ID',
}

ServerConfig.DiscordBotToken = 'YOUR_BOT_TOKEN'
ServerConfig.DiscordGuildId = 'YOUR_DISCORD_GUILD_ID'

ServerConfig.Webhooks = {
    logs = 'WEBHOOK_URL',
    alerts = 'WEBHOOK_URL',
    screenshots = 'WEBHOOK_URL',
}
```

5. In the Discord Developer Portal (`discord.com/developers`), enable **Server Members Intent** under your bot's Privileged Gateway Intents.
6. In-game, press `F10` to open the Admin Panel, navigate to **Staff & roles > Roles**, and link your Discord roles to staff permissions.

***

### Controls & Features

* **`F10`**: Open the full NUI Admin Panel (player management, live inventories, chat-style reports, persistent bans, WebRTC screen monitoring, and web panel).
* **`F9`**: Open the keyboard-only Quick Menu.
* Discord slash commands and automated webhook logging.
