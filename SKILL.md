---
name: peek-context-map
description: >
  PEEK-inspired context map system for Hermes Agent. Maintains a compact,
  evolving "orientation cache" about recurring projects in Memory — distilling
  cross-session knowledge, structured sectioning with stable IDs, and priority-based
  eviction. Load this skill when starting work on a recurring project (codebase,
  novel, research, etc.) that spans multiple sessions.
metadata:
  source: "PEEK: Context Map as an Orientation Cache for Long-Context LLM Agents (MIT CSAIL, arXiv:2605.19932, May 2026)"
---

# PEEK Context Map for Hermes Agent

## Theory (Brief)

PEEK paper (MIT CSAIL 2026, arXiv:2605.19932) argues that existing agent
memory systems preserve either:
- **Trajectory** (chat history / session search) — noisy, low density
- **Raw material** (RAG / vector DB / files) — passive, no curation
- **Task strategies** (prompt learning / skills) — not context knowledge

**Missing quadrant**: *active external-context state* — a compact, evolving
artifact that captures what the agent has learned *about the recurring context
itself* (its structure, entities, schemas, what's been explored, what matters).

PEEK's insight: put a tiny "context map" in the system prompt (already resident,
never compacted away), and update it programmatically after each query via three
modules:
1. **Distiller** — extract transferable knowledge from execution
2. **Cartographer** — translate into structured updates
3. **Evictor** — enforce fixed token budget by priority

## Mapping to Hermes

| PEEK Concept | Hermes Equivalent |
|---|---|
| Context Map (prompt-resident) | `memory` entries — always injected into every turn |
| Distiller | Explicit distillation step after complex sessions |
| Cartographer | Structured Memory sections with stable IDs |
| Evictor | Priority-based memory pruning |
| External Context | A recurring project (codebase, doc set, domain) |
| Query/Q&A | A session's work on that project |

## Workflow

### 1. Initialize a Context Map for a Project

When starting a recurring project, create a structured context map in Memory:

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

Call `memory(action='add', target='memory', content='...')` with the above.

### 2. Distill (After Each Session)

After a session involving the project, run the Distiller step:

```
After completing work on [Project], distill 2-5 compact facts about
the project context itself (not about the user, not task progress):
• New entity discovered + its relevance
• Structural insight about the context
• Pattern that saved time or caused errors
• Something that should be remembered next session
```

Call `memory(action='add', ...)` for each. Prefix with the project name
for easy identification, e.g. `[MAP:mydocs] PDF parsing uses PyMuPDF, 5x faster than pdfminer`.

### 3. Cartographer (Maintain Structure)

Periodically (every 3-5 sessions, or when the context map feels messy):

1. Read all Memory entries matching the project prefix
2. Reorganize into structured sections with stable IDs:
   ```
   [MAP:myproject.structure] Project structure
   [MAP:myproject.entities.EntityName] Entity description
   [MAP:myproject.patterns.PatternName] Pattern notes
   ```
3. Remove duplicate or superseded entries
4. Keep total under ~800 tokens per project

Use `memory(action='replace', old_text='[MAP:...', ...)` to patch entries.

### 4. Evictor (Token Budget Management)

When Memory is approaching its capacity (~2000 chars / 4000 chars total):

```
Eviction priority (keep → remove):
1. 🔥 Structure & entity maps (low token, high value)
2. ⚡ Historical patterns (medium value)
3. 🔄 Exploration log entries (lowest — can be rediscovered)
```

Call `memory(action='remove', old_text='[MAP:project.entry]', ...)`
for low-value entries.

**Heuristic**: if an entry hasn't been referenced or relevant in 5+ sessions,
downgrade its priority and consider evicting.

## Trigger Conditions

Load this skill (`skill_view(name='peek-context-map')`) when:

1. Starting a multi-session project (codebase, novel, research, etc.)
2. After a complex session and before ending — distil context updates
3. When Memory feels crowded — run eviction pass
4. When starting work on an existing project after a gap — read context map

## Practical Example

After a codebase refactoring session:

```
memory(action='add', target='memory',
  content='[MAP:payment] Pattern: Webhook retry uses exponential backoff
  (3 attempts). Idempotency key = transaction_id + event_type hash.')

memory(action='add', target='memory',
  content='[MAP:payment] Entity: IdempotencyMiddleware in src/middleware/
  caches responses by idempotency_key for 24h.')
```

After 10 such entries, evict the oldest/lowest-signal ones:

```
memory(action='remove', old_text='[MAP:payment] ...old entry...')
```

## Quality Gates

- [ ] Context map stays under ~800 tokens per project
- [ ] Each entry is a self-contained fact (readable without surrounding context)
- [ ] Entries are about the **context itself**, not task progress or to-dos
- [ ] Project prefix used consistently (`[MAP:projectname]`)
- [ ] Eviction run at least once every 10 sessions per project

## Known Limitations vs PEEK Paper

| Aspect | PEEK Paper | This Implementation |
|---|---|---|
| Distiller | Separate LLM call per query | Manual step at session end |
| Cartographer | Automated structured edits | Manual reorganize periodically |
| Evictor | Learned priority scoring | Heuristic priority tiers |
| Token budget | Fixed, enforced in prompt | Memory capacity (soft limit) |
| Prompt placement | Always in system prompt | Memory injected every turn |

This is a **human-in-the-loop adaptation** — the agent proposes updates,
the user can accept/reject/modify. Over time, as Hermes gains more autonomous
memory management capabilities, these mappings can be tightened.
