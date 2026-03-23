# learn-claude-code 学习笔记

> 从零构建类 Claude Code 的 AI 编程 Agent
> 仓库：https://github.com/shareAI-lab/learn-claude-code
> Stars：27.5K+ | 许可证：MIT | 语言：Python + Next.js Web

---

## 一、核心理念（最重要）

### Agent 是模型，不是框架

这个仓库的第一课不是代码，而是认知：

> **Agent = 模型本身（经过训练的神经网络）**
> **Harness = 包裹模型的代码（工具、知识、上下文、权限）**

```
Agent = Claude / GPT / Gemini（训练出来的智能）
Harness = Tools + Knowledge + Context + Permissions（代码构建的环境）
```

### 什么是 Harness 工程师

你不编写智能，你构建智能栖居的世界：

| 职责 | 说明 |
|------|------|
| **实现工具** | 给 agent "双手"：文件读写、Shell、浏览器、API |
| **策划知识** | 给 agent "专长"：文档、规范、风格指南 |
| **管理上下文** | 给 agent "记忆"：压缩、隔离、持久化 |
| **控制权限** | 给 agent "边界"：沙箱、审批、信任边界 |

### Agent Pattern（最小循环）

所有 AI Agent 都是这个模式：

```
User --> messages[] --> LLM --> response
                              |
                    stop_reason == "tool_use"?
                   /                        \
                 yes                         no
                  |                           |
            execute tools                  return text
            append results
            loop back -----------------> messages[]
```

**这个循环永远不变。12 个课程都在这个循环之上叠加 Harness 机制。**

---

## 二、12 个递进式课程详解

### 学习路径总览

```
第一阶段：循环                     第二阶段：规划与知识
==================                 ==============================
s01  Agent 循环              [1]   s03  TodoWrite               [5]
     while + stop_reason              TodoManager + nag 提醒
     |                                |
     +-> s02  Tool Use          [4]   s04  子智能体             [5]
              dispatch map              独立 messages[] 隔离
                                       |
                                  s05  Skills               [5]
                                       SKILL.md 按需注入
                                       |
                                  s06  Context Compact      [5]
                                       三层上下文压缩

第三阶段：持久化                   第四阶段：团队
==================                 =====================
s07  任务系统               [8]   s09  智能体团队           [9]
     JSON 持久化 + 依赖图            队友 + JSONL 邮箱
     |                                |
s08  后台任务               [6]   s10  团队协议             [12]
     守护线程 + 通知队列               关机 + 计划审批 FSM
                                      |
                                 s11  自治智能体           [14]
                                      空闲轮询 + 自动认领
                                 |
                                 s12  Worktree 隔离        [16]
                                      任务 + 目录按 ID 绑定

[N] = 工具数量
```

---

### s01：Agent 循环（50 行代码的完整 Agent）

**格言：One loop & Bash is all you need**

**核心代码**（整个 Agent 的精华）：

```python
def agent_loop(messages):
    while True:
        response = client.messages.create(
            model=MODEL, system=SYSTEM,
            messages=messages, tools=TOOLS,
        )
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":
            return  # 模型说"我做完了"，退出循环

        # 模型调了工具，执行并返回结果
        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = TOOL_HANDLERS[block.name](**block.input)
                results.append({"type": "tool_result",
                               "tool_use_id": block.id, "content": output})
        messages.append({"role": "user", "content": results})
```

**关键理解**：
- `stop_reason == "tool_use"` = 模型还想继续做事
- `stop_reason != "tool_use"` = 模型认为任务完成了
- 循环把工具结果喂回模型，模型自己决定下一步

**安全措施**：`run_bash()` 过滤危险命令（`rm -rf /`, `sudo`, `shutdown`）

---

### s02：Tool Use（加工具不改循环）

**格言：加一个工具，只加一个 handler**

**关键设计 — Dispatch Map**：

```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"], kw["new_text"]),
}
```

**核心理解**：`agent_loop` 完全不变！只是 TOOLS 数组多了一个工具，HANDLERS 字典多了一个映射。这就是扩展性。

**路径安全**：`safe_path()` 确保所有文件操作都在工作目录内，防止路径逃逸。

---

### s03：TodoWrite（先规划再动手）

**格言：没有计划的 agent 走哪算哪**

**问题**：10 步重构，做到第 3 步就开始即兴发挥，后面的步骤被挤出上下文。

**解决方案**：

```python
class TodoManager:
    def update(self, items):
        # 同一时间只能有一个 in_progress（强制聚焦）
        # 返回渲染后的待办列表
```

