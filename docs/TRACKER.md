# TRACKER.md — Sprint Ladder & Rules

*The agent entry point. Newest state lives here.*
*Last updated: {{DATE}} · Owner: **{{OWNER}}***

---

## Rules for Agents (READ FIRST, EVERY SESSION)

1. **Read this whole document cover-to-cover first, every session.** Then skim
   `docs/SPEC.md` and `docs/DESIGN.md`. Read the top ~3 entries of
   `docs/DEV_LOG.md`.
2. **Take small code bites.** One TODO at a time, target ~300 LoC. If SPEC.md
   is too thin to inform the bite, make a Lead call (CLAUDE.md, "How this team
   works" 5); {{OWNER}} is asked only about the items listed there.
3. **Four nibbles per bite (no {{OWNER}} gate in any of them):**
   1. **Plan** — at the top of the draft PR; QC checks it against SPEC / TRACKER / DESIGN.
   2. **Code + unit tests.**
   3. **Self-test** — the builder runs the tests and the manual checks; the PR
      says what was run and what was seen.
   4. **PR to QC** — it merges as soon as QC passes its exact head (CLAUDE.md,
      "How this team works" 2 and 3).
4. **Feature branch for all new work** — `sprint/<n>-<slug>`, PR to `main`. Never commit to main.
5. **Every sprint ends with one demo {{OWNER}} runs** — exact steps in the
   sprint's Demo section and the PR description. Their feedback becomes
   TRACKER items.
6. **End of every session:** DEV_LOG.md entry (newest on top); DESIGN.md updated
   on any architecture/decision change.
7. **Facts carry sources; unknowns get flagged, not guessed.**
8. <Project-specific hard rules — safety, environments, secrets.>

### Project layout

```
docs/     SPEC.md TRACKER.md DESIGN.md DEV_LOG.md PROMPTS.md
<code dirs>
```

---

## Sprint ladder

State key: `[ ]` pending · `[~]` in progress · `[x]` done · `[!]` blocked

### S0 — <name>  `[ ]`
**Goal:**
- [ ]
**Demo ({{OWNER}}):** <exact command → expected visible result>
**Needs:**

---

## Icebox (captured, not scheduled)

-
