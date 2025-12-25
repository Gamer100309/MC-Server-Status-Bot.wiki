<html><body>
<!--StartFragment--><html><head></head><body><h1>🌍 Contributing Translations</h1>
<p>Help make the bot accessible to more communities worldwide!</p>
<hr>
<h2>🎯 Overview</h2>
<p>We welcome translation contributions in any language!</p>
<p><strong>Currently available:</strong></p>
<ul>
<li>🇬🇧 English (<code>en</code>)</li>
<li>🇩🇪 German (<code>de</code>)</li>
</ul>
<p><strong>Want to add yours?</strong> Follow this guide!</p>
<hr>
<h2>📋 Before You Start</h2>
<h3>Prerequisites</h3>
<ul>
<li>✅ Fluent in both English and target language</li>
<li>✅ GitHub account</li>
<li>✅ Basic understanding of JSON format</li>
<li>✅ Familiarity with Discord terminology</li>
</ul>
<h3>What You'll Translate</h3>
<ul>
<li>Bot messages and responses</li>
<li>Command descriptions</li>
<li>Error messages</li>
<li>Setup menu text</li>
<li>Status messages</li>
</ul>
<p><strong>Total:</strong> ~50-80 text strings</p>
<p><strong>Time needed:</strong> 1-2 hours</p>
<hr>
<h2>🚀 Quick Start</h2>
<h3>Step 1: Get the Template</h3>
<ol>
<li>Go to the repository</li>
<li>Navigate to <code>Mc Server Stats Bot/languages/</code></li>
<li>Download <code>en.json</code> (English template)</li>
</ol>
<h3>Step 2: Create Your Language File</h3>
<ol>
<li>Copy <code>en.json</code></li>
<li>Rename to <code>[language-code].json</code>
<ul>
<li>Examples: <code>fr.json</code>, <code>es.json</code>, <code>pt.json</code></li>
<li>Use <a href="https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes">ISO 639-1 codes</a></li>
</ul>
</li>
</ol>
<h3>Step 3: Translate</h3>
<p>Open your language file and translate <strong>ONLY the values</strong>:</p>
<pre><code class="language-json">{
  "welcome": "Welcome to MC Server Status Bot!"
}
</code></pre>
<p><strong>Translate to:</strong></p>
<pre><code class="language-json">{
  "welcome": "Bienvenue sur MC Server Status Bot!"
}
</code></pre>
<p><strong>⚠️ DO NOT translate the keys!</strong></p>
<hr>
<h2>📝 Translation Guidelines</h2>
<h3>Keys vs Values</h3>
<pre><code class="language-json">{
  "key_name": "Value to translate"
}
</code></pre>
<ul>
<li><strong>Keys</strong> (left side): Leave unchanged!</li>
<li><strong>Values</strong> (right side): Translate these!</li>
</ul>
<h3>Placeholders</h3>
<p>Some values contain placeholders like <code>{0}</code>, <code>{1}</code>, <code>{serverName}</code>:</p>
<pre><code class="language-json">{
  "serverStatus": "Server {serverName} is {status}"
}
</code></pre>
<p><strong>Keep placeholders intact:</strong></p>
<pre><code class="language-json">{
  "serverStatus": "Le serveur {serverName} est {status}"
}
</code></pre>
<h3>Special Characters</h3>
<p><strong>Escape special characters:</strong></p>
<pre><code class="language-json">{
  "quote": "He said: \"Hello\""
}
</code></pre>
<p><strong>Keep emojis:</strong></p>
<pre><code class="language-json">{
  "online": "🟢 Online",
  "offline": "🔴 Offline"
}
</code></pre>
<h3>Line Breaks</h3>
<p>Use <code>\n</code> for line breaks:</p>
<pre><code class="language-json">{
  "multiline": "Line 1\nLine 2\nLine 3"
}
</code></pre>
<hr>
<h2>🎯 Translation Best Practices</h2>
<h3>1. Cultural Adaptation</h3>
<ul>
<li>Use natural phrasing in target language</li>
<li>Adapt idioms and expressions</li>
<li>Consider cultural context</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-json">// English
"allGood": "You're all set!"

