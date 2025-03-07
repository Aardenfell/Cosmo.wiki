# Setup & Installation

## Prerequisites
Before installing Nova, ensure you have the following installed on your system:

- [[Node.js](https://nodejs.org/)](https://nodejs.org/) (Latest LTS version recommended)
- [[Git](https://git-scm.com/)](https://git-scm.com/) (Optional but recommended for version control)
- A Discord bot token (from the [[Discord Developer Portal](https://discord.com/developers/applications)](https://discord.com/developers/applications))
- API credentials for **Twitch** and **YouTube** (if using stream announcements)

## Cloning the Repository
```sh
# Clone the repository
git clone https://github.com/your-repo/nova.git
cd nova
```

## Installing Dependencies
```sh
npm install
```

## Configuration
Nova uses a `config.json` file for settings. Modify `config.json` to fit your server's needs.

### Example `config.json`
```json
{
    "prefix": "!",
    "token": "YOUR_BOT_TOKEN",
    "owner": "YOUR_DISCORD_ID",
    "client_id": "YOUR_BOT_CLIENT_ID",
    "test_guild_id": "YOUR_TEST_GUILD_ID",
    "twitch": {
        "client_id": "YOUR_TWITCH_CLIENT_ID",
        "client_secret": "YOUR_TWITCH_CLIENT_SECRET",
        "announce_channel": "CHANNEL_ID"
    },
    "youtube": {
        "api_key": "YOUR_YOUTUBE_API_KEY",
        "announce_channel": "CHANNEL_ID"
    },
    "permissions": {
        "admin": "ROLE_ID",
        "moderator": "ROLE_ID",
        "content_notifier": "ROLE_ID"
    },
    "welcome": {
        "channel_id": "CHANNEL_ID",
        "image_url": "WELCOME_IMAGE_URL",
        "thumbnail_url": "THUMBNAIL_IMAGE_URL"
    },
    "leveling": {
        "enabled": true,
        "xp_methods": {
            "message_xp": { "enabled": true, "min_xp": 5, "max_xp": 15, "cooldown": 60 },
            "voice_xp": { "enabled": true, "min_xp": 10, "max_xp": 20, "cooldown": 300 },
            "reaction_xp": { "enabled": true, "min_xp": 3, "max_xp": 10, "cooldown": 90 }
        },
        "level_formula": { "multiplier": 1, "base_xp": 100 },
        "levelup_messages": { "enabled": true, "channel_id": "CHANNEL_ID" }
    }
}
```
Replace all `YOUR_*` placeholders with actual values from your Discord, Twitch, and YouTube setups.

## Running the Bot
### Development Mode
To run the bot locally:
```sh
node bot.js
```

### Running in Production
For stability, it's recommended to use a process manager like **PM2**:
```sh
npm install -g pm2
pm2 start bot.js --name "Nova"
```

## Next Steps
- [[Commands & Features](https://chatgpt.com/g/g-p-67c8ade5fbf08191a794c5628247d03b-dd-discord-bot/c/link_placeholder)](link_placeholder)
- [[Troubleshooting](https://chatgpt.com/g/g-p-67c8ade5fbf08191a794c5628247d03b-dd-discord-bot/c/link_placeholder)](link_placeholder)