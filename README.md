# PEEK Context Map — Hermes Agent Skill

> **PEEK-inspired context map for recurring project memory in Hermes Agent.**
>
> Based on: *"PEEK: Context Map as an Orientation Cache for Long-Context LLM Agents"*
> — Zhuohan Gu, Qizheng Zhang, Omar Khattab, Samuel Madden (MIT CSAIL, arXiv:2605.19932, May 2026)

---

> **中文**：基于 MIT 2026年 PEEK 论文的上下文地图技能，为 Hermes Agent 提供跨 session 的
> 项目知识缓存。让 agent 在反复访问同一个项目时，能记住关于上下文本身的"导航知识"。

---

## What This Does

When you work on a **recurring project** across multiple Hermes sessions (codebase maintenance, novel writing, data analysis, research tracking), your agent needs more than isolated facts — it needs **orientation knowledge** about the project context itself:

- What does this project contain? How is it organized?
- What entities, patterns, and schemas matter?
- What has been explored? What are known pitfalls?

This skill adapts the PEEK paper's **context map** concept to Hermes' built-in tools (`memory`, `skill_manage`), giving your agent a compact, evolving "orientation cache" that persists across sessions.

> **中文**：当你在多个 Hermes session 中反复处理同一个项目时（代码库维护、小说写作、数据分析、研究跟踪），你的 agent 需要的不仅是零散的事实——它需要关于**项目上下文本身**的导航知识：项目里有什么、怎么组织的、哪些实体和模式重要、什么地方已经探索过、踩过什么坑。这个技能将 PEEK 论文的 Context Map 概念映射到 Hermes 的内置工具（memory, skill_manage），让你的 agent 拥有一个跨 session 持续进化的小型"方向缓存"。

---

## How It Works

The skill maps PEEK's three core modules to Hermes:

| PEEK Module | What It Does | Hermes Implementation |
|---|---|---|
| **Distiller** | Extract reusable knowledge from execution trajectories | After each session, distill 2–5 compact facts about the project context |
| **Cartographer** | Translate knowledge into structured updates | Maintain Memory entries with `[MAP:project]` prefix and stable section IDs |
| **Evictor** | Enforce token budget by priority | Prune low-value entries when Memory approaches capacity |

> **中文**：
> - **Distiller（蒸馏器）**：从执行轨迹中提取可复用的知识 → 每次 session 结束后，蒸馏 2-5 条关于项目上下文的精炼事实
> - **Cartographer（制图师）**：将知识转化为结构化更新 → 用 `[MAP:project]` 前缀和稳定 ID 维护 Memory 条目
> - **Evictor（驱逐器）**：按优先级控制 token 预算 → 当 Memory 容量不足时，淘汰低价值条目

### The Context Map

A structured artifact stored in Hermes Memory that lives in the agent's prompt across sessions:

```markdown
# Context Map: [Project Name] v1

## Structure
- What this context contains, how it's organized
- Key files/directories/sources

## Entities
- Core concepts, APIs, data schemas, constants
- Links between entities

## Exploration Log
- What's been inspected, what hasn't
- Areas with known problems

## Historical Patterns
- Reusable query strategies that worked
- Common pitfalls discovered
```

> **中文**：一个存储在 Hermes Memory 中的结构化产物，始终存在于 agent 的 prompt 中。
> 包含四个结构化区块：项目结构、核心实体、探索日志、历史模式。

---

## Installation

```bash
# Clone or download to your Hermes skills directory
mkdir -p ~/.hermes/skills/productivity/peek-context-map/
cp SKILL.md ~/.hermes/skills/productivity/peek-context-map/
```

Hermes auto-discovers skills in `~/.hermes/skills/` — no restart needed.

To use, ask your agent to load the skill:

```
Load the peek-context-map skill
```

> **中文**：将 SKILL.md 复制到 `~/.hermes/skills/productivity/peek-context-map/` 即可。
> Hermes 会自动发现技能，无需重启。使用前让 agent 加载该技能：`Load the peek-context-map skill`

