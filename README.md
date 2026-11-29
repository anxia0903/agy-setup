<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Antigravity Setup Guide Banner" />

<br /><br />

<p>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-0F172A?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Stack-Zero%20Conflict-4F46E5?style=flat-square" alt="Zero Conflict" />
  <a href="https://antigravity.google/docs/slash-commands"><img src="https://img.shields.io/badge/Docs-antigravity.google-0284C7?style=flat-square" alt="Official Docs" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-059669?style=flat-square" alt="License: MIT" /></a>
</p>

<p>
  <a href="#-为什么需要这套方案">痛点与原则</a> &nbsp;·&nbsp;
  <a href="#-架构总览与选型理由">架构与选型</a> &nbsp;·&nbsp;
  <a href="#-5-分钟零冲突安装">5 分钟安装</a> &nbsp;·&nbsp;
  <a href="#--斜杠命令实战指南"><code>/</code> 命令讲透</a> &nbsp;·&nbsp;
  <a href="#-避坑原理与常见排错">避坑与排错</a> &nbsp;·&nbsp;
  <a href="#-引用仓库与致谢">引用致谢</a>
</p>

</div>

> **免责声明**：本仓库为个人整理的**非官方**开源经验手册，与 Google LLC、Anthropic 及所列第三方开源项目作者无官方关联；文中相关商标归各自权利人所有。**本仓库不搬运、不二次分发任何第三方源码**，仅提供原创配置思路、命令示例及上游仓库链接；使用第三方项目前请查阅其仓库内对应的许可协议。

---

## 💡 为什么需要这套方案？

刚开始使用 **Google Antigravity**（桌面端 App / IDE / `agy` CLI）时，很容易踩进以下四个坑：

1. **插件和 Skill 越装越多，反而互相“打架”**：装了强势的第三方流程框架后，会和 Antigravity 原生 `/plan`、`/grill-me` 抢流程；或者装了两套修改桌面 UI 的工具，互相遮挡报错。
2. **魔改客户端导致签名损坏或升级失效**：直接解包改写 `app.asar` 的补丁，在 macOS 上会破坏应用签名，而且客户端每次自动更新都会把补丁覆盖掉。
3. **只把 `/` 命令当普通聊天用**：不了解 `/grill-me`、`/btw`、`/compact`、`/learn`、`/swarm` 的分工与机制，白白浪费多代理协作、旁支提问和经验沉淀的能力。
4. **跨 macOS / Windows / Linux 多机切换痛苦**：换一台新电脑又要重新搜链接、试兼容性、踩一遍权限配置的坑。

这份指南的目标是：**讲清楚每个工具“为什么装、为什么不装、怎么配合着干活”**，让你用一套精简、零冲突的配置在任何系统的电脑上快速复现。

---

## ✨ 架构总览与选型理由

判断“能不能共存”的核心原则：**只补充“原生没有的领域知识、外部调试工具与桌面增强”，绝不叠加“抢着替你接管规划/对话流”的重框架。**

<p align="center">
  <img src="./assets/stack-and-workflow.svg" width="100%" alt="Zero-Conflict Stack and Daily Workflow" />
</p>

