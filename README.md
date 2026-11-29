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
  <a href="#-架构与工作流总览">架构总览</a> &nbsp;·&nbsp;
  <a href="#-5-分钟零冲突安装">5 分钟安装</a> &nbsp;·&nbsp;
  <a href="#--斜杠命令实战指南"><code>/</code> 命令讲透</a> &nbsp;·&nbsp;
  <a href="#-避坑与常见排错">避坑清单</a> &nbsp;·&nbsp;
  <a href="#-引用仓库与致谢">引用致谢</a>
</p>

</div>

> **免责声明**：本仓库为社区个人整理的**非官方**效率配置手册，与 Google LLC、Anthropic 及所列开源项目作者无官方关联；相关商标归各自权利人所有。**本仓库不搬运任何第三方源码**，仅提供原创指南与上游仓库链接，使用前请查阅对应项目许可协议。

---

## ✨ 架构与工作流总览

很多人用 Antigravity 越装越卡、甚至互相“打架”，根本原因在于**装了抢流程的框架**或**同功能组件重复叠加**。遵循 **“原生内核 + 领域知识 + 实机校验 + 桌面增强”** 四层原则，即可做到零冲突：

<p align="center">
  <img src="./assets/stack-and-workflow.svg" width="100%" alt="Zero-Conflict Stack and Daily Workflow" />
</p>

<table>
  <tr>
    <th width="50%" align="left">🧩 必装核心（全场景收益最高）</th>
    <th width="50%" align="left">🎛️ 按需选装（不盲目堆砌）</th>
  </tr>
  <tr>
    <td valign="top">
      <p><strong>1. Context7</strong>（Marketplace 插件）<br /><sub>实时拉取最新框架文档与 API 示例，解决模型知识滞后。</sub></p>
      <p><strong>2. Chrome DevTools</strong>（Marketplace 插件）<br /><sub>直连浏览器查 DOM、控制台与性能，前端开发闭环神器。</sub></p>
      <p><strong>3. <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill">ui-ux-pro-max-skill</a></strong>（全局 Skill）<br /><sub>配色、字体、动效与设计系统知识库，告别界面“模板感”。</sub></p>
      <p><strong>4. <a href="https://github.com/WhiteBr1ck/agy-powertools">Agy Powertools</a></strong>（桌面增强）<br /><sub>简体中文、用量看板、上下文与 TPS 监控、会话分支、多账号切换。</sub></p>
    </td>
    <td valign="top">
      <p><strong>5. <a href="https://github.com/anthropics/skills">Anthropic Document Skills</a></strong><br /><sub>需要生成或精修 <code>docx / pdf / pptx / xlsx</code> 时再装。</sub></p>
      <p><strong>6. <a href="https://github.com/obra/superpowers">obra/superpowers</a>（仅取子集）</strong><br /><sub>只单挑 <code>systematic-debugging</code>、<code>verification-before-completion</code>。</sub></p>
      <p><strong>7. <a href="https://github.com/INK-Q/agy-fast">INK-Q/agy-fast</a></strong>（需 Node 20+）<br /><sub>大仓库高频改代码时用于合并检索与编辑，节省轮次与额度。</sub></p>
      <p><strong>8. <a href="https://github.com/edison-land/paragravity">ParaGravity</a></strong>（仅 macOS）<br /><sub>需要多账号<strong>同时开多个窗口并排跑</strong>时再用。</sub></p>
    </td>
  </tr>
</table>

---

## ⚡ 5 分钟零冲突安装

### Step 1 · Marketplace 插件（图形界面直接添加）

在 Antigravity 内打开 **Plugins / Marketplace**（或使用 `/plugin`），直接搜索并安装：
- **`Context7`**
- **`Chrome DevTools`**

### Step 2 · 全局 Skills（按需加载，不占平时上下文）

> [!IMPORTANT]
> `anthropics/skills` 仓库根目录无统一 MIT 协议，其中 `docx / pdf / pptx / xlsx` 各自附带独立 `LICENSE.txt` 条款，拉取前请阅读对应目录说明。

