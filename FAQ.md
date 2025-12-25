# ❓ Frequently Asked Questions

Common questions and answers about the MC Server Status Bot.

---

## 🚀 General Questions

### What is this bot?

A Discord bot that monitors Minecraft servers and displays real-time status updates with player counts, latency, and server icons.

### Is it free?

Yes! Completely free and open source under GPL v3.

### What Minecraft versions are supported?

- Java Edition (all versions)
- Bedrock Edition (all versions)

### How many servers can I monitor?

Unlimited! Monitor as many servers as you want.

---

## 📦 Installation Questions

### Do I need a VPS/dedicated server?

No! The bot can run on:
- Your home PC (Windows/Linux/Mac)
- Raspberry Pi
- VPS/Cloud server
- Any computer with Node.js

### Can I run it 24/7 on my PC?

Yes, but your PC must stay on. For 24/7 uptime, consider:
- VPS (cheap, $3-5/month)
- Raspberry Pi (one-time cost)
- Free tier cloud services

### How much resources does it use?

Very light:
- RAM: ~50-150 MB
- CPU: <1% idle, ~5% when updating
- Disk: ~100 MB

---

## 🤖 Discord Bot Questions

### Do I need my own Discord bot?

Yes! You need to create a bot on Discord Developer Portal. See [Discord Bot Setup](Discord-Bot-Setup).

### Can multiple people use the same bot?

Yes! One bot can serve unlimited Discord servers (guilds).

### Why doesn't the bot respond to commands?

Common causes:
1. Bot offline
2. Missing `applications.commands` scope
3. No permissions in channel
4. Discord cache (restart Discord)

---

## 🔧 Configuration Questions

### Where are config files located?