// Don't translate literally, adapt:
"allGood": "Tout est prêt!" (French)
"allGood": "¡Todo listo!" (Spanish)
</code></pre>
<h3>2. Consistency</h3>
<p><strong>Use consistent terminology:</strong></p>
<ul>
<li>"Server" → always same word</li>
<li>"Channel" → always same word</li>
<li>"Permission" → always same word</li>
</ul>
<h3>3. Discord Terms</h3>
<p><strong>Keep Discord terminology consistent:</strong></p>
<ul>
<li>Guild → Use Discord's term in your language</li>
<li>Channel → Same as Discord uses</li>
<li>Slash Commands → Same as Discord UI</li>
</ul>
<h3>4. Formality</h3>
<p><strong>Match the bot's tone:</strong></p>
<ul>
<li>Friendly and helpful</li>
<li>Professional but not stiff</li>
<li>Appropriate for gaming community</li>
</ul>
<hr>
<h2>✅ Translation Checklist</h2>
<p>Before submitting:</p>
<ul>
<li>[ ] All keys present from <code>en.json</code></li>
<li>[ ] All values translated (no English left)</li>
<li>[ ] Placeholders <code>{0}</code>, <code>{name}</code> intact</li>
<li>[ ] Emojis preserved</li>
<li>[ ] JSON syntax valid (use <a href="https://jsonlint.com">JSONLint</a>)</li>
<li>[ ] No trailing commas</li>
<li>[ ] File saved as UTF-8</li>
<li>[ ] Tested with the bot (if possible)</li>
</ul>
<hr>
<h2>🧪 Testing Your Translation</h2>
<h3>Local Testing</h3>
<ol>
<li>Place your language file in <code>languages/</code></li>
<li>Edit <code>global-config.json</code>:
<pre><code class="language-json">{  "language": "fr"}
</code></pre></li>
<li>Restart bot</li>
<li>Test all commands</li>
<li>Check for missing translations</li>
</ol>
<h3>What to Test</h3>
<ul>
<li>[ ] All commands work</li>
<li>[ ] Setup menu displays correctly</li>
<li>[ ] Status messages show properly</li>
<li>[ ] Error messages appear</li>
<li>[ ] No <code>undefined</code> or <code>[object Object]</code> text</li>
</ul>
<hr>
<h2>📤 Submitting Your Translation</h2>
<h3>Via Pull Request (Recommended)</h3>
<ol>
<li><strong>Fork the repository</strong></li>
<li><strong>Add your language file</strong> to <code>languages/</code></li>
<li><strong>Create Pull Request:</strong>
<ul>
<li>Title: <code>Add [Language] translation</code></li>
<li>Use <a>Language File PR template</a></li>
<li>Add <code>Language File</code> label</li>
</ul>
</li>
</ol>
<h3>Via Issue</h3>
<p>If you can't use Git:</p>
<ol>
<li>Create a <a href="https://github.com/Gamer100309/MC-Server-Status-Bot/issues/new">new issue</a></li>
<li>Title: <code>[Translation] Language Name</code></li>
<li>Attach your <code>.json</code> file</li>
<li>We'll add it for you!</li>
</ol>
<hr>
<h2>🏆 Translation Quality Levels</h2>
<h3>⭐ Basic Translation</h3>
<ul>
<li>All strings translated</li>
<li>Grammatically correct</li>
<li>Placeholders intact</li>
</ul>
<h3>⭐⭐ Good Translation</h3>
<ul>
<li>Basic + culturally adapted</li>
<li>Natural phrasing</li>
<li>Consistent terminology</li>
</ul>
<h3>⭐⭐⭐ Excellent Translation</h3>
<ul>
<li>Good + tested with bot</li>
<li>Native speaker quality</li>
<li>Discord terminology accurate</li>
<li>Community reviewed</li>
</ul>
<hr>
<h2>🤝 Translation Team</h2>
<h3>Become a Maintainer</h3>
<p>Active translators can become maintainers for their language:</p>
<p><strong>Benefits:</strong></p>
<ul>
<li>Review PRs for your language</li>
<li>Keep translation updated</li>
<li>Listed as contributor</li>
<li>Help shape language support</li>
</ul>
<p><strong>Requirements:</strong></p>
<ul>
<li>Native or fluent speaker</li>
<li>Active on GitHub</li>
<li>Quality translations</li>
<li>Community trust</li>
</ul>
<hr>
<h2>🌍 Available Languages</h2>

Language | Code | Status | Maintainer
-- | -- | -- | --
English | en | ✅ Complete | @Gamer100309
German | de | ✅ Complete | @Gamer100309
French | fr | 🔄 In Progress | -
Spanish | es | 🔄 In Progress | -


