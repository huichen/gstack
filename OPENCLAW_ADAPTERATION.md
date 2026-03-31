# gstack 适配 OpenClaw 分析报告

## 概述

gstack 最初为 Claude Code 设计，在 OpenClaw 上运行需要以下关键修改。

---

## 🔴 高优先级（必须修改）

### 1. 路径硬编码问题

**问题：** 所有技能中硬编码了 `~/.openclaw/skills/gstack/` 路径

**影响文件：**
- 所有技能的 SKILL.md preamble 部分
- `bin/gstack-*` 脚本

**需要修改：**
```bash
# 当前 (Claude Code)
~/.openclaw/skills/gstack/bin/gstack-config

# 改为 (OpenClaw)
~/.openclaw/skills/gstack/bin/gstack-config
```

**建议方案：** 使用环境变量 `GSTACK_SKILLS_DIR` 或自动检测

---

### 2. 工具名称映射

**问题：** Claude Code 和 OpenClaw 使用不同的工具名称

| Claude Code | OpenClaw | 状态 |
|-------------|----------|------|
| `Bash` | `exec` | ⚠️ 需要映射 |
| `Read` | `read` | ⚠️ 需要映射 |
| `Write` | `write` | ⚠️ 需要映射 |
| `Edit` | `edit` | ⚠️ 需要映射 |
| `Glob` | `exec` (ls/find) | ⚠️ 需要映射 |
| `Grep` | `exec` (grep) | ⚠️ 需要映射 |
| `AskUserQuestion` | `feishu_ask_user_question` | ⚠️ 需要映射 |
| `WebSearch` | `web_search` | ✅ 类似 |

**影响：** `allowed-tools` 声明需要调整或添加兼容层

---

### 3. AskUserQuestion 工具差异

**Claude Code:**
```
AskUserQuestion: 内置工具，直接在对话中显示选项
```

**OpenClaw:**
```
feishu_ask_user_question: 通过飞书卡片交互
- 返回立即发送卡片
- 用户答案作为新消息到达
- 不能轮询，只能等待响应
```

**需要修改：**
- 技能中所有 `AskUserQuestion` 调用需要适配为 `feishu_ask_user_question`
- 参数格式不同：
  - Claude Code: 简单选项列表
  - OpenClaw: 需要 `questions` 数组，每个问题有 `header`, `options`, `multiSelect`

---

### 4. Hooks 系统

**问题：** investigate 等技能使用 Claude Code 特有的 hooks 系统

```yaml
hooks:
  PreToolUse:
    - matcher: "Edit"
      hooks:
        - type: command
          command: "bash ${CLAUDE_SKILL_DIR}/../freeze/bin/check-freeze.sh"
```

**OpenClaw 状态：** 不支持此 hooks 语法

**解决方案：**
- 方案 A: 在技能 preamble 中手动检查 freeze 状态
- 方案 B: 修改 OpenClaw 支持类似 hooks
- 方案 C: 移除 hooks，依赖 skill 内部检查

---

### 5. 环境变量

**问题：** 使用 Claude Code 特有环境变量

```bash
CLAUDE_SKILL_DIR  # OpenClaw 中不存在
```

**需要修改：** 改为使用 `GSTACK_SKILLS_DIR` 或自动检测

---

## 🟡 中优先级（强烈建议修改）

### 6. 配置文件名称

**当前：** `CLAUDE.md`
**建议：** 支持 `OPENCLAW.md` 或保持 `CLAUDE.md` 兼容

**影响：**
- 项目配置检测
- 技能路由规则
- 测试命令配置

---

### 7. 技能发现机制

**Claude Code:**
- 通过 symlink 到 `~/.claude/skills/`
- 自动发现所有子目录

**OpenClaw:**
- 当前也使用 symlink 到 `~/.openclaw/skills/`
- ✅ 机制类似，应该工作

**注意：** 需要确认 OpenClaw 的技能前缀处理（`gstack-` vs 无前缀）

---

### 8. Browse 二进制路径

**当前设置：**
```bash
$B = ~/.openclaw/skills/gstack/browse/dist/browse
```

**需要修改：**
```bash
# 方案 1: 修改 setup 脚本检测 OpenClaw
# 方案 2: 使用环境变量 GSTACK_BROWSE_BIN
# 方案 3: 在 PATH 中添加别名
```