<table>
  <tr>
    <th width="50%" align="left">🧩 必装核心（为什么推荐它们）</th>
    <th width="50%" align="left">🎛️ 按需选装（什么时候才需要）</th>
  </tr>
  <tr>
    <td valign="top">
      <p><strong>1. Context7</strong>（Marketplace 插件）<br /><sub><strong>为什么装：</strong>模型的训练数据天然滞后，写 Next.js、React、Tailwind、Python 新库时容易“编造过时 API”。Context7 能实时拉取指定版本的官方文档与代码示例，几乎零成本消除 API 幻觉。</sub></p>
      <p><strong>2. Chrome DevTools</strong>（Marketplace 插件）<br /><sub><strong>为什么装：</strong>让 Agent 直接连上真实浏览器读取 DOM、Console 报错、网络请求和性能指标。和前端审美 Skill 配合，能形成“写页面 → 实机检查 → 自动修错”的闭环。</sub></p>
      <p><strong>3. <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill">ui-ux-pro-max-skill</a></strong>（全局 Skill）<br /><sub><strong>为什么装：</strong>按需加载的 UI/UX 知识库（含配色、字体搭配、设计系统、动效与框架规范）。只在写界面时触发，平时做纯后端<strong>零上下文负担</strong>，能明显去掉 AI 页面的“模板塑料感”。</sub></p>
      <p><strong>4. <a href="https://github.com/WhiteBr1ck/agy-powertools">Agy Powertools</a></strong>（桌面端增强 · Win/macOS/Linux）<br /><sub><strong>为什么装：</strong>不动客户端 <code>app.asar</code>，安全提供内置简体中文、用量与费用看板、上下文与 TPS 监控、历史节点分叉、消息原地编辑、单窗口多账号切换及免 TUN 代理。</sub></p>
    </td>
    <td valign="top">
      <p><strong>5. <a href="https://github.com/anthropics/skills">Anthropic Document Skills</a></strong>（全局 Skill）<br /><sub><strong>何时需要：</strong>经常让 Agent 生成或修改 <code>.docx / .pdf / .pptx / .xlsx</code> 时再装（不写文档就不用装）。它沉淀了版面校验、公式重算和防文本溢出的完整套路，比临场写脚本稳得多。</sub></p>
      <p><strong>6. <a href="https://github.com/obra/superpowers">obra/superpowers</a></strong>（<strong>只挑互补单项</strong>）<br /><sub><strong>何时需要：</strong>中大型项目想强化工程纪律时，只单独复制 <code>systematic-debugging</code>（先复现查根因）、<code>verification-before-completion</code>（交付前必跑真实测试）、<code>test-driven-development</code>，<strong>切勿装全套</strong>。</sub></p>
      <p><strong>7. <a href="https://github.com/INK-Q/agy-fast">INK-Q/agy-fast</a></strong>（底层 MCP · 需 Node 20+）<br /><sub><strong>何时需要：</strong>在大仓库高频改代码、在意响应速度和 Token 额度时可选装。它工作在底层 MCP 层，合并多次代码搜索与多文件修改，减少工具往返轮次。</sub></p>
      <p><strong>8. <a href="https://github.com/edison-land/paragravity">ParaGravity</a></strong>（<strong>仅 macOS</strong>）<br /><sub><strong>何时需要：</strong>如果你不只是想在单窗口里切换账号，而是需要<strong>同时开多个独立窗口让不同账号并排干活</strong>，用它通过 <code>--user-data-dir</code> 做物理隔离最干净。</sub></p>
    </td>
  </tr>
</table>

---

## ⚡ 5 分钟零冲突安装

### Step 1 · Marketplace 插件（图形界面直接添加）

在 Antigravity 内打开 **Plugins / Marketplace**（或直接运行 `/plugin`），搜索并安装：
- **`Context7`**
- **`Chrome DevTools`**

### Step 2 · 安装全局 Skills（按需加载机制，平时零干扰）

Antigravity 会自动扫描全局目录（macOS/Linux 为 `~/.gemini/config/skills/`，Windows 为 `%USERPROFILE%\.gemini\config\skills\`）。日常只注入名称和简短描述，只有命中对应任务时才加载完整规范。安装完成后**新开一个对话**（或在 `agy` CLI 中运行 `/skills reload`）即可生效。

> [!IMPORTANT]
> 请注意 `anthropics/skills` 仓库根目录没有统一 MIT 协议，其中 `skills/docx`、`skills/pdf`、`skills/pptx`、`skills/xlsx` 各自包含独立的 `LICENSE.txt` 条款，拉取使用前请先阅读对应目录内的许可说明。

<details>
<summary><strong>macOS / Linux 一键安装 / 更新命令（点击展开）</strong></summary>

```bash
rm -rf /tmp/agy-skills-setup
mkdir -p ~/.gemini/config/skills /tmp/agy-skills-setup && cd /tmp/agy-skills-setup