<p><strong>Want to add yours?</strong> <a href="#quick-start">Start now!</a></p>
<hr>
<h2>📚 Resources</h2>
<h3>Helpful Tools</h3>
<ul>
<li><a href="https://jsonlint.com">JSONLint</a> - Validate JSON syntax</li>
<li><a href="https://www.deepl.com">DeepL</a> - High-quality translations (use as reference, not copy!)</li>
<li><a href="https://discord.com/developers/docs/reference#locales">Discord Localization</a> - Official Discord translations</li>
</ul>
<h3>ISO Language Codes</h3>
<p>Use <a href="https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes">ISO 639-1 codes</a>:</p>
<ul>
<li>French: <code>fr</code></li>
<li>Spanish: <code>es</code></li>
<li>Portuguese: <code>pt</code></li>
<li>Italian: <code>it</code></li>
<li>Japanese: <code>ja</code></li>
<li>Chinese: <code>zh</code></li>
<li>Russian: <code>ru</code></li>
<li>etc.</li>
</ul>
<hr>
<h2>❓ FAQ</h2>
<h3>Can I update an existing translation?</h3>
<p>Yes! Submit a PR with improvements.</p>
<h3>What if I find an error in the English version?</h3>
<p>Report it or fix it! English is the source template.</p>
<h3>Can I translate to a regional variant?</h3>
<p>Yes! Examples:</p>
<ul>
<li><code>pt-BR</code> (Brazilian Portuguese)</li>
<li><code>es-MX</code> (Mexican Spanish)</li>
<li><code>en-GB</code> (British English)</li>
</ul>
<h3>How long until my translation is added?</h3>
<p>Usually within a few days after PR review.</p>
<hr>
<h2>🙏 Thank You!</h2>
<p>Your translation helps make this bot accessible to more communities!</p>
<p><strong>Every translation matters:</strong></p>
<ul>
<li>Helps non-English speakers</li>
<li>Grows the bot's user base</li>
<li>Brings communities together</li>
<li>Makes open source better</li>
</ul>
<hr>
<h2>📞 Need Help?</h2>
<ul>
<li>💬 <a href="https://github.com/Gamer100309/MC-Server-Status-Bot/discussions">Ask in Discussions</a></li>
<li>🐛 <a href="https://github.com/Gamer100309/MC-Server-Status-Bot/issues">Report Translation Issues</a></li>
<li>📧 Contact the maintainer</li>
</ul>
<hr>
<p><a>← Back to Home</a> | <a>Translation Guidelines →</a></p></body></html><!--EndFragment-->
</body>
</html># 🌍 Contributing Translations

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
2. Navigate to `Mc Server Stats Bot/languages/`
3. Download `en.json` (English template)

### Step 2: Create Your Language File

1. Copy `en.json`
2. Rename to `[language-code].json`
   - Examples: `fr.json`, `es.json`, `pt.json`
   - Use [[ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)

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
- [ ] JSON syntax valid (use [[JSONLint](https://jsonlint.com/)](https://jsonlint.com))
- [ ] No trailing commas
- [ ] File saved as UTF-8
- [ ] Tested with the bot (if possible)

---

## 🧪 Testing Your Translation

### Local Testing

1. Place your language file in `languages/`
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
2. **Add your language file** to `languages/`
3. **Create Pull Request:**
   - Title: `Add [Language] translation`
   - Use [Language File PR template](.github/PULL_REQUEST_TEMPLATE.md)
   - Add `Language File` label

### Via Issue

If you can't use Git:

1. Create a [[new issue](https://github.com/Gamer100309/MC-Server-Status-Bot/issues/new)](https://github.com/Gamer100309/MC-Server-Status-Bot/issues/new)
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

**Want to add yours?** [[Start now!](https://github.com/Gamer100309/MC-Server-Status-Bot/wiki/_new#quick-start)](#quick-start)

---

## 📚 Resources

### Helpful Tools

- [[JSONLint](https://jsonlint.com/)](https://jsonlint.com) - Validate JSON syntax
- [[DeepL](https://www.deepl.com/)](https://www.deepl.com) - High-quality translations (use as reference, not copy!)
- [[Discord Localization](https://discord.com/developers/docs/reference#locales)](https://discord.com/developers/docs/reference#locales) - Official Discord translations

### ISO Language Codes

Use [[ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes):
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

- 💬 [[Ask in Discussions](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)](https://github.com/Gamer100309/MC-Server-Status-Bot/discussions)
- 🐛 [[Report Translation Issues](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)](https://github.com/Gamer100309/MC-Server-Status-Bot/issues)
- 📧 Contact the maintainer

---

[← Back to Home](Home) | [Translation Guidelines →](Translation-Guidelines)