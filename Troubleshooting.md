# 🐛 Troubleshooting Guide

Solutions to common problems and error messages.

---

## 🚨 Bot Won't Start

### Error: "Invalid token"

**Cause:** Bot token in `global-config.json` is incorrect or missing.

**Solution:**
1. Open `global-config.json`
2. Verify token is correct (should be 50+ characters)
3. No spaces before/after token
4. If exposed, regenerate in Discord Developer Portal

---

### Error: "Cannot find module"

**Cause:** Missing dependencies.

**Solution:**
```bash
npm install
```

---

### Error: "Node version too old"

**Cause:** Node.js version below 18.

**Solution:**
```bash
# Check version
node --version

# If <18, update Node.js
# Download from: https://nodejs.org/
```

---

## 💬 Commands Don't Work

### Commands don't appear in Discord

**Solutions:**

1. **Wait 5-10 minutes** - Discord caches commands
2. **Restart Discord** - Force refresh
3. **Check bot scope:**
   - Re-invite with `applications.commands` scope
   - Use Installation settings method
4. **Type `/`** in chat to force refresh

---

### "Unknown interaction" error

**Cause:** Network lag or expired interaction (>3 seconds).

**Solution:**
- Try command again
- Check bot's internet connection
- If persists, report as bug

---

### Permission denied

**Solutions:**

1. **Check your permissions:**
   - Need Administrator OR Setup Role

2. **Verify Setup Role (if configured):**
   - Open `configs/[guild-id].json`
   - Check `setupRole` is your role ID
   - Run `/reload`

---

## 📊 Status Messages Issues

### Status shows "Server Offline" but server is online

**Causes & Solutions:**

**1. Wrong IP or Port**
- Verify IP is correct (not `localhost`)
- Check port: 25565 (Java) or 19132 (Bedrock)
- Try with/without `srv` record

**2. Firewall blocking queries**
- Check server firewall allows status queries
- Port must be open for both gameplay AND queries

**3. Server query disabled**

For **Java Edition:**
```properties
# server.properties
enable-query=true
query.port=25565
```

For **Bedrock Edition:**
```properties
# server.properties
server-authoritative-movement=server-auth
```

---

### Status message doesn't update

**Solutions:**

1. **Check update interval:**
   - Default: 60 seconds
   - Edit `configs/[guild-id].json`

2. **Restart monitoring:**
   ```
   /reload
   ```

3. **Check bot logs:**
   - Look for errors
   - Verify internet connection

---

### Status message disappeared

**Causes:**

1. **Message deleted** - Bot will recreate in 1-2 minutes
2. **Channel deleted** - Run `/setup` to reconfigure
3. **Bot lost permissions** - Check `/checkperms`

**Solution:**
```
/refresh
```

---

## 🔐 Permission Errors

### Bot can't send messages

**Check:**

1. **Channel permissions:**
   - Right-click channel → Edit Channel
   - Permissions → Bot Role
   - Enable: Send Messages, Embed Links

2. **Role hierarchy:**
   - Bot role above restricted roles
   - Not below "muted" roles

3. **Run diagnostic:**
   ```
   /checkperms
   ```

---

### Bot can't see channels

**Solution:**

1. Channel Settings → Permissions
2. Add bot role
3. Enable: View Channels

---

## 🌍 Language Issues

### Bot shows wrong language

**Solution:**

1. Edit `global-config.json`:
   ```json
   {
     "language": "en"
   }
   ```

2. Reload:
   ```
   /reload
   ```

**Available:** `en`, `de`

---

### Translation missing/incorrect

**Solutions:**

1. **Switch to English temporarily:**
   ```json
   { "language": "en" }
   ```

2. **Report the issue:**
   - GitHub Issues
   - Include language code and missing text

3. **Fix it yourself:**
   - Edit `languages/[lang].json`
   - Submit PR!

---

## 🖼️ Server Icon Issues

### Icon not showing

**Causes:**

1. **Bedrock servers** - Don't support icons
2. **Server offline** - Can't fetch icon
3. **No favicon** - Server doesn't have one

