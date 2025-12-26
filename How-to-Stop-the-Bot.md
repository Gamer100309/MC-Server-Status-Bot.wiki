<html><body>
<!--StartFragment--><html><head></head><body><h1>🛑 How to Stop the Bot</h1>
<p>Complete guide for stopping the MC Server Status Bot on all platforms.</p>
<hr>
<h2>🪟 <strong>Windows</strong></h2>
<h3><strong>Method 1: Task Manager</strong> (Easiest)</h3>
<ol>
<li>Press <code>Ctrl + Shift + Esc</code></li>
<li>Click the "Details" tab</li>
<li>Find <code>node.exe</code></li>
<li>Right-click → "End Task"</li>
</ol>
<hr>
<h3><strong>Method 2: Command Line</strong></h3>
<pre><code class="language-cmd"># Stop all Node.js processes
taskkill /F /IM node.exe
</code></pre>
<hr>
<h3><strong>Method 3: PowerShell</strong> (Safest)</h3>
<pre><code class="language-powershell"># Show all Node processes
Get-Process node

# Stop all Node processes
Stop-Process -Name node -Force

# Stop only bot processes (by path)
Get-Process | Where-Object {$_.Path -like "*MC-Server-Status-Bot*"} | Stop-Process -Force
</code></pre>
<hr>
<h3><strong>Method 4: By Process ID (PID)</strong></h3>
<pre><code class="language-cmd"># Find the PID
wmic process where "CommandLine like '%index.js%'" get ProcessId,CommandLine

# Kill specific PID
taskkill /F /PID 12345
</code></pre>
<hr>
<h2>🐧 <strong>Linux</strong></h2>
<h3><strong>Method 1: pkill</strong> (Easiest)</h3>
<pre><code class="language-bash"># Stop bot by process name
pkill -f "node index.js"

# If that doesn't work, force kill
pkill -9 -f "node index.js"
</code></pre>
<hr>
<h3><strong>Method 2: killall</strong></h3>
<pre><code class="language-bash"># Stop all Node.js processes
killall node

# Force kill all Node.js processes
killall -9 node
</code></pre>
<hr>
<h3><strong>Method 3: By Process ID (PID)</strong></h3>
<pre><code class="language-bash"># Find the PID
ps aux | grep "node index.js" | grep -v grep

# Kill specific PID
kill 12345

# Force kill specific PID
kill -9 12345
</code></pre>
<hr>
<h3><strong>Method 4: Multiple processes at once</strong></h3>
<pre><code class="language-bash"># Find all PIDs and kill them
pgrep -f "node index.js" | xargs kill -9
</code></pre>
<hr>
<h2>🍎 <strong>macOS</strong></h2>
<p>Same commands as Linux:</p>
<pre><code class="language-bash"># Quick kill
pkill -f "node index.js"

# Force kill
pkill -9 -f "node index.js"
</code></pre>
<hr>
<h2>🔍 <strong>Verify Bot is Stopped</strong></h2>
<h3><strong>Windows:</strong></h3>
<pre><code class="language-cmd">tasklist | findstr "node"
</code></pre>
<p><strong>→ Should show nothing (or only unrelated processes)</strong></p>
<hr>
<h3><strong>Linux/macOS:</strong></h3>
<pre><code class="language-bash">pgrep -f "node index.js"
</code></pre>
<p><strong>→ Should show nothing</strong></p>
<hr>
<h2>⚠️ <strong>Special Case: Background Mode from Installer</strong></h2>
<p>If the bot was started in <strong>background mode</strong> using the installer, it might run as the installer binary itself!</p>
<h3><strong>How to detect:</strong></h3>
<p><strong>Linux:</strong></p>
<pre><code class="language-bash"># Look for installer process
ps aux | grep "RedCity_Industries" | grep -v grep

