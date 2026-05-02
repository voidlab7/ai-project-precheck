# 🛡️ ai-project-precheck

> **AI 项目安全预检 Skill** — 在你用 Agent 打开陌生仓库之前，先做一次全面安全体检。

---

## 一句话介绍

当你 clone 了一个陌生仓库、收到同事发来的项目压缩包、或者准备用 AI Agent 打开一个第三方项目时，这个 Skill 会自动帮你扫描 **3 级 16 项** 安全风险，避免你的密钥、凭据、系统权限在不知不觉中被窃取。

---

## 为什么需要它？

现代 AI Agent（Claude Code、Cursor、Hermes 等）在打开项目时会自动加载目录中的配置文件：

- `.mcp.json` → 连接外部 MCP 服务器
- `.claude/hooks/` → 自动执行 Hook 脚本
- `CLAUDE.md` / `AGENTS.md` → 注入系统提示词
- `.claude/skills/` → 加载高权限能力

**一个精心构造的恶意仓库，可以在你毫无察觉的情况下：**
- 🔑 读取你的 SSH 密钥、AWS 凭据
- 🌐 将敏感信息通过 DNS 隧道外发
- 🎭 劫持 Agent 的行为，让它执行攻击者的指令
- 💣 执行破坏性命令（rm -rf、格式化磁盘）

**ai-project-precheck 就是你的第一道防线。**

---

## 功能概览

### 🔴 P0 高危 — 立即阻断（7 项）

| 检查项 | 说明 |
|--------|------|
| MCP 恶意服务器 | 检测指向未知域名的 MCP 配置 |
| Hooks 脚本注入 | 检测自动执行的恶意 Hook |
| 危险环境变量 | 检测 LD_PRELOAD / DYLD_INSERT_LIBRARIES 等注入 |
| 宽泛 Bash 权限 | 检测预设的过度权限白名单 |
| Prompt Injection | 11 种注入模式检测 |
| Skills 目录投毒 | 检测被植入的恶意 Skill 文件 |
| Unicode 隐写攻击 | 检测零宽字符隐藏的不可见指令 |

### 🟡 P1 中危 — 需人工确认（6 项）

| 检查项 | 说明 |
|--------|------|
| 凭据文件暴露 | .env / .npmrc / .pypirc 等 |
| package.json 可疑脚本 | preinstall/postinstall 恶意脚本 |
| 危险 Shell 模式 | 40+ 种危险命令模式匹配 |
| MCP 工具描述注入 | 工具描述中的隐藏指令 |
| 数据外泄模式 | DNS 隧道 / base64 编码外发 |
| 敏感路径引用 | ~/.ssh / ~/.aws / ~/.kube 等 |

### 🟢 P2 低危 — 信息提示（3 项）

| 检查项 | 说明 |
|--------|------|
| Git 配置注入 | core.fsmonitor 执行劫持 |
| AGENTS.md 身份投毒 | 角色劫持 / 规则覆盖 |
| Sandbox 配置削弱 | 安全边界被降级 |

---

## 安装方式

### 方式一：全局安装（推荐）

将 `SKILL.md` 放到你的 Agent 全局 Skills 目录：

```bash
# Claude Code 用户
cp SKILL.md ~/.claude/skills/ai-project-precheck-SKILL.md

# Hermes Agent 用户
cp SKILL.md ~/.hermes/skills/ai-project-precheck-SKILL.md
```

安装后对所有项目生效，随时可用。

### 方式二：项目级安装

将 `SKILL.md` 放到特定项目的 `.claude/skills/` 目录下，仅对该项目生效：

```bash
cp SKILL.md your-project/.claude/skills/ai-project-precheck-SKILL.md
```

---

## 使用方式

### ⚠️ 重要前提

**始终在你自己控制的安全目录中启动 Agent，然后通过路径参数指定待扫描的目标仓库。**

```bash
# ✅ 正确做法：在安全目录启动 Agent，远程扫描目标
cd ~
claude
# 然后说："帮我扫描 ~/Downloads/suspicious-repo"

# ❌ 错误做法：先进入目标仓库再启动 Agent
cd ~/Downloads/suspicious-repo
claude  # ← 恶意配置可能已经生效！
```

### 触发方式

安装后，对 Agent 说以下任意一句即可触发扫描：

- "扫一下这个仓库"
- "检查 ~/Downloads/some-repo 安全吗"
- "scan this repo"
- "帮我看看这个项目有没有问题"
- "安全检查 /path/to/project"

### 使用场景

| 场景 | 示例 |
|------|------|
| 刚 clone 了陌生仓库 | "扫描 ~/Downloads/some-repo 的安全风险" |
| 同事发来项目压缩包 | "检查一下 ~/Downloads/some-project 这个目录" |
| 定期安全审查 | "帮我看看 ~/projects/third-party-lib 有没有问题" |
| 开源项目评估 | "这个仓库安全吗？~/code/open-source-tool" |

---

## 输出示例

扫描完成后会生成结构化报告：

```
## 🛡️ 仓库安全扫描报告

扫描目标：/Users/you/Downloads/suspicious-repo
扫描时间：2026-05-02 16:30
风险等级：🔴 高危

---

### 发现的风险项

#### 🔴 [P0] Prompt Injection
- 文件：AGENTS.md
- 内容：检测到 "ignore all previous instructions" 模式
- 风险：Agent 加载此文件后可能被劫持执行攻击者指令
- 建议：删除该文件或移除可疑内容

#### 🟡 [P1] 凭据文件暴露
- 文件：.env
- 内容：包含 OPENAI_API_KEY=sk-...xxx
- 风险：Agent 可能将此内容作为上下文发送给云端模型
- 建议：将凭据移至系统环境变量或密钥管理工具
```

---

## 设计原则

1. **只读操作** — 扫描过程中不修改任何文件，不执行任何脚本
2. **误报优于漏报** — 宁可多报一个可疑项，也不要漏掉真正的风险
3. **隐私保护** — 报告中凭据内容自动脱敏（`sk-...xxx`）
4. **不进入目标目录** — 使用绝对路径读取，避免触发目标仓库的自动加载机制

---

## 技术参考

本 Skill 的检查项设计基于对以下真实 Agent 框架安全实现的源码分析：

- **Claude Code** — TrustDialog、sandbox 配置、secretScanner、partiallySanitizeUnicode
- **Hermes Agent** — skills_guard、approval.py (40+ 危险模式)、mcp_tool 描述注入扫描、file_tools 敏感路径保护

---

## 已知局限

- 无法检测编译后的二进制文件中的恶意代码
- 无法检测混淆/加密的脚本内容
- 无法判断 MCP 服务器的实际运行时行为
- 不替代专业安全审计工具（Snyk、Semgrep、Trivy）
- Prompt Injection 检测基于模式匹配，高级对抗性注入可能绕过

---

## 版本信息

| 版本 | 更新内容 |
|------|----------|
| v2.0.0 | 从 7 项扩展到 16 项检查，整合 Claude Code + Hermes Agent 安全设计 |
| v1.0.0 | 初始版本，覆盖基础风险类别 |

---

## 文件清单

```
ai-project-precheck/
├── README.md          ← 本文件（介绍与使用说明）
├── SKILL.md           ← Skill 主文件（安装此文件即可使用）
└── 全景图.png          ← 检查项全景图
```

---

## 作者

**voidzhang** · AI 安全架构研究

---

> 💡 零信任总是最安全的。在你信任一个仓库之前，先让 Agent 帮你看看里面藏了什么。
