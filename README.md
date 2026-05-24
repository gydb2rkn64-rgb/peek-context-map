# PEEK Context Map — Hermes Agent Skill

> **PEEK-inspired context map for recurring project memory in Hermes Agent.**
>
> Based on: *"PEEK: Context Map as an Orientation Cache for Long-Context LLM Agents"*
> — Zhuohan Gu, Qizheng Zhang, Omar Khattab, Samuel Madden (MIT CSAIL, arXiv:2605.19932, May 2026)

## What This Does

When you work on a **recurring project** across multiple Hermes sessions (codebase maintenance, novel writing, data analysis, research tracking), your agent needs more than isolated facts — it needs **orientation knowledge** about the project context itself:

- What does this project contain? How is it organized?
- What entities, patterns, and schemas matter?
- What has been explored? What are known pitfalls?

This skill adapts the PEEK paper's **context map** concept to Hermes' built-in tools (`memory`, `skill_manage`), giving your agent a compact, evolving "orientation cache" that persists across sessions.

## How It Works

The skill maps PEEK's three core modules to Hermes:

| PEEK Module | What It Does | Hermes Implementation |
|---|---|---|
| **Distiller** | Extract reusable knowledge from execution trajectories | After each session, distill 2–5 compact facts about the project context |
| **Cartographer** | Translate knowledge into structured updates | Maintain Memory entries with `[MAP:project]` prefix and stable section IDs |
| **Evictor** | Enforce token budget by priority | Prune low-value entries when Memory approaches capacity |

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

## Usage Workflow

### 1. Initialize for a New Project

Tell your agent:

```
Create a context map for my [project] in Memory with structured
sections: Structure, Entities, Exploration Log, Historical Patterns.
```

The agent calls `memory(action='add', ...)` to persist it.

### 2. Distill After Each Session

After completing work on your project, tell the agent:

```
After this session on [project], distill 2-5 facts about the project
context into Memory as [MAP:project] entries.
```

### 3. Reorganize Periodically

Every 5–10 sessions, tell the agent:

```
Run the Cartographer step: reorganize all [MAP:project] Memory entries
into clean sections, merge duplicates, remove superseded entries.
Keep total under ~800 tokens.
```

### 4. Evict When Full

```
Memory is getting full. Run the Evictor step:
Keep: Structure & entity maps (highest value, low token cost)
Keep: Historical patterns (medium value)
Remove: Exploration log entries (lowest — easily rediscovered)
```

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

## Comparison with Other Skills

| Skill | Purpose | Key Difference |
|---|---|---|
| `self-improvement` | Log errors, corrections, feature requests | Reactive — logs what went wrong |
| `peek-context-map` (this) | Maintain orientation knowledge about recurring projects | Proactive — builds a structured knowledge map of the context itself |

## Related Work

- **PEEK paper**: [arXiv:2605.19932](https://arxiv.org/abs/2605.19932) — Zhuohan Gu et al., MIT CSAIL, May 2026
- **PEEK code**: [github.com/zhuohangu/peek](https://github.com/zhuohangu/peek)
- **Hermes Agent**: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **License**: MIT (this skill) — PEEK paper is CC BY 4.0
