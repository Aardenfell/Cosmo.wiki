<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration Guide</h1>
<p>Nova's configuration is managed through the <code inline="">config.json</code> file. This file allows customization of bot behavior, permissions, stream notifications, leveling, and more.</p>
<h2><strong>General Settings</strong></h2>

Key | Description
-- | --
prefix | (Legacy) Prefix for command handling. Only included for backwards compatibility (default: !). Slash commands are the primary method of interaction.
token | The bot's Discord token (keep this secret!).
owner | The Discord User ID of the bot's owner (used for admin commands).
client_id | The bot’s Discord application ID.
test_guild_id | The Discord server (guild) ID used for testing commands before global deployment.


<h2><strong>Next Steps</strong></h2>
<ul>
<li><a href="https://chatgpt.com/g/g-p-67c8ade5fbf08191a794c5628247d03b-dd-discord-bot/c/link_placeholder">Setup &amp; Installation</a></li>
<li><a href="https://chatgpt.com/g/g-p-67c8ade5fbf08191a794c5628247d03b-dd-discord-bot/c/link_placeholder">Commands &amp; Interactions</a></li>
<li><a href="https://chatgpt.com/g/g-p-67c8ade5fbf08191a794c5628247d03b-dd-discord-bot/c/link_placeholder">Troubleshooting</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Configuration Guide

Nova's configuration is managed through the `config.json` file. This file allows customization of bot behavior, permissions, stream notifications, leveling, and more.

## **General Settings**

| Key           | Description |
|--------------|-------------|
| `prefix`     | **(Legacy)** Prefix for command handling. Only included for backwards compatibility (default: `!`). Slash commands are the primary method of interaction. |
| `token`      | The bot's **Discord token** (keep this secret!). |
| `owner`      | The **Discord User ID** of the bot's owner (used for admin commands). |
| `client_id`  | The bot’s **Discord application ID**. |
| `test_guild_id` | The Discord server (guild) ID used for **testing commands** before global deployment. |

## **Permissions**
Nova allows role-based permissions for different bot functions.

| Key                 | Description |
|---------------------|-------------|
| `admin`            | Role ID for **server administrators** who can access bot settings and sensitive commands. |
| `moderator`        | Role ID for **moderators** (currently unused, can be expanded in the future). |
| `content_notifier` | Role ID for users allowed to trigger **stream and video notifications** manually. |

## **Stream Announcements**
Nova integrates with **Twitch** and **YouTube** to send stream notifications.

### **Twitch Configuration**
| Key                | Description |
|-------------------|-------------|
| `client_id`      | Your **Twitch API Client ID**. |
| `client_secret`  | Your **Twitch API Secret**. |
| `announce_channel` | The **Discord channel ID** where live stream notifications will be posted. |

### **YouTube Configuration**
| Key                | Description |
|-------------------|-------------|
| `api_key`        | Your **YouTube API Key** (used to fetch new video uploads). |
| `announce_channel` | The **Discord channel ID** where new YouTube video announcements will be posted. |

## **Welcome System**
Nova supports a **custom welcome message system**.

| Key                | Description |
|-------------------|-------------|
| `channel_id`      | The **Discord channel ID** where welcome messages are sent. |
| `image_url`       | URL of a **background image** used in the welcome embed. |
| `thumbnail_url`   | URL of a **thumbnail image** (e.g., server logo or bot avatar). |

## **Leveling System**
Nova includes a customizable **XP-based leveling system**.

### **General Leveling Settings**
| Key       | Description |
|----------|-------------|
| `enabled` | Enables or disables the leveling system (`true` or `false`). |

### **XP Methods**
XP is awarded based on **messages, voice activity, and reactions**.

| Key            | Description |
|--------------|-------------|
| `message_xp`  | XP for sending messages. |
| `voice_xp`    | XP for participating in voice channels. |
| `reaction_xp` | XP for reacting to messages. |

Each XP method has sub-settings:

| Sub-Key   | Description |
|-----------|-------------|
| `enabled` | Enables XP for this method. |
| `min_xp`  | Minimum XP gain per event. |
| `max_xp`  | Maximum XP gain per event. |
| `cooldown` | Cooldown (in seconds) before XP can be gained again. |

### **Leveling Formula**
| Key           | Description |
|--------------|-------------|
| `multiplier` | Scaling factor for XP progression. |
| `base_xp`    | Base XP required for level-ups. |

### **Level-Up Messages**
| Key          | Description |
|-------------|-------------|
| `enabled`   | Enables level-up notifications (`true` or `false`). |
| `channel_id` | The **Discord channel ID** where level-up messages are sent. |

## **Next Steps**
- [[Setup & Installation]()](link_placeholder)
- [[Commands & Interactions]()](link_placeholder)
- [[Troubleshooting]()](link_placeholder)