# Or check Discord connection (port 443)
lsof -i :443 | grep RedCity
</code></pre>
<p><strong>Windows:</strong></p>
<pre><code class="language-cmd"># Look for installer process
tasklist | findstr "RedCity_Industries"
</code></pre>
<hr>
<h3><strong>How to stop:</strong></h3>
<p><strong>Linux:</strong></p>
<pre><code class="language-bash"># Find the process
ps aux | grep "RedCity_Industries" | grep -v grep

# Kill by name
pkill -9 -f "RedCity_Industries"

# Or kill by PID
kill -9 &lt;PID&gt;
</code></pre>
<p><strong>Windows:</strong></p>
<pre><code class="language-cmd"># Kill installer binary
taskkill /F /IM RedCity_Industries_MC_Stats_Bot_Installer_Win_x64.exe
</code></pre>
<hr>
<h2>🚨 <strong>Troubleshooting</strong></h2>
<h3><strong>Bot still running after kill command?</strong></h3>
<p>Try force kill:</p>
<p><strong>Linux:</strong></p>
<pre><code class="language-bash">pkill -9 -f "node index.js"
</code></pre>
<p><strong>Windows:</strong></p>
<pre><code class="language-cmd">taskkill /F /IM node.exe
</code></pre>
<hr>
<h3><strong>Bot restarting automatically?</strong></h3>
<p>Check if you have a process manager running:</p>
<pre><code class="language-bash"># Linux/macOS
ps aux | grep pm2
ps aux | grep forever

# Stop PM2 if running
pm2 stop all
pm2 delete all
</code></pre>
<hr>
<h3><strong>Multiple bots running?</strong></h3>
<p><strong>Linux/macOS:</strong></p>
<pre><code class="language-bash"># Show all Node processes with full command
ps aux | grep node | grep -v grep

# Kill all at once
pkill -9 node
</code></pre>
<p><strong>Windows:</strong></p>
<pre><code class="language-cmd"># Show all Node processes
wmic process where "name='node.exe'" get ProcessId,CommandLine

# Kill all
taskkill /F /IM node.exe
</code></pre>
<hr>
<h3><strong>Don't know if bot is running?</strong></h3>
<p><strong>Check Discord:</strong></p>
<ul>
<li>Look at your Discord server member list</li>
<li>If the bot shows as "Online" → it's running somewhere</li>
<li>If the bot shows as "Offline" → it's stopped</li>
</ul>
<p><strong>Check the logs:</strong></p>
<pre><code class="language-bash"># Navigate to bot folder
cd /path/to/bot

# Check latest log
tail logs/bot-$(date +%Y-%m-%d).log

# Or watch live
tail -f logs/bot-$(date +%Y-%m-%d).log
</code></pre>
<p>Then run a command in Discord (like <code>/botinfo</code>). If the log updates, the bot is running on that machine.</p>
<hr>
<h2>💡 <strong>Quick Reference</strong></h2>

Platform | Quick Kill Command
-- | --
Windows | taskkill /F /IM node.exe
Linux | pkill -9 -f "node index.js"
macOS | pkill -9 -f "node index.js"
Installer Binary (Linux) | pkill -9 -f "RedCity_Industries"
Installer Binary (Windows) | taskkill /F /IM RedCity_Industries*.exe


<hr>
<h2>🎯 <strong>Recommended Approach</strong></h2>
<h3><strong>For Normal Use:</strong></h3>
<ol>
<li>✅ Try the easy method first (pkill / Task Manager)</li>
<li>✅ If bot still runs, use force kill</li>
<li>✅ Verify it's stopped</li>
</ol>
<h3><strong>For Development:</strong></h3>
<ol>
<li>✅ Use PID-based killing to avoid killing other Node processes</li>
<li>✅ Check logs to ensure clean shutdown</li>
<li>✅ Verify no orphaned processes remain</li>
</ol>
<h3><strong>For Background Mode:</strong></h3>
<ol>
<li>✅ Check for installer binary process first</li>
<li>✅ Kill by process name or PID</li>
<li>✅ Verify no orphaned processes remain</li>
</ol>
<hr>
<h2>📊 <strong>Advanced: Check if Bot is Running</strong></h2>
<h3><strong>Windows:</strong></h3>
<pre><code class="language-cmd"># Method 1: Simple check
tasklist | findstr "node"

