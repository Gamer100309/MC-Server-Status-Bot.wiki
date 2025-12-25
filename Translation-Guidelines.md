# 📖 Translation Guidelines

Best practices for creating high-quality translations.

---

## 🎯 Translation Philosophy

Our goal is to make the bot feel **native** to each language, not just translated.

### Good Translation

✅ Natural phrasing  
✅ Cultural adaptation  
✅ Consistent terminology  
✅ Gaming-appropriate tone  

### Bad Translation

❌ Word-for-word literal translation  
❌ Inconsistent terms  
❌ Overly formal or stiff  
❌ Machine translation without review  

---

## 📝 Core Principles

### 1. Know Your Audience

**Target users:**
- Minecraft server owners
- Discord server admins
- Gaming community members

**Tone:**
- Friendly and helpful
- Professional but approachable
- Clear and concise

### 2. Cultural Adaptation

Don't translate literally - adapt to your culture.

**Example - English:**
```json
"allSet": "You're all set!"
```

**❌ Bad (literal):**
```json
"allSet": "Du bist alle gesetzt!" (German - nonsense)
"allSet": "Vous êtes tous réglés!" (French - wrong meaning)
```

**✅ Good (natural):**
```json
"allSet": "Fertig!" (German - natural)
"allSet": "C'est bon!" (French - natural)
```

### 3. Discord Terminology

Use Discord's **official** translations for Discord terms.

**Check Discord's UI in your language for:**
- Server/Guild
- Channel
- Permission
- Role
- Slash Command

**Example:**
- English: "Server" (for Discord server)
- German: "Server" (Discord uses "Server")
- French: "Serveur" (Discord uses "Serveur")

---

## 🔤 Technical Guidelines

### Placeholders

**Always preserve placeholders:**
```json
"status": "Server {serverName} is {status} with {players} players"
```

**Placeholders can be reordered:**
```json
// English
"status": "{players} players on {serverName}"

// German (different order is fine)
"status": "{players} Spieler auf {serverName}"

// French
"status": "{players} joueurs sur {serverName}"
```

### Punctuation

**Follow your language's rules:**

**English:** Uses period at end of sentences  
**Spanish:** Uses inverted punctuation: `¿` and `¡`  
**French:** Uses spaces before `:` `!` `?`  
**German:** Uses capitalized nouns  

### Numbers and Formatting

**Keep number placeholders intact:**
```json
"playerCount": "{0}/{1} players"
```

**Can adapt text:**
```json
// French
"playerCount": "{0} joueur(s) sur {1}"

// Spanish
"playerCount": "{0} de {1} jugadores"
```

---

## 🎨 Style Guide

### Formality Level

**Use informal/friendly:**
- German: "du" not "Sie"
- French: "tu" not "vous"
- Spanish: "tú" not "usted"

**Exception:** Formal languages where informal is inappropriate

### Tone Examples

**✅ Good - Friendly:**
```json
"welcome": "Welcome! Let's set up your server!"
"welcome": "Willkommen! Lass uns deinen Server einrichten!"
```

**❌ Bad - Too stiff:**
```json
"welcome": "Greetings. We shall now proceed with configuration."
```

### Error Messages

**Be helpful, not technical:**

**✅ Good:**
```json
"error": "Oops! Couldn't connect to the server. Check the IP and try again."
```

**❌ Bad:**
```json
"error": "ECONNREFUSED: Connection refused at port 25565"
```

---

## 📚 Terminology Consistency

### Create a Glossary

For your language, decide on ONE translation for each term:

| English | Your Language | Notes |
|---------|---------------|-------|
| Server (Minecraft) | Server | Keep English |
| Server (Discord) | Server | Discord term |
| Channel | Kanal | Discord term |
| Status | Status | Keep English |
| Online | Online | Keep English |
| Offline | Offline | Keep English |

### Common Terms

**Gaming terms (often kept in English):**
- Server
- Status
- Ping
- Lag
- Admin

