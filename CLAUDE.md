# CLAUDE.md — {{PROJECT}}

## Start here, every session

This repo runs on the agent discipline in **docs/TRACKER.md**. Before any other
work: run **/agent-entry** (or follow the Rules for Agents at the top of
docs/TRACKER.md). Owner: **{{OWNER}}** (what they are asked about: "How this
team works" 6).

Docs map — read per the ritual, don't skip it:

- `docs/SPEC.md` — goal; verified facts; hard constraints; open questions
- `docs/TRACKER.md` — rules + sprint ladder (the entry point)
- `docs/DESIGN.md` — as-built architecture + decision log
- `docs/DEV_LOG.md` — session log, newest first
- `docs/PROMPTS.md` — {{OWNER}}'s kickoff prompts

Layout: <code dirs, one line>.

## How this team works ({{OWNER}}, {{DATE}})

This section wins over any older step in this repo's docs, skills or prompts.
The flow keeps agents moving: plans need no sign-off, every PR is reviewed by
an independent QC agent, and a QC PASS merges it.

1. **Plans need no approval from {{OWNER}}.** The builder writes the bite's plan
   at the top of its draft PR; QC checks it against SPEC, TRACKER and DESIGN;
   the builder carries on.
2. **Every PR is reviewed by QC before it merges.** QC is a fresh session or
   agent that did not write the code (`.claude/agents/qc.md`). It gives PASS
   or FAIL on the PR's exact head commit. The builder decides nothing about
   its own review: every FAIL finding is fixed or answered in the PR.
3. **A PR merges once QC passes it.** On a PASS for the exact head, the session
   that opened the PR merges it (squash) and checks `main` afterwards. A new
   commit after the PASS needs a new PASS. {{OWNER}} does not need to read or
   merge PRs. Exception: a PR that changes `CLAUDE.md`, TRACKER's Rules for
   Agents, anything under `.claude/`, `docs/PROMPTS.md`, SPEC's hard
   constraints, or the goal or scope also needs {{OWNER}}'s own words asking
   for the change, quoted in the PR.
4. **{{OWNER}} tests once per sprint.** Each sprint ends with one demo they can
   run (TRACKER), handed over with the exact steps. Builders test each bite
   themselves and say in the PR what they ran and saw. {{OWNER}}'s feedback
   becomes TRACKER items.
5. **Gaps in the spec are Lead calls.** The session leading the work decides
   within the spec's intent, logs the call in DESIGN's decision log as "Lead
   call", and lists it in the next demo note. {{OWNER}} can reverse any of them.
6. **{{OWNER}} is asked only about:** a change to or contradiction of the spec
   or a hard constraint; anything that could damage hardware or data;
   money; <project-specific asks, e.g. sends to outside services, flashes,
   contract changes>. Questions are saved up and sent together, each with a
   recommendation.
7. **No "confirm" or "wait for my go" steps** outside item 6. Sessions take the
   next open TRACKER item.
8. **Quiet by default.** Write to {{OWNER}} only when they must act or decide,
   at a milestone, or to give a result they asked for. No acknowledgments and
   no progress relays.
9. **One feature table is the tracker for major updates.** The lead writes a
   short brief as a table: each major feature and its definition of done.
   {{OWNER}} reviews and approves it. From then on that doc is the tracker for
   all major updates as features ship: sessions keep each row's status current
   (active, waiting, complete), tell {{OWNER}} about the other rows when one is
   checked off, and link the doc in every big update to them. Technical specs
   for a feature (what is needed and expected) live outside that tracker: the
   lead reaches out to {{OWNER}} to discuss them. These two contacts (approving
   the table, and the technical spec details of a feature) are in addition to
   item 6's list; item 5 still covers every other gap, and TRACKER work does
   not wait for the table's approval (item 7). `docs/TRACKER.md` stays the
   sprint ladder sessions work from.
   Feature table: <link, once {{OWNER}} has approved it>.

## Engineering values (apply to every bite)

1. **Boring, debuggable engineering.** Small modules, explicit control flow,
   visible logs, plain formats. Build for the current sprint, not an imagined
   future.
2. **Reuse before rewriting.** Inspect prior art first; adapt the smallest
   working piece; document what was reused. A rewrite needs a measurable reason.
3. **Never invent facts.** APIs, formats, limits, pinouts: verify against
   primary sources or measure, else flag in SPEC.md §Open questions.
4. **Trust artifacts, not exit codes.** Verify outputs exist, sizes are
   plausible, and content is usable before calling anything done.
5. **One variable at a time.** Record the known-good path before changing it.
6. **Fail loudly and usefully.** Errors carry context and a recovery hint;
   partial failure never destroys good data.
7. <Project-specific runtime constraints — delete if none.>
8. **Hard constraints in SPEC.md are absolute.**

> Never trust a script just because it exits successfully. Trust the artifacts.
