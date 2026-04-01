# Session recovery for multi-session builds

## What the new session reads

If a build must span sessions, the new session reads these artifacts to resume:

1. **reports/build-progress.md** — where things stand (which stations are done, which remain)
2. **reports/mk-export-station-arc.md** — approved content design for all stations
3. **reports/mk-export-project-brief.md** — project brief and key decisions
4. **memory-keeper build channel** — decisions, friction notes, template changes
5. **reports/build-pattern-guide.md** — established patterns from Station 1
6. **git status and git log** — which files exist and when they were committed

## When to hand off to a new session

Three signals that a handoff is better than pushing through:

1. **Context budget:** A postmortem or large analysis would consume more than 50% of remaining context. Hand off the analysis to a fresh session.
2. **Scope boundary:** The next task targets a different repo (e.g., template upgrades after a lab build). Clean handoff prevents cross-repo confusion.
3. **Artifact portability:** Everything produced so far lives in files and memory-keeper. Nothing is trapped in conversation context that would be lost.

## What makes artifacts portable

- **Memory-keeper entries** with consistent channel naming (e.g., "hap-events-build")
- **Reports in reports/** with self-describing filenames (not "notes.md")
- **Per-phase git commits** (not one giant commit at the end) — enables git log as a progress record
- **Exported mk content in reports/** for sessions without memory-keeper access
- **Pattern guide** checked into the repo, not just in conversation context

## Anti-patterns

- Pushing through a session when context is nearly full — quality degrades silently
- Relying on conversation memory for decisions instead of writing them to files
- Single monolithic commit that hides the build sequence
- Starting a new session without reading the progress report first