**Solution:**
- Icons only work for Java Edition
- Server must have `server-icon.png`

---

### Wrong icon showing

**Cause:** Cached from previous server.

**Solution:**
```
/refresh
```

This clears cache and fetches fresh icon.

---

## 💾 High Memory Usage

### Bot using >300 MB RAM

**Solutions:**

1. **Restart bot:**
   - Stop and start again
   - Should return to ~50-150 MB

2. **Check for memory leaks:**
   - Monitor over 24 hours
   - If grows continuously, report bug

3. **Reduce update frequency:**
   ```json
   {
     "updateInterval": 120000
   }
   ```
   (2 minutes instead of 1)

---

## 🔄 Update Problems

### Bot won't start after update

**Solutions:**

1. **Reinstall dependencies:**
   ```bash
   rm -rf node_modules
   npm install
   ```

2. **Check breaking changes:**
   - Read [[Changelog](https://github.com/Gamer100309/MC-Server-Status-Bot/releases)](https://github.com/Gamer100309/MC-Server-Status-Bot/releases)
   - May need to update config

3. **Rollback if needed:**
   ```bash
   git checkout [previous-version]
   npm install
   ```

---

## 🌐 Network Issues

### Bot can't connect to Minecraft server

**Check:**

1. **Server is online:**
   - Connect via Minecraft client
   - Use online server status checkers

2. **Bot's internet:**
   - Can bot reach internet?
   - Try pinging server from bot's machine

3. **Firewall:**
   - Server firewall allows queries
   - Bot's network allows outbound connections

---

### High latency shown

**Causes:**

1. **Actual network latency** - Server is slow
2. **Bot's connection** - Bot has slow internet
3. **Server overloaded** - Server lagging

**Not a bot issue** if:
- Minecraft client also shows high ping
- Other status checkers show same latency

---

## 🔧 Configuration Problems

### Config file corrupted

**Symptoms:**
- Bot won't start
- JSON parse errors

**Solution:**

1. **Validate JSON:**
   - Use https://jsonlint.com
   - Check for missing commas, brackets

2. **Common mistakes:**
   ```json
   // ❌ WRONG
   {
     "token": "abc123",  // No comma on last item
   }
   
   // ✅ CORRECT
   {
     "token": "abc123"
   }
   ```

3. **Restore from backup:**
   - Use your backup (you made one, right?)
   - Or recreate with `/setup`

---

### Guild config not loading

**Check:**

1. **Filename:**
   - Must be `[guild-id].json`
   - Get guild ID with Developer Mode

2. **Location:**
   - Must be in `configs/` folder

3. **Reload:**
   ```
   /reload
   ```

---

## 📱 Mobile App Issues

### Commands don't work on mobile

**Cause:** Mobile Discord sometimes lags.

**Solution:**
- Wait a bit longer
- Restart Discord app
- Use desktop version

---

## 🔍 Debug Tools

### Using Debug Tools

**Windows:**
```bash
Test_all_debug_tools.bat
```

**Linux/Mac:**
```bash
./Test_all_debug_tools.sh
```

**Individual tests:**
```bash
node Debug/token-validator.js
node Debug/network-test.js
node Debug/config-validator.js
```

See [Debug Tools](Debug-Tools) for full documentation.

---

## 📞 Still Need Help?

If your issue isn't listed here:

1. **Check logs:**
   - Look in `logs/` folder
   - Recent errors often indicate the problem

2. **Search existing issues:**
   - [[GitHub Issues](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)
   - Your problem might be solved already

3. **Ask for help:**
   - [[GitHub Discussions](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)
   - [[Report a Bug](https://github.com/Gamer100309/MC-Server-Status-Bot/issues/new)](https://github.com/Gamer100309/MC-Server-Status-Bot/issues/new)

**When asking for help, include:**
- Bot version
- Operating system
- Error message (full text)
- What you tried already
- Relevant log files

---

[← Back to Home](Home) | [Commands Reference →](Commands)