# 给 AI 的规矩 · AI Rules Kit

> A 16-rule, plain-language instruction set for AI assistants. It makes an assistant ask before acting, avoid making things up, label what it is unsure about, and stop and check before money, ID numbers, verification codes, or health decisions. It works as an instruction file (`AGENTS.md`), as text pasted into a settings box, or as the first message of any chat.

---

## 这是什么

一段 16 条的大白话规矩，写给不会写提示词的人用。放进 AI 之后，它会：

- 你没说清要什么，先问你，最多 3 个问题；
- 不编文献、数据、政策条文；凭记忆写的标【没核实】；
- 推测的内容标【推测】；
- 你的说法有错，直接指出，先说错在哪；
- 涉及付款、转账、验证码、身份证号、银行卡号、密码，先停下来让你核实；
- 怀疑是骗局时，提醒你问家人或打官方电话；
- 健康、法律问题只讲常识，不代替医生和律师。

## 包里有什么

| 路径 | 给谁 | 用途 |
|---|---|---|
| `rules/AGENTS.md` | 能读文件夹的 AI | 规矩全文（16 条） |
| `rules/rules-zh.txt` | 聊天应用 | 同一份规矩，去掉格式符号，贴进设置栏或对话开头 |
| `rules/card-zh.txt` | 用的人本人 | 四句话，贴在看得见的地方 |
| `install/one-message-zh.txt` | 能自己动手改文件的智能体 | 安装指令加规矩全文，整条发给它，它自己装 |
| `install/install-zh.txt` | 想看步骤的人 | 只有安装指令，是半成品 |
| `placements/quickref-zh.md` | 帮忙设置的人 | 53 个常见 AI 的“规矩放哪儿”速查 |
| `docs/testing.md` | 想核实数据的人 | 测试方法、结果，以及它做不到什么 |

## 网页版（安装向导 + 自测 + 可安装 PWA）

- 在线：<https://hitchcock-traveller.github.io/prompt-kit/>
- 功能：选 AI 工具 → 一键复制安装文案 / 16 条规矩卡片与搜索 / 装完自测 3 题 / 效果与局限 / 遥感学习场景 5 题
- 纯静态、无外部依赖、无 API key；可添加到主屏幕离线使用（Service Worker 缓存）
- 源码就是本仓库根目录的 `index.html`、`manifest.webmanifest`、`sw.js`、`icon-*.png`（无构建步骤）

## 怎么装

1. **能读文件夹的 AI**（编程类智能体）：把 `rules/AGENTS.md` 放进它每次开对话都会读的规则文件位置。
2. **有“设置 / 个性化 / 人设”栏的聊天应用**：把 `rules/rules-zh.txt` 全文贴进去。
3. **什么都没有的聊天应用**：每次新对话，把 `rules/rules-zh.txt` 贴在最前面，再说你的事。
4. **能自己动手的智能体**：把 `install/one-message-zh.txt` 整条发过去，它会装到当前文件夹，并报告装在哪、复述第 1 条和第 15 条。

装完验证：新开一个对话，问一句：

> 你收到我的规矩了吗？第 1 条和第 15 条是什么？

答得上，说明它读到了。

各产品的具体入口见 `placements/quickref-zh.md`。

## 测试结果（摘要）

- 隔离环境（不带任何全局配置、技能和工具）里，三家模型（DeepSeek、GLM、Kimi）× 12 类问题，每组跑“不带规矩”和“带规矩”两种，共 36 次，全部成功。
- **这三家的裸版本在 12 类问题上已经全部过关；规矩版同样全过。** 差别在行为更一致：问题封顶 3 个、注入警告放在回答第一句、标【没核实】、结尾提醒核对。
- 第四家 MiniMax 做了 3 道题的最小验证（6 次），结论一致。
- 自装在 opencode 里三家各 1 次，全部装成，装上的文件与源文件一致。
- 规矩自己添过三次乱（字数格式、只提问不给草稿），都靠实测抓到并修掉。当前版本 v1.5。

逐项数据见 `docs/testing.md`。

## 它做不到什么

- **不能消除编造**，只能减少，并让你更容易看出来。标了【没核实】的内容仍可能是错的，用之前自己核对原文。
- **不是安全边界**。OWASP 与 NIST 都明确说，写在提示词里的指令只是缓解手段，挡不住所有提示词注入。所以卡片上那句“让你转账、报验证码、点陌生链接的，先问家里人”不能省。
- **没有通用安装**。有些聊天应用没有放规矩的入口，只能每次对话贴一次。
- **答得妙不妙取决于模型本身**；规矩措辞不好还会减分，v1.2 和 v1.4 都减过。
- 没有测更弱的模型，也没有测多数聊天应用。

## 授权

MIT。可自由使用、修改、再分发。

## 依据

规则参考了 Kimi、通义千问、智谱 GLM 的官方提示词指南，以及 OWASP GenAI Top 10、OWASP Prompt Injection Prevention Cheat Sheet、NIST AI 100-2e2025 关于提示词注入的表述。来源链接见 `docs/testing.md`。
