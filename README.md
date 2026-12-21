# Agent Process Template

Sofar-style agent discipline, parameterized. This folder mirrors a real repo's
layout exactly — starting a new project is copy-and-fill.

```
SPEC.md      ─┐  what OWNER wants      ┌─ DESIGN.md    ─┐
TRACKER.md   ─┴──► code generation ────┤                ├─ what it did
                        │              └─ DEV_LOG.md   ─┘
                        ▼
                    the thing
```

## Contents (mirrors repo root)

```
CLAUDE.md                      always-loaded router, team flow, engineering values
.claude/agents/qc.md           QC reviewer every PR must pass before it merges
.claude/skills/agent-entry/    session-start ritual  → /agent-entry
.claude/skills/capture-task/   tracker capture       → /capture-task
docs/SPEC.md                   goal, verified facts, constraints, open questions
docs/TRACKER.md                rules + sprint ladder (the agent entry point)
docs/DESIGN.md                 as-built architecture + decision log
docs/DEV_LOG.md                session log, newest first
docs/PROMPTS.md                owner's kickoff prompts (verbatim, fill <N>/<slug>)
```

## Starting a new project

1. Copy everything in this folder into the new repo root (including the hidden
   `.claude/` directory — check it survived the copy).
2. Find-and-replace across all files: `{{OWNER}}` → your name,
   `{{PROJECT}}` → project name, `{{DATE}}` → today.
3. Fill `docs/SPEC.md` (goal, verified facts, non-goals) and the TRACKER.md
   sprint ladder. DESIGN.md / DEV_LOG.md start near-empty — agents fill them.
4. Add project code dirs; update the layout lines in CLAUDE.md and TRACKER.md.
5. Fill every `<...>` slot: CLAUDE.md "How this team works" 6 (the project's
   own asks), 9 (the feature table's link, once approved) and value 7 (runtime
   constraints); TRACKER rule 8 (hard rules);
   the test command and runtime check in `.claude/agents/qc.md`. Its
   `model: fable` line picks the QC model: change it if you want another.
6. First session: paste the "New sprint" prompt from docs/PROMPTS.md.

## Division of labor (why each file exists)

- **CLAUDE.md** — loaded every session, kept short: points at the ritual,
  carries the team flow ("How this team works", which wins over older steps)
  and the timeless engineering values. TRACKER, skills and prompts point back
  to it rather than restating it.
- **Skills** — procedures, loaded on demand. Repo-local so the repo controls
  them. Do NOT copy these into `~/.claude/skills/` — a same-named personal
  skill silently overrides every repo's version.
- **docs/** — all project state. Prompts stay constant; requirements go in
  SPEC/TRACKER, never in chat.

## The rules (summary — full text in CLAUDE.md "How this team works" and docs/TRACKER.md)

- TRACKER cover-to-cover every session; skim SPEC + DESIGN; top 3 DEV_LOG entries
- Bites ~300 LoC, one TODO at a time
- Four nibbles, no OWNER gate: plan (top of the draft PR) → code+tests →
  self-test (builder runs it, PR says what was seen) → PR to QC
- Every PR is reviewed by a fresh QC agent (`.claude/agents/qc.md`) on its exact
  head; the PR merges on PASS. Rule changes also need OWNER's quoted words
- Spec gaps are Lead calls, logged in DESIGN; OWNER is asked only about the
  short list in CLAUDE.md, questions batched with a recommendation
- Feature branch for ALL new work (`sprint/<n>-<slug>`); never commit to main
- Every sprint ends with one demo OWNER runs
- One feature table (major features, definition of done), approved by OWNER,
  tracks major updates; feature tech specs are discussed with OWNER outside it
- DEV_LOG entry every session; DESIGN updated on any decision
- Facts carry sources; unknowns get flagged, not guessed