# Method 2: Detailed info
wmic process where "name='node.exe'" get ProcessId,CommandLine

# Method 3: PowerShell
Get-Process node
</code></pre>
<hr>
<h3><strong>Linux/macOS:</strong></h3>
<pre><code class="language-bash"># Method 1: Process name
pgrep -a node

# Method 2: Full process list
ps aux | grep node | grep -v grep

# Method 3: Check Discord connection
lsof -i :443 | grep node

# Method 4: Check working directory
lsof | grep "/path/to/bot"
</code></pre>
<hr>
<h2>🆘 <strong>Still Having Issues?</strong></h2>
<p>If you're still having trouble stopping the bot:</p>
<ol>
<li><strong>Restart your computer</strong> - This will definitely stop all processes</li>
<li><strong>Check the <a>Troubleshooting Guide</a></strong> for more help</li>
<li><strong>Ask in the <a href="https://github.com/Gamer100309/MC-Server-Status-Bot/discussions">Discussions</a></strong> section</li>
</ol>
<hr>
<p><strong>Need more help? Check out:</strong></p>
<ul>
<li><a>Installation Guide</a></li>
<li><a>Troubleshooting</a></li>
<li><a>FAQ</a></li>
</ul>
<hr>
<p><em>Created by RedCity Industries | Gamer100309</em><br>
<em>v5.1.2 - December 2025</em></p></body></html><!--EndFragment-->
</body>
</html># 🛑 How to Stop the Bot

Complete guide for stopping the MC Server Status Bot on all platforms.

---

## 🪟 **Windows**

### **Method 1: Task Manager** (Easiest)
1. Press `Ctrl + Shift + Esc`
2. Click the "Details" tab
3. Find `node.exe`
4. Right-click → "End Task"

---

### **Method 2: Command Line**
```cmd
# Stop all Node.js processes
taskkill /F /IM node.exe
```

---

### **Method 3: PowerShell** (Safest)
```powershell
# Show all Node processes
Get-Process node

# Stop all Node processes
Stop-Process -Name node -Force

# Stop only bot processes (by path)
Get-Process | Where-Object {$_.Path -like "*MC-Server-Status-Bot*"} | Stop-Process -Force
```

---

### **Method 4: By Process ID (PID)**
```cmd
# Find the PID
wmic process where "CommandLine like '%index.js%'" get ProcessId,CommandLine

# Kill specific PID
taskkill /F /PID 12345
```

---

## 🐧 **Linux**

### **Method 1: pkill** (Easiest)
```bash
# Stop bot by process name
pkill -f "node index.js"

# If that doesn't work, force kill
pkill -9 -f "node index.js"
```

---

### **Method 2: killall**
```bash
# Stop all Node.js processes
killall node

# Force kill all Node.js processes
killall -9 node
```

---

### **Method 3: By Process ID (PID)**
```bash
# Find the PID
ps aux | grep "node index.js" | grep -v grep

# Kill specific PID
kill 12345

# Force kill specific PID
kill -9 12345
```

---

### **Method 4: Multiple processes at once**
```bash
# Find all PIDs and kill them
pgrep -f "node index.js" | xargs kill -9
```

---

## 🍎 **macOS**

Same commands as Linux:

```bash
# Quick kill
pkill -f "node index.js"

# Force kill
pkill -9 -f "node index.js"
```

---

## 🔍 **Verify Bot is Stopped**

### **Windows:**
```cmd
tasklist | findstr "node"
```
**→ Should show nothing (or only unrelated processes)**

---

### **Linux/macOS:**
```bash
pgrep -f "node index.js"
```
**→ Should show nothing**

---

## ⚠️ **Special Case: Background Mode from Installer**

If the bot was started in **background mode** using the installer, it might run as the installer binary itself!

### **How to detect:**

**Linux:**
```bash
# Look for installer process
ps aux | grep "RedCity_Industries" | grep -v grep

# Or check Discord connection (port 443)
lsof -i :443 | grep RedCity
```

