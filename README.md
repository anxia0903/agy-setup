# Antigravity 跨平台配置与效率提升参考手册

> 适用环境：macOS / Windows / Linux（Antigravity Desktop / IDE / `agy` CLI）  
> 目标：零冲突安装高价值增强组件，在不同系统的新终端上快速复现完整环境。

---

## 一、推荐安装的零冲突组合

| 类别 | 名称 | 核心价值 | 安装前提 / 平台说明 |
| :--- | :--- | :--- | :--- |
| **Marketplace 插件** | **Context7** | 实时查询最新版本框架与库官方文档，减少 API 编造 | 全平台通用，在插件市场搜索 `context7` 添加 |
| **Marketplace 插件** | **Chrome DevTools** | 前端自动化调试、DOM / Console / 性能分析 | 全平台通用，在插件市场搜索 `chrome-devtools-plugin` 添加 |
| **全局 Skill** | **ui-ux-pro-max** | 前端 UI/UX 审美、配色、字体、动效与设计系统规范 | macOS/Linux 放 `~/.gemini/config/skills/`；Windows 放 `%USERPROFILE%\.gemini\config\skills\` |
| **全局 Skill** | **Anthropic Document Skills** | 生成与编辑 `.docx` / `.pdf` / `.pptx` / `.xlsx` | 按需放到全局 `skills/` 目录 |
| **桌面端增强** | **Agy Powertools** | 中文界面、用量/费用看板、上下文与 TPS 监控、会话分支、消息编辑、多账号切换、免 TUN 代理 | 支持 Windows / macOS / Linux / WSL2 |
| **工程规范 Skill** *(可选)* | **obra/superpowers（仅挑互补项）** | 只挑 `systematic-debugging`、`verification-before-completion`、`test-driven-development` | **不要装全套**，只复制互补子目录 |
| **底层提速 MCP** *(可选)* | **INK-Q/agy-fast** | 合并搜索与多文件编辑、会话快照，减少轮次与额度消耗 | 需 Node.js >= 20，大项目重度开发再装 |
| **多开启动器** *(可选)* | **ParaGravity (`pgrav`)** | 通过 `--user-data-dir` 并排多开多个独立账号窗口 | **仅支持 macOS**；Windows/Linux 直接用 Powertools 自带多账号切换 |

---

## 二、新终端安装命令（按系统区分）

### 1. 安装全局 Skills（`ui-ux-pro-max` + `docx / pdf / pptx / xlsx`）

**macOS / Linux：**
```bash
mkdir -p ~/.gemini/config/skills /tmp/agy-skills-setup && cd /tmp/agy-skills-setup

# 1) 前端审美知识库 ui-ux-pro-max
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
cp -R ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max ~/.gemini/config/skills/

# 2) Anthropic Document Skills（按需可删掉不需要的格式）
git clone --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git anthropic-skills
cd anthropic-skills && git sparse-checkout set skills/docx skills/pdf skills/pptx skills/xlsx
cp -R skills/docx skills/pdf skills/pptx skills/xlsx ~/.gemini/config/skills/

rm -rf /tmp/agy-skills-setup
```

**Windows (PowerShell)：**
```powershell
$skillsDir = "$HOME\.gemini\config\skills"
$tmpDir = "$env:TEMP\agy-skills-setup"
New-Item -ItemType Directory -Force -Path $skillsDir, $tmpDir | Out-Null
Set-Location $tmpDir

# 1) 前端审美知识库 ui-ux-pro-max
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
Copy-Item -Recurse -Force "ui-ux-pro-max-skill\.claude\skills\ui-ux-pro-max" "$skillsDir\ui-ux-pro-max"

# 2) Anthropic Document Skills
git clone --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git anthropic-skills
Set-Location anthropic-skills
git sparse-checkout set skills/docx skills/pdf skills/pptx skills/xlsx
foreach ($s in @("docx", "pdf", "pptx", "xlsx")) {
  Copy-Item -Recurse -Force "skills\$s" "$skillsDir\$s"
}

