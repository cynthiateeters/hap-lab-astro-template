# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**HAP's Learning Lab** - An Astro-based static site template for creating 6-station educational experiences. HAP (HyBit A. ProtoBot) is Prof. Teeters' apprentice who guides students through hands-on learning with his friendly first-person narrative.

To create a new lab, fork this repository and customize.

## Commands

```bash
bun run dev        # Start dev server at localhost:4321
bun run build      # Production build to dist/
bun run preview    # Preview production build
```

**Toolchain boundary:** This repo is built and maintained with `bun`. Students read the resulting site but never clone, fork, or build these repos. All builder-facing files (README, CLAUDE.md, package.json scripts, CI configs) use `bun`. Teaching content inside stations — code examples, cheat sheets, demos — uses `npm`/`npx`/`node` when teaching package management. See `.claude/teaching-content-boundary.md` for the full rules.

## Architecture

### Layout system

```text
src/layouts/
├── MainLayout.astro     # Base layout with header, footer, navigation
└── StationLayout.astro  # Wraps MainLayout with station-specific props
                         # Auto-calculates prev/next navigation from stationNumber
```

Station pages pass a `stationNumber` prop (1-6) to `StationLayout`, which handles navigation links automatically.

### Component hierarchy

```text
StationLayout (stationNumber, title, subtitle, introContent, ...)
    └── MainLayout (pageTitle, navigation, footer)
        ├── Header.astro (avatar, titles)
        ├── Navigation.astro (station dots, prev/next)
        ├── <slot /> (station content)
        └── Footer.astro (copyright, reminder)
```

### Syntax highlighting

Uses Astro's built-in Shiki with `css-variables` theme, customized in `src/styles/shiki-hap-theme.css`. The `CodeBlock.astro` component wraps Astro's `<Code>` component.

Supported languages: html, css, javascript, json, markdown, bash, text, nunjucks

## Content creation workflow

1. Complete `docs/reference-cards/station-blueprint-template.md` for each station
2. Copy template to `src/pages/stations/station[N].astro` or `src/pages/cheat-sheets/[topic].astro`
3. Replace all `[PLACEHOLDER_*]` markers with content
4. Use `station6-template.astro` for the final station (different structure)
5. Run `bun run build` to verify

### Template files

| Template                                   | Purpose                                             |
| ------------------------------------------ | --------------------------------------------------- |
| `src/templates/hub-template.astro`         | Landing page → `src/pages/index.astro`              |
| `src/templates/station-template.astro`     | Stations 1-5                                        |
| `src/templates/station6-template.astro`    | Final station (flexible AI collaboration structure) |
| `src/templates/cheat-sheet-template.astro` | Companion reference pages                           |

## HAP's voice (critical)

HAP always speaks in **first-person apprentice voice**. This is non-negotiable.

- Required: "I learned from Prof. Teeters that...", "When I was practicing...", "This was tricky for me too..."
- Forbidden: "You should...", "Obviously...", "It's simple...", "Just", "simply"
- Share specific mistakes and what they taught

See `docs/reference-cards/hap-voice-card.md` for complete guidelines.

## Characters

| Character     | Role      | Voice                                                               |
| ------------- | --------- | ------------------------------------------------------------------- |
| HAP           | Narrator  | First-person, curious, humble, uses 🟠 emoji                        |
| Prof. Teeters | Mentor    | Calm, encouraging, uses analogies (sparingly, earn each appearance) |
| Grace Hopper  | Assistant | Precise, no contractions, no emojis (only when precision matters)   |

## CSS requirements

All colors must use **hsl() format** — never hex or rgb. Use "CSS custom property" terminology, never "CSS variable". Color definitions live in `src/styles/global.css` `:root` block. See `skills/css-standards/SKILL.md` for full rules.

### Available modifier classes

- `.hap-note-callout--grace` — Blue-tinted variant of `.hap-note-callout` for Grace Hopper's precise, technical notes
- `.challenge-box` — Teal-bordered box for hands-on activities and exercises (used in Station 6 template)

### Long tokens and horizontal overflow

The end of `global.css` carries a block that stops file paths, error names, and
function names from widening the page on a phone. Do not remove it, and add a
new card grid's children to its `min-width: 0` list when you add a card grid.

Three things had to be true at once, which is why the block looks redundant:

