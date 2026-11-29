# Config

## ⚙️ Server & Discord Bot Configuration (`server_config.lua`)

Configure your owners, Discord bot credentials, and automated logging webhooks in `server_config.lua`:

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

***

## 🛡️ Staff Ranks & Role Sync

1. Open the Discord Developer Portal (`discord.com/developers`) and enable **Server Members Intent** under **Bot > Privileged Gateway Intents**.
2. Invite the Discord bot to your server with slash command and role-reading permissions.
3. In-game, press **`F10`** to open the Admin Panel, navigate to **Staff & roles > Roles**, and link your Discord roles to staff permissions.