<details>
<summary><strong>macOS / Linux 一键安装命令（~/.gemini/config/skills/）</strong></summary>

```bash
mkdir -p ~/.gemini/config/skills /tmp/agy-skills-setup && cd /tmp/agy-skills-setup

# 1. 前端审美知识库
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
cp -R ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max ~/.gemini/config/skills/

# 2. Anthropic Document Skills（按需删减不需要的格式）
git clone --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git anthropic-skills
cd anthropic-skills && git sparse-checkout set skills/docx skills/pdf skills/pptx skills/xlsx
cp -R skills/docx skills/pdf skills/pptx skills/xlsx ~/.gemini/config/skills/

rm -rf /tmp/agy-skills-setup
```

</details>

<details>
<summary><strong>Windows PowerShell 一键安装命令（%USERPROFILE%\.gemini\config\skills\）</strong></summary>

```powershell
$skillsDir = "$HOME\.gemini\config\skills"
$tmpDir = "$env:TEMP\agy-skills-setup"
New-Item -ItemType Directory -Force -Path $skillsDir, $tmpDir | Out-Null
Set-Location $tmpDir

# 1. 前端审美知识库
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
Copy-Item -Recurse -Force "ui-ux-pro-max-skill\.claude\skills\ui-ux-pro-max" "$skillsDir\ui-ux-pro-max"

# 2. Anthropic Document Skills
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

### Step 3 · 安装 Agy Powertools（Win / macOS / Linux 通用）

将下面这段官方引导语直接发给 Antigravity 即可自动安装（不改动原版客户端安装包）：

```text
请帮我安装 Agy Powertools：https://github.com/WhiteBr1ck/agy-powertools 。先阅读 README 和 docs/INSTALL_AGENT.md，使用项目提供的统一安装器，优先使用已有 Node.js 或 Antigravity 自带运行环境。保留其他插件、账户设置和聊天记录，不要强制退出当前客户端。安装后核对版本并告诉我结果；需要重启时最后提醒我。
```

<details>
<summary><strong>手动命令行安装 / 卸载与 macOS ParaGravity 安装命令</strong></summary>

**Agy Powertools（解压 [Release ZIP](https://github.com/WhiteBr1ck/agy-powertools/releases) 后执行）**
- Windows：`powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`（卸载：`.\uninstall.ps1`）
- macOS / Linux：`sh ./install.sh`（卸载：`sh ~/.gemini/config/plugins/agy-powertools/uninstall.sh`）

**ParaGravity（仅 macOS 并排多开需要）**
```bash
curl -fsSL https://raw.githubusercontent.com/edison-land/paragravity/main/install.sh | bash
source ~/.zshrc
pgrav create acc2 && pgrav launch acc2   # 或 pgrav web 打开控制台
```

</details>

---

## 🎯 `/` 斜杠命令实战指南

在输入框键入 `/` 即可打开命令面板。**不要死记命令表，按“想清楚 → 动手做 → 查信息 → 省上下文 → 变资产”来选就够了：**

### 1. 动手前先对齐（Planning）

| 命令 | 适用端 | 一句话定位 | 什么时候用 |
| :--- | :--- | :--- | :--- |
| **`/grill-me`** `[task]` | App · CLI · IDE | 逐个反向提问对齐需求 | 只有模糊想法、怕理解偏差返工时 |
| **`/plan`** `[task]` | App · CLI · IDE | 先读代码再出可审阅方案 | 中大型改动前，确认步骤再写代码 |

> [!TIP]
> **最强起手式**：输入 **`/plan /grill-me <你的任务>`**，先让 Agent 一次一个问题把边界问清，再直接落成可审阅的实施计划。

### 2. 委派执行与多代理协作（Delegation）

| 命令 | 适用端 | 一句话定位 | 典型场景 |
| :--- | :--- | :--- | :--- |
| **`/goal`** `<objective>` | App · CLI · IDE | 不中途停顿直到验证达成 | 批量修单测、大重构、挂机跑通目标 |
| **`/boost`** `<task>` | App · CLI · IDE *(付费)* | 多代理深度推理 | 疑难 Bug、竞态条件、复杂算法 |
| **`/swarm`** `<task>` | App · CLI | 具名分工 + 校验者消息板 | 多模块协同，可用 `/swarm board` 看板 |
| **`/teamwork`** `<task>` | App · CLI · IDE *(付费)* | 长周期多代理团队 | 跨多天大型工程、系统迁移与调研 |
| **`/run-workflow`** | App · CLI | Python 编排并发流水线 | 对大量独立文件/模块按阶段批量处理 |
| **`/browser`** `<task>` | App · CLI · IDE | 浏览器子代理实机操作 | 页面验收、点表单、截图与控制台排错 |
| **`/schedule`** `<when> <task>` | App · CLI · IDE | 当前会话延时或 Cron 唤醒 | 如定时拉代码汇总 PR（会话内生效） |
| **`/automation`** | App | 独立后台定时任务 | 在 Automations 面板长期托管日常任务 |

### 3. 提问、上下文与经验沉淀（Context & Mastery）

| 命令 | 适用端 | 核心技巧 |
| :--- | :--- | :--- |
| **`/btw`** `<query>` | App · CLI · IDE | **神级旁支提问**：在只读分支回答小问题，**不打断主线，也不污染主对话历史** |
| **`/compact`** `[message]` | App · CLI | **带指令压缩上下文**：如 `/compact 保留接口 Schema 结论，继续写集成测试` |
| **`/learn`** `[instruction]` | App · CLI · IDE | **越用越聪明**：每次纠正完 Agent 习惯，跑一次 `/learn` 沉淀为 Rule 或 Skill |
| **`/generative_ui`** | App | 在对话或侧栏渲染交互式图表、架构图与演示组件 |
| **`/agy-customizations`** | App · CLI · IDE | 加载官方定制规范，帮你写 Rules、Skills、Plugins、Hooks 与 MCP |
| **`/antigravity-guide`** | App · CLI | 直接检索 Antigravity 官方文档解答用法与配置 |
| **`/diff`** · **`/context`** · **`/usage`** | CLI | 快速查看代码变更、上下文占用与模型配额（别名 `/quota`） |
| **`/resume`** · **`/fork`** · **`/rewind`** | CLI | 恢复历史会话、分叉探索新思路、回滚到上一条消息 |

<details>
<summary><strong>高频效率习惯：<code>@</code> 上下文引用 + 权限调优 + 两套连招</strong></summary>

1. **`@` 精准引用 + 直接拖图**：输入 `@` 选中具体文件、目录、历史会话或终端；UI 报错与设计稿直接截图拖进输入框。
2. **减少审批打断**：在 Settings 开启 `Terminal Sandbox`，策略设为 `Auto` / `proceed-in-sandbox`，常用无害命令加入 `Command Allowlist`，打开 `Notifications`。
3. **两套常用连招**：
   - **新功能闭环**：`/grill-me` → `/plan` → `Skills + Context7` 编码 → `/browser` 实机验收 → `/learn` 沉淀规范
   - **长任务排查**：`/boost` 或 `/goal` 推进 → 中途问细节用 `/btw` → 上下文变重时用 `/compact`

</details>

---

## 🚧 避坑与常见排错

<table>
  <tr>
    <th width="42%" align="left">🚫 不建议装 / 不要混用</th>
    <th width="58%" align="left">💡 原因与推荐替代</th>
  </tr>
  <tr>
    <td>全套 <a href="https://github.com/obra/superpowers">obra/superpowers</a></td>
    <td><code>using-superpowers</code>、<code>brainstorming</code> 等强制规则会和原生 <code>/grill-me</code>、<code>/plan</code> 冲突；<strong>只单挑不重叠的调试/校验 Skill 即可</strong>。</td>
  </tr>
  <tr>
    <td>同时装 <code>Agy Powertools</code> 与 <a href="https://github.com/RMvdesi/obsidian-prism">Obsidian Prism</a></td>
    <td>两者都通过 CDP 修改桌面端输入框与侧栏 UI，叠装会相互打架；<strong>重效率看板选 Powertools，重光学颜值选 Prism，二选一</strong>。</td>
  </tr>
  <tr>
    <td>修改 <code>app.asar</code> 的汉化补丁（如 <a href="https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization">Chinese-Localization</a>）</td>
    <td>会破坏 macOS 应用签名且每次客户端更新失效；<strong>直接用 Agy Powertools 内置简体中文最稳</strong>。</td>
  </tr>
  <tr>
    <td><a href="https://github.com/nextcortex/antigravity-monitor">antigravity-monitor</a> / <a href="https://github.com/yuhuan-dev/antigravity-usage-monitor">usage-monitor</a></td>
    <td>Token、配额、TPS 与缓存监控已被 <code>Agy Powertools</code> 覆盖，无需重复叠装。</td>
  </tr>
  <tr>
    <td>未用 Stitch 时装 <a href="https://github.com/google-labs-code/stitch-skills">stitch-skills</a></td>
    <td>强依赖 Stitch MCP 服务；纯本地前端开发用 <code>ui-ux-pro-max</code> + <code>Chrome DevTools</code> 足够。</td>
  </tr>
  <tr>
    <td>用 iCloud 同步跨系统配置</td>
    <td>iCloud 在 Linux 上支持不佳；Win / Linux / macOS 三端同步建议用 <strong>Git 私有仓库</strong> 或全平台云笔记。</td>
  </tr>
</table>

> [!NOTE]
> **macOS 上重开 Antigravity 后偶尔没看到 `Agy Powertools`？**  
> 无需敲命令：插件内置 **120 秒防循环冷却保护**，2 分钟内连续手动重开不会再次自动带 `--remote-debugging-port=0` 重启。直接点右侧栏 **插件 → Powertools →「立即重启启用」** 即可一键恢复；日常切号建议直接在左侧 **Powertools → 多账号** 里点选。

---

## 📚 引用仓库与致谢

感谢以下官方工具与开源项目作者（均附上游仓库链接及协议说明）：

| 项目 / 文档 | 上游地址 | 协议 | 说明 |
| :--- | :--- | :--- | :--- |
| **Antigravity 官方文档** | [antigravity.google/docs](https://antigravity.google/docs) | — | 官方功能、CLI 与 Slash Commands 参考 |
| **ui-ux-pro-max-skill** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `MIT` | 前端 UI/UX 设计智能知识库 |
| **Anthropic Skills** | [anthropics/skills](https://github.com/anthropics/skills) | 见各目录 `LICENSE.txt` | `docx` / `pdf` / `pptx` / `xlsx` 文档处理技能 |
| **Agy Powertools** | [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | `MIT` | Antigravity 2.0 原生增强插件 |
| **ParaGravity** | [edison-land/paragravity](https://github.com/edison-land/paragravity) | `MIT` | macOS 多账号并行隔离启动器 |
| **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | `MIT` | 工程化工作流 Skill 集合（推荐取互补子集） |
| **agy-fast** | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | `MIT` | 本地低延迟批量操作 MCP 加速插件 |
| **Stitch Skills** | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `Apache-2.0` | Google Stitch 设计转代码工作流 |
| **Obsidian Prism** | [RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism) | `GPL-3.0` | Antigravity 光学主题与 UI 动效美化套件 |
| **Chinese Localization** | [antigravity-cn-community/Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) | `MIT` | 客户端 `app.asar` 社区汉化补丁 |
| **Antigravity Monitor** | [nextcortex/antigravity-monitor](https://github.com/nextcortex/antigravity-monitor) | `MIT` | 本地配额与用量监控插件 |
| **Antigravity Usage Monitor** | [yuhuan-dev/antigravity-usage-monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor) | `GPL-3.0` | 实时用量、TPS 与上下文监控插件 |

---

<div align="center">
  <sub>如果这份踩坑与配置手册帮到了你，欢迎点个 Star ⭐ · 本文档采用 <a href="./LICENSE">MIT License</a> 开源分享</sub>
</div>
