<html><body>
<!--StartFragment--><html><head></head><body><h1>🤖 Discord Bot Setup Guide</h1>
<p>Learn how to create a Discord bot and get your bot token.</p>
<hr>
<h2>Step 1: Create a Discord Application</h2>
<ol>
<li>Go to the <a href="https://discord.com/developers/applications">Discord Developer Portal</a></li>
<li>Log in with your Discord account</li>
<li>Click <strong>"New Application"</strong> (top right)</li>
<li>Give your bot a name (e.g., <code>MC Server Stats Bot</code>)</li>
<li>Click <strong>"Create"</strong></li>
</ol>
<hr>
<h2>Step 2: Generate Bot Token</h2>
<ol>
<li>Click on <strong>"Bot"</strong> in the left sidebar</li>
<li>Click <strong>"Reset Token"</strong> (or <strong>"Copy"</strong> if visible)</li>
<li><strong>Save this token immediately!</strong></li>
</ol>
<blockquote>
<p>⚠️ <strong>Warning:</strong> Never share this token publicly. Anyone with this token can control your bot.</p>
</blockquote>
<hr>
<h2>Step 3: Configure Installation Settings</h2>
<p>This ensures the bot creates a proper role when invited:</p>
<ol>
<li>
<p>Click on <strong>"Installation"</strong> in the left sidebar</p>
</li>
<li>
<p>Under <strong>"Installation Contexts"</strong>:</p>
<ul>
<li>❌ <strong>Uncheck</strong> User Install</li>
<li>✅ <strong>Check</strong> Guild Install</li>
</ul>
</li>
<li>
<p>Under <strong>"Default Install Settings"</strong>:</p>
<p><strong>Scopes:</strong></p>
<ul>
<li>✅ <code>bot</code></li>
<li>✅ <code>applications.commands</code></li>
</ul>
<p><strong>Permissions:</strong></p>
<ul>
<li>✅ <code>View Channels</code></li>
<li>✅ <code>Send Messages</code></li>
<li>✅ <code>Embed Links</code></li>
<li>✅ <code>Attach Files</code></li>
<li>✅ <code>Read Message History</code></li>
</ul>
</li>
<li>
<p>Click <strong>"Save Changes"</strong></p>
</li>
</ol>
<blockquote>
<p>💡 <strong>Note:</strong> This bot uses Slash Commands and does not require Privileged Gateway Intents.</p>
</blockquote>
<hr>
<h2>Step 4: Get Invite Link</h2>
<ol>
<li>Stay in the <strong>"Installation"</strong> tab</li>
<li>Scroll to <strong>"Install Link"</strong></li>
<li>Copy the <strong>Discord Provided Link</strong></li>
<li>Paste into browser, select server, <strong>"Authorize"</strong></li>
</ol>
<h3>Alternative: OAuth2 URL Generator</h3>
<ol>
<li>Go to <strong>"OAuth2"</strong> → <strong>"URL Generator"</strong></li>
<li>Select scopes: <code>bot</code> + <code>applications.commands</code></li>
<li>Select the same permissions as above</li>
<li>Copy generated URL and use to invite bot</li>
</ol>
<hr>
<h2>Step 5: Configure the Bot</h2>
<p>Add your token to the bot:</p>
<p><strong>Using the Installer:</strong></p>
<ul>
<li>The installer will ask for your token during setup</li>
<li>Simply paste it when prompted</li>
</ul>
<p><strong>Manual Configuration:</strong></p>
<ol>
<li>Open <code>global-config.json</code></li>
<li>Find: <code>"token": ""</code></li>
<li>Paste your token: <code>"token": "YOUR_TOKEN_HERE"</code></li>
<li>Save the file</li>
</ol>
<hr>
<h2>🎯 Recommended Permissions</h2>

Permission | Why Needed
-- | --
View Channels | See where to post updates
Send Messages | Post status messages
Embed Links | Display rich embeds
Attach Files | Server icons
Read Message History | Update existing messages


<hr>
<h2>⚠️ Troubleshooting</h2>
<h3>Token is invalid</h3>
<ul>
<li>Make sure you copied the complete token</li>
<li>Token must be at least 50 characters</li>
<li>If exposed, regenerate immediately</li>
</ul>
<h3>Bot doesn't respond</h3>
<ul>
<li>Verify bot is online</li>
<li>Check you invited with <code>applications.commands</code> scope</li>
<li>Ensure permissions in channel</li>
</ul>
<h3>Commands don't appear</h3>
<ul>
<li>Wait a few minutes (Discord caches)</li>
<li>Restart Discord</li>
<li>Type <code>/</code> in chat to refresh</li>
</ul>
<hr>
<h2>🔒 Security Best Practices</h2>
<ol>
<li><strong>Never commit token to Git</strong> - Add <code>global-config.json</code> to <code>.gitignore</code></li>
<li><strong>Don't share screenshots</strong> with token visible</li>
<li><strong>Regenerate if exposed</strong> immediately</li>
<li><strong>Use environment variables</strong> in production</li>
</ol>
<hr>
<h2>📚 Additional Resources</h2>
<ul>
<li><a href="https://discord.com/developers/docs">Discord Developer Docs</a></li>
<li><a href="https://discordjs.guide/">Discord.js Guide</a></li>
</ul>
<hr>
<p><a>← Back to Installation</a> | <a>Next: First Steps →</a></p></body></html><!--EndFragment-->
</body>
</html># 🤖 Discord Bot Setup Guide

Learn how to create a Discord bot and get your bot token.

---

## Step 1: Create a Discord Application

1. Go to the [[Discord Developer Portal](https://discord.com/developers/applications)](https://discord.com/developers/applications)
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

## Step 4: Get Invite Link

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

## Step 5: Configure the Bot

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

- [[Discord Developer Docs](https://discord.com/developers/docs)](https://discord.com/developers/docs)
- [[Discord.js Guide](https://discordjs.guide/)](https://discordjs.guide/)

---

[← Back to Installation](Installation) | [Next: First Steps →](First-Steps)