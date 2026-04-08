# skills/ — Claude Code skill definitions for HAP Learning Labs

**Last updated**: 2026-04-08

## What are skills?

Each subdirectory contains a `SKILL.md` that gives Claude structured instructions for a specific domain. Skills are loaded into context when relevant — they are reference docs, not executable code.

## Skill inventory

| Skill                | Path                            | Last updated | Purpose                                                 |
| -------------------- | ------------------------------- | ------------ | ------------------------------------------------------- |
| accessibility-check  | `accessibility-check/SKILL.md`  | 2026-04-08   | WCAG 2.2 AA validation for station HTML                 |
| css-standards        | `css-standards/SKILL.md`        | 2026-04-08   | HSL color enforcement, custom property conventions      |
| demo-builder         | `demo-builder/SKILL.md`         | 2026-04-08   | HTML/CSS/JS patterns for interactive demos              |
| hap-image-validation | `hap-image-validation/SKILL.md` | 2026-04-08   | Emotional context mapping, URL/alt/attribute validation |
| hap-video            | `hap-video/hap-video.md`        | 2025-10      | Video embedding pattern (minimal)                       |
| hap-voice            | `hap-voice/SKILL.md`            | 2025-10      | HAP first-person apprentice voice enforcement           |
| security-audit       | `security-audit/SKILL.md`       | 2026-04-08   | OWASP JavaScript security patterns                      |
| station-content      | `station-content/SKILL.md`      | 2026-04-08   | Station structure, required sections, heading hierarchy |
| testing-framework    | `testing-framework/SKILL.md`    | 2026-04-08   | Testing tool selection and patterns                     |

## Change log

### 2026-04-08

- **hap-image-validation**: Full rewrite. Removed hardcoded 24-image list and stale inventory file. Now references memory-keeper `cloudinary-inventory` channel. Added emotional context mapping for all 69 current images including Grace poses.
- **css-standards**: Fixed `css/style.css` -> `src/styles/global.css`, `prism-hap-theme.css` -> `shiki-hap-theme.css`
- **accessibility-check**: Fixed `css/style.css` -> `src/styles/global.css`
- **demo-builder**: Fixed `../css/style.css` -> `../styles/global.css`
- **station-content**: Replaced reference to deleted inventory file with memory-keeper `cloudinary-inventory` channel
- **security-audit**: Replaced `easter-egg.js` references (file doesn't exist) with generic examples
- **testing-framework**: Replaced `data/hybit-insights.json` reference (file doesn't exist) with generic examples
- Deleted `hap-image-validation/hap-cloudinary-complete-inventory.md` (stale since 2025-11, superseded by memory-keeper)

## How skills relate to hooks

Some skills have corresponding automated hooks in `.claude/hooks/`:

All hooks block (exit 2) — violations must be fixed before proceeding.

| Skill                      | Hook                           | Blocks on                                                       |
| -------------------------- | ------------------------------ | --------------------------------------------------------------- |
| css-standards              | `hap_hsl_enforce.sh`           | Hex/rgb colors in .css/.astro                                   |
| hap-image-validation       | `hap_image_validate.sh`        | Missing alt, missing dimensions, old URL format                 |
| hap-voice                  | `hap_voice_check.sh`           | Forbidden phrases ("You should", "Obviously", "Just", "simply") |
| (CLAUDE.md copyright rule) | `hap_copyright_check.sh`       | Missing HAP copyright comment                                   |
| security-audit             | `hap_dangerous_js.sh` (global) | eval, innerHTML, document.write, new Function                   |

Skills without hooks (station-content, demo-builder, accessibility-check, testing-framework, hap-video) rely on Claude reading the skill at the right time. CLAUDE.md directs Claude to the relevant skill for each task type.
