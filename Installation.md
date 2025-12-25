# 📦 Installation Guide

Complete installation guide for **MC Server Status Bot** on Windows, Linux, and macOS.

---

## 🎯 Choose Your Platform

Jump to your operating system:
- [[🪟 Windows](https://github.com/Gamer100309/MC-Server-Status-Bot/wiki/_new#windows)](#windows)
- [[🐧 Linux](https://github.com/Gamer100309/MC-Server-Status-Bot/wiki/_new#linux)](#linux)
- [[🍎 macOS](https://github.com/Gamer100309/MC-Server-Status-Bot/wiki/_new#macos)](#macos)
- [[⚙️ Manual Installation](https://github.com/Gamer100309/MC-Server-Status-Bot/wiki/_new#manual-installation)](#manual-installation)

---

## 🪟 Windows

### Prerequisites
- Windows 10 or higher
- Internet connection

### One-Click Installation

**Step 1: Download the Installer**

[[⬇️ Download Windows x64 Installer](https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest/download/RedCity_Industries_MC_Stats_Bot_Installer_Windows_x64.exe)](https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest/download/RedCity_Industries_MC_Stats_Bot_Installer_Windows_x64.exe)

**Step 2: Run the Installer**

1. Double-click the downloaded `.exe` file
2. If you see "Windows protected your PC":
   - Click **"More info"**
   - Click **"Run anyway"**

**Step 3: Follow the Wizard**

The installer will:
1. ✅ Check for Node.js and npm
2. ✅ Download the bot files
3. ✅ Install dependencies automatically
4. ✅ Ask for your Discord Bot Token
5. ✅ Create start scripts
6. ✅ Optionally start the bot

**Step 4: Done!**

Your bot is now installed and ready to use!

### Troubleshooting

**Antivirus blocks the installer**
- Add an exception for the installer
- The installer is safe and open-source

**Node.js not found**
- Download from [[nodejs.org](https://nodejs.org/)](https://nodejs.org/)
- Install Node.js 18 or higher
- Re-run the installer

---

## 🐧 Linux

### Prerequisites
- Any modern Linux distribution
- Internet connection
- `curl` or `wget` installed

### Method 1: One-Line Install (Recommended)

Simply paste this command in your terminal:

```bash
curl -sSL https://raw.githubusercontent.com/Gamer100309/MC-Server-Status-Bot/main/install.sh | bash
```

The script automatically:
- Detects your architecture (x64 or ARM64)
- Downloads the correct installer
- Makes it executable
- Runs the installation

### Method 2: Manual Download

**For x64 Systems (Ubuntu, Debian, Fedora, etc.):**

```bash
# Download
wget https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest/download/RedCity_Industries_MC_Stats_Bot_Installer_Linux_x64

# Make executable
chmod +x RedCity_Industries_MC_Stats_Bot_Installer_Linux_x64

# Run
./RedCity_Industries_MC_Stats_Bot_Installer_Linux_x64
```

**For ARM64 Systems (Raspberry Pi, ARM servers):**

```bash
# Download
wget https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest/download/RedCity_Industries_MC_Stats_Bot_Installer_Linux_ARM64

# Make executable
chmod +x RedCity_Industries_MC_Stats_Bot_Installer_Linux_ARM64

# Run
./RedCity_Industries_MC_Stats_Bot_Installer_Linux_ARM64
```

### Troubleshooting

**Permission denied error**
```bash
chmod +x RedCity_Industries_MC_Stats_Bot_Installer_Linux_x64
```

**Node.js not installed**

Ubuntu/Debian:
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Fedora:
```bash
sudo dnf install nodejs npm
```

Arch Linux:
```bash
sudo pacman -S nodejs npm
```

---

## 🍎 macOS

⚠️ **Community Support** - These installers are provided but not officially tested.

### Prerequisites
- macOS 10.15 (Catalina) or higher
- Internet connection

### Installation

**For Apple Silicon (M1/M2/M3/M4):**

```bash
# Download
curl -L https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest/download/RedCity_Industries_MC_Stats_Bot_Installer_macOS_ARM64 -o installer-macos

# Remove quarantine (required!)
xattr -d com.apple.quarantine installer-macos

# Make executable
chmod +x installer-macos

# Run
./installer-macos
```

**For Intel Macs:**

```bash
# Download
curl -L https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest/download/RedCity_Industries_MC_Stats_Bot_Installer_macOS_x64 -o installer-macos

# Remove quarantine (required!)
xattr -d com.apple.quarantine installer-macos

# Make executable
chmod +x installer-macos

# Run
./installer-macos
```

### Troubleshooting

**"App cannot be opened" error**

Method 1: Remove quarantine (recommended)
```bash
xattr -d com.apple.quarantine installer-macos
```

Method 2: System Preferences
1. Go to **System Preferences → Security & Privacy**
2. Click **"Open Anyway"** next to the blocked app message

**Still having issues?**
- Use the [[Manual Installation](https://github.com/Gamer100309/MC-Server-Status-Bot/wiki/_new#manual-installation)](#manual-installation) method
- Report the issue on [[GitHub](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)

---

## ⚙️ Manual Installation

For advanced users or if the automated installer doesn't work.

### Prerequisites
- Node.js 18+ and npm installed
- Git (optional, for cloning)

### Steps

**1. Download the Bot**

Option A: Clone with Git
```bash
git clone https://github.com/Gamer100309/MC-Server-Status-Bot.git
cd MC-Server-Status-Bot/Mc\ Server\ Stats\ Bot
```

Option B: Download ZIP
1. Go to [[Releases](https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest)](https://github.com/Gamer100309/MC-Server-Status-Bot/releases/latest)
2. Download "Source code (zip)"
3. Extract to your desired location
4. Navigate to `Mc Server Stats Bot` folder

**2. Install Dependencies**

```bash
npm install
```

**3. Configure Bot Token**

Create a `global-config.json` file:

```json
{
  "token": "YOUR_DISCORD_BOT_TOKEN_HERE",
  "clientId": "YOUR_BOT_CLIENT_ID",
  "defaultLanguage": "en"
}
```

See [Discord Bot Setup](Discord-Bot-Setup) for getting your token.

**4. Start the Bot**

```bash
node index.js
```

The bot should now be online! ✅

### Creating Start Scripts

**Windows (start_bot.bat):**
```batch
@echo off
node index.js
pause
```

**Linux/Mac (start_bot.sh):**
```bash
#!/bin/bash
node index.js
```

Make it executable:
```bash
chmod +x start_bot.sh
```

---

## 📋 What the Installer Does

For transparency, here's what the automated installer does:

1. **System Validation**
   - Checks for Node.js 18+
   - Checks for npm
   - Verifies write permissions

2. **Downloads Bot Files**
   - Fetches latest release from GitHub
   - Extracts to chosen directory

3. **Creates Directory Structure**
   - `configs/` - Per-guild configuration
   - `states/` - Status message tracking
   - `Icons/` - Server favicons
   - `logs/` - Debug and error logs

4. **Configuration Setup**
   - Prompts for Discord Bot Token
   - Validates token format
   - Creates `global-config.json`

5. **Dependency Installation**
   - Runs `npm install` automatically
   - Installs discord.js and minecraft-server-util

6. **Start Scripts**
   - Creates platform-specific launch scripts
   - Makes them executable (Linux/Mac)

7. **Optional Auto-Start**
   - Offers to start the bot immediately

---

## ✅ Verify Installation

After installation, verify everything works:

**1. Check bot is online in Discord**
- Bot should appear in your server's member list
- Status should be "Online" (green dot)

**2. Test a command**
```
/botinfo
```

If you see the bot information embed, installation was successful! 🎉

**3. Set up your first server**
```
/setup
```

Follow the interactive wizard to add your Minecraft server.

---

## 🔄 Next Steps

Now that the bot is installed:

1. [🤖 Discord Bot Setup](Discord-Bot-Setup) - If you haven't created your bot yet
2. [⚙️ First Steps](First-Steps) - Configure your first Minecraft server
3. [🎯 Commands](Commands) - Learn all available commands
4. [🎨 Customization](Customization) - Make it your own

---

## 💡 Need Help?

- ❓ [FAQ](FAQ) - Common questions
- 🐛 [Troubleshooting](Common-Issues) - Fix problems
- 💬 [Get Support](Getting-Help) - Ask the community

---

[🏠 Back to Home](Home) | [➡️ Next: Discord Bot Setup](Discord-Bot-Setup)