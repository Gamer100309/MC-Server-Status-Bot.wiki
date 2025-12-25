# 🔧 Contributing Code

Guidelines for contributing code to the MC Server Status Bot.

---

## 🎯 Ways to Contribute

### Bug Fixes

Found a bug? Fix it and submit a PR!

**Process:**
1. Check [existing issues](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)
2. Create issue if not reported
3. Fork repository
4. Fix the bug
5. Test thoroughly
6. Submit pull request

### New Features

Have an idea? Let's discuss it first!

**Process:**
1. Open a [Discussion](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)
2. Describe the feature
3. Get feedback
4. Fork and implement
5. Submit pull request

### Code Improvements

Refactoring, optimization, documentation:

**Examples:**
- Code cleanup
- Performance improvements
- Better error handling
- Documentation updates

---

## 📋 Before You Start

### Prerequisites

- ✅ Node.js 18+ installed
- ✅ Git installed
- ✅ GitHub account
- ✅ Basic JavaScript knowledge
- ✅ Discord.js familiarity (helpful)

### Development Setup

See [Development Setup](Development-Setup) for detailed instructions.

---

## 🔀 Git Workflow

### 1. Fork the Repository

Click "Fork" on GitHub

### 2. Clone Your Fork
```bash
git clone https://github.com/YOUR_USERNAME/MC-Server-Status-Bot.git
cd MC-Server-Status-Bot
```

### 3. Create Feature Branch
```bash
git checkout -b feature/your-feature-name
```

**Branch naming:**
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation
- `refactor/` - Code improvements

**Examples:**
- `feature/bedrock-support`
- `fix/memory-leak`
- `docs/update-readme`

### 4. Make Changes

Edit code, test thoroughly

### 5. Commit Changes
```bash
git add .
git commit -m "Add feature: description"
```

**Commit message format:**
```
Type: Brief description

Longer description if needed

Fixes #123
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `style:` - Formatting
- `refactor:` - Code restructuring
- `test:` - Adding tests
- `chore:` - Maintenance

### 6. Push to Fork
```bash
git push origin feature/your-feature-name
```

### 7. Create Pull Request

1. Go to GitHub
2. Click "New Pull Request"
3. Fill in PR template
4. Submit!

---

## 📝 Code Style

### JavaScript Style

**Follow existing code style:**
```javascript
// ✅ Good
async function checkServerStatus(server) {
  try {
    const status = await queryServer(server.ip, server.port);
    return status;
  } catch (error) {
    logger.error(`Failed to query ${server.name}:`, error);
    return null;
  }
}

// ❌ Bad
async function checkServerStatus(server){
try{
const status=await queryServer(server.ip,server.port);
return status
}catch(error){
logger.error(`Failed to query ${server.name}:`,error)
return null}}
```

### Formatting

**Use consistent formatting:**

- **Indentation:** 2 spaces
- **Quotes:** Single quotes `'` for strings
- **Semicolons:** Required
- **Line length:** Max 100 characters (soft limit)

### Naming Conventions

**Variables & Functions:**
```javascript
// camelCase
const serverStatus = getStatus();
function updateMessage() {}
```

**Classes:**
```javascript
// PascalCase
class StatusChecker {}
class ConfigManager {}
```

**Constants:**
```javascript
// UPPER_CASE
const MAX_RETRIES = 3;
const DEFAULT_PORT = 25565;
```

**Files:**
```javascript
// PascalCase for classes
StatusChecker.js
ConfigManager.js

// kebab-case for utilities
check-permissions.js
format-message.js
```

---

## 🧪 Testing

### Test Your Changes

**Before submitting:**

1. **Run the bot locally**
```bash
   node index.js
```

2. **Test all commands**
   - `/setup`
   - `/reload`
   - `/refresh`
   - `/botinfo`
   - `/checkperms`

3. **Test edge cases**
   - Server offline
   - Invalid IP
   - Network errors
   - Permission issues

4. **Check logs**
   - No errors
   - Expected output
   - Clean shutdown

### Debug Tools

Use existing debug tools:
```bash
# Windows
Test_all_debug_tools.bat

# Linux/Mac
./Test_all_debug_tools.sh
```

