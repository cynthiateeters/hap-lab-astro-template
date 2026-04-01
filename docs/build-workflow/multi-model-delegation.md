# Multi-model delegation for lab builds

## The strategy

Build Station 1 with Opus to establish the pattern. Write a pattern guide documenting every decision (see pattern-guide-template.md). Delegate Stations 2-5 to Sonnet subagents in parallel, giving them file paths to read (not inline content) plus arc content and image assignments inline. Build Station 6 with Opus (custom structure needs complex reasoning). Validate with Haiku.

## Model assignment rationale

- **Hub + Station 1 + pattern guide (Opus):** Creative decisions, voice calibration, establishes the pattern all other stations follow. Quality of the pattern guide directly determines delegation success.
- **Stations 2-5 + cheat sheets (Sonnet, parallel):** Pattern-following with arc-specified content. Sonnet scored 2.9/3.0 average in the Events lab when given a thorough pattern guide.
- **Station 6 + cheat sheet (Opus):** Custom structure, narrative complexity, AI collaboration topic requires nuanced reasoning.
- **Mechanical validation (Haiku):** Prop checks, forbidden word scans, image filename verification, external link attribute checks. Fast and cheap for repetitive validation.

## What the pattern guide must include

See `pattern-guide-template.md` for the complete template. The pattern guide is the single most important artifact for delegation quality. Gaps in the guide become errors in delegated stations.

Key sections that directly affect Sonnet output quality:

- Section structure (so Sonnet knows what to build)
- Character callout formats (so Sonnet uses the right CSS classes)
- Image assignments (so Sonnet does not guess filenames)
- Astro gotchas (so Sonnet avoids JSX escaping errors)
- Forbidden words (so Sonnet maintains voice consistency)

## Subagent prompt structure

Sonnet subagents should READ files from disk, not receive them inline. This keeps prompts short and ensures agents see the actual current state of files.

Files to read (pass as file paths):

- Station 1 source (the pattern to follow)
- station-template.astro (the skeleton)
- cheat-sheet-template.astro (if building a cheat sheet)
- Pattern guide (conventions)
- docs/reference-cards/hap-voice-card.md (voice rules)

The prompt inlines only:

- Arc content for the specific stations being built (shorter, narrative)
- Image assignments per station (filenames and alt text)
- Cheat sheet filenames and titles

## Measurement

Minimum viable measurement (do not skip):

1. **Sonnet review scorecard** — 5 dimensions per station, 0-3 scale:
   - Voice consistency (HAP first-person, no forbidden words)
   - Section structure (matches pattern guide)
   - Code block quality (correct language, proper wrappers)
   - Image accuracy (correct filenames, meaningful alt text)
   - Accessibility (semantic HTML, contrast, alt text)

2. **Pattern guide gap log** — what the guide missed that caused Sonnet errors

Defer to post-build:

- Template adaptation log
- Consistency read-through across all stations
- Time comparison and counterfactual estimate

## Lessons from the Events lab

- Sonnet scored 2.9/3.0 average. The pattern guide strategy works.
- JSX brace escaping was a pattern guide gap. Always include Astro gotchas.
- External link attributes (target, rel) were missed everywhere. Include in the guide.
- 18 minutes total build time was fast but skipped all measurement artifacts. Budget measurement time separately from build time.
- Commit after each phase for git-based session recovery.
- The "zero corrections" claim should be formally verified with a scorecard, not asserted.