---

## Usage Workflow

### 1. Initialize for a New Project

Tell your agent:

```
Create a context map for my [project] in Memory with structured
sections: Structure, Entities, Exploration Log, Historical Patterns.
```

The agent calls `memory(action='add', ...)` to persist it.

> **中文**：让 agent 在 Memory 中为你的项目创建一个包含 Structure、Entities、Exploration Log、Historical Patterns 四个区块的 Context Map。

### 2. Distill After Each Session

After completing work on your project, tell the agent:

```
After this session on [project], distill 2-5 facts about the project
context into Memory as [MAP:project] entries.
```

> **中文**：每次 session 结束后，让 agent 提取 2-5 条关于项目上下文本身的事实（不是任务进度），用 `[MAP:项目名]` 前缀存入 Memory。

### 3. Reorganize Periodically

Every 5–10 sessions, tell the agent:

```
Run the Cartographer step: reorganize all [MAP:project] Memory entries
into clean sections, merge duplicates, remove superseded entries.
Keep total under ~800 tokens.
```

> **中文**：每 5-10 个 session 运行一次 Cartographer 步骤：整理所有 `[MAP:项目名]` 前缀的条目，合并重复、淘汰过期、保持总 token 在 800 以下。

### 4. Evict When Full

```
Memory is getting full. Run the Evictor step:
Keep: Structure & entity maps (highest value, low token cost)
Keep: Historical patterns (medium value)
Remove: Exploration log entries (lowest — easily rediscovered)
```

> **中文**：当 Memory 接近上限时，运行 Evictor：保留结构/实体映射（高价值、低 token）和历史模式（中等价值），移除探索日志（最低价值、可重新发现）。

---

## Example — Codebase Maintenance

After two weeks of refactoring a Python web service:

**Initial context map:**

```markdown
# Context Map: Payment Service v1

## Structure
- Flask app in `src/`, tests in `tests/`
- Three main modules: `api/`, `core/`, `db/`

## Entities
- `PaymentGateway` class: handles Stripe + PayPal
- `Transaction` model: status flow pending→processing→completed→failed
- `WebhookRouter`: routes external webhooks by event type

## Exploration Log
- [ ] Understand the retry logic in `core/retry.py`
- [ ] Check test coverage on edge cases

## Historical Patterns
- (empty)
```

**After a session fixing webhook retries — distill:**

```python
memory(action='add', target='memory',
  content='[MAP:payment] Pattern: Webhook retries use exponential backoff with 3 attempts. Idempotency key is transaction_id + event_type hash.')
memory(action='add', target='memory',
  content='[MAP:payment] Entity: IdempotencyMiddleware discovered in src/middleware/. Caches responses by idempotency_key for 24h.')
```

> **中文**：以重构 Python Web 服务为例：
> 1. 创建初始 Context Map，记录项目结构（Flask app，3 个主要模块）、核心实体（PaymentGateway、Transaction、WebhookRouter）
> 2. 修复 webhook 重试逻辑后，蒸馏两条知识到 Memory——重试策略信息 + 新发现的中间件

---

## Comparison with Other Skills

| Skill | Purpose | Key Difference |
|---|---|---|
| `self-improvement` | Log errors, corrections, feature requests | Reactive — logs what went wrong |
| `peek-context-map` (this) | Maintain orientation knowledge about recurring projects | Proactive — builds a structured knowledge map of the context itself |

> **中文**：与 self-improvement 技能对比——后者是被动的错误/修正日志，这个技能是主动构建项目上下文的结构化知识地图。

---

## Related Work

- **PEEK paper**: [arXiv:2605.19932](https://arxiv.org/abs/2605.19932) — Zhuohan Gu et al., MIT CSAIL, May 2026
- **PEEK code**: [github.com/zhuohangu/peek](https://github.com/zhuohangu/peek)
- **Hermes Agent**: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **License**: MIT (this skill) — PEEK paper is CC BY 4.0