---

## 📚 Documentation

### Code Comments

**Add comments for:**
- Complex logic
- Non-obvious code
- Important functions
- Public APIs

**Example:**
```javascript
/**
 * Queries a Minecraft server for status information
 * @param {string} ip - Server IP or hostname
 * @param {number} port - Server port
 * @param {string} type - Server type ('java' or 'bedrock')
 * @returns {Promise<Object>} Server status object
 */
async function queryServer(ip, port, type) {
  // Implementation
}
```

### Update Documentation

If your change affects:
- Commands → Update [Commands](Commands) page
- Configuration → Update [Configuration](Configuration) page
- Installation → Update [Installation](Installation) page
- README.md → Update it!

---

## ✅ Pull Request Checklist

Before submitting:

- [ ] Code follows style guidelines
- [ ] Tested locally
- [ ] No console errors
- [ ] All commands work
- [ ] Documentation updated
- [ ] Commit messages clear
- [ ] Branch is up to date with main
- [ ] PR description explains changes

---

## 🔍 Code Review Process

### What We Look For

**Code Quality:**
- Clean, readable code
- Follows style guide
- Proper error handling
- No obvious bugs

**Functionality:**
- Works as intended
- Doesn't break existing features
- Handles edge cases

**Documentation:**
- Code comments where needed
- Updated docs if needed

### After Submission

1. **Maintainer reviews** your PR
2. **Feedback provided** if changes needed
3. **You update** based on feedback
4. **Approved** when ready
5. **Merged** into main branch

**Be patient!** Reviews may take a few days.

---

## 🐛 Reporting Bugs

### Before Reporting

1. **Check existing issues** - Already reported?
2. **Test latest version** - Bug still present?
3. **Reproduce** - Can you make it happen again?

### Bug Report Template
```markdown
**Describe the bug**
Clear description of what's wrong

**To Reproduce**
Steps to reproduce:
1. Run command '...'
2. Do action '....'
3. See error

**Expected behavior**
What should happen

**Actual behavior**
What actually happens

**Screenshots/Logs**
If applicable

**Environment:**
- OS: [e.g. Windows 10]
- Node.js: [e.g. v18.19.0]
- Bot version: [e.g. v5.1.0]

**Additional context**
Any other relevant info
```

---

## 💡 Feature Requests

### Suggesting Features

**Use GitHub Discussions:**
1. Go to [Discussions](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)
2. Category: "Ideas"
3. Describe your idea
4. Explain use case
5. Community votes/comments

**Good feature requests include:**
- Clear description
- Why it's useful
- How it would work
- Example use cases

---

## 🎯 Good First Issues

Looking for where to start?

**Check for issues labeled:**
- `good first issue`
- `help wanted`
- `documentation`
- `beginner friendly`

**Easy contributions:**
- Fix typos
- Improve comments
- Update documentation
- Add translations
- Improve error messages

---

## 🤝 Getting Help

### Questions?

**Ask in:**
- 💬 [GitHub Discussions](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)
- 🐛 [Issues](https://github.com/Gamer100309/MC-Server-Status-Bot/issues) (for bugs)

**When asking:**
- Be specific
- Provide context
- Show what you've tried
- Include error messages

---

## 📖 Learn More

**Helpful resources:**
- [Discord.js Guide](https://discordjs.guide/)
- [Discord.js Documentation](https://discord.js.org/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Git Tutorial](https://git-scm.com/docs/gittutorial)

---

## 🙏 Recognition

**Contributors are credited:**
- GitHub contributors page
- Release notes
- README.md (for significant contributions)

**Your contributions help:**
- Improve the bot
- Help the community
- Build your portfolio
- Learn and grow

---

## 📋 Quick Reference

### Useful Commands
```bash
# Run bot
node index.js

# Install dependencies
npm install

# Check for updates
git pull

# Create branch
git checkout -b feature/my-feature

# Commit changes
git add .
git commit -m "feat: description"

# Push to fork
git push origin feature/my-feature
```

---

## 🎉 Thank You!

Every contribution, big or small, makes a difference!

**Welcome to the community!** 🚀

---

[← Back to Home](Home)