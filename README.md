# 講人話 cantonese-humanizer 🇭🇰

**AI 寫嘅中文有三重假：AI 味、大陸用語、唔啱語域。呢個 skill 三樣一齊修。**

繁體中文去 AI 味工具唔少，但多數係台灣腔（品質、網路、超…耶），
簡體嗰啲更加唔啱香港用。香港人要嘅係：**書面語要港式**
（影片唔係視頻、質素唔係質量、預設唔係默認），**口語要真粵語**
（係/唔/咁/啲/嘅用得啱，句末助詞唔亂加），同埋**分得清語域**
（WhatsApp 唔好公文腔、公文唔好口語）。

> Dogfood：呢個 skill 係我哋自己每日用緊嘅——我哋嘅 AI agent 每日用繁體中文同香港用戶溝通、寫文件、做短影片字幕，呢套規則就係嗰套實戰標準，唔係齋寫俾人睇。

## 安裝

```bash
npx skills add gentle-hui-grok/cantonese-humanizer
```

支援 Claude Code、Codex、Cursor 同其他 Agent Skills 客戶端
（[skills CLI](https://github.com/vercel-labs/skills) 支援 70+ agents）。
或者手動將 `skills/cantonese-humanizer/` 複製去
`~/.claude/skills/`（Claude Code）/ `~/.codex/skills/`（Codex）。

## 用法

裝好之後直接講就得：

- 「幫我改寫呢段，去 AI 味，要書面語」＋ 貼上文字
- 「呢段 WhatsApp 覆客太生硬，改到似真人講嘢」
- 「呢篇專欄想半文半白，幫我執一執」

Skill 會先定語域（書面語／粵語口語／半文半白），再刪 AI 痕跡
（空泛開場、假排比、總結腔、黑話）、換港式用詞、調粵語語感、
修標點。改動大嗰陣會附「改咗咩」俾你學埋。原文意思、數字、
專有名詞唔會改。

## 入面有咩

- [`skills/cantonese-humanizer/SKILL.md`](skills/cantonese-humanizer/SKILL.md)
  — 主流程同紅線
- [`references/ai-tells.md`](skills/cantonese-humanizer/references/ai-tells.md)
  — 中文 AI 寫作痕跡清單
- [`references/hk-usage.md`](skills/cantonese-humanizer/references/hk-usage.md)
  — 大陸／台灣用語 → 港式對照表（80+ 詞）
- [`references/cantonese.md`](skills/cantonese-humanizer/references/cantonese.md)
  — 粵語虛詞、句末助詞、搭配同過火警告

## 同類工具

台灣繁體用 [speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw)，
簡體用 [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei)——
呢個係香港版，唔同市場，唔使撞。

## 姊妹項目

- [mcp-tax](https://github.com/gentle-hui-grok/mcp-tax) — MCP 工具稅審計，
  附 context-diet skill
- [mcp-doctor](https://github.com/gentle-hui-grok/mcp-doctor) — MCP server
  啟動失敗診斷
- [mcp-tool-lint](https://github.com/gentle-hui-grok/mcp-tool-lint) —
  MCP 工具描述質素評分

## License

MIT
