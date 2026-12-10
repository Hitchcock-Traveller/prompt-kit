# 放法速查：规矩该放在哪（2026-12-09）

先看对方用的是哪一类，按对应的放法做。三种放法总有一种能用；都找不到入口的，用最后的兜底办法。

标记：**✅** 取证时在厂商官方页面直接核实；**🔶** 只有第三方说法，或官方页面只拿到搜索摘录；**⚠️** 没找到入口。
**我亲核** = 除了取证，我自己又抓了一次官方页面，并搜到了原句。

## 放法一：它会读文件夹 → 把规矩存成文件，放进去

| 工具 | 文件放哪 | 备注 | 来源 |
|---|---|---|---|
| opencode | 项目根目录 `AGENTS.md`；全局 `~/.config/opencode/AGENTS.md` | 没有 `AGENTS.md` 时读 `CLAUDE.md` | ✅ 我亲核 |
| Codex CLI | 项目根目录 `AGENTS.md`；全局 `~/.codex/AGENTS.md` | 所有规则文件合计默认 32 KiB | 🔶 |
| Claude Code | `CLAUDE.md`；也认项目里的 `AGENTS.md`；个人文件 `~/.claude/CLAUDE.md` | 建议每个文件 200 行以内 | ✅ |
| Cursor | 项目根目录 `AGENTS.md`；或 `.cursor/rules/`；另有“用户规则”设置栏 | 建议 500 行以内 | 🔶 |
| Gemini CLI | 项目根目录 `GEMINI.md`；全局 `~/.gemini/GEMINI.md` | | ✅ |
| GitHub Copilot | `.github/copilot-instructions.md`；也认 `AGENTS.md` | | ✅ |
| Trae | 项目里 `.trae/rules/*.md`；或在设置里开启读取根目录 `AGENTS.md` | 所有规则合计不超过 32K 字节 | ✅ 我亲核 |
| 腾讯云 CodeBuddy | 项目里 `.codebuddy/rules/`；根目录 `CODEBUDDY.md`；没有时读 `AGENTS.md` | 单条建议 500 行以内 | ✅ 我亲核 |
| Qwen Code | 项目根目录 `QWEN.md`；全局 `~/.qwen/QWEN.md`；也认 `AGENTS.md` | | ✅ 我亲核 |
| Windsurf | 项目里 `.windsurf/rules/*.md`；也认 `AGENTS.md` | 全局规则 6000 字符，单个项目规则文件 12000 字符 | ✅ |
| Cline | 项目里 `.clinerules/`；也认 `AGENTS.md` | | ✅ 我亲核 |
| Roo Code | 项目里 `.roo/rules/`；根目录 `.roorules`；也认 `AGENTS.md` | | ✅ |
| Kilo Code | 根目录 `AGENTS.md`；全局 `~/.config/kilo/AGENTS.md` | | ✅ |
| OpenHands | 仓库根目录 `AGENTS.md` | | ✅ |
| Devin | 根目录 `AGENTS.md`；个人文件 `AGENTS.local.md` | 每个文件开头 16 KiB 自动带入 | ✅（上限我亲核） |
| Replit Agent | 项目根目录 `replit.md` | | ✅ |
| Goose | 根目录 `.goosehints`；也认 `AGENTS.md` | | ✅ 我亲核 |
| Zed | 项目里第一个找到的规则文件（`AGENTS.md`、`.rules`、`.cursorrules` 等）；个人 `~/.config/zed/AGENTS.md` | | ✅ |
| Amazon Kiro | 项目里 `.kiro/steering/*.md`；也认 `AGENTS.md` | | ✅ 我亲核 |
| JetBrains | AI Assistant：设置 → Tools → AI Assistant → Rules；Junie：`.junie/AGENTS.md` | | AI Assistant ✅；Junie 🔶 |
| Amp | 根目录 `AGENTS.md`；个人 `~/.config/amp/AGENTS.md` | | ✅ |
| Droid (Factory) | 根目录 `AGENTS.md`；个人 `~/.factory/` 或 `~/.agents/` | 首次加载 8 万字符 | ✅ |
| Continue | 项目里 `.continue/rules/` | | ✅ |
| Aider | 约定文件（如 `CONVENTIONS.md`），用 `/read` 读入，或写进 `.aider.conf.yml` 的 `read:` | | ✅ |
| 通义灵码 | 项目里 `.lingma/rules` | 只有第三方说法 | 🔶 |

