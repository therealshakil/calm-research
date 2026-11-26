# Spec — ai-scout (v1 digest + v2 learnings-as-PRs)
<!-- filename: 001-ai-scout.md — numbered per collection, in introduction order -->

**Status:** locked — co-authored with the maintainer (2026-11-26: "public", "good", leans accepted) · **Date:** 2026-07-05, redrafted 2026-11-26 · **Scope:** `calm-research` (public, full calm), with draft PRs into calm

The weekly AI-signal scout, specified.
v1 (built) writes one glanceable digest through the maintainer's lens.
v2 (new) folds a genuine learning back into calm as a draft PR,
the loop first done by hand on 2026-07-05 (research entry → parked spec-drop → article note).

## Why

The maintainer reads the week's AI signal to build and ship as a supervisor of agentic teams.
v1 gathers and filters that into a calm digest.
Some signals should change calm itself (ponytail → the Subtraction Ladder; the AI-cost trend → the headroom drop),
and today that fold-back is manual.
v2 makes the scout offer it as a draft PR, to merge or ignore.
Advances VIII (calm learns without a standing chore), VII (recommend, never execute)
and loose-human / strict-machine (the scout drafts; the person glances).

The load-bearing risk is the opposite of the benefit:
a queue of PRs waiting on you is the unread-count dread the suite refuses (Articles I, IV).
So v2 keeps the PR rare, batched, and ignorable at zero cost.

## Where it lives

calm is public and its `main` is a release channel adopters follow (spec 014),
so a weekly feed doesn't belong in it.
The scout gets its own public repo, `calm-research`, and calm pulls from it by draft PR.

- **`calm-research` holds the raw material:** the skill, this spec, and every weekly digest.
  Digests commit straight to its `main`; a digest is a two-way door.
- **calm holds the decisions:** `docs/research.md`, spec-drops, article notes.
  They arrive only through a scout PR the person merges.
- **Both are public, so the privacy guard covers both.** It runs on any push from a public repo; nothing to add.
- **Adopters don't inherit the scout.** Its lens is personal, so it stays out of calm's `.claude/skills`.

Layout of `calm-research`:

```text
.claude/skills/ai-scout/SKILL.md
docs/specs/001-ai-scout.md
digests/<ISO-year>-W<week>.md
CLAUDE.md        → points at calm (full calm, read live)
README.md        → one paragraph: what this is, that it feeds calm
```

## What it does

**v1, the digest (built).**
Weekly, the scout reads the week through the lens (agentic teams · spec-first · product/shipping · calm-aligned · model layer),
casts wide, cuts hard, and writes one 5–8 item page to `calm-research/digests/<year>-W<week>.md`.
It informs and never acts. Full behaviour in `SKILL.md`.

**v2, the learning-PR (new).**
After the digest, the scout asks one more question of each kept item: does this genuinely warrant a change to calm?
If any do, it opens one draft PR into calm gathering them, and writes one quiet line that it's waiting.

- **Happy (rare):** one or more items clear the bar.
  The scout drafts the artifacts on a branch in calm and opens one batched draft PR
  (description = links to the digest lines + a Constitution Check per change).
  The person merges in a glance, or closes it. They never edit it.
- **Quiet & empty (the common week):** nothing clears the bar. No PR.
  The digest still lands. Silence is correct here, not a failure.
- **When it fails / is ignored:** an unmerged PR rolls gently.
  It waits with no red and no count, and auto-closes when stale.
  Nothing is lost: the learning is still in the public digest.

## The write envelope (what a PR into calm may contain)

A scout PR is draft-only. The scout never pushes to calm's `main`; only the person merges. It may touch only:

- `docs/research.md` — a new research entry (evidence, the call, sources, a link to the digest).
- `docs/specs/spec-ideas.md` or an app's `spec-ideas.md` — park a spec-drop.
- article notes inside calm.

It must never write a numbered or locked spec, edit `CLAUDE.md` or `CONSTITUTION.md`, or touch the idea-space
(private since spec 014, out of reach of any public repo).
Promoting a parked drop into a real spec stays a human-initiated, co-authored act (Amendment 3).

## Surfaced where you already look

A pending learning-PR is shown as one calm line ("1 learning PR waiting — glance or let it roll"),
no red, no count.
calm has no status surface yet (the parked *Calm progress + todo* seed).
Interim: the line sits at the top of the latest digest in `calm-research`, and moves when that surface lands.

## Requirements

- **R1 (Event).** WHEN the weekly run finishes the digest, the scout shall assess each kept item for whether it warrants a change to calm.
- **R2 (Event).** WHEN one or more items clear that bar, the scout shall open exactly one draft PR into calm batching all of them, and never more than one open scout PR at a time.
- **R3 (Unwanted).** IF no item clears the bar, THEN the scout shall open no PR and the run ends with the digest alone, silent.
- **R4 (Ubiquitous).** A scout PR shall be a draft, shall never be merged or pushed to calm's `main` by the scout, and shall touch only the write envelope.
- **R5 (Ubiquitous).** The scout shall never write a numbered or locked spec, `CLAUDE.md`, `CONSTITUTION.md`, or the idea-space.
- **R6 (State).** WHILE a scout PR is open, the latest digest shall carry one quiet, non-red line that it's waiting.
- **R7 (Unwanted).** IF a scout PR stays unmerged past the stale window, THEN the scout shall close it with a plain note, leaving the learning in the digest.
- **R8 (Ubiquitous).** Every proposed change in a PR shall carry its four-line Constitution Check.
- **R9 (Ubiquitous).** Digests, the skill and this spec shall live in `calm-research`; calm shall carry none of them.