- `body { overflow-wrap: break-word }` gives a long token in a `<strong>` or a
  `<p>` a break opportunity it otherwise has none of.
- `min-width: 0` on the **children** of each card grid. A grid or flex item
  defaults to `min-width: auto`, which resolves to min-content, so it refuses
  to shrink below its longest token and its column grows to match. Setting
  this on the container does nothing, because the container is not the item
  that refuses to shrink. `.tip-card` is the trap here: it is itself a grid,
  and the unclassed `<div>` inside each tip is the item that fails.
- `overflow-wrap: anywhere` on card headings and paragraphs. Only `anywhere`
  reduces the min-content width that sized the column. `break-word` wraps the
  text and leaves the column exactly as wide.

Block code is deliberately excluded from wrapping. It scrolls instead, because
breaking a command across lines would misrepresent what to type.

**Check overflow before calling a page done.** In the browser,
`document.documentElement.scrollWidth - document.documentElement.clientWidth`
should be 0 at 320px and 375px. Measuring an element's `getBoundingClientRect`
is misleading on its own: anything inside a container with `overflow: auto` is
scrolling correctly and contributes nothing to page width.

### External links

All external `<a href="https://...">` links must include `target="_blank" rel="noopener noreferrer"`.

## HAP images

**Never guess image filenames.** Run `/hap-inventory` to verify against memory-keeper (`cloudinary-inventory` channel). Use `/hap-inventory sync` to reconcile with Cloudinary. Use `/hap-pose` or `/grace-pose` to generate new images.

## Heading case conventions

- **HTML files**: Title Case ("What You'll Learn")
- **Markdown files**: Sentence case ("What you'll learn")

## Copyright notice

All HTML files must include:

```html
<!--
HAP Educational Content © 2026 Cynthia Teeters. All rights reserved.
HyBit A. ProtoBot (HAP) character and the apprentice learning methodology are proprietary educational innovations.
-->
```

## StationLayout optional props

- **Demo banner:** Pass `demoUrl` and `demoLabel` for stations with interactive demos.
- **Cheat sheet banner:** Pass `cheatSheetUrl` and `cheatSheetTitle` for companion reference pages. Renders banners at top (eager) and bottom (lazy) of station.

Omit props for stations that don't need them.

## Skills and hooks

This repo includes project-level skills and automated hooks. Read these when working in the relevant domain:

- **`skills/README.md`** — inventory of all skills with change log
- **`.claude/README.md`** — hook documentation and configuration guide

Key skills to consult:

- `skills/hap-image-validation/SKILL.md` — emotional context mapping, image validation
- `skills/hap-voice/SKILL.md` — HAP apprentice voice enforcement
- `skills/station-content/SKILL.md` — station structure and required sections
- `skills/css-standards/SKILL.md` — hsl() colors, custom property conventions
- `skills/security-audit/SKILL.md` — OWASP JS security patterns
- `skills/accessibility-check/SKILL.md` — WCAG 2.2 AA validation

## Key documentation

| Document                                                | Purpose                      |
| ------------------------------------------------------- | ---------------------------- |
| `docs/designing-labs/hap-narrative-and-scene-design.md` | Complete narrative framework |
| `docs/reference-cards/hap-voice-card.md`                | HAP voice quick reference    |
| `docs/reference-cards/station-blueprint-template.md`    | Pre-writing checklist        |
| `docs/reference-cards/character-quick-ref.md`           | All three characters         |
| `docs/build-workflow/pattern-guide-template.md`         | Station 1 pattern decisions  |
| `docs/build-workflow/multi-model-delegation.md`         | Subagent delegation strategy |
| `docs/build-workflow/session-recovery.md`               | Multi-session handoff        |

## Postmortem workflow

After each lab build, run a postmortem to improve this template:

1. **During the build:** Note friction in memory-keeper — missing CSS classes, rigid template structures, placeholder gaps
2. **After the build:** Write `reports/template-postmortem.md` in the lab repo cataloging what worked, what broke, and what the template should have provided
3. **Backport to template:** Create `reports/template-upgrade-plan.md` with tiered changes (infrastructure gaps, template flexibility, docs, polish) and apply to this repo
4. **Commit per tier** for clean git history and easy rollback
5. **Delegation:** CSS and small edits stay in main thread; large rewrites and independent doc files can go to Sonnet worktree agents

See `docs/build-workflow/` for the pattern guide template, delegation strategy, and session recovery protocol.