# 1. 前端审美知识库 ui-ux-pro-max
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
rm -rf ~/.gemini/config/skills/ui-ux-pro-max
cp -R ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max ~/.gemini/config/skills/

# 2. Anthropic Document Skills（不需要的格式可从 sparse-checkout 和复制列表中删掉）
git clone --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git anthropic-skills
cd anthropic-skills && git sparse-checkout set skills/docx skills/pdf skills/pptx skills/xlsx
rm -rf ~/.gemini/config/skills/docx ~/.gemini/config/skills/pdf ~/.gemini/config/skills/pptx ~/.gemini/config/skills/xlsx
cp -R skills/docx skills/pdf skills/pptx skills/xlsx ~/.gemini/config/skills/

cd ~ && rm -rf /tmp/agy-skills-setup
```

</details>

<details>
<summary><strong>Windows PowerShell 一键安装 / 更新命令（点击展开）</strong></summary>

```powershell
$skillsDir = "$HOME\.gemini\config\skills"
$tmpDir = "$env:TEMP\agy-skills-setup"
Remove-Item -Recurse -Force $tmpDir -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force -Path $skillsDir, $tmpDir | Out-Null
Set-Location $tmpDir

# 1. 前端审美知识库 ui-ux-pro-max
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
Remove-Item -Recurse -Force "$skillsDir\ui-ux-pro-max" -ErrorAction SilentlyContinue
Copy-Item -Recurse -Force "ui-ux-pro-max-skill\.claude\skills\ui-ux-pro-max" "$skillsDir\ui-ux-pro-max"

# 2. Anthropic Document Skills
git clone --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git anthropic-skills
Set-Location anthropic-skills
git sparse-checkout set skills/docx skills/pdf skills/pptx skills/xlsx
foreach ($s in @("docx", "pdf", "pptx", "xlsx")) {
  Remove-Item -Recurse -Force "$skillsDir\$s" -ErrorAction SilentlyContinue
  Copy-Item -Recurse -Force "skills\$s" "$skillsDir\$s"
}

Set-Location $HOME
Remove-Item -Recurse -Force $tmpDir
```

</details>

### Step 3 · 安装 Agy Powertools（Windows / macOS / Linux 通用）

在新电脑打开 Antigravity 后，直接把下面这段引导语发给 Agent 即可自动完成安装（不修改原版客户端包，也不强制退出当前会话）：

```text
请帮我安装 Agy Powertools：https://github.com/WhiteBr1ck/agy-powertools 。先阅读 README 和 docs/INSTALL_AGENT.md，使用项目提供的统一安装器，优先使用已有 Node.js 或 Antigravity 自带运行环境。保留其他插件、账户设置和聊天记录，不要强制退出当前客户端。安装后核对版本并告诉我结果；需要重启时最后提醒我。
```

<details>
<summary><strong>手动命令行安装 / 卸载与 macOS ParaGravity 安装命令（点击展开）</strong></summary>

**Agy Powertools（从 [GitHub Releases](https://github.com/WhiteBr1ck/agy-powertools/releases) 下载最新 ZIP 解压后在目录内安装）**
- **Windows (PowerShell)**：
  - 安装：`powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`
  - 卸载：`powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.gemini\config\plugins\agy-powertools\uninstall.ps1"`
- **macOS / Linux / WSL2**：
  - 安装：`sh ./install.sh`
  - 卸载：`sh ~/.gemini/config/plugins/agy-powertools/uninstall.sh`（加 `--keep-settings` 可保留配置）

