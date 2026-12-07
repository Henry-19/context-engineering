---
name: context-engineering
description: >-
  Designs high-signal LLM context windows via lazy slicing, cache-friendly prompt
  prefix ordering, scoped rules files, and lean MCP tool schemas. Use when reducing
  context bloat, improving prompt cache hit rates, or structuring agent instructions.
license: MIT
---

# Context Engineering

## Overview
Maximizes model reasoning accuracy per token by putting the right facts in context at the right time while preserving prompt-cache prefixes.

## When to Use
- **Use when:** Structuring `GEMINI.md`/`AGENTS.md`, debugging degraded reasoning in long sessions, or optimizing prompt cache hit rates and MCP payloads.
- **NOT for:** Runtime cost routing across Flash vs Pro models alone (pair with `llm-token-optimizer`).

## Core Process
1. **Cache-Aware Prefix Ordering:** Keep static system rules and tool schemas at the top of the prompt; place volatile session state and user queries at the end so prefix caches stay warm (see `references/eval-cases.md`).
2. **Progressive Disclosure & Lazy Slicing:** Load index/metadata first (~100 tokens), read targeted line ranges (`<=150` lines) via `rg` before `read_file`, and store heavy specs in `references/`.
3. **Prune Context Rot:** Compact or hand off via `.agent/state.md` before context saturates; never dump raw 10KB+ logs inline.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Put every repo doc into `GEMINI.md` so the agent knows everything." | Bloated always-on rules burn tokens on every turn and dilute instruction adherence. |
| "Read the entire 1,200-line file instead of searching first." | Full-file reads fill context with noise; grep the symbol first, then slice. |

## Red Flags

- Changing static system instructions mid-session (busting prompt cache).
- Dumping raw multi-kilobyte command/MCP outputs without filtering.

## Verification

- [ ] Rules stay concise, static prefix precedes dynamic state, and `references/eval-cases.md` checks pass.