## 放法二：它有“设置”或“个性化”栏 → 贴一次，长期生效

| 工具 | 在哪贴 | 备注 | 来源 |
|---|---|---|---|
| Kimi | 设置 → 个性化 → 会话设定 | | ✅ 我亲核 |
| ChatGPT | Settings → Personalization → Custom instructions | 免费版 1500 字符，付费版 5000 字符 | ✅ |
| Claude | Settings → Your Claude → Instructions | | 🔶 |
| Gemini | Settings → Personal Intelligence → Instructions for Gemini | | 🔶 |
| 跃问（现称阶跃AI） | “个性化信息”页：`您希望阶跃AI了解的信息`、`输出偏好` | | ✅ |
| 扣子 / 扣子空间 | 对话里直接说“重点记住：……”，会写进长期记忆 | 不是设置框 | ✅ |
| Perplexity | Projects → New project → Project settings → General → instructions | 只对这个 Project 生效；至多 8000 字符 | 🔶 |
| Le Chat（现称 Vibe） | Work：左侧 Context → Instructions → Custom instructions | 只影响之后的新任务 | 🔶 |
| Grok | Settings → Customize → Custom Instructions | 第三方说法；字数上限说法不一（约 4000 或 12000） | 🔶 |
| Microsoft Copilot | 只有“记忆 / 个性化”，没找到固定指令文本框 | | ⚠️ |

## 放法三：只能自己建智能体 → 把规矩写进它的“设定”

| 工具 | 怎么建、写在哪 | 备注 | 来源 |
|---|---|---|---|
| 豆包 | 创建 AI 智能体 → `设定描述` | 字数上限和“私密”选项没查到 | 🔶 |
| 千问 | 创建“AI 角色智能体” → `角色设定信息` | 发布时可选“仅自己可见” | ✅ 我亲核 |
| 文小言（文心智能体平台） | 登录平台 → 创建智能体 → 人物与回复逻辑 → 指令（prompt） | 可“仅自己可访问” | ✅（我复核时页面没返回正文） |
| 智谱清言 | 左上角 `创建智能体` → `生成配置` → 改 `配置信息` | 发布时可选私密 / 分享 / 公开（第三方教程） | 🔶 |
| 讯飞星火 | 讯飞星辰 Agent 开发平台 → 创建应用 → 提示词创建 → 角色 / 任务 / 回复要求 | | ✅ |
| 360 纳米AI | 智能体创建 → `角色介绍`（系统提示词） | 可“仅自己可用”或“公开发布” | 🔶 |
| 秘塔AI搜索 | 自定义技能 → 新建技能 → 提示词的名称和内容 | | 🔶 |
| Poe | Create a bot → Provide a prompt | 关掉“Bot publicly accessible”即仅自己可见 | 🔶 |
| Meta AI | AI Studio → Create a custom AI | | 🔶 |

## 没找到入口的

DeepSeek App、腾讯元宝、夸克、海螺AI、Qoder、文心快码 Comate、Manus、智谱 AutoGLM、MiniMax Agent。

“没找到”是指在查过的官方页面里没有，不等于产品一定没有这个功能。

## 兜底办法

每次新对话，先把规矩全文贴在最前面，再说要办的事。任何聊天应用都能用，缺点是每次都要贴。

## 这份速查怎么来的，可信到什么程度

- 四轮取证共查了 53 个条目：44 个查到了放法，9 个没找到入口。✅ 表示在厂商官方页面直接核实；🔶 表示只有第三方说法，或官方页面只拿到搜索摘录。
- ✅ 的行里，有 9 行又在官方页面复核过一次：Kimi、opencode、千问、Trae、CodeBuddy、Qwen Code、Cline、Goose、Amazon Kiro。
- 国外不少官网在部分网络环境里直连不了，这些行只能标 🔶。
- 界面会更新，以对方实际看到的为准。
