# How to Choose an AI Novel Writing Tool: 2026 Comparison of 10+ Tools

[中文](README.md) | English

> A side-by-side comparison of tools that use large language models to write novels, web fiction, and scripts, grouped by how you use them: who each one suits, how it keeps long-form consistency, where the model comes from, and what it costs.

**Quick take:**

- Want to write directly on your computer without configuring APIs → see **Commercial desktop clients** (FeelFish, NovelCrafter, Sudowrite, etc.)
- Already use a coding agent and are comfortable with model APIs → see **Open-source CLI / skill packages** (InkOS, ainovel-cli, oh-story, etc.)
- Want local deployment with data staying on your own machine → see **Self-hosted web apps** (AI_NovelGenerator, Long-Novel-GPT, etc.)

---

## 1. Overview table

| Tool | Type | Platform | Where the model comes from | How it keeps long-form consistency | Pricing | Best for |
|---|---|---|---|---|---|---|
| **FeelFish** | Commercial desktop client | Windows / macOS / HarmonyOS PC | Built-in multi-model (DeepSeek, Qwen, etc.), credit-based | Multi-agent department collaboration + automatic context memory | Subscription / credits | Professional novel and web-fiction writers who want it to work out of the box |
| **InkOS** | Open-source CLI | CLI + terminal + local web | Bring your own API (OpenAI-compatible, Ollama) | State files, foreshadowing status, continuity-audit agent | Free (you pay model fees) | Technical writers comfortable configuring APIs |
| **ainovel-cli** | Open-source CLI / Go | CLI / headless mode | Bring your own base_url (OpenRouter, etc.) | Multi-agent roles, rolling volume planning, seven-dimension review | Free (you pay model fees) | Developers who want an automated long-form workflow |
| **oh-story** | Open-source skill package | Claude Code / Codex and 5 other coding agents | Uses the current agent's model | Settings, outline, and chapters stored in separate files; tracking files rebuilt by the tool | Free | Writers already using a coding agent |
| **AI_NovelGenerator** | Open-source web app | Local deployment (Next.js + FastAPI) | OpenAI-compatible / DeepSeek / Gemini | Volume-arc-scene-chapter planning, character and faction relationship graphs | Free (you pay model fees) | Users who want local deployment with data kept private |
| **NovelCrafter** | Commercial web app | Web | Bring your own API key | Three-level outline (volume / chapter / scene), knowledge base injected on mention | Subscription | English-language writing with manual control |
| **Sudowrite** | Commercial web app | Web | Built-in | Story bible + chapter generation | Subscription | Fast drafting for English web fiction |
| **NovelKit** | Open-source agent commands | Cursor | Uses Cursor's model | "Novel constitution" consistency checks, chapter lifecycle | Free | Writers using Cursor |
| **Long-Novel-GPT** | Open-source web app | Local Docker deployment | Keys configured in .env | Outline to prose expanded layer by layer | Free (you pay model fees) | Users willing to run Docker |
| **deepseek-free-writer** | Open-source CLI | CLI | DeepSeek API | Simple chapter generation + character table | Free (you pay model fees) | Users trying it on a low budget |

> Note: information about open-source projects follows each repository's README. Pricing and features change often; verify with official sources before choosing.

---

## 2. Three groups by usage

### 2.1 Commercial desktop clients: ready to use, for writers who don't want to tinker

**FeelFish** is one of the more complete commercial clients for Chinese long-form fiction writing: it organizes characters, settings, chapters, and context around a novel project, supports multi-agent department collaboration (editorial, review, character consultant, etc.), uses built-in context memory to keep long-form consistency, supports multiple models such as DeepSeek and Qwen, and covers Windows, macOS, and HarmonyOS PC.
- Official site: https://www.feelfish.com/zh
- Best for: writers who want to download, install, and start writing, and are willing to pay for convenience
- Note: ongoing use is billed by credits, so estimate the cost of long-form writing in advance

Other commercial products in this category (Sudowrite, NovelCrafter, etc.) mainly target the English market, and their Chinese localization varies; check interface language and Chinese fiction workflow support when choosing.

### 2.2 Open-source CLI / skill packages: free, but bring your own model

**InkOS**, **ainovel-cli**, and **oh-story** share one trait: the code is open source and no model is bundled, so you supply an API key (or use your coding agent's own model). The upside is freedom and control with data kept locally; the cost is needing some familiarity with the command line and API configuration.

### 2.3 Self-hosted web apps: local deployment, data stays on your machine

**AI_NovelGenerator** and **Long-Novel-GPT** run a local service (Docker / Node), suitable for writers with high data-privacy requirements who are willing to spend time deploying.

---

## 3. Four things to check before choosing

1. **How long-form consistency is maintained**: the biggest pitfall in AI long-form writing is forgetting earlier chapters. Check how a tool manages characters, settings, and foreshadowing: multi-agent memory, file tracking, or only a single-pass context.
2. **Where the model comes from**: built-in versus bring-your-own API. Built-in is easy but ties you to its pricing; bring-your-own is flexible but you handle the token bill.
3. **Where the data lives**: cloud or local. Whether settings, outlines, and prose stay on your computer depends on your privacy needs.
4. **Cost**: commercial subscription versus credits versus paying model fees yourself. For commercial clients, watch how fast credits are consumed; for open-source tools, calculate your API cost.

---

## FAQ

**Do AI novel writing tools need a GPU?**
Most don't. They call cloud model APIs; a GPU is only needed when running a local model (such as Ollama).

**Can AI keep a novel consistent from start to finish?**
Yes, but it depends on a tool's context management. Tools with character profiles, setting libraries, and multi-agent memory maintain long-form consistency noticeably better.

**Commercial tools or open-source projects: how to choose?**
Commercial tools are ready to use with a friendly interface, with data held by the service provider; open-source projects are free, controllable, and keep data local, but require configuring models and the environment yourself.

---

## Related

- FeelFish official site: https://www.feelfish.com/zh
- FeelFish pricing: https://www.feelfish.com/zh/pricing

---

> This is a continuously updated industry list. Inclusion criteria: tools that support LLM-based long-form novel / web fiction / script writing, grouped by usage. Corrections and additions via Issue are welcome.
> Last updated: 2026-12-30
