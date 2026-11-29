<div align="center">

# Antigravity Setup & Efficiency Guide

**Google Antigravity 跨平台（macOS / Windows / Linux）零冲突效率配置与实战手册**

少踩坑 · 不打架 · 高频 `/` 斜杠命令讲透 · 多设备无缝复用

<p>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-1e293b?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Focus-Zero%20Conflict%20Setup-2563eb?style=flat-square" alt="Zero Conflict" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a?style=flat-square" alt="License: MIT" /></a>
  <a href="https://antigravity.google/docs/slash-commands"><img src="https://img.shields.io/badge/Docs-antigravity.google-0f172a?style=flat-square" alt="Official Docs" /></a>
</p>

<p>
  <a href="#一为什么需要这份手册">为什么看这份手册</a> ·
  <a href="#二推荐的零冲突生态组合">推荐组合</a> ·
  <a href="#三新电脑快速配置指南">新机安装命令</a> ·
  <a href="#四antigravity--斜杠命令完全指南"><code>/</code> 命令讲透</a> ·
  <a href="#五避坑清单与常见问题-faq">避坑与排错</a> ·
  <a href="#六引用仓库与致谢">引用仓库</a>
</p>

</div>

> [!NOTE]
> **非官方与版权声明（Non-Affiliation & Copyright Notice）**  
> 本仓库为个人整理的开源经验笔记，与 **Google LLC**、**Anthropic** 及文中提及的任何第三方开源项目作者**无官方关联**。文中出现的 *Google Antigravity*、*Claude*、*Obsidian* 等名称与商标归各自权利人所有。  
> 为尊重上游开源与源码许可协议，**本仓库不搬运、不二次分发任何第三方插件或 Skill 源码**，仅提供原创配置思路、命令示例及上游官方仓库链接；安装第三方项目前请自行查阅其仓库内对应的 `LICENSE` 条款。

---

## 一、为什么需要这份手册？

刚开始折腾 **Google Antigravity**（桌面端 App / IDE / `agy` CLI）时，很多人都会遇到同样几个痛点：

- **插件和 Skill 越装越多，反而开始“打架”**：比如装了强势的第三方流程框架，结果和原生 `/plan`、`/grill-me` 抢流程，或者两套 UI 注入插件互相遮挡报错。
- **改客户端补丁导致更新崩溃**：直接修改 `app.asar` 的汉化或魔改包，不仅可能破坏 macOS 应用签名，客户端一更新就失效。
- **内置 `/` 命令只会一两个**：把所有任务都当普通对话发，没发挥出多代理、定时任务、旁支提问、上下文压缩和经验沉淀的真正威力。
- **跨 macOS / Windows / Linux 多台设备**：每次换新电脑都要重新找链接、查路径、试坑。

这份手册的目标很简单：**只保留经过实战验证、互不冲突、真正提效的配置**，让你在任何一台新电脑上 5 分钟搭好开箱即用。

---

## 二、推荐的零冲突生态组合

判断“能不能一起装”的核心原则：**只补充“原生没有的领域知识、外部调试工具与底层增强”，不安装“抢着替你重写规划/对话流程的框架级规则”**。

