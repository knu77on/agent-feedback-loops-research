# Research: Agent Feedback Loops & User Preference Learning

> Compiled: 2026-06-10
> Sources: GitHub repositories (numberly/reviewate, wenshao/codeagents, danielmiessler/Personal_AI_Infrastructure,
> nibzard/awesome-agentic-patterns, caliber-ai-org/ai-setup, willynikes2/knowledge-base-server, NousResearch/hermes-agent)

---

## 1. Overview of Approaches

### The Four-Pillar Closed Learning Loop

Every successful agent learning system implements these four pillars:

| Pillar | Description | Key Question |
|--------|-------------|-------------|
| **Experience Identification** | Detecting "worth learning" moments from natural interaction | What triggers learning? |
| **Storage** | Persisting learned knowledge durably | Where is it saved? |
| **Recall** | Finding relevant knowledge in future sessions | How is it retrieved? |
| **Improvement** | Autonomous patching of outdated/incorrect knowledge | Does the agent self-correct? |

### Current Landscape

| Approach | ID | Store | Recall | Improve | Open Source |
|----------|----|-------|--------|---------|-------------|
| **Hermes Agent** (NousResearch) | ✅ Dual nudge counters | ✅ SQLite FTS5 + files | ✅ FTS5 + LLM summary | ✅ skill_manage(patch) | ✅ Yes |
| **Reviewate** (numberly) | ✅ Implicit feedback (emoji, replies) | ✅ SQLite implicit_guidelines | ✅ Semantic key matching | ❌ Manual | ✅ Yes |
| **Caliber AI** (caliber-ai-org) | ✅ Tool call event analysis | ✅ CALIBER_LEARNINGS.md | ✅ Via CLAUDE.md | ❌ Manual | ✅ Yes |
| **Claude Code Auto-Memory** | ⚠️ Passive heuristic | ✅ ~/.claude/projects/*/memory/ | ⚠️ Current project only | ❌ Manual | ❌ No |
| **Codex CLI** | ✅ Session-end extraction | ✅ AGENTS.md (hierarchical) | ⚠️ Project-scoped | ⚠️ Dedup only | ⚠️ Partial |
| **Knowledge Base Server** | ✅ kb_capture_* tools | ✅ Three-tier KB | ✅ FTS5 + semantic | ⚠️ kb_promote | ✅ Yes |
| **Cursor** | ⚠️ Server-side memories | ❓ Unknown | ❓ Unknown | ❌ | ❌ No |
| **Aider** | ❌ None | ✅ .aider.chat.history.md | ⚠️ Repo-scoped | ❌ | ✅ Yes |

---

## 2. Hermes Agent — The Reference Implementation

**Repository**: https://github.com/NousResearch/hermes-agent

Hermes Agent is the only current implementation with a **fully closed learning loop** across all 4 pillars.

### 2.1 Experience Identification: Dual Counter Nudges

**Source**: `run_agent.py` (memory_nudge_interval=10, skill_nudge_interval=10)

- **Memory review**: Every 10 user turns, reviews conversation for user preferences, facts, profile details.
- **Skill review**: Every 10 tool calls, reviews conversation to decide if a new skill or patch is needed.
- **Independent counters**: Memory and skill counters increment and reset independently.
- **Post-response dispatch**: Reviews run AFTER the response is delivered, never competing with the user's task.
- **Sub-agent isolation**: Review sub-agents have `max_iterations=8`, `quiet_mode=True`, `nudge_interval=0`.

### 2.2 Storage: Local-First Dual Layer

```
~/.hermes/
├── memories/
│   ├── MEMORY.md        # Agent observations (facts, preferences)
│   └── USER.md          # User profile/persona
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md
│       ├── references/
│       ├── templates/
│       ├── scripts/
│       └── assets/
└── state.db             # SQLite + FTS5 full-text index
```

- **Frozen snapshot mode**: Session-start snapshot → prompt injection → immutability for cache. Mid-session writes update disk but NOT the running prompt — preserving prefix cache. Cache reads cost ~1/10th of writes.
- **SQLite FTS5**: All messages indexed for cross-session full-text search.

### 2.3 Recall: FTS5 Search + LLM Summarization

- FTS5 BM25 ranking finds relevant messages
- Groups by session, top 3 dedup
- ~100K char context window → Gemini Flash summary
- Returns compact summary, not raw transcript

### 2.4 Improvement: Autonomous Skill Patching

"When using a skill and finding it outdated, incomplete, or wrong, patch it immediately with skill_manage(action='patch') — don't wait to be asked."

- Autonomous detection of stale/incorrect skills
- `patch` supports precise find-and-replace
- Skills mutate over time based on real usage

### 2.5 Key Design Principles

1. **Frozen snapshot mode**: 90% input token savings in long sessions
2. **Post-response review**: Never competes with user tasks
3. **Conservative learning**: "Nothing to save" is a valid outcome
4. **Independent dual counters**: Prevent one learning path from starving the other
5. **Tool-aware guidance**: Memory/skill guidance injected only when tools are loaded

---

## 3. Reviewate — Implicit Feedback via LLM Semantic Canonicalization

**Repository**: https://github.com/numberly/reviewate

### 3.1 Core Concept

Learns user preferences from **implicit feedback signals** (emoji reactions, reply comments, resolved/dismissed reviews) without explicit configuration.

### 3.2 Feedback Sources

| Source | Signal Type | How It's Used |
|--------|-------------|---------------|
| Emoji reactions (thumbs down) | Negative | Contradicts/weakens a rule |
| Reply comments ("we use attrs, not pydantic") | Explicit correction | Creates or reinforces a rule |
| Resolved/dismissed reviews | Neutral/Positive | Reinforces default behavior |

### 3.3 LLM Semantic Canonicalization

Uses the **existing LLM** to canonicalize feedback into structured rules (no vector DB needed):

```python
class RuleCanonicalization(BaseModel):
    rule: str                    # "Use attrs instead of pydantic"
    semantic_key: str            # "validation:prefer:attrs:avoid:pydantic"
    category: Literal["library_preference", "pattern_preference",
                      "style_preference", "practice_preference"]
    action: Literal["prefer", "avoid", "require", "forbid"]
    target: str | None           # What to use/do
    avoid: str | None            # What not to use/do
    domain: str                  # "validation", "testing", "logging", etc.
```

### 3.4 Semantic Key Matching

- Deterministic string like `validation:prefer:attrs:avoid:pydantic`
- Same key = same rule; merged/reinforced, not duplicated
- Avoids fuzzy threshold problem of embedding similarity

### 3.5 Confidence Tracking

```python
def update_confidence(guideline, is_reinforcement):
    if is_reinforcement:
        guideline.signal_count += 1
        increment = 0.3 / (1 + 0.5 * guideline.signal_count)  # diminishing returns
        guideline.confidence = min(1.0, guideline.confidence + increment)
    else:
        guideline.contradiction_count += 1
        guideline.confidence = max(0.0, guideline.confidence - 0.2)
```

- Rules below 0.6 confidence not injected into prompts
- Decays over time if not reinforced

### 3.6 Cost Analysis

| Scale | MRs/Month | Events | Cost (Gemini Flash) |
|-------|-----------|--------|---------------------|
| Small | 250 | 62 | $0.01/mo |
| Medium | 1,000 | 250 | $0.04/mo |
| Large | 5,000 | 1,250 | $0.20/mo |
| Enterprise | 25,000 | 6,250 | $1.00/mo |

### 3.7 Why Not Embeddings?

| Factor | Embeddings | LLM Canonicalization |
|--------|------------|---------------------|
| Infrastructure | Vector DB required | None |
| Dependencies | Embedding model | Existing LLM |
| Accuracy | Similarity-based | Intent-based |
| Matching | Fuzzy threshold | Deterministic |
| Open source | Heavy | Lightweight |
| Cost | Similar | ~$0.01/month |

---

## 4. Caliber AI — Learning from Tool Call Events

**Repository**: https://github.com/caliber-ai-org/ai-setup

### 4.1 Core Concept

Analyzes **raw tool call event sequences** to extract reusable operational lessons.

### 4.2 Observation Types

| Type | Priority | Example |
|------|----------|---------|
| `[correction]` | Highest | "User said 'use pnpm not npm'" |
| `[gotcha]` | High | "tsup swallows type errors — run tsc --noEmit first" |
| `[fix]` | High | "npm install fails with ERESOLVE — use --legacy-peer-deps" |
| `[pattern]` | Medium | "Always use npm run test, not jest directly" |
| `[env]` | Medium | "DATABASE_URL must be set from .env.test" |
| `[convention]` | Medium | "API calls to /v2/users require X-Api-Version header" |

### 4.3 Extraction Criteria

Litmus test: "Would a different developer, working on a DIFFERENT task in this same repo next week, benefit from knowing this?"

**Excludes**: One-time debugging, session-specific paths, general best practices.
**Filters for**: Failure→Recovery sequences, environment gotchas, user corrections.

---

## 5. Knowledge Base Server — Three-Tier Intelligence Pipeline

**Repository**: https://github.com/willynikes2/knowledge-base-server

### 5.1 Three-Tier Memory

| Tier | Contents | Decay |
|------|----------|-------|
| **Hot** | Active decisions, recent findings | 7-14 days |
| **Warm** | Proven patterns, validated lessons | Slow |
| **Cold** | Raw archives, terminal logs | Never deleted |

### 5.2 Intelligence Pipeline

```
Capture → Classify → Synthesize → Promote → Retrieve → Apply → [Loop]
```

### 5.3 The Compounding Curve

- Sessions 1-10: Foundation — agent makes mistakes, you correct it
- Sessions 10-50: Pattern recognition — fixes prevent re-occurrence
- Sessions 50-100: Deep context — agent knows your patterns, preferences
- Sessions 100+: One-shot quality — accumulated context covers most scenarios

---

## 6. Team-Shared Agent Configuration Patterns

**Repository**: https://github.com/nibzard/awesome-agentic-patterns

### 6.1 Configuration as Code

| File | Agent | Purpose |
|------|-------|---------|
| `CLAUDE.md` | Claude Code | Project context, commands, architecture |
| `AGENTS.md` | Codex, OpenCode | Primary instructions file |
| `.cursor/rules/*.mdc` | Cursor | Path-scoped rules with globs |
| `.claude/rules/*.md` | Claude Code | Path-scoped rules with YAML frontmatter |
| `.claude/skills/*/SKILL.md` | Claude Code | OpenSkills format |
| `.github/copilot-instructions.md` | GitHub Copilot | Repository-wide instructions |
| `CALIBER_LEARNINGS.md` | Caliber AI | Auto-extracted learnings |

### 6.2 Key Results

- 10x migration speedup in enterprise deployments
- 3x+ team efficiency gains
- Layerable: Global → Org → Repo → Subdirectory

---

## 7. Design Patterns Summary

| # | Pattern | When | Key Benefit |
|---|---------|------|-------------|
| 1 | **LLM Semantic Canonicalization** | Implicit feedback | No vector DB needed, $0.01-1.00/mo |
| 2 | **Nudge-Based Autonomous Review** | Proactive learning | Catches opportunities passively |
| 3 | **Frozen Snapshot Mode** | Mid-session writes | 90% token savings via cache |
| 4 | **Confidence Tracking** | Learned preferences | Prevents noise from becoming policy |
| 5 | **Conservative Learning** | Skill/memory creation | Prevents bloat |
| 6 | **Three-Tier Memory** | Accumulated knowledge | Signal-to-noise management |
| 7 | **Tool Call Trajectory Analysis** | Behavior learning | Catches unarticulated patterns |

---

## 8. Recommendations

### Prioritization

| Feature | Effort | Impact | Priority |
|---------|--------|--------|----------|
| Implicit feedback canonicalization | Low | High | P0 |
| Nudge-based autonomous review | Medium | High | P0 |
| Frozen snapshot + prompt cache | Low | High | P0 |
| Confidence tracking | Low | Medium | P1 |
| Conservative learning policy | Low | Medium | P1 |
| Tool call trajectory analysis | High | Medium | P2 |
| Three-tier memory hierarchy | High | Medium | P2 |

---

## Sources

- https://github.com/numberly/reviewate/blob/main/adr/001-implicit-feedback-learning.md
- https://github.com/wenshao/codeagents/blob/main/docs/comparison/closed-learning-loop-deep-dive.md
- https://github.com/danielmiessler/Personal_AI_Infrastructure/blob/main/Packs/Migrate/src/SKILL.md
- https://github.com/nibzard/awesome-agentic-patterns/blob/main/research/team-shared-agent-configuration-report.md
- https://github.com/caliber-ai-org/ai-setup/blob/master/src/ai/prompts.ts
- https://github.com/willynikes2/knowledge-base-server/blob/master/docs/workflow/SELF-LEARNING.md
- https://github.com/NousResearch/hermes-agent/blob/main/README.md
- https://github.com/davidloiret/agentic-design/blob/main/ai-agent-patterns.md
