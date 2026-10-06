# Context and cost threshold

**TL;DR:** Context means every token the request carried. The widget warns at **150k** (warn) and **300k** (bad). This is a cost heuristic (H), **not** the point where Claude Code auto-compacts.

## Context size

```
ctx = inp + cr + c5 + c1
```

This counts all input tokens: fresh, cached and newly cached. It is the "Nk context" number in the menu.

Example: 2,000 + 140,000 + 0 + 8,000 = **150,000** → shown as "150k context".

## Cost threshold (H)

| Level | Rule | Default |
|---|---|---|
| ok | `ctx <= ctx_big_tokens` | ≤ 150k |
| warn | `ctx > ctx_big_tokens` | > 150k |
| bad | `ctx > 2 × ctx_big_tokens` | > 300k |

To change it, edit `ctx_big_tokens` in `config.json`. One number applies to all models.

### Why 150k and not 200k?

Some setups have a **hard 200k context window**: Opus 4.6, Bedrock/Foundry, or `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`. With the warning at 200k, those sessions would auto-compact before the warning could ever fire. At 150k, you get a warning first.

## The real auto-compact point (D)

| Context window | Auto-compact fires near |
|---|---|
| Standard 200k | ~200k |
| Native 1M | ~967k |

**Prices don't jump at either point.** Compaction is about window space. The cost threshold is about money: every request re-reads the whole context, so a big context costs more on every turn.

---
Next: [Cache TTL →](Cache-TTL)