**ParaGravity（仅 macOS 并排多开多个独立窗口时需要）**
```bash
curl -fsSL https://raw.githubusercontent.com/edison-land/paragravity/main/install.sh | bash
source ~/.zshrc
pgrav create acc2 && pgrav launch acc2   # 或 pgrav web 打开网页控制台管理
```

</details>

---

## 🎯 `/` 斜杠命令实战指南

在输入框键入 `/` 即可弹出命令菜单。**真正拉开效率差距的，不是背下命令列表，而是理解每个命令“为什么设计出来”以及什么时候切它最划算：**

> [!TIP]
> 以下命令能力与适用端（`App` = 桌面端，`CLI` = `agy` 命令行，`IDE` = 编辑器扩展/Antigravity IDE）均对照 [官方 Slash Commands 文档](https://antigravity.google/docs/slash-commands) 整理。

### 1. 动手前先对齐：Planning（防跑偏返工）

| 命令 | 适用端 | 核心原理与适用场景 | 实战示例 |
| :--- | :--- | :--- | :--- |
| **`/grill-me`** `[task]` | App · CLI · IDE | **为什么用**：人写需求常默认省略边界条件，AI 靠猜最容易写歪。它会像资深技术主管一样**一次只问 1 个关键问题**并给出推荐选项，先把坑全排完。 | `/grill-me 我想做一个支持多端同步的个人记账工具` |
| **`/plan`** `[task]` | App · CLI · IDE | **为什么用**：阻止 AI 没看清代码就直接“莽改”。它会先检索代码库、确认影响面，产出一份可审阅的分步 Implementation Plan，你点头后再动手。 | `/plan 重构鉴权中间件，支持 OIDC Token 校验与 JWKS 缓存` |

**🔥 黄金起手式**：直接组合输入 **`/plan /grill-me <你的任务>`** —— 先让 Agent 逐个问题烤透需求边界，再直接把对齐后的结论转成可审批执行的实施计划。

---

### 2. 委派与自主推进：Delegation（解放双手与多代理协作）

| 命令 | 适用端 | 核心原理与适用场景 | 实战示例 |
| :--- | :--- | :--- | :--- |
| **`/goal`** `<objective>` | App · CLI · IDE | **为什么用**：普通对话做几步就会停下来问你意见。`/goal` 会让 Agent 保持自治持续推进，直到验证目标真正达成（适合修完所有单测、批量重构、过夜长任务）。 | `/goal 修复所有失败的单元测试，确保 npm test 全部通过` |
| **`/boost`** `<task>` | App · CLI · IDE *(付费)* | **为什么用**：单路线性思考容易漏掉并发竞态或深层设计漏洞。它启动多代理深度推理，从多个视角交叉推演和验证。 | `/boost 排查 WebSocket 断线重连时偶发的状态竞争 Bug` |
| **`/swarm`** `<task>` | App · CLI | **为什么用**：把任务拆给具名 Worker 与 Verifier（校验者），在共享消息板实时协作（用 `/swarm board` 或 `Alt+S` 打开实时看板），兼顾并行度与结果核验。 | `/swarm 按模块并行重构 API 客户端并由专人跑全量校验` |
| **`/teamwork`** `<task>` | App · CLI · IDE *(付费)* | **为什么用**：面向跨天级大型工程、大规模代码迁移和长周期调研，拉起完整的自主协作团队分头推进。 | `/teamwork 将整个后台系统从 Pages Router 迁移到 App Router` |
| **`/run-workflow`** | App · CLI | **为什么用**：当任务需要按固定流程对几十上百个文件/模块做并发或分阶段流水线处理时，由 Agent 编写并运行 Python 编排脚本。 | `/run-workflow 并发扫描 src/ 下所有接口并汇总缺失鉴权的路由` |
| **`/browser`** `<task>` | App · CLI · IDE | **为什么用**：改完前端代码光看代码不够，必须真点真看。交给内置浏览器或 Chrome 子代理做交互点击、截图检查与控制台排错。 | `/browser 打开 http://localhost:3000/dashboard 检查图表渲染并截图` |
| **`/schedule`** `<when> <task>` | App · CLI · IDE | **为什么用**：在当前会话里设置一次性延时提醒或 Cron 定时唤醒，让 Agent 到点自动继续干活。 | `/schedule "0 9 * * 1-5" 执行 git fetch 并汇总待审 PR` |
| **`/automation`** | App | **为什么用**：和 `/schedule` 不同，它用于创建**长期独立的后台自动化任务**，并在桌面端 Automations 面板集中开关与管理。 | `/automation 每天早上 8 点半汇总项目待办与未解决 Issue` |

<details>
<summary><strong>📌 速查：<code>/boost</code>、<code>/swarm</code>、<code>/teamwork</code>、<code>/goal</code> 到底怎么选？</strong></summary>

- **问题是“难”（根因难找、算法/并发复杂）** → 用 `/boost`（深度多维推理）
- **目标是“长且明确”（别中途停下来问我，一直跑到验证通过）** → 用 `/goal`
- **需要“分工 + 核验”（多人协作 + 专人验收，想看实时消息板）** → 用 `/swarm`
- **规模是“跨天大工程”（系统重构、大迁移，付费计划）** → 用 `/teamwork`
- **结构是“重复批量”（对几十个文件/模块跑同一套流程）** → 用 `/run-workflow`

</details>

---

### 3. 提问、上下文与经验沉淀：Context & Mastery

| 命令 | 适用端 | 核心原理与实战技巧 |
| :--- | :--- | :--- |
| **`/btw`** `<query>` | App · CLI · IDE | **极实用却常被忽略的神命令**：在当前对话的**只读分支**里顺便回答一个旁支问题，**既不会打断主线任务，也不会把无关问答塞进主对话上下文**。例如：`/btw 刚才提到的 UserSession 接口定义在哪个文件？` |
| **`/compact`** `[message]` | App · CLI | **为什么用**：对话太长后模型注意力会分散、速度变慢、Token 消耗变大。`/compact` 会把前文总结成一个检查点释放空间，还能在后面直接附带**保留重点与下一步指令**：`/compact 保留 API Schema 调研结论，接下来继续补写集成测试` |
| **`/learn`** `[instruction]` | App · CLI · IDE | **让 Agent 越用越顺手的关键**：每次你在对话里纠正了 Agent 的习惯（比如“不要改无关注释”“本项目统一用 pnpm”），或者踩坑配好一套环境后，执行 `/learn` 让它生成可审阅的 Rule/Skill 提案，永久固化下来。 |
| **`/generative_ui`** | App | 当纯文字不够直观时，让 Agent 在对话内或侧栏直接渲染交互式架构图、数据可视化或演示控件。 |
| **`/agy-customizations`** | App · CLI · IDE | 加载官方定制规范，帮你编写或排查 Rules、Skills、Plugins、Hooks 与 MCP Server。 |
| **`/antigravity-guide`** | App · CLI | 忘记某个设置项、快捷键或 CLI 参数时，直接从官方文档检索权威答案。 |
| **`/codesearch`** `<query>` · **`/voice`** | CLI | 终端端专用：`/codesearch`（别名 `/cs`, `/search`）不退出会话快速搜代码；`/voice live` 语音对话，`/voice dictate` 或 `/record` 口述转写。 |
| **`/diff`** · **`/context`** · **`/usage`** | CLI | `/diff` 交互式审阅改动；`/context` 看上下文占用；`/usage`（别名 `/quota`）与 `/credits` 查模型配额与余额。 |
| **`/resume`** · **`/fork`** · **`/rewind`** | CLI | `/resume`（`/switch`）切回历史会话；`/fork`（`/branch`）克隆分叉探索另一条思路；`/rewind`（`/undo`）回滚到之前的消息。 |

---

### 4. 搭配使用的 3 个核心习惯

1. **用 `@` 精准给上下文 + 直接拖图**：在输入框键入 `@` 直接选择文件、目录、历史会话、终端或 MCP 工具，避免 Agent 全库瞎翻浪费轮次；UI 报错、设计稿、终端截图直接粘贴/拖入对话框。
2. **调好权限策略减少“点允许”打断**：在 **Settings** 里开启 **Terminal Sandbox**（沙箱隔离），执行策略设为 `Auto` / `proceed-in-sandbox`，把 `git status`、`git diff`、单测命令加入 **Command Allowlist**，并开启 **Notifications**（长任务跑完系统弹窗通知）。
3. **两套完整效率连招**：
   - **新功能开发闭环**：`/grill-me`（烤透需求）→ `/plan`（审阅计划）→ 编码（自动触发 `Context7` + `ui-ux-pro-max`）→ `/browser`（配合 `Chrome DevTools` 实机验收）→ `/learn`（沉淀成团队规则）
   - **长任务 / 疑难排查**：`/boost` 或 `/goal` 持续推进 → 中途想问小细节用 `/btw` 不打断主线 → 上下文变重时用 `/compact` 精准减负

---

## 🚧 避坑原理与常见排错

<table>
  <tr>
    <th width="42%" align="left">🚫 不建议装 / 不要混用</th>
    <th width="58%" align="left">💡 底层原因与正确替代方案</th>
  </tr>
  <tr>
    <td>装全套 <a href="https://github.com/obra/superpowers">obra/superpowers</a></td>
    <td>其中的 <code>using-superpowers</code> 元规则和 <code>brainstorming</code> / <code>writing-plans</code> 会强制接管提问与计划落盘流程，和原生 <code>/grill-me</code>、<code>/plan</code> 高度重叠导致反复追问。<strong>只挑不冲突的单项（如 <code>systematic-debugging</code>）即可</strong>。</td>
  </tr>
  <tr>
    <td>同时装 <code>Agy Powertools</code> 与 <a href="https://github.com/RMvdesi/obsidian-prism">Obsidian Prism</a></td>
    <td>两者都通过本地 CDP 调试端口往桌面端注入 UI 与 CSS（都修改输入框、上下文条与侧栏），同时开容易错位或互相覆盖。<strong>重实用看板/效率选 <code>Agy Powertools</code>，重光学颜值/壁纸选 <code>Obsidian Prism</code>，二选一</strong>。</td>
  </tr>
  <tr>
    <td>修改 <code>app.asar</code> 的汉化补丁（如 <a href="https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization">Chinese-Localization</a>）</td>
    <td>解包修改主程序包会破坏 macOS 应用代码签名，且每次客户端自动升级都会失效覆盖。<strong>直接用 <code>Agy Powertools</code> 设置里内置的简体中文最稳</strong>。</td>
  </tr>
  <tr>
    <td><a href="https://github.com/nextcortex/antigravity-monitor">antigravity-monitor</a> / <a href="https://github.com/yuhuan-dev/antigravity-usage-monitor">usage-monitor</a></td>
    <td>Token、配额、TPS、首字延迟与缓存命中率监控已完整内置在 <code>Agy Powertools</code> 中，叠加安装只会多跑后台进程。</td>
  </tr>
  <tr>
    <td>不用 Google Stitch 时装 <a href="https://github.com/google-labs-code/stitch-skills">stitch-skills</a></td>
    <td>该套件强依赖 Stitch MCP 服务；纯本地前端开发用 <code>ui-ux-pro-max</code> + <code>Chrome DevTools</code> 已构成完整闭环。</td>
  </tr>
  <tr>
    <td>一次性塞入几十上百个合集 Skill</td>
    <td>虽说是按需加载，但过多近似描述会增加模型误触发率与决策噪声，精简保留 3～6 个高频刚需 Skill 最稳。</td>
  </tr>
</table>

### 常见问题（FAQ）

1. **macOS 上装了 `Agy Powertools`，为什么有时切号或重开后界面短暂没挂载？**  
   - **原因**：`Agy Powertools` 需要客户端以 `--remote-debugging-port=0` 启动才能挂载；为防重启死循环，插件内置了 **120 秒冷却期**与**最多连续 2 次自动重启保护**。如果在 2 分钟内手动连续强退并重开多次，会触发冷却保护，该次冷启动不会自动带参数重启。此外，通过 `ParaGravity` 指定独立 `--user-data-dir` 打开的窗口，也不会读取默认目录的调试端口文件。
   - **免命令行一键恢复**：直接打开右侧栏 **插件（Plugins）→ Powertools** 面板，点击 **「立即重启启用」** 按钮即可恢复，同时确保面板内的 **「冷启动自动重启启用（macOS）」** 处于开启状态。日常切号推荐直接在左侧栏 **Powertools → 多账号** 里点选切换。

2. **跨 Windows / Linux / macOS 三端，这类配置放哪里最好？GitHub 要建目录吗？**  
   - **不要用 iCloud 同步**：iCloud Drive 在 Linux 上无法原生使用；**GitHub 私有仓库**（配一个根目录 `README.md`）或全平台云笔记（Obsidian+Git / Notion / 飞书）是三端最稳的选择。
   - **GitHub 上不用找“仓库文件夹”**：GitHub 账号下的仓库本来就是扁平列表，以后私有仓库多了，靠**统一前缀命名**（如 `agy-setup`、`dotfiles`、`proj-xxx`）或网页端的 **Star Lists（星标分组）** 分类即可；仓库内部放一个 `README.md` 就足够清爽好用。

---

## 📚 引用仓库与致谢

感谢以下官方工具与开源项目作者（均附上游仓库链接及协议说明）：

| 项目 / 文档 | 上游地址 | 协议 | 说明 |
| :--- | :--- | :--- | :--- |
| **Antigravity 官方文档** | [antigravity.google/docs](https://antigravity.google/docs) | — | 官方功能、CLI 与 Slash Commands 参考 |
| **ui-ux-pro-max-skill** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `MIT` | 前端 UI/UX 设计智能知识库 |
| **Anthropic Skills** | [anthropics/skills](https://github.com/anthropics/skills) | 见各目录 `LICENSE.txt` | `docx` / `pdf` / `pptx` / `xlsx` 文档处理技能 |
| **Agy Powertools** | [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | `MIT` | Antigravity 2.0 原生增强插件（多语言/看板/分支/多账号） |
| **ParaGravity** | [edison-land/paragravity](https://github.com/edison-land/paragravity) | `MIT` | macOS 多账号并行隔离启动器 |
| **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | `MIT` | 工程化工作流 Skill 集合（推荐取互补子集） |
| **agy-fast** | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | `MIT` | 本地低延迟批量操作 MCP 加速插件 |
| **Stitch Skills** | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `Apache-2.0` | Google Stitch 设计转代码工作流 |
| **Obsidian Prism** | [RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism) | `GPL-3.0` | Antigravity 光学主题与 UI 动效美化套件 |
| **Antigravity Chinese Localization** | [antigravity-cn-community/Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) | `MIT` | 客户端 `app.asar` 社区汉化补丁 |
| **Antigravity Monitor** | [nextcortex/antigravity-monitor](https://github.com/nextcortex/antigravity-monitor) | `MIT` | 本地配额与用量监控插件 |
| **Antigravity Usage Monitor** | [yuhuan-dev/antigravity-usage-monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor) | `GPL-3.0` | 实时用量、TPS 与上下文监控插件 |

---

<div align="center">
  <sub>如果这份踩坑与配置手册帮到了你，欢迎点个 Star ⭐ · 本文档采用 <a href="./LICENSE">MIT License</a> 开源分享</sub>
</div>