**Windows:**
```cmd
# Look for installer process
tasklist | findstr "RedCity_Industries"
```

---

### **How to stop:**

**Linux:**
```bash
# Find the process
ps aux | grep "RedCity_Industries" | grep -v grep

# Kill by name
pkill -9 -f "RedCity_Industries"

# Or kill by PID
kill -9 <PID>
```

**Windows:**
```cmd
# Kill installer binary
taskkill /F /IM RedCity_Industries_MC_Stats_Bot_Installer_Win_x64.exe
```

---

## 🚨 **Troubleshooting**

### **Bot still running after kill command?**

Try force kill:

**Linux:**
```bash
pkill -9 -f "node index.js"
```

**Windows:**
```cmd
taskkill /F /IM node.exe
```

---

### **Bot restarting automatically?**

Check if you have a process manager running:

```bash
# Linux/macOS
ps aux | grep pm2
ps aux | grep forever

# Stop PM2 if running
pm2 stop all
pm2 delete all
```

---

### **Multiple bots running?**

**Linux/macOS:**
```bash
# Show all Node processes with full command
ps aux | grep node | grep -v grep

# Kill all at once
pkill -9 node
```

**Windows:**
```cmd
# Show all Node processes
wmic process where "name='node.exe'" get ProcessId,CommandLine

# Kill all
taskkill /F /IM node.exe
```

---

### **Don't know if bot is running?**

**Check Discord:**
- Look at your Discord server member list
- If the bot shows as "Online" → it's running somewhere
- If the bot shows as "Offline" → it's stopped

**Check the logs:**
```bash
# Navigate to bot folder
cd /path/to/bot

# Check latest log
tail logs/bot-$(date +%Y-%m-%d).log

# Or watch live
tail -f logs/bot-$(date +%Y-%m-%d).log
```

Then run a command in Discord (like `/botinfo`). If the log updates, the bot is running on that machine.

---

## 💡 **Quick Reference**

| Platform | Quick Kill Command |
|----------|-------------------|
| **Windows** | `taskkill /F /IM node.exe` |
| **Linux** | `pkill -9 -f "node index.js"` |
| **macOS** | `pkill -9 -f "node index.js"` |
| **Installer Binary (Linux)** | `pkill -9 -f "RedCity_Industries"` |
| **Installer Binary (Windows)** | `taskkill /F /IM RedCity_Industries*.exe` |

---

## 🎯 **Recommended Approach**

### **For Normal Use:**
1. ✅ Try the easy method first (pkill / Task Manager)
2. ✅ If bot still runs, use force kill
3. ✅ Verify it's stopped

### **For Development:**
1. ✅ Use PID-based killing to avoid killing other Node processes
2. ✅ Check logs to ensure clean shutdown
3. ✅ Verify no orphaned processes remain

### **For Background Mode:**
1. ✅ Check for installer binary process first
2. ✅ Kill by process name or PID
3. ✅ Verify no orphaned processes remain

---

## 📊 **Advanced: Check if Bot is Running**

### **Windows:**
```cmd
# Method 1: Simple check
tasklist | findstr "node"

# Method 2: Detailed info
wmic process where "name='node.exe'" get ProcessId,CommandLine

# Method 3: PowerShell
Get-Process node
```

---

### **Linux/macOS:**
```bash
# Method 1: Process name
pgrep -a node

# Method 2: Full process list
ps aux | grep node | grep -v grep

# Method 3: Check Discord connection
lsof -i :443 | grep node

# Method 4: Check working directory
lsof | grep "/path/to/bot"
```

---

## 🆘 **Still Having Issues?**

If you're still having trouble stopping the bot:

1. **Restart your computer** - This will definitely stop all processes
2. **Check the [Troubleshooting Guide](Troubleshooting)** for more help
3. **Ask in the [Discussions](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)** section

---

**Need more help? Check out:**
- [Installation Guide](Installation)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Created by RedCity Industries | Gamer100309*  
*v5.1.2 - December 2025*