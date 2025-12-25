# 🌍 Contributing Translations

Help make the bot accessible to more communities worldwide!

---

## 🎯 Overview

We welcome translation contributions in any language!

**Currently available:**
- 🇬🇧 English (`en`)
- 🇩🇪 German (`de`)

**Want to add yours?** Follow this guide!

---

## 📋 Before You Start

### Prerequisites

- ✅ Fluent in both English and target language
- ✅ GitHub account
- ✅ Basic understanding of JSON format
- ✅ Familiarity with Discord terminology

### What You'll Translate

- Bot messages and responses
- Command descriptions
- Error messages
- Setup menu text
- Status messages

**Total:** ~50-80 text strings

**Time needed:** 1-2 hours

---

## 🚀 Quick Start

### Step 1: Get the Template

1. Go to the repository
2. Navigate to `Mc Server Stats Bot/texts/`
3. Download `en.json` (English template)

### Step 2: Create Your Language File

1. Copy `en.json`
2. Rename to `[language-code].json`
   - Examples: `fr.json`, `es.json`, `pt.json`
   - Use [ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)

### Step 3: Translate

Open your language file and translate **ONLY the values**:
```json
{
  "welcome": "Welcome to MC Server Status Bot!"
}
```

**Translate to:**
```json
{
  "welcome": "Bienvenue sur MC Server Status Bot!"
}
```

**⚠️ DO NOT translate the keys!**

---

## 📝 Translation Guidelines

### Keys vs Values
```json
{
  "key_name": "Value to translate"
}
```

- **Keys** (left side): Leave unchanged!
- **Values** (right side): Translate these!

### Placeholders

Some values contain placeholders like `{0}`, `{1}`, `{serverName}`:
```json
{
  "serverStatus": "Server {serverName} is {status}"
}
```

**Keep placeholders intact:**
```json
{
  "serverStatus": "Le serveur {serverName} est {status}"
}
```

### Special Characters

**Escape special characters:**
```json
{
  "quote": "He said: \"Hello\""
}
```

**Keep emojis:**
```json
{
  "online": "🟢 Online",
  "offline": "🔴 Offline"
}
```

### Line Breaks

Use `\n` for line breaks:
```json
{
  "multiline": "Line 1\nLine 2\nLine 3"
}
```

---

## 🎯 Translation Best Practices

### 1. Cultural Adaptation

- Use natural phrasing in target language
- Adapt idioms and expressions
- Consider cultural context

**Example:**
```json
// English
"allGood": "You're all set!"

// Don't translate literally, adapt:
"allGood": "Tout est prêt!" (French)
"allGood": "¡Todo listo!" (Spanish)
```

### 2. Consistency

**Use consistent terminology:**
- "Server" → always same word
- "Channel" → always same word
- "Permission" → always same word

### 3. Discord Terms

**Keep Discord terminology consistent:**
- Guild → Use Discord's term in your language
- Channel → Same as Discord uses
- Slash Commands → Same as Discord UI

### 4. Formality

**Match the bot's tone:**
- Friendly and helpful
- Professional but not stiff
- Appropriate for gaming community

---

## ✅ Translation Checklist

Before submitting:

- [ ] All keys present from `en.json`
- [ ] All values translated (no English left)
- [ ] Placeholders `{0}`, `{name}` intact
- [ ] Emojis preserved
- [ ] JSON syntax valid (use [JSONLint](https://jsonlint.com))
- [ ] No trailing commas
- [ ] File saved as UTF-8
- [ ] Tested with the bot (if possible)

---

## 🧪 Testing Your Translation

### Local Testing

1. Place your language file in `Mc Server Stats Bot/texts/`
2. Edit `global-config.json`:
```json
   {
     "language": "fr"
   }
```
3. Restart bot
4. Test all commands
5. Check for missing translations

### What to Test

- [ ] All commands work
- [ ] Setup menu displays correctly
- [ ] Status messages show properly
- [ ] Error messages appear
- [ ] No `undefined` or `[object Object]` text

---

## 📤 Submitting Your Translation

### Via Pull Request (Recommended)

1. **Fork the repository**
2. **Add your language file** to `Mc Server Stats Bot/texts/`
3. **Create Pull Request:**
   - Title: `Add [Language] translation`
   - Use [Language File PR template](.github/PULL_REQUEST_TEMPLATE.md)
   - Add `Language File` label

### Via Issue

If you can't use Git:

1. Create a [new issue](https://github.com/Gamer100309/MC-Server-Status-Bot/issues/new)
2. Title: `[Translation] Language Name`
3. Attach your `.json` file
4. We'll add it for you!

---

## 🏆 Translation Quality Levels

### ⭐ Basic Translation

- All strings translated
- Grammatically correct
- Placeholders intact

### ⭐⭐ Good Translation

- Basic + culturally adapted
- Natural phrasing
- Consistent terminology

### ⭐⭐⭐ Excellent Translation

- Good + tested with bot
- Native speaker quality
- Discord terminology accurate
- Community reviewed

---

## 🤝 Translation Team

### Become a Maintainer

Active translators can become maintainers for their language:

**Benefits:**
- Review PRs for your language
- Keep translation updated
- Listed as contributor
- Help shape language support

**Requirements:**
- Native or fluent speaker
- Active on GitHub
- Quality translations
- Community trust

---

## 🌍 Available Languages

| Language | Code | Status | Maintainer |
|----------|------|--------|------------|
| English | `en` | ✅ Complete | @Gamer100309 |
| German | `de` | ✅ Complete | @Gamer100309 |
| French | `fr` | 🔄 In Progress | - |
| Spanish | `es` | 🔄 In Progress | - |

**Want to add yours?** [Start now!](#quick-start)

---

## 📚 Resources

### Helpful Tools

- [JSONLint](https://jsonlint.com) - Validate JSON syntax
- [DeepL](https://www.deepl.com) - High-quality translations (use as reference, not copy!)
- [Discord Localization](https://discord.com/developers/docs/reference#locales) - Official Discord translations

### ISO Language Codes

Use [ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes):
- French: `fr`
- Spanish: `es`
- Portuguese: `pt`
- Italian: `it`
- Japanese: `ja`
- Chinese: `zh`
- Russian: `ru`
- etc.

---

## ❓ FAQ

### Can I update an existing translation?

Yes! Submit a PR with improvements.

### What if I find an error in the English version?

Report it or fix it! English is the source template.

### Can I translate to a regional variant?

Yes! Examples:
- `pt-BR` (Brazilian Portuguese)
- `es-MX` (Mexican Spanish)
- `en-GB` (British English)

### How long until my translation is added?

Usually within a few days after PR review.

---

## 🙏 Thank You!

Your translation helps make this bot accessible to more communities!

**Every translation matters:**
- Helps non-English speakers
- Grows the bot's user base
- Brings communities together
- Makes open source better

---

## 📞 Need Help?

- 💬 [Ask in Discussions](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)
- 🐛 [Report Translation Issues](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)
- 📧 Contact the maintainer

---

[← Back to Home](Home) | [Translation Guidelines →](Translation-Guidelines)