**Nag 机制**：如果模型连续 3 轮不更新 todo，自动注入提醒：

```python
if rounds_since_todo >= 3:
    last["content"].insert(0, {"type": "text",
        "text": "<reminder>Update your todos.</reminder>"})
```

**类比 OpenClaw**：OpenClaw 的 HEARTBEAT.md 就是类似机制 — 定期提醒 agent 检查任务。

---

### s04：子智能体（上下文隔离）

**格言：大任务拆小，每个小任务干净的上下文**

**核心思想**：

```
Parent agent                     Subagent
+------------------+             +------------------+
| messages=[...]   |             | messages=[]      |  <-- 全新上下文
| 上下文很干净     |  传递任务   |                  |
|                  | ---------> | 独立执行         |
| 只收到摘要结果   | <--------- | return last text |
+------------------+             +------------------+
```

**关键代码**：

```python
def run_subagent(prompt):
    sub_messages = [{"role": "user", "content": prompt}]  # 全新上下文
    for _ in range(30):  # 安全限制
        response = client.messages.create(model=MODEL, system=SUBAGENT_SYSTEM,
                                          messages=sub_messages, tools=CHILD_TOOLS, ...)
        if response.stop_reason != "tool_use":
            break
        # 执行工具...
    # 只返回最终文本摘要，子 agent 上下文被丢弃
    return "".join(b.text for b in response.content if hasattr(b, "text"))
```

**设计要点**：
- 子 agent 不继承父 agent 的对话历史（干净上下文）
- 子 agent 不能递归派生子 agent（防止无限嵌套）
- 父 agent 只收到摘要，不收到完整工具结果（节省上下文）

**类比 OpenClaw**：`sessions_spawn` 就是这个模式 — 主 agent 派生子 agent，子 agent 独立执行。

---

### s05：Skills（按需加载知识）

**格言：用到什么知识，临时加载什么知识**

**两层注入**：

```
Layer 1（便宜）：system prompt 里只有 skill 名称 + 一句话描述（~100 tokens/skill）
Layer 2（按需）：模型调用 load_skill 时，完整 skill 内容通过 tool_result 注入
```

**为什么不直接放 system prompt？**
- 10 个 skill × 1000 tokens = 10000 tokens 的固定开销
- 按需加载 = 用到才花 token，不用不花钱

**Skill 格式**（和 OpenClaw 完全一致！）：

```markdown
---
name: pdf
description: Process PDF files
tags: utility
---

Full PDF processing instructions...
Step 1: ...
Step 2: ...
```

**类比 OpenClaw**：OpenClaw 的 SKILL.md 就是这个模式 — description 放在 `<available_skills>` 列表里，需要时 read SKILL.md 获取完整内容。

---

### s06：Context Compact（上下文压缩）

**格言：上下文总会满，要有办法腾地方**

**三层压缩策略**：

```
每轮对话：
  工具结果 → Layer 1: micro_compact（静默，每轮执行）
                    ↓
  token > 50000? → Layer 2: auto_compact（自动保存 + LLM 摘要）
                    ↓
  模型主动调用 → Layer 3: compact 工具（手动触发）
```

**Layer 1 — micro_compact**：
- 保留最近 3 个 tool_result，旧的替换为 `[Previous: used bash]`
- 静默执行，模型无感知

**Layer 2 — auto_compact**：
- 保存完整对话到 `.transcripts/` 目录（JSONL 格式）
- 让 LLM 生成摘要：做了什么、当前状态、关键决策
- 用摘要替换全部 messages

**Layer 3 — compact 工具**：
- 模型主动调用 `compact` 工具触发压缩
- 和 Layer 2 相同逻辑，但由模型自主决定

**类比 OpenClaw**：OpenClaw 的 compact turn 和 context compaction 就是 Layer 2/3。

---

### s07：任务系统（持久化目标）

**格言：大目标要拆成小任务，排好序，记在磁盘上**

**为什么需要任务系统？**
- TodoWrite（s03）在内存里，上下文压缩后丢失
- 任务需要跨会话持久化（退出重开还在）
- 多 agent 需要共享任务状态

**设计**：每个任务一个 JSON 文件，支持依赖图

```
.tasks/
  task_1.json  {"id":1, "status":"completed", "blockedBy":[]}
  task_2.json  {"id":2, "status":"in_progress", "blockedBy":[1]}
  task_3.json  {"id":3, "status":"pending", "blockedBy":[2]}
```

**依赖解析**：
- 任务 1 完成后，自动从任务 2 的 `blockedBy` 中移除
- 只有没有 `blockedBy` 的任务才能开始

