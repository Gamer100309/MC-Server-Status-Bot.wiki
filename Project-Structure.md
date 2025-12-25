# 📂 Project Structure

Overview of the bot's code organization and architecture.

---

## 🗂️ Directory Structure
```
MC-Server-Status-Bot/
├── Mc Server Stats Bot/          # Main bot directory
│   ├── index.js                  # Main entry point
│   ├── package.json              # Dependencies
│   ├── global-config.json        # Global configuration
│   │
│   ├── classes/                  # Core classes
│   │   ├── StatusChecker.js      # Server status checking
│   │   ├── CommandHandler.js     # Command processing
│   │   ├── ConfigManager.js      # Configuration management
│   │   ├── EmbedBuilder.js       # Discord embed creation
│   │   ├── IconManager.js        # Server icon handling
│   │   ├── InteractionHandler.js # Button/menu interactions
│   │   ├── Logger.js             # Logging utility
│   │   ├── MessageHandler.js     # Message management
│   │   ├── MonitoringManager.js  # Status monitoring
│   │   ├── PermissionManager.js  # Permission checking
│   │   ├── SetupMenus.js         # Setup menu system
│   │   └── StateManager.js       # State management
│   │
│   ├── configs/                  # Per-guild configurations
│   │   └── [guild-id].json       # Guild-specific settings
│   │
│   ├── texts/                    # Language files
│   │   ├── en.json               # English
│   │   └── de.json               # German
│   │
│   ├── Debug/                    # Debug & testing tools
│   │   ├── master-debug.js       # Master debug script
│   │   ├── token-validator.js    # Token validation
│   │   ├── config-validator.js   # Config validation
│   │   ├── network-test.js       # Network testing
│   │   └── ... (30+ tools)
│   │
│   └── LICENSE                   # GPL v3.0 license
│
├── install.sh                    # Linux one-line installer
├── .gitignore                    # Git ignore rules
└── README.md                     # Main documentation
```

---

## 🔧 Core Components

### Entry Point

**File:** `Mc Server Stats Bot/index.js`

**Responsibilities:**
- Initialize Discord client
- Load configuration
- Register commands
- Start monitoring
- Handle events

**Key code:**
```javascript
const client = new Client({ intents: [...] });
const configManager = new ConfigManager();
const statusChecker = new StatusChecker();
// ... initialization
client.login(config.token);
```

---

## 📚 Classes Overview

### StatusChecker.js

**Purpose:** Check Minecraft server status

**Key methods:**
- `checkServer(ip, port, type)` - Query server
- `parseResponse(data)` - Parse server data
- `handleTimeout()` - Handle timeouts

**Dependencies:**
- `minecraft-server-util`

---

### CommandHandler.js

**Purpose:** Process slash commands

**Key methods:**
- `handleCommand(interaction)` - Route commands
- `validatePermissions(interaction)` - Check permissions
- `executeCommand(command, args)` - Run command

**Handled commands:**
- `/setup`
- `/reload`
- `/refresh`
- `/botinfo`
- `/checkperms`

---

### ConfigManager.js

**Purpose:** Manage configurations

**Key methods:**
- `loadGlobalConfig()` - Load global settings
- `loadGuildConfig(guildId)` - Load guild config
- `saveConfig(guildId, data)` - Save changes
- `validateConfig(data)` - Validate structure

**Config locations:**
- Global: `global-config.json`
- Guild: `configs/[guild-id].json`

---

### EmbedBuilder.js

**Purpose:** Create Discord embeds

**Key methods:**
- `createStatusEmbed(server, status)` - Server status
- `createErrorEmbed(message)` - Error messages
- `createInfoEmbed(title, description)` - Info messages

**Features:**
- Color coding (online/offline)
- Server icons
- Player count
- Latency display

---

### MessageHandler.js

**Purpose:** Manage status messages

**Key methods:**
- `createMessage(channel, embed)` - Create new message
- `updateMessage(messageId, embed)` - Update existing
- `deleteMessage(messageId)` - Delete message
- `fetchMessage(channelId, messageId)` - Fetch message

---

### MonitoringManager.js

**Purpose:** Monitor servers continuously

**Key methods:**
- `startMonitoring(guildId)` - Start monitoring
- `stopMonitoring(guildId)` - Stop monitoring
- `updateStatus(server)` - Check and update
- `scheduleNextUpdate()` - Schedule next check

**Update cycle:**
1. Check server status
2. Update Discord message
3. Schedule next update
4. Handle errors

---

### PermissionManager.js

**Purpose:** Check permissions

**Key methods:**
- `hasPermission(member, type)` - Check permission
- `canUseSetup(member)` - Can use setup commands
- `getBotPermissions(channel)` - Get bot permissions
- `checkRequiredPermissions()` - Verify bot has needed perms

---

### SetupMenus.js

**Purpose:** Interactive setup system

**Key methods:**
- `showMainMenu(interaction)` - Show main menu
- `handleAddServer(interaction)` - Add server flow
- `handleRemoveServer(interaction)` - Remove server flow
- `handleServerSelection()` - Server selection menu

**Menu flow:**
```
Main Menu
├── Add Server → Server Details → Confirm
├── Remove Server → Select Server → Confirm
├── View Servers → Server List
└── Refresh → Confirm → Execute
```

---

### StateManager.js

**Purpose:** Manage bot state