**Translate these:**
- Player
- Settings
- Configuration
- Message
- Error

---

## 🧪 Quality Checklist

Before submitting your translation:

### Completeness
- [ ] All keys translated
- [ ] No English text left
- [ ] All placeholders present

### Accuracy
- [ ] Meanings correct
- [ ] Context appropriate
- [ ] No mistranslations

### Consistency
- [ ] Same terms used throughout
- [ ] Discord terms match Discord
- [ ] Tone is consistent

### Technical
- [ ] JSON syntax valid
- [ ] No trailing commas
- [ ] UTF-8 encoding
- [ ] Placeholders intact

### Testing
- [ ] Tested with bot
- [ ] All commands work
- [ ] No `undefined` text
- [ ] Emojis display correctly

---

## 🔍 Review Process

### Self-Review

1. **Read it aloud** - Does it sound natural?
2. **Compare with English** - Same meaning?
3. **Check Discord** - Terms match?
4. **Test in bot** - Everything displays correctly?

### Peer Review

**Get feedback from:**
- Native speakers
- Other translators
- Bot users in your language

**Ask:**
- Is this natural?
- Does this make sense?
- Any suggestions?

---

## 🌍 Regional Variants

### When to Create Variants

**Create regional variant if:**
- Significant vocabulary differences
- Different formal/informal norms
- Cultural context varies

**Examples:**
- `pt-BR` vs `pt-PT` (Brazilian vs European Portuguese)
- `es-MX` vs `es-ES` (Mexican vs Spanish Spanish)
- `en-US` vs `en-GB` (American vs British English)

### Naming Convention

Use ISO 639-1 + ISO 3166-1:
- `pt-BR.json` - Brazilian Portuguese
- `es-MX.json` - Mexican Spanish
- `fr-CA.json` - Canadian French

---

## 📖 Resources

### Official Discord Translations

Check how Discord translates terms:
1. Change Discord language in settings
2. Note official terminology
3. Use same terms in your translation

### Translation Tools

**Use as reference only (don't copy!):**
- DeepL - High quality
- Google Translate - Quick reference
- Context.reverso.net - See usage in context

**Validation:**
- JSONLint - Check syntax
- JSON Formatter - Readable formatting

---

## 💡 Tips from Experienced Translators

### Do's

✅ **Read context** - Understand what the bot does  
✅ **Play test** - Use the bot yourself  
✅ **Ask questions** - When unsure, ask!  
✅ **Iterate** - First draft doesn't need to be perfect  
✅ **Get feedback** - Native speakers help a lot  

### Don'ts

❌ **Don't rush** - Quality over speed  
❌ **Don't copy/paste** machine translation  
❌ **Don't translate placeholders** - `{serverName}` stays as is  
❌ **Don't ignore Discord terms** - Match official Discord  
❌ **Don't be too literal** - Adapt culturally  

---

## 🤝 Getting Help

### Questions?

- 💬 [GitHub Discussions](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)
- 🐛 [Report Issues](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)
- 📧 Contact maintainers

### Join the Translation Community

- Share tips and best practices
- Help review other translations
- Coordinate on terminology
- Improve translation quality together

---

## 📊 Translation Quality Levels

### ⭐ Acceptable

- Understandable
- No major errors
- Basic functionality works

### ⭐⭐ Good

- Natural phrasing
- Consistent terminology
- Culturally appropriate
- Tested with bot

### ⭐⭐⭐ Excellent

- Native speaker quality
- Perfect Discord terminology
- Community reviewed
- Comprehensive testing
- Cultural nuances respected

---

## 🎯 Your Goal

**Create a translation that makes users think:**
> "This bot was made for my language!"

**Not:**
> "This was clearly translated from English..."

---

## 🙏 Thank You

Quality translations make the bot accessible worldwide.

Your effort helps:
- Non-English speakers use the bot
- Grow the global community
- Make open source better

**Every quality translation matters!**

---

[← Back to Contributing Translations](Contributing-Translations) | [Home →](Home)