---

### 9. 遥测和分析

**当前路径：**
```bash
~/.gstack/analytics/skill-usage.jsonl
~/.gstack/projects/$SLUG/learnings.jsonl
```

**状态：** ✅ 这些是用户级数据目录，不需要修改
**注意：** 确保 OpenClaw 不干扰这些路径

---

## 🟢 低优先级（可选优化）

### 10. 技能前缀

**当前：** 支持 `gstack-` 前缀（如 `/gstack-qa`）
**OpenClaw:** 需要确认命名空间策略

---

### 11. 响应格式

**问题：** gstack 假设输出直接显示在终端
**OpenClaw:** 通过飞书消息发送，需要考虑：
- 消息长度限制
- Markdown 渲染差异
- 代码块格式

---

### 12. 图片显示

**当前流程：**
```bash
$B screenshot /tmp/x.png
# 然后使用 Read 工具读取图片
```

**OpenClaw:** 需要确认图片如何自动附加到消息

---

## 📋 修改清单

### 立即修改（阻塞性）

1. [ ] 修改所有 SKILL.md 中的 `~/.claude/skills/` → `~/.openclaw/skills/`
2. [ ] 修改 `bin/gstack-*` 脚本中的路径
3. [ ] 添加 `allowed-tools` 映射层（Bash→exec 等）
4. [ ] 适配 `AskUserQuestion` → `feishu_ask_user_question`
5. [ ] 移除或重构 hooks 系统依赖

### 短期修改（重要）

6. [ ] 支持 `OPENCLAW.md` 作为配置文件
7. [ ] 添加环境变量检测（`GSTACK_SKILLS_DIR`）
8. [ ] 修改 setup 脚本支持 OpenClaw 安装
9. [ ] 测试 browse 二进制在 OpenClaw 中的运行

### 长期优化（可选）

10. [ ] 优化飞书消息格式
11. [ ] 图片自动附加集成
12. [ ] 技能前缀策略统一

---

## 🔧 建议的适配层

创建一个 `openclaw-compat.sh` 脚本：

```bash
#!/usr/bin/env bash
# gstack OpenClaw 兼容层

# 自动检测技能目录
if [ -d ~/.openclaw/skills/gstack ]; then
  export GSTACK_SKILLS_DIR=~/.openclaw/skills/gstack
elif [ -d ~/.claude/skills/gstack ]; then
  export GSTACK_SKILLS_DIR=~/.claude/skills/gstack
fi

# 工具名称映射（用于技能内部调用）
alias claude_read="read"
alias claude_write="write"
alias claude_edit="edit"
alias claude_exec="exec"

# AskUserQuestion 包装器
claude_ask_user_question() {
  # 转换为 feishu_ask_user_question 格式
  # ...
}
```

---

## 📊 影响评估

| 技能类别 | 影响程度 | 备注 |
|----------|----------|------|
| browse | 🟡 中 | 二进制路径、工具映射 |
| qa | 🔴 高 | AskUserQuestion、hooks |
| investigate | 🔴 高 | hooks 系统 |
| ship | 🟡 中 | 工具映射 |
| review | 🟡 中 | 工具映射 |
| office-hours | 🔴 高 | AskUserQuestion 密集 |
| plan-* | 🔴 高 | AskUserQuestion 密集 |
| autoplan | 🔴 高 | 复杂决策流 |

---

## 🚀 推荐实施顺序

1. **Phase 1:** 路径和环境变量适配（1-2 天）
2. **Phase 2:** 工具名称映射层（1 天）
3. **Phase 3:** AskUserQuestion 适配（2-3 天）
4. **Phase 4:** Hooks 系统重构（1-2 天）
5. **Phase 5:** 全面测试和优化（2-3 天）

**总计：** 约 1-2 周完成完整适配

---

## 📝 结论

gstack 在 OpenClaw 上运行的**核心障碍**：
1. 路径硬编码
2. 工具名称差异
3. AskUserQuestion 工具差异
4. Hooks 系统不兼容

这些都是**可解决的技术问题**，不需要重构 gstack 的核心逻辑。建议先创建一个小的适配层，然后逐步迁移各个技能。
