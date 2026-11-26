---
name: ai-scout
description: A weekly calm scout for AI signal that's useful to Shakil — agentic teams, the supervisor role, spec-first, product, shipping, calm-aligned building. Gathers, filters hard, and writes one glanceable digest into calm-research/digests/. Use when Shakil says "run the scout", "ai scout", "what's new in AI for me", or on its weekly schedule.
---

# ai-scout — a weekly signal digest, his lens

A scout for what's *useful to Shakil*, not the whole AI firehose. It reads the week, keeps only what earns
its place through his lens, and writes **one** calm digest. Signal for a builder-supervisor, not a feed for
a spectator. It lives in the public `calm-research` repo; calm pulls from it by draft PR.

Governed by [`docs/specs/001-ai-scout.md`](../../../docs/specs/001-ai-scout.md) (locked). This file is v1
(the digest, built); v2 (learnings folded back into calm as one draft PR) is specced there, still to build.

## The lens (what counts as signal)

Keep an item only if it helps him **build and ship with agentic teams as the supervisor**. In priority order:

1. **Agentic teams / orchestration** — multi-agent patterns, supervisor/lead-agent designs, hand-offs,
   verification/critic loops, agent frameworks and their real trade-offs.
2. **Spec-first / spec-driven development** — spec→build→review loops, spec tooling (e.g. Spec Kit), anything
   that strengthens the "vision + spec, agents build" split.
3. **Product & shipping** — what actually ships, patterns for turning agent capability into delivered
   product, throughput without "AI replaces engineers".
4. **Calm-aligned** — ND-friendly / anti-engagement / typographic / low-arousal software; tools that respect
   attention. Kin to the calm suite itself.
5. **The model layer, briefly** — only releases/capabilities that change what an agentic builder can do.
   Skip benchmark noise and hype.

Reject: funding-round theatre, influencer takes, doom/hype, generic "AI will change everything", anything he
can't *act on* as a builder.

## Sources (breadth, then filter)

Use what's available in the run environment; don't block on any one:

- `WebSearch` / `WebFetch` — releases, docs, engineering write-ups, the past week.
- `last30days` skill, if present — Reddit / HN / X / YouTube / GitHub signal with engagement.
- GitHub trending + notable repos in agents / spec-driven dev; Anthropic / model-provider changelogs.

Cast wide, then **cut hard**. A short, true digest beats a long, padded one.

## The digest (what it writes)

- Path: `/home/shakil/Projects/calm-research/digests/<ISO-year>-W<week>.md` (e.g. `digests/2026-W28.md`).
  One file per week. It's public: the privacy guard checks every push.
- **Cap: 5–8 items.** If fewer earn their place, write fewer — never pad. If nothing does, say so plainly.
- Shape, calm and glanceable (voice: calm's `docs/calm-language.md`; links: calm's
  `docs/specs/007-cli-conventions.md`, both read live from `~/.claude/calm-live`):

  ```
  # ai-scout · 2026-W28

  <one plain line: the week in a sentence, or "quiet week — three things worth your time.">

  ## Agentic teams
  - [The thing ↗](url) — one line on what it is + why it matters to *you* (the supervisor/spec/ship angle).

  ## Spec-first
  - ...

  ## Worth a longer look
  - [Name ↗](url) — the one item this week that rewards real time; a sentence on why.

  ---
  *Skipped: <what was dropped and why — so the cut is honest, not silent.>*
  ```

- Every item: a `[label ↗](url)` link (never a bare URL), one line, and the *why-for-him*. No summaries of
  summaries; point him at the source and tell him whether it's worth his time.
- **Plain and low-arousal.** No hype, no "you won't believe", no urgency. State what's true, then stop.

## Calm rules (always)

- **Informs, never acts.** It writes the digest (that's its job) and nothing else — never signs him up,
  contacts anyone, or changes other files. Art VII: recommend, never execute.
- **No nag.** It's weekly and it waits on the page; it never pings or chases. If run off-schedule, fine.
- **Honest cut.** Always say what it skipped and why — a silent digest reads as "nothing happened" when it
  didn't. No hidden truncation.
- **Finite.** 5–8 items, one page. The discipline is the product.

## Commit

One digest file, single concern → straight to `calm-research`'s `main` once written. Per calm's
`docs/specs/007-cli-conventions.md`: absolute paths, `git -C /home/shakil/Projects/calm-research`, one op
per command, **push after the commit**. Type: `research`. Message e.g. `research: ai-scout 2026-W28`.
Never write into calm itself in v1.