Set-Location $HOME
Remove-Item -Recurse -Force $tmpDir
```

### 2. 安装 Agy Powertools（Windows / macOS / Linux 通用）

在新终端打开 Antigravity 后，直接把下面这段发给 Agent 自动安装（官方支持全平台自动识别）：

```text
请帮我安装 Agy Powertools：https://github.com/WhiteBr1ck/agy-powertools 。先阅读 README 和 docs/INSTALL_AGENT.md，使用项目提供的统一安装器，优先使用已有 Node.js 或 Antigravity 自带运行环境。保留其他插件、账户设置和聊天记录，不要强制退出当前客户端。安装后核对版本并告诉我结果；需要重启时最后提醒我。
```

- **手动命令安装 / 卸载（从 Release ZIP 解压目录执行）**：
  - **Windows (PowerShell)**：安装 `powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1` ｜ 卸载 `.\uninstall.ps1`
  - **macOS / Linux / WSL2**：安装 `sh ./install.sh` ｜ 卸载 `sh ./uninstall.sh`

### 3. *(仅 macOS 可选)* 安装 ParaGravity 多开工具

```bash
curl -fsSL https://raw.githubusercontent.com/edison-land/paragravity/main/install.sh | bash
source ~/.zshrc

# 创建并启动第二个独立账号窗口：
pgrav create acc2 && pgrav launch acc2
# 或打开网页控制台：
pgrav web
```

---

## 三、常见避坑与冲突说明

1. **不要装全套 `obra/superpowers`**  
   它的 `using-superpowers`、`brainstorming`、`writing-plans` 会与 Antigravity 原生 `/plan`、`/grill-me` 抢流程；如需工程纪律，只单独拿 `systematic-debugging` 等不重叠的 Skill。
2. **不要同时装 `Agy Powertools` 和 `Obsidian Prism`**  
   两者都是通过 CDP 注入修改桌面端 UI（输入框、上下文条、侧栏），同时安装会互相干扰，二选一即可。
3. **不要装修改 `app.asar` 的第三方汉化补丁（`Antigravity-Chinese-Localization`）**  
   修改主程序包会破坏 macOS 应用签名且每次更新失效；直接使用 `Agy Powertools` 设置内置的简体中文即可。
4. **不要重复装 `antigravity-monitor` / `antigravity-usage-monitor`**  
   Token、配额、TPS、缓存命中率监控已被 `Agy Powertools` 完整覆盖。
5. **不用 Google Stitch 时不必装 `stitch-skills`**  
   它强依赖 Stitch MCP 服务；本地前端开发有 `ui-ux-pro-max` + `Chrome DevTools` 已足够。
6. **不要一次性堆砌几十上百个合集 Skill**  
   精简保留高频刚需的 Skill，能避免误触发与上下文噪声。

---

## 四、Agy Powertools 使用与界面恢复技巧（免敲命令）

- **单窗口多账号切换**：在左侧栏 **Powertools → 多账号** 里直接点选账号切换，会自动带调试参数重启，无需 `ParaGravity`。
- **为什么换号重开后有时界面暂时没出来**：macOS 冷启动需要 `--remote-debugging-port=0`，若 2 分钟内连续重开多次触发了 120 秒防循环冷却保护，该次启动不会自动带参数重启。
- **界面一键恢复（不用敲命令）**：打开右侧栏 **插件（Plugins）→ Powertools** 面板，直接点击 **「立即重启启用」** 即可恢复；并确保面板内的 **「冷启动自动重启启用（macOS）」** 保持开启。

---

## 五、新机首次调优建议

1. **Settings 权限优化**：开启 `Terminal Sandbox`，执行策略设为 `proceed-in-sandbox`，常用安全命令（如 `git status`、`git diff`、单测命令）加入 `Command Allowlist`，并开启 `Notifications`。
2. **原生效率指令**：
   - `/grill-me`（先对齐需求）→ `/plan`（先出方案再动手）
   - `/boost`（复杂任务深度模式）、`/goal`（长耗时任务不中断）、`/teamwork`（多代理并行）
   - `/browser`（网页验收）、`/schedule`（定时任务）、`/compact`（长对话压缩）、`/learn`（沉淀个人经验）
3. **日常高频技巧**：用 `@` 精准引用文件/目录/历史会话；UI 报错或设计稿直接拖拽截图进输入框；项目级规范放到项目根目录 `.agents/` 下。
