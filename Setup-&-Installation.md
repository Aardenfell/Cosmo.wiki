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

## Basic Configuration
Nova uses a `config.json` file for settings. At a minimum, you need to update the following fields before running the bot:

```json
{
    "token": "YOUR_BOT_TOKEN",
    "client_id": "YOUR_BOT_CLIENT_ID",
    "test_guild_id": "YOUR_TEST_GUILD_ID"
}
```

Replace `YOUR_*` placeholders with actual values from your Discord setup. This ensures the bot can authenticate and function in your test guild.

For a **detailed breakdown** of Nova's configuration options, visit the **[[Configuration Guide](https://chatgpt.com/g/g-p-67c8ade5fbf08191a794c5628247d03b-dd-discord-bot/c/link_placeholder)](link_placeholder)**.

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
- [[Configuration Guide](https://github.com/Aardenfell/Cosmo/wiki/Configuration-Guide)]
- [[Commands & Interactions](https://github.com/Aardenfell/Cosmo/wiki/Commands-&-Interactions)]
- [[Troubleshooting]()](link_placeholder)