**Key methods:**
- `saveState(key, value)` - Save state
- `loadState(key)` - Load state
- `clearState(key)` - Clear state

**Stored state:**
- Active monitoring sessions
- Pending interactions
- Message IDs
- Temporary data

---

### Logger.js

**Purpose:** Logging system

**Key methods:**
- `info(message)` - Info logs
- `error(message, error)` - Error logs
- `debug(message)` - Debug logs
- `warn(message)` - Warning logs

**Log format:**
```
[2025-12-25 18:00:00] [INFO] Bot started
[2025-12-25 18:00:01] [ERROR] Failed to query server: ECONNREFUSED
```

---

## 🌍 Language System

### Text Files

**Location:** `Mc Server Stats Bot/texts/`

**Structure:**
```json
{
  "welcome": "Welcome!",
  "setup": {
    "title": "Server Setup",
    "addServer": "Add Server"
  },
  "errors": {
    "serverOffline": "Server is offline"
  }
}
```

**Loading:**
```javascript
const language = config.language || 'en';
const texts = require(`./texts/${language}.json`);
```

---

## 🐛 Debug Tools

### Debug Directory

**Location:** `Mc Server Stats Bot/Debug/`

**Purpose:** Testing and diagnostics

**Categories:**

**Validation:**
- `token-validator.js` - Validate bot token
- `config-validator.js` - Validate configs
- `language-validator.js` - Validate language files

**Testing:**
- `network-test.js` - Test network connectivity
- `command-tester.js` - Test commands
- `status-simulator.js` - Simulate server status

**Analysis:**
- `error-analyzer.js` - Analyze errors
- `performance-monitor.js` - Monitor performance
- `state-analyzer.js` - Analyze bot state

**Utilities:**
- `fix-syntax.js` - Fix JSON syntax
- `export-report.js` - Export debug report
- `health-monitor.js` - Health check

---

## 🚀 Installation Script

### install.sh

**Location:** Root directory

**Purpose:** One-line Linux installation

**Usage:**
```bash
curl -sSL https://raw.githubusercontent.com/Gamer100309/MC-Server-Status-Bot/main/install.sh | bash
```

**Features:**
- Auto-detects architecture (x64/ARM64)
- Downloads correct installer
- Makes executable
- Runs installation
- Cleanup

**Supported architectures:**
- x86_64 (standard Linux)
- aarch64/arm64 (Raspberry Pi, ARM servers)

---

## 📦 Dependencies

### Production Dependencies

**Discord.js v14:**
```json
"discord.js": "^14.14.1"
```
- Discord API wrapper
- Slash commands
- Interactions

**minecraft-server-util:**
```json
"minecraft-server-util": "^5.4.3"
```
- Server status queries
- Java & Bedrock support
- Server icons

**Other:**
- `fs` - File system (built-in)
- `path` - Path utilities (built-in)

---

## 🔄 Data Flow

### Command Execution Flow
```
User types /setup
    ↓
Discord API
    ↓
index.js (event handler)
    ↓
CommandHandler.handleCommand()
    ↓
PermissionManager.hasPermission()
    ↓
SetupMenus.showMainMenu()
    ↓
User interaction (button click)
    ↓
InteractionHandler.handleInteraction()
    ↓
Execute action
    ↓
Update Discord message
```

### Status Update Flow
```
MonitoringManager schedules update
    ↓
StatusChecker.checkServer()
    ↓
Query Minecraft server
    ↓
Parse response
    ↓
EmbedBuilder.createStatusEmbed()
    ↓
MessageHandler.updateMessage()
    ↓
Discord API updates message
    ↓
Schedule next update
```

---

## 🔧 Configuration Flow

### Loading Configurations
```
Bot starts
    ↓
ConfigManager.loadGlobalConfig()
    ↓
Load global-config.json
    ↓
Bot joins guild
    ↓
ConfigManager.loadGuildConfig(guildId)
    ↓
Load configs/[guild-id].json
    ↓
Start monitoring for guild
```

---

## 📊 State Management

### In-Memory State

**Active monitoring:**
```javascript
{
  "guildId": "123456789",
  "servers": [
    {
      "id": "server-1",
      "lastCheck": 1234567890,
      "status": "online",
      "messageId": "987654321"
    }
  ]
}
```

**Persistent state** is saved to configs.

---

## 🔗 Module Relationships
```
index.js
├── ConfigManager → loads configs
├── CommandHandler → processes commands
│   ├── PermissionManager → checks permissions
│   ├── SetupMenus → interactive menus
│   └── InteractionHandler → handles buttons
├── MonitoringManager → monitors servers
│   ├── StatusChecker → queries servers
│   ├── EmbedBuilder → creates embeds
│   └── MessageHandler → updates messages
└── Logger → logs everything
```

---

## 🎯 Adding New Features

### To add a new command:

1. Register command in `index.js`
2. Add handler in `CommandHandler.js`
3. Add translations in `texts/*.json`
4. Update documentation

### To add a new server type:

1. Add support in `StatusChecker.js`
2. Update `EmbedBuilder.js` if needed
3. Add type validation
4. Test thoroughly

---

## 📚 Learn More

- [Development Setup](Development-Setup) - Set up dev environment
- [Contributing Code](Contributing-Code) - Contribution guidelines
- [Debug Tools](Debug-Tools) - Using debug utilities

---

[← Back to Home](Home)