| 类别 | 名称 | 核心作用 | 适用场景 | 平台支持 |
| :--- | :--- | :--- | :--- | :--- |
| **官方/合作插件** | **Context7** | 实时拉取指定版本框架与库的最新官方文档和示例，减少过时 API 幻觉 | **全场景强烈推荐** | 全平台（Marketplace `context7`） |
| **官方插件** | **Chrome DevTools** | 让 Agent 直连浏览器查 DOM、控制台报错、网络与性能指标 | **前端开发强烈推荐** | 全平台（Marketplace `chrome-devtools-plugin`） |
| **全局 Skill** | [**ui-ux-pro-max-skill**](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 按需加载的 UI/UX 审美知识库（配色、字体、设计系统、动效、多框架规范） | **前端 / UI 开发必装** | 全平台（全局 `skills/` 目录） |
| **全局 Skill** | [**Anthropic Document Skills**](https://github.com/anthropics/skills) | 专门处理 `docx` / `pdf` / `pptx` / `xlsx` 的规范、公式校验与视觉检查 | **需处理 Office / PDF 必装** | 全平台（按需挑对应子目录） |
| **桌面端增强** | [**Agy Powertools**](https://github.com/WhiteBr1ck/agy-powertools) | 原生简体中文界面、用量/费用看板、上下文与 TPS 监控、会话分支、消息编辑、多账号切换、免 TUN 代理 | **桌面端重度用户强烈推荐** | Windows / macOS / Linux / WSL2 |
| **工程规范 Skill** *(可选)* | [**obra/superpowers**](https://github.com/obra/superpowers) *(精选子集)* | 仅单挑 `systematic-debugging`、`verification-before-completion`、`test-driven-development` | **中大型代码库可选** | 全平台（**只装互补单项，别装全套**） |
| **底层提速 MCP** *(可选)* | [**INK-Q/agy-fast**](https://github.com/INK-Q/agy-fast) | 合并代码搜索、符号大纲与多文件编辑，减少工具调用轮次与 Token 消耗 | **大项目高频改代码可选** | 全平台（需 Node.js >= 20） |
| **物理多开器** *(可选)* | [**ParaGravity (`pgrav`)**](https://github.com/edison-land/paragravity) | 基于 `--user-data-dir` 为不同账号创建隔离实例，实现多窗口并排同时运行 | **仅多号同时并排干活需要** | **仅 macOS**（Win/Linux 用 Powertools 切号） |

---

## 三、新电脑快速配置指南

### 1. Marketplace 官方插件（零命令行）
在 Antigravity 内打开插件市场（或使用 `/plugin` 命令），直接添加以下两个插件：
- **Context7**
- **Chrome DevTools**

### 2. 安装全局 Skills（`ui-ux-pro-max` + 文档处理技能）

Antigravity 会自动发现全局配置目录下的技能（`~/.gemini/config/skills/` 或 Windows `%USERPROFILE%\.gemini\config\skills\`），采用**按需加载（Progressive Disclosure）**机制，平时写代码不占上下文。

> [!IMPORTANT]
> 请注意 `anthropics/skills` 仓库根目录下没有统一 MIT 协议，其中 `skills/docx`、`skills/pdf`、`skills/pptx`、`skills/xlsx` 各自包含独立的 `LICENSE.txt` 条款，从上游拉取使用前请先阅读对应目录内的许可说明。

<details>
<summary><strong>macOS / Linux 一键安装命令（点击展开）</strong></summary>

```bash
mkdir -p ~/.gemini/config/skills /tmp/agy-skills-setup && cd /tmp/agy-skills-setup

# 1) 安装前端审美知识库 ui-ux-pro-max
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
cp -R ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max ~/.gemini/config/skills/

# 2) 按需拉取 Anthropic Document Skills（不需要的格式可从 sparse-checkout 中删掉）
git clone --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git anthropic-skills
cd anthropic-skills && git sparse-checkout set skills/docx skills/pdf skills/pptx skills/xlsx
cp -R skills/docx skills/pdf skills/pptx skills/xlsx ~/.gemini/config/skills/

# 清理临时目录
rm -rf /tmp/agy-skills-setup
```

</details>

<details>
<summary><strong>Windows (PowerShell) 一键安装命令（点击展开）</strong></summary>

```powershell
$skillsDir = "$HOME\.gemini\config\skills"
$tmpDir = "$env:TEMP\agy-skills-setup"
New-Item -ItemType Directory -Force -Path $skillsDir, $tmpDir | Out-Null
Set-Location $tmpDir

# 1) 安装前端审美知识库 ui-ux-pro-max
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
Copy-Item -Recurse -Force "ui-ux-pro-max-skill\.claude\skills\ui-ux-pro-max" "$skillsDir\ui-ux-pro-max"

# 2) 按需拉取 Anthropic Document Skills
git clone --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git anthropic-skills
Set-Location anthropic-skills
git sparse-checkout set skills/docx skills/pdf skills/pptx skills/xlsx
foreach ($s in @("docx", "pdf", "pptx", "xlsx")) {
  Copy-Item -Recurse -Force "skills\$s" "$skillsDir\$s"
}

Set-Location $HOME
Remove-Item -Recurse -Force $tmpDir
```

</details>

### 3. 安装 Agy Powertools（Windows / macOS / Linux 通用）

在新设备打开 Antigravity 后，最省事的方式是把下面这段官方推荐提示词直接发给 Antigravity：

```text
请帮我安装 Agy Powertools：https://github.com/WhiteBr1ck/agy-powertools 。先阅读 README 和 docs/INSTALL_AGENT.md，使用项目提供的统一安装器，优先使用已有 Node.js 或 Antigravity 自带运行环境。保留其他插件、账户设置和聊天记录，不要强制退出当前客户端。安装后核对版本并告诉我结果；需要重启时最后提醒我。
```

<details>
<summary><strong>手动命令行安装 / 卸载方式（点击展开）</strong></summary>

从 [Agy Powertools Releases](https://github.com/WhiteBr1ck/agy-powertools/releases) 下载最新 ZIP 解压后，在目录内运行：
- **Windows (PowerShell)**：
  - 安装：`powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`
  - 卸载：`powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1`
- **macOS / Linux / WSL2**：
  - 安装：`sh ./install.sh`
  - 卸载：`sh ~/.gemini/config/plugins/agy-powertools/uninstall.sh`（加 `--keep-settings` 可保留配置）

</details>

### 4. *(仅 macOS 可选)* 安装 ParaGravity 多开工具

如果你需要在 macOS 上**同时打开多个账号窗口并排干活**（而不仅仅是单窗口轮流切号）：

```bash
curl -fsSL https://raw.githubusercontent.com/edison-land/paragravity/main/install.sh | bash
source ~/.zshrc

# 创建并启动第二个独立账号窗口：
pgrav create acc2 && pgrav launch acc2
# 或打开网页图形控制台管理实例：
pgrav web
```

---

## 四、Antigravity `/` 斜杠命令完全指南

在 Antigravity 桌面端（App）、IDE 或终端 CLI（`agy`）输入框里键入 `/` 即可打开命令菜单。**用好 `/` 命令的关键不是死记全表，而是按任务阶段选对模式。**

> [!TIP]
> 以下命令能力与适用端（`App` = 桌面端，`CLI` = `agy` 命令行，`IDE` = 编辑器扩展/Antigravity IDE）均对照 [官方 Slash Commands 文档](https://antigravity.google/docs/slash-commands) 整理。

### 1. 动手前先对齐：规划类命令

| 命令 | 适用端 | 核心作用 | 实战用法与技巧 |
| :--- | :--- | :--- | :--- |
| **`/grill-me`** `[task]` | App / CLI / IDE | **苏格拉底式反向提问**。Agent 一次只问你 1 个关键问题，并附带推荐答案，帮你把模糊想法彻底问透。 | 适合“只知道大方向、细节没想清”的需求，避免写到一半推倒重来。 |
| **`/plan`** `[task]` | App / CLI / IDE | **先看代码再出实施计划**。先探索项目现状，生成可审阅的分步计划，经你确认后再修改代码。 | 示例：`/plan 重构鉴权中间件，支持 OIDC Token 校验与 JWKS 缓存` |

**🔥 黄金组合**：直接连用 **`/plan /grill-me <你的想法>`**——先让 Agent 逐个问题把你的意图烤透，再顺手整理成可直接审批执行的实施计划！

---

### 2. 自主执行与多代理协作：委派类命令

| 命令 | 适用端 | 核心作用 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **`/goal`** `<objective>` | App / CLI / IDE | **目标驱动自治模式**。不中途停下等确认，持续推进并自我验证，直到目标达成。 | 修完所有失败单测、大重构、批量迁移、需要挂机跑完的任务。 |
| **`/boost`** `<task>` | App / CLI / IDE *(付费计划)* | **多代理深度推理**。针对硬核疑难问题进行更深入、多角度的分析与验证。 | 棘手 Bug、并发竞态、复杂算法设计与性能瓶颈排查。 |
| **`/swarm`** `<task>` | App / CLI | **蜂群协作**。把任务分给多个具名 Worker 与一个 Verifier 校验者在共享消息板协同（可用 `/swarm board` 或 `Alt+S` 看看板）。 | 需要明确分工并交叉核验的多模块并行任务。 |
| **`/teamwork`** `<task>` | App / CLI / IDE *(付费计划)* | **长周期团队模式**。拉起协作代理团队处理跨天级别的大工程、迁移或大型调研。 | 大型全栈项目、架构级迁移。 |
| **`/run-workflow`** | App / CLI | **编排脚本工作流**。生成并运行 Python 编排脚本，对几十上百个独立文件/模块做并发或分阶段流水线处理。 | 按固定结构批量扫文件、批量修同类问题、多阶段聚合汇总。 |
| **`/browser`** `<task>` | App / CLI / IDE | **浏览器子代理**。交给内置浏览器或 Chrome 执行页面点击、视觉检查、截图与端到端排错。 | 示例：`/browser 打开 http://localhost:3000/dashboard 检查图表渲染并截图` |
| **`/schedule`** `<when> <task>` | App / CLI / IDE | **当前会话定时唤醒**。设置一次性延时计时器或 Cron 表达式，到点自动唤醒继续执行。 | 示例：`/schedule "0 9 * * 1-5" 拉取最新代码并汇总待审 PR` |
| **`/automation`** | App | **独立后台自动化**。创建长期运行的定时自动化任务，并在桌面端 Automations 面板集中管理。 | 每天定时日报汇总、固定周期巡检。 |

<details>
<summary><strong>不知道选 <code>/boost</code>、<code>/swarm</code>、<code>/teamwork</code> 还是 <code>/goal</code>？一图看懂</strong></summary>

- **任务难、需要死磕根因或算法** → `/boost`
- **目标清楚、需要一路跑到验证通过别停下** → `/goal`
- **多个角色分工 + 专人核验，想看消息板协作过程** → `/swarm`
- **长周期大工程（付费计划）** → `/teamwork`
- **几十个文件按同一规则批量并发处理** → `/run-workflow`

</details>

---

### 3. 提问、搜索与可视化：辅助类命令

| 命令 | 适用端 | 核心作用 | 实战技巧 |
| :--- | :--- | :--- | :--- |
| **`/btw`** `<query>` | App / CLI / IDE | **旁支提问（超好用）**。在当前对话的只读分支中回答小问题，**不打断主线执行，也不污染主对话上下文**。 | Agent 正在跑长任务或刚改完一堆代码，你想顺便问一句 `刚才提到的 UserSession 定义在哪个文件？` 时直接用 `/btw`。 |
| **`/generative_ui`** | App | **富交互组件渲染**。在对话内或侧栏生成交互式图表、流程图、结构演示或控制面板。 | 想直观理解复杂架构、数据分布或交互逻辑时触发。 |
| **`/codesearch`** `<query>` | CLI *(别名 `/cs`, `/search`)* | **不退出会话搜代码**。打开交互式代码搜索面板。 | 终端里快速定位符号与调用点。 |
| **`/voice`** | CLI | **语音交互**。`/voice live` 实时语音对话；`/voice dictate` 或 `/record` 语音口述转文字输入。 | 懒得打字描述长需求时很顺手。 |
| **`/antigravity-guide`** `[question]` | App / CLI | **官方配置顾问**。直接检索 Antigravity 官方文档回答用法与配置问题。 | 忘记某个设置项或 CLI 参数怎么配时直接问。 |

---

### 4. 会话控制与上下文管理

| 命令 | 适用端 | 核心作用 | 实战技巧 |
| :--- | :--- | :--- | :--- |
| **`/compact`** `[message]` | App / CLI | **上下文压缩**。把冗长的历史对话压缩成检查点释放空间，**还可附带保留指令与下一步动作**。 | 示例：`/compact 保留 API Schema 调研结论，接下来继续补写集成测试` |
| **`/context`** | CLI | 查看当前会话占用了多少上下文窗口。 | 感觉响应变慢或上下文快满时自检，配合 `/compact` 使用。 |
| **`/diff`** | CLI | 交互式查看工作区变更、提交记录及每轮修改。 | 改完代码后快速 Code Review。 |
| **`/resume`** | CLI *(别名 `/switch`)* | 打开历史会话列表并恢复之前的对话。 | — |
| **`/fork`** | CLI *(别名 `/branch`)* | 把当前会话完整克隆分叉到新会话并行尝试另一条思路。 | 桌面端可在对话菜单使用「Fork conversation」。 |
| **`/rewind`** | CLI *(别名 `/undo`)* | 将对话历史回滚到之前的某条消息。 | 发现某一步走偏时快速撤销。 |
| **`/agents`** | CLI | 切换自定义 Agent，并监控后台子代理状态。 | — |
| **`/usage`** / **`/credits`** | CLI *(部分 IDE 支持 `/usage`)* | 查看模型配额（别名 `/quota`）与 AI 点数余额。 | — |

---

### 5. 越用越顺手：沉淀与定制类命令

| 命令 | 适用端 | 核心作用 | 实战技巧 |
| :--- | :--- | :--- | :--- |
| **`/learn`** `[instruction]` | App / CLI / IDE | **把踩坑经验固化成资产**。将当前会话里你对 Agent 的纠正、复杂环境配置生成可审阅的 Rule 或 Skill 提案。 | 每次教完 Agent 一个项目习惯，顺手跑一次 `/learn`，下次开新会话直接记住。 |
| **`/agy-customizations`** `[request]` | App / CLI / IDE | **定制系统专家**。加载完整规范来创建或修复 Rules、Skills、Plugins、Hooks 与 MCP 配置。 | 想给新项目写 `.agents/rules/` 或自定义 Skill 时调用。 |
| **`/plugin`** | App / CLI / IDE | 管理插件与浏览官方 Marketplace（支持 `install`/`list` 等）。 | — |
| **`/mcp-app-development`** | App | 开发、调试或打包带交互式 UI 的 MCP App 插件。 | — |

---

### 6. 搭配使用效率翻倍的 3 个习惯

1. **用 `@` 精准喂上下文 + 直接拖图**  
   输入 `@` 直接选中目标文件、目录、历史会话、终端输出或规则；UI 报错、设计稿、终端堆栈直接截图拖进输入框，省去大段文字描述。
2. **调好权限策略减少“点允许”打断**  
   在 **Settings** 中开启 **Terminal Sandbox**（沙箱），执行策略设为 `Auto` / `proceed-in-sandbox`，把 `git status`、`git diff`、单测命令等加入 **Command Allowlist**，并开启 **Notifications**（长任务跑完系统弹窗通知）。
3. **两套高频连招工作流**：
   - **新功能开发**：`/grill-me`（对齐细节）→ `/plan`（审阅方案）→ 编码执行（自动触发 `ui-ux-pro-max` + `Context7`）→ `/browser`（配合 `Chrome DevTools` 实机验收）→ `/learn`（沉淀规范）
   - **长任务 / 疑难排查**：`/boost` 或 `/goal` 推进 → 中途想问小细节用 `/btw` → 上下文变重时用 `/compact`

---

## 五、避坑清单与常见问题（FAQ）

### 1. 哪些热门工具不建议盲目叠加安装？

- **不要装全套 [`obra/superpowers`](https://github.com/obra/superpowers)**：它的 `using-superpowers`、`brainstorming`、`writing-plans` 会强行接管提问与规划流，容易和 Antigravity 原生 `/grill-me`、`/plan` 冲突导致重复追问。**正确用法**：只单独挑 `systematic-debugging`、`verification-before-completion`、`test-driven-development` 等不重叠的 Skill。
- **不要同时装 [`Agy Powertools`](https://github.com/WhiteBr1ck/agy-powertools) 和 [`Obsidian Prism`](https://github.com/RMvdesi/obsidian-prism)**：两者都通过 CDP 往桌面端注入 UI 和样式（输入框、上下文条、侧栏），同时开容易布局错位或互相覆盖。**重实用看板/效率选 `Agy Powertools`，重光学玻璃颜值/壁纸选 `Obsidian Prism`，二选一即可。**
- **不要装修改 `app.asar` 的汉化补丁（如 [`Antigravity-Chinese-Localization`](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization)）**：直接拆包修改客户端 `app.asar` 在 macOS 上会破坏官方应用签名，且每次客户端升级都会失效。直接使用 `Agy Powertools` 内置的简体中文界面最稳。
- **不要重复装 [`antigravity-monitor`](https://github.com/nextcortex/antigravity-monitor) / [`antigravity-usage-monitor`](https://github.com/yuhuan-dev/antigravity-usage-monitor)**：Token、配额、TPS 与缓存监控已被 `Agy Powertools` 覆盖，叠装只会多跑后台进程。
- **不用 Google Stitch 时不必装 [`stitch-skills`](https://github.com/google-labs-code/stitch-skills)**：该套件强依赖 Stitch MCP 服务；纯本地前端开发使用 `ui-ux-pro-max-skill` + `Chrome DevTools` 闭环已经足够。
- **不要把上百个“Skill 大全集”全塞进全局目录**：精简保留 3～6 个高频刚需 Skill，能降低模型误触发率与无关上下文噪声。

### 2. macOS 上装了 `Agy Powertools`，为什么有时切完账号或重开后界面没出来？

- **原因**：`Agy Powertools` 需要桌面端带有 `--remote-debugging-port=0` 启动参数才能挂载 UI；为防止死循环，插件内置了 **120 秒冷却期**与**最多连续 2 次自动重启保护**。如果你在 2 分钟内手动连续强退/重开多次，会触发冷却保护，该次冷启动不会自动带参数重启；另外若用 `ParaGravity` 隔离目录启动独立窗口，由于 `--user-data-dir` 不同，也不会挂载到原目录的调试端口。
- **零命令恢复方法**：打开右侧栏 **插件（Plugins）→ Powertools** 面板，直接点击 **「立即重启启用」** 按钮即可恢复，同时确保面板内 **「冷启动自动重启启用（macOS）」** 处于开启状态。
- **单窗口多账号切换**：建议直接在左侧栏 **Powertools → 多账号** 面板里点选切换账号，系统会自动带调试参数平滑重启，不需要再装多开工具。

### 3. 跨 Windows / Linux / macOS 多台电脑怎么同步这类配置？

- **GitHub 上不需要找“文件夹”分类**：GitHub 账号下的仓库本身就是扁平列表，以后私有仓库多了，建议用**统一前缀命名**（如 `agy-setup`、`dotfiles`、`proj-xxx`）或网页端的 **Star Lists** 分组。
- **不要用 iCloud 同步**：iCloud Drive 在 Linux 上使用不便；**Git 仓库** + **全平台云笔记（Obsidian+Git / Notion / 飞书）** 是 Win / Linux / Mac 三端最省心的方案。

---

## 六、引用仓库与致谢

感谢以下开源社区项目与官方工具（按文中出现顺序整理，均附上游开源协议供参考）：

| 项目 / 文档 | 仓库 / 链接 | 开源协议 | 说明 |
| :--- | :--- | :--- | :--- |
| **Antigravity 官方文档** | [antigravity.google/docs](https://antigravity.google/docs) | — | 官方功能、CLI 与 Slash Commands 文档 |
| **ui-ux-pro-max-skill** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `MIT` | 前端 UI/UX 设计智能知识库 |
| **Anthropic Skills** | [anthropics/skills](https://github.com/anthropics/skills) | 见各目录 `LICENSE.txt` | `docx` / `pdf` / `pptx` / `xlsx` 文档处理技能 |
| **Agy Powertools** | [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | `MIT` | Antigravity 2.0 原生增强插件（多语言/看板/分支/多账号） |
| **ParaGravity** | [edison-land/paragravity](https://github.com/edison-land/paragravity) | `MIT` | macOS 多账号并行隔离启动器 |
| **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | `MIT` | 工程化工作流 Skill 集合（推荐单挑互补项） |
| **agy-fast** | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | `MIT` | 本地低延迟批量操作 MCP 加速插件 |
| **Stitch Skills** | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `Apache-2.0` | Google Stitch 设计转代码工作流技能 |
| **Obsidian Prism** | [RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism) | `GPL-3.0` | Antigravity 光学主题与 UI 动效美化套件 |
| **Antigravity Chinese Localization** | [antigravity-cn-community/Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) | `MIT` | 客户端 `app.asar` 社区汉化补丁项目 |
| **Antigravity Monitor** | [nextcortex/antigravity-monitor](https://github.com/nextcortex/antigravity-monitor) | `MIT` | 本地配额与用量监控插件 |
| **Antigravity Usage Monitor** | [yuhuan-dev/antigravity-usage-monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor) | `GPL-3.0` | 实时用量、TPS 与上下文监控插件 |

---

<div align="center">
  <sub>如果这份踩坑与配置清单帮到了你，欢迎点个 Star ⭐ 备忘。本指南内容采用 <a href="./LICENSE">MIT License</a> 开源分享。</sub>
</div>
