# 🤖 Discord Bot Setup Guide

Learn how to create a Discord bot and get your bot token.

---

## Step 1: Create a Discord Application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Log in with your Discord account
3. Click **"New Application"** (top right)
4. Give your bot a name (e.g., `MC Server Stats Bot`)
5. Click **"Create"**

---

## Step 2: Generate Bot Token

1. Click on **"Bot"** in the left sidebar
2. Click **"Reset Token"** (or **"Copy"** if visible)
3. **Save this token immediately!**

> ⚠️ **Warning:** Never share this token publicly. Anyone with this token can control your bot.

---

## Step 3: Configure Installation Settings

This ensures the bot creates a proper role when invited:

1. Click on **"Installation"** in the left sidebar

2. Under **"Installation Contexts"**:
   - ❌ **Uncheck** User Install
   - ✅ **Check** Guild Install

3. Under **"Default Install Settings"**:
   
   **Scopes:**
   - ✅ `bot`
   - ✅ `applications.commands`
   
   **Permissions:**
   - ✅ `View Channels`
   - ✅ `Send Messages`
   - ✅ `Embed Links`
   - ✅ `Attach Files`
   - ✅ `Read Message History`

4. Click **"Save Changes"**

> 💡 **Note:** This bot uses Slash Commands and does not require Privileged Gateway Intents.

---

## Step 4: Bot Privacy Settings (Optional)

If you want to prevent others from adding your bot to their servers:

1. Click on **"Bot"** in the left sidebar
2. Scroll down to **"Authorization Flow"**
3. Find **"Public Bot"** toggle
4. **Disable** the toggle (slide to OFF/gray)

**What this does:**
- ✅ Only YOU can invite the bot to servers
- ✅ Others cannot use your invite link to add it to their servers
- ✅ Recommended for private/personal bots

**Leave enabled if:**
- You want others to be able to add your bot
- You're creating a public bot for the community

> 💡 **Tip:** For personal server monitoring, disable "Public Bot" to keep your bot private!

---

## Step 5: Get Invite Link

1. Stay in the **"Installation"** tab
2. Scroll to **"Install Link"**
3. Copy the **Discord Provided Link**
4. Paste into browser, select server, **"Authorize"**

### Alternative: OAuth2 URL Generator

1. Go to **"OAuth2"** → **"URL Generator"**
2. Select scopes: `bot` + `applications.commands`
3. Select the same permissions as above
4. Copy generated URL and use to invite bot

---

## Step 6: Configure the Bot

Add your token to the bot:

**Using the Installer:**
- The installer will ask for your token during setup
- Simply paste it when prompted

**Manual Configuration:**
1. Open `global-config.json`
2. Find: `"token": ""`
3. Paste your token: `"token": "YOUR_TOKEN_HERE"`
4. Save the file

---

## 🎯 Recommended Permissions

| Permission | Why Needed |
|-----------|-----------|
| View Channels | See where to post updates |
| Send Messages | Post status messages |
| Embed Links | Display rich embeds |
| Attach Files | Server icons |
| Read Message History | Update existing messages |

---

## ⚠️ Troubleshooting

### Token is invalid
- Make sure you copied the complete token
- Token must be at least 50 characters
- If exposed, regenerate immediately

### Bot doesn't respond
- Verify bot is online
- Check you invited with `applications.commands` scope
- Ensure permissions in channel

### Commands don't appear
- Wait a few minutes (Discord caches)
- Restart Discord
- Type `/` in chat to refresh

---

## 🔒 Security Best Practices

1. **Never commit token to Git** - Add `global-config.json` to `.gitignore`
2. **Don't share screenshots** with token visible
3. **Regenerate if exposed** immediately
4. **Use environment variables** in production

---

## 📚 Additional Resources

- [Discord Developer Docs](https://discord.com/developers/docs)
- [Discord.js Guide](https://discordjs.guide/)

---

[← Back to Installation](Installation) | [Next: First Steps →](First-Steps)