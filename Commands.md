# 🎯 Commands Reference

Complete reference for all available bot commands.

---

## 📋 Command Overview

| Command | Description | Permission |
|---------|-------------|-----------|
| `/setup` | Interactive setup wizard | Admin/Setup Role |
| `/reload` | Reload configuration | Admin/Setup Role |
| `/refresh` | Recreate status messages | Admin/Setup Role |
| `/botinfo` | Show bot information | Everyone |
| `/checkperms` | Check bot permissions | Everyone |

---

## 🛠️ `/setup`

**Interactive setup menu for server configuration**

**Usage:** `/setup`

**What it does:**
- Add/remove Minecraft servers
- Configure server settings
- Set monitoring channels
- Customize display messages

**Menu Options:**
- 🆕 Add Server
- 🗑️ Remove Server
- ⚙️ Configure
- 📊 View All
- 🔄 Refresh

---

## 🔄 `/reload`

**Reload bot configuration and restart monitoring**

**Usage:** `/reload`

**When to use:**
- After editing config files
- When monitoring seems stuck
- After server IP changes

**What happens:**
1. Stops current monitoring
2. Reloads all configurations
3. Restarts monitoring
4. Updates status messages

---

## 🔃 `/refresh`

**Delete and recreate all status messages**

**Usage:** `/refresh`

**When to use:**
- Messages are corrupted
- Channel permissions changed
- Reset message formatting

**Caution:** Old message links will break!

---

## ℹ️ `/botinfo`

**Display bot statistics**

**Usage:** `/botinfo`

**Shows:**
- Version, uptime
- Guild/server count
- Memory usage
- Node.js/Discord.js versions

---

## ✅ `/checkperms`

**Check bot permissions in current channel**

**Usage:** `/checkperms`

**Checks:**
- View Channels
- Send Messages
- Embed Links
- Attach Files
- Read Message History

---

[← Back to Home](Home)