# Agent Process Template

Sofar-style agent discipline, parameterized. Four docs + two Claude Code skills.

```
SPEC.md      ─┐  what OWNER wants      ┌─ DESIGN.md    ─┐
TRACKER.md   ─┴──► code generation ────┤                ├─ what it did
                        │              └─ DEV_LOG.md   ─┘
                        ▼
                    the thing
```

## Starting a new project

1. Copy `docs/` into the new repo. Copy `skills/` into the repo's
   `.claude/skills/` (or `~/.claude/skills/` to apply globally).
2. Find-and-replace `{{OWNER}}` → your name (default in this copy: **Nick**).
3. Fill SPEC.md (goal, success criteria, verified facts, non-goals) and the
   TRACKER.md sprint ladder. DESIGN.md and DEV_LOG.md start nearly empty —
   agents fill them.
4. First message to a Claude Code session: `/agent-entry` (or just tell it to
   read docs/TRACKER.md — the rules take over from there).

## The rules (summary — full text lives in TRACKER.md's skeleton)

- TRACKER cover-to-cover every session; skim SPEC + DESIGN; top 3 DEV_LOG entries
- Bites ~300 LoC, one TODO at a time
- Four nibbles: plan (OWNER gate) → code+tests → manual tests (OWNER runs,
  copy-pastable CLI) → PR
- Feature branch for ALL new work (`sprint/<n>-<slug>`); never commit to main
- Every sprint ends with a live demo OWNER can run
- DEV_LOG entry every session; DESIGN updated on any architecture/decision change
- Facts carry sources; unknowns get flagged, not guessed