## Not this (non-goals)

- **No auto-merge.** A PR is a recommendation; the person locks (VII).
- **No stream.** Never more than one open scout PR; never per-item PRs.
- **No editing by the person.** If a draft needs rework, close it; don't turn it into a chore.
- **No nag, no red, no count** (I, IV).
- **Not law-making.** It parks drops; it doesn't write numbered specs or amend the Constitution.
- **No sync machinery.** calm doesn't mirror or vendor `calm-research`; the PR is the only bridge.

## Research

- 2026-07-05 · *Minimalism skills in the wild* (ponytail → Subtraction Ladder), the first hand-run of this loop (`docs/research.md` in calm).
- 2026-07-05 · *The AI-cost trend validates calm*, the second hand-run (headroom). Same file.
- Kin: the parked *Official research agent* and *Calm progress + todo* seeds in `spec-ideas.md`.

## How (the plan)

1. **Make the home (R9).** Create public `calm-research`; move `SKILL.md` and this spec in; add a short `CLAUDE.md` and `README.md`. Delete calm's `feat/ai-scout` branch unmerged; calm's `main` gains nothing.
2. **Repoint v1.** The digest path becomes `digests/`, committed and pushed in `calm-research`.
3. **Assess (R1).** After the digest, run each kept item through the calm-change bar.
4. **Draft + one PR (R2, R4).** Branch in calm, commit the artifacts (CLI hygiene: `git -C`, one op per command, literal paths), open one draft PR.
5. **Surface (R6).** Write the waiting line atop the latest digest.
6. **Roll gently (R7).** On a later run, close a stale PR with a plain note.

Steps 1–2 ship first; v2 (3–6) follows, assess-and-park before auto-close.

## Decided (at lock)

- **The calm-change bar (R1).** Strict. Only items that map to a named artifact and advance a specific Article; when unsure, leave it in the digest.
- **Stale window (R7).** About three weekly runs.
- **Status surface (R6).** The digest line is enough until *Calm progress + todo* is built.

## Amendment 1 — it runs in the cloud: research, debate, propose

**Status:** draft — to lock · **Date:** 2026-11-26

The scout runs on its own, weekly, even with the laptop off.
It becomes a cloud scheduled task, and gains a debate between research and proposal,
so a learning reaches calm only after the council has tested it.

**The run, once a week (Monday 07:00 Nairobi, 04:00 UTC):**

1. **Research.** v1 as specified: one digest in `digests/`, committed and pushed in `calm-research`.
2. **Debate.** Only for items that clear the calm-change bar, the scout convenes the `calm-council`
   (from calm's `.claude/skills`): independent personas on different models argue the change.
   Items the council doesn't back stay in the digest, with one line on why.
   Most weeks nothing clears the bar, so there is no debate and no cost.
3. **Propose.** What the council backs becomes the one draft PR into calm (v2, unchanged),
   with the council's synthesis in the PR description beside each Constitution Check.

**The cloud has none of the laptop's setup.**
It can't see `~/.claude`, calm-live, or the global privacy-guard hook.
So the run clones what it needs: `calm-research`, `calm` (the Constitution, voice, council, the guard script),
and `calm-terms`, a private repo that holds one file, the privacy term list.
The list moves there from `calm-private`, so the run never holds the private notes at all;
the local guard's default path moves with it, so there's still one list.
`calm-research` carries its own project hook that runs the guard on every push, pointed at that list.

- **R10 (Ubiquitous).** The scout shall run as a weekly cloud scheduled task that needs no local machine.
- **R11 (Event).** WHEN an item clears the calm-change bar, the scout shall convene the calm-council on it
  before proposing; only items the council backs shall enter the PR.
- **R12 (Ubiquitous).** Every push from the cloud run shall pass the privacy guard.
- **R13 (Unwanted).** IF the term list can't be read in the cloud, THEN the run shall push nothing and
  leave one plain line in the run log. (Unlike local R4: there, no list means someone else's machine;
  here it means the guard is broken, so it fails closed.)
- **R14 (Ubiquitous).** The run shall never clone `calm-private`. Its only private source is `calm-terms`,
  which holds the term list and nothing else, and the run writes nothing to it.

**Not this:** no notifications; the digest and the PR wait where they are.
No council on weeks with nothing to debate.
No second scheduled task; one run does all three steps.

**Check.**
Serves VIII (calm learns while you're away) and VII (the council advises; the PR still waits for you).
Violates none; the guard fails closed.
Subtracts the need to remember to run it.
Calm: a weekly run that's usually quiet, and nothing pings.

## Tasks

Filled at build time (after lock); each cites its requirement.

## Constitution Check

1. **Serves:** VIII (calm learns without a standing chore), VII (draft PR = recommend, never execute), X (calm's release channel stays clean of a personal feed).
2. **Violates:** none. Draft-only, envelope-bounded, guarded by the privacy guard, specs stay human-locked (Amendment 3).
3. **Subtracts:** the manual fold-back chore; the personal skill leaves calm's adopter-inherited surface; no sync machinery.
4. **Calm:** the quiet no-PR week is the norm; an ignored PR rolls to auto-close; nothing pings, reddens, or counts.
