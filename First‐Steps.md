# 🎯 First Steps

Get started with your MC Server Status Bot after installation.

---

## ✅ Prerequisites

Before starting, ensure you have:
- ✅ Bot installed ([Installation Guide](Installation))
- ✅ Discord bot created and invited ([Discord Bot Setup](Discord-Bot-Setup))
- ✅ Bot online and running

---

## Step 1: Verify Bot is Online

1. Check your Discord server
2. Bot should appear in member list with green status
3. If offline, start the bot:
   - **Windows:** Double-click `start_bot.bat`
   - **Linux/Mac:** Run `./start_bot.sh`

---

## Step 2: Check Permissions

Run `/checkperms` in the channel where you want status messages:

```
/checkperms
```

**Expected result:**
```
✅ All Permissions OK
```

**If permissions missing:**
1. Right-click the channel → Edit Channel
2. Go to Permissions
3. Add bot role with required permissions
4. Run `/checkperms` again

---

## Step 3: Add Your First Server

1. Run the setup command:
   ```
   /setup
   ```

2. Click **"Add Server"** button

3. Fill in server details:
   - **Server IP:** `play.yourdomain.com` (or IP address)
   - **Port:** `25565` (Java default) or `19132` (Bedrock)
   - **Display Name:** `My Server`
   - **Channel:** Select where to post status

4. Click **"Confirm"**

5. Wait 10-30 seconds for status message to appear!

---

## Step 4: Customize (Optional)

### Change Server Icon

Server favicons are automatically fetched from Minecraft servers.

### Change Display Name

1. Run `/setup`
2. Select server
3. Click "Edit"
4. Update name

### Change Update Interval

Edit `configs/[guild-id].json`:
```json
{
  "updateInterval": 60000
}
```
(Value in milliseconds, 60000 = 1 minute)

Then run `/reload`

---

## Step 5: Test Everything

### Check Status Updates

1. Wait 1-2 minutes
2. Status message should update automatically
3. Player count should reflect current state

### Test Server Offline Detection

1. Stop your Minecraft server
2. Within 1-2 minutes, status should show offline
3. Restart server
4. Status should return to online

---

## 🎨 Advanced Configuration

### Multi-Server Setup

Repeat Step 3 for each server:
- Different Minecraft servers
- Same server, different channels
- Different guilds

### Language Settings

Change bot language in `global-config.json`:
```json
{
  "language": "de"
}
```
Available: `en` (English), `de` (German)

Then `/reload`

### Custom Emojis

Edit emoji configuration in your guild config:
```json
{
  "emojis": {
    "online": "🟢",
    "offline": "🔴"
  }
}
```

---

## ⚠️ Common First-Time Issues

### Bot doesn't respond to `/setup`

**Solution:**
- Wait a few minutes after inviting
- Restart Discord
- Verify bot has `applications.commands` scope

### Status message doesn't appear

**Solution:**
- Check bot has permissions in channel
- Run `/checkperms`
- Verify server IP is correct
- Check firewall allows query protocol

### "Server Offline" but server is running

**Solution:**
- Verify IP and port are correct
- Check server allows status queries
- Enable `enable-query=true` in server.properties (Java)

---

## 🎓 Next Steps

Now that your bot is running:

- 📖 [Learn all commands](Commands)
- ⚙️ [Advanced configuration](Configuration)
- 🌍 [Help translate](Contributing-Translations)
- 🐛 [[Report issues](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)

---

[← Back to Installation](Installation) | [Next: Commands →](Commands)