**工具**：`task_create`, `task_update`, `task_list`, `task_get`

**类比 OpenClaw**：MEMORY.md + memory/ 目录 + todo 文件就是持久化任务系统。

---

### s08：后台任务（异步执行）

**格言：慢操作丢后台，agent 继续想下一步**

```
主线程：agent ----[启动A]----[启动B]----[做其他事]----
                         |              |
后台线程：              [A运行]       [B运行]（并行）
                         |              |
                         +-- 通知队列 --> [结果注入下一次 LLM 调用]
```

**实现**：
- `BackgroundManager`：Python `threading.Thread` 执行 subprocess
- 通知队列：后台任务完成后，结果入队
- 每次调用 LLM 前，`drain_notifications()` 取出所有已完成结果注入

**类比 OpenClaw**：`exec` 工具的 `background` 参数 + `process` 工具管理后台任务。

---

### s09：智能体团队（持久化队友 + 异步邮箱）

**格言：任务太大一个人干不完，要能分给队友**

**子 agent vs 队友的区别**：

| 特性 | 子 agent (s04) | 队友 (s09) |
|------|---------------|------------|
| 生命周期 | 一次性，执行完销毁 | 持久化，可以反复使用 |
| 上下文 | 全新，执行完丢弃 | 保持，跨任务延续 |
| 通信 | 父→子（单向） | 双向（JSONL 邮箱） |
| 状态 | 无 | config.json 持久化 |

**邮箱系统**：
```
.team/inbox/
  alice.jsonl    ← 给 alice 的消息
  bob.jsonl      ← 给 bob 的消息
  lead.jsonl     ← 给 lead 的消息
```

**5 种消息类型**：
1. `message` — 普通消息
2. `broadcast` — 广播给所有人
3. `shutdown_request` — 请求关闭（s10）
4. `shutdown_response` — 批准/拒绝关闭
5. `plan_approval_response` — 批准/拒绝计划

**类比 OpenClaw**：`sessions_send` + `subagents` 就是跨 agent 通信。OpenClaw 的多 agent（main + coder）架构和这个思路一致。

---

### s10：团队协议（统一沟通规矩）

**格言：队友之间要有统一的沟通规矩**

**关机协议**（FSM 状态机）：
```
shutdown_request → shutdown_response (approve/reject) → shutdown/continue
```

**计划审批协议**：
```
leader 提议计划 → broadcast 给队友 → 队友 approve/reject → 多数通过则执行
```

**类比 OpenClaw**：OpenClaw 的 `/approve` 机制和这个审批流程类似。

---

### s11：自治智能体（自组织）

**格言：队友自己看看板，有活就认领**

**空闲轮询机制**：

```
队友生命周期：
  spawn → WORK → IDLE → (检查) → WORK 或 SHUTDOWN

IDLE 阶段（每 5 秒检查一次，最多 60 秒）：
  1. 检查收件箱 → 有消息？→ 回到 WORK
  2. 扫描任务看板 → 有未认领任务？→ 自动认领 → 回到 WORK
  3. 超时 60 秒 → 自动关机
```

**身份重注入**：
- 上下文压缩后，agent 可能忘了自己是谁
- 如果 messages 长度 <= 3，说明发生了压缩
- 在开头插入身份块：`<identity>You are 'coder', role: backend</identity>`

**类比 OpenClaw**：HEARTBEAT 机制就是这个模式 — 定期唤醒 agent 检查有没有事做。

---

### s12：Worktree 任务隔离（并行不碰撞）

**格言：各干各的目录，互不干扰**

**两个平面**：
```
控制平面 (.tasks/)              执行平面 (.worktrees/)
+------------------+             +------------------------+
| task_1.json      |             | auth-refactor/         |
|   status: in_progress  <---->  branch: wt/auth-refactor |
|   worktree: "auth-refactor"    task_id: 1              |
+------------------+             +------------------------+
| task_2.json      |             | ui-login/              |
|   status: pending    <---->    branch: wt/ui-login      |
|   worktree: "ui-login"        task_id: 2              |
+------------------+             +------------------------+
```

**核心操作**：
1. `create_worktree("auth-refactor", task_id=1)` → 创建目录 + 绑定任务
2. 在 worktree 中执行命令（cwd 指向隔离目录）
3. `remove(name, complete_task=True)` → 删除目录 + 完成任务

**事件流**：`.worktrees/events.jsonl` 记录所有生命周期事件，崩溃后可恢复。

---

## 三、源码结构与统计

```
learn-claude-code/
├── agents/                     # Python 参考实现
│   ├── s01_agent_loop.py      # 107 行 — 最小循环
│   ├── s02_tool_use.py        # 149 行 — 工具分发
│   ├── s03_todo_write.py      # 210 行 — 待办管理
│   ├── s04_subagent.py        # 184 行 — 子智能体
│   ├── s05_skill_loading.py   # 226 行 — 按需技能加载
│   ├── s06_context_compact.py # 248 行 — 上下文压缩
│   ├── s07_task_system.py     # 248 行 — 持久化任务
│   ├── s08_background_tasks.py# 234 行 — 后台任务
│   ├── s09_agent_teams.py     # 406 行 — 团队邮箱
│   ├── s10_team_protocols.py  # 487 行 — 团队协议
│   ├── s11_autonomous_agents.py# 579 行 — 自治智能体
│   ├── s12_worktree_task_isolation.py # 781 行 — Worktree 隔离
│   └── s_full.py              # 736 行 — 全部机制合一
├── docs/zh/                    # 中文文档（12 篇）
├── web/                        # Next.js 交互式学习平台
└── skills/                     # s05 的 Skill 文件示例
```

**总代码量：4598 行 Python**

---

## 四、与 OpenClaw 的对照

| learn-claude-code 概念 | OpenClaw 对应 |
|----------------------|-------------|
| s01 agent_loop | Gateway 的核心消息循环 |
| s02 dispatch map | 工具注册 + 执行 |
| s03 TodoManager + nag | HEARTBEAT.md 任务提醒 |
| s04 subagent | sessions_spawn 子 agent |
| s05 Skills (SKILL.md) | skills/*/SKILL.md |
| s06 context compact | compact turn 机制 |
| s07 task system | memory/ + MEMORY.md |
| s08 background tasks | exec background + process |
| s09 agent teams | sessions_send + subagents |
| s10 team protocols | /approve 审批机制 |
| s11 autonomous + heartbeat | HEARTBEAT + CRON |
| s12 worktree isolation | sessions (独立工作空间) |

---

## 五、核心架构总结

```
Claude Code / OpenClaw = 一个 agent loop
                       + 工具 (bash, read, write, edit, browser...)
                       + 按需 skill 加载
                       + 上下文压缩
                       + 子 agent 派生
                       + 带依赖图的任务系统
                       + 异步邮箱的团队协调
                       + worktree 隔离的并行执行
                       + 权限治理
```

**这就是全部架构。没有魔法，没有黑盒。**

---

## 六、关键启示

### 1. 模型决定 80% 的能力
- 换更好的模型 >> 加更多工具
- Harness 工程是锦上添花，模型才是根本

### 2. 简单胜复杂
- 整个 Claude Code 的核心就是一个 while 循环
- 12 个课程都是在这个循环上叠加一个机制
- 不要试图"编"智能，要"搭"环境

### 3. 持久化 > 内存
- 内存中的状态（对话、todo）会在压缩时丢失
- 磁盘上的状态（JSON 文件、JSONL 日志）可以恢复
- 会话是易失的，磁盘是持久的

### 4. 隔离是安全的基石
- 子 agent 独立上下文（s04）
- 每个任务独立目录（s12）
- 路径安全防止逃逸（s02）

### 5. 自治是最终形态
- 从手动指派（s09）到自动认领（s11）
- agent 自己找活干，不需要人类逐一分配
- 心跳 + 看板 = 最小自治系统

---

## 七、如何运行

```bash
git clone https://github.com/shareAI-lab/learn-claude-code
cd learn-claude-code
pip install -r requirements.txt
cp .env.example .env    # 填入 ANTHROPIC_API_KEY

# 从最简单的开始
python agents/s01_agent_loop.py

# 逐步进阶
python agents/s04_subagent.py      # 子智能体
python agents/s07_task_system.py   # 任务系统
python agents/s12_worktree_task_isolation.py  # 完整版

# 全部机制合一
python agents/s_full.py

# 交互式 Web 平台
cd web && npm install && npm run dev  # http://localhost:3000
```

---

## 八、姊妹项目

| 项目 | 说明 |
|------|------|
| **claw0** | 常驻 Agent Harness（心跳 + 定时任务 + IM + 记忆 + Soul） |
| **Kode Agent CLI** | 生产级编程 Agent CLI（支持 Windows + 多模型） |
| **Kode Agent SDK** | 嵌入式 Agent SDK（无 per-user 进程开销） |

---

**总结：Bash is all you need. 模型就是 Agent，代码是 Harness。造好 Harness，Agent 会完成剩下的。**
