<div align="center">

<h1>Extract design tokens</h1>

**Pull a named design-token set - palette, type, spacing, radii, shadows, and motion - from a live URL, a screenshot, or a CSS file, and get back CSS custom properties plus W3C-shaped JSON, built for design teams and the engineers who work with them.**

[![CI](https://img.shields.io/github/actions/workflow/status/humbleteam/extract-design-tokens/validate.yml?branch=main&style=for-the-badge&logo=github&label=CI)](https://github.com/humbleteam/extract-design-tokens/actions/workflows/validate.yml)
[![GitHub stars](https://img.shields.io/github/stars/humbleteam/extract-design-tokens?style=for-the-badge&logo=github&color=181717)](https://github.com/humbleteam/extract-design-tokens/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/humbleteam/extract-design-tokens?style=for-the-badge&color=339933)](https://github.com/humbleteam/extract-design-tokens/commits/main)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/humbleteam/extract-design-tokens/blob/main/SKILL.md)

</div>

`extract-design-tokens` turns a production URL, screenshots, or a raw CSS file into a design-token set: role-named CSS custom properties plus JSON in Design Tokens Format Module 2025.10. The rule that keeps it honest: any value not visible in the source is marked not extracted, never guessed.

## Table of contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Example output](#example-output)
- [How it works](#how-it-works)
- [How is this different from just asking the model?](#how-is-this-different-from-just-asking-the-model)
- [FAQ](#faq)
- [Related skills](#related-skills)
- [Who maintains this](#who-maintains-this)

## What it does

- Reads a live URL, screenshots, or a CSS/SCSS file and pulls out color, typography, spacing, radii, shadow, and motion values.
- Names every token by role (`--accent`, `--text-secondary`), not by value (`--blue-500`), so the set survives a rebrand.
- Outputs a ready-to-paste `:root` CSS block and JSON in Design Tokens Format Module 2025.10, every time, with each `$value` in the shape that version gives its `$type`.
- Groups any color past the first 5-8 structural ones into a flagged long tail, instead of padding the main palette with near-duplicates.
- Leaves a small palette small. A design built on three colors comes back as three tokens, not five with two derived from the others - padding is the same fabrication at whichever end of the range it happens.
- Marks every unconfirmed value as `not extracted - provide a screenshot/URL and re-run` instead of guessing, in a form each file actually keeps: a comment in the CSS, an empty group with a `$description` in the JSON.
- Keeps the unit the source authored, so a `rem` type scale does not come back frozen as pixels and a `clamp()` value does not get flattened to whatever the fetch viewport happened to be.
- Re-emits the complete token set on every update, so an edit never silently drops a token you did not ask to change.
- Reads both halves of a themed source. A light and dark palette is one role under two declared conditions, not two sources disagreeing, so neither half gets dropped for being the one you did not fetch under.

## Quick start

**Personal (all projects):**

```bash
git clone https://github.com/humbleteam/extract-design-tokens ~/.claude/skills/extract-design-tokens
```

**Project only:**

```bash
git clone https://github.com/humbleteam/extract-design-tokens .claude/skills/extract-design-tokens
```

**Other agents (Cursor, Codex, or any LLM agent):** this skill is plain markdown per the Agent Skills format. Paste the contents of `SKILL.md` into the system prompt.

Restart Claude Code after cloning, then confirm the skill is listed - it loads from `~/.claude/skills/` and `.claude/skills/` at startup.

## Usage

- "Extract the design tokens from https://example.com" - reads computed styles and linked CSS, returns the CSS and JSON blocks.
- "Pull the design tokens out of this screenshot" (image attached) - reads colors and proportions visually, flags them as estimates.
- "Add a warning color token to the set we extracted earlier" - re-emits the complete set with the new token folded in.

## Example output

Below is an example run against a fictional product, Northwind Analytics, from its marketing homepage.

```css
:root {
  /* Palette */
  --bg-primary: #0B1220;
  --bg-secondary: #141C2E;
  --accent: #4F7CFF;
  --accent-hover: #3A63E0;
  --text-primary: #F4F6FB;
  --text-secondary: #8993A8;
  --success: #34C77B;
  --danger: #E4574C;

  /* Typography (authored in rem, root 16px) */
  --font-heading: 'Sora', system-ui, sans-serif;
  --font-body: 'Inter', system-ui, sans-serif;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.375rem;
  --text-xl: clamp(2rem, 4vw, 2.5rem);

  /* Spacing (base 4px) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 16px;
  --space-4: 24px;

  /* Radii */
  --radius-sm: 4px;
  --radius-md: 10px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(4, 8, 20, 0.24);

  /* Motion: not extracted - provide a screenshot/URL and re-run */
}
```

```json
{
  "color": {
    "bg-primary": { "$value": { "colorSpace": "srgb", "components": [0.0431, 0.0706, 0.1255], "hex": "#0B1220" }, "$type": "color" },
    "bg-secondary": { "$value": { "colorSpace": "srgb", "components": [0.0784, 0.1098, 0.1804], "hex": "#141C2E" }, "$type": "color" },
    "accent": { "$value": { "colorSpace": "srgb", "components": [0.3098, 0.4863, 1], "hex": "#4F7CFF" }, "$type": "color" },
    "accent-hover": { "$value": { "colorSpace": "srgb", "components": [0.2275, 0.3882, 0.8784], "hex": "#3A63E0" }, "$type": "color" },
    "text-primary": { "$value": { "colorSpace": "srgb", "components": [0.9569, 0.9647, 0.9843], "hex": "#F4F6FB" }, "$type": "color" },
    "text-secondary": { "$value": { "colorSpace": "srgb", "components": [0.5373, 0.5765, 0.6588], "hex": "#8993A8" }, "$type": "color" },
    "success": { "$value": { "colorSpace": "srgb", "components": [0.2039, 0.7804, 0.4824], "hex": "#34C77B" }, "$type": "color" },
    "danger": { "$value": { "colorSpace": "srgb", "components": [0.8941, 0.3412, 0.298], "hex": "#E4574C" }, "$type": "color" }
  },
  "typography": {
    "font-heading": { "$value": ["Sora", "system-ui", "sans-serif"], "$type": "fontFamily" },
    "font-body": { "$value": ["Inter", "system-ui", "sans-serif"], "$type": "fontFamily" },
    "text-sm": { "$value": { "value": 0.875, "unit": "rem" }, "$type": "dimension" },
    "text-base": { "$value": { "value": 1, "unit": "rem" }, "$type": "dimension" },
    "text-lg": { "$value": { "value": 1.375, "unit": "rem" }, "$type": "dimension" },
    "text-xl-min": { "$value": { "value": 2, "unit": "rem" }, "$type": "dimension", "$description": "floor of clamp(2rem, 4vw, 2.5rem)" },
    "text-xl-max": { "$value": { "value": 2.5, "unit": "rem" }, "$type": "dimension", "$description": "ceiling of clamp(2rem, 4vw, 2.5rem)" }
  },
  "spacing": {
    "space-1": { "$value": { "value": 4, "unit": "px" }, "$type": "dimension" },
    "space-2": { "$value": { "value": 8, "unit": "px" }, "$type": "dimension" },
    "space-3": { "$value": { "value": 16, "unit": "px" }, "$type": "dimension" },
    "space-4": { "$value": { "value": 24, "unit": "px" }, "$type": "dimension" }
  },
  "radii": {
    "radius-sm": { "$value": { "value": 4, "unit": "px" }, "$type": "dimension" },
    "radius-md": { "$value": { "value": 10, "unit": "px" }, "$type": "dimension" }
  },
  "shadow": {
    "shadow-sm": {
      "$type": "shadow",
      "$value": {
        "color": { "colorSpace": "srgb", "components": [0.0157, 0.0314, 0.0784], "alpha": 0.24 },
        "offsetX": { "value": 0, "unit": "px" },
        "offsetY": { "value": 1, "unit": "px" },
        "blur": { "value": 2, "unit": "px" },
        "spread": { "value": 0, "unit": "px" }
      },
      "$description": "0 1px 2px rgba(4, 8, 20, 0.24)"
    }
  },
  "motion": { "$description": "not extracted - provide a screenshot/URL and re-run" }
}
```

The two blocks hold the same set, which is what makes reading one against the other a check. The only name that differs is `--text-xl`: a `clamp()` is one custom property in CSS and a floor and a ceiling in JSON, because a `dimension` is one number with one unit and cannot hold the expression (Step 8).

`--shadow-sm` shows the other half of that. Its shape differs between the blocks and its place in the set does not: `shadow` is a composite type, so the JSON carries the offsets, blur and spread as named sub-values with the CSS expression in `$description`, and it is still one custom property against one leaf token. Each of those four is itself a dimension, which is why they carry the same `value` and `unit` object the spacing tokens do rather than a `"0px"` string.

The `color` tokens show the third shape in the set. 2025.10 defers the color type to its [Color module](https://www.designtokens.org/TR/2025.10/color/), which wants a `colorSpace` and a `components` array rather than a hex string, so the authored hex stays as the optional six-digit fallback next to the channels it converts to - and it is left off `--shadow-sm`, whose color is 24% opaque and whose fallback would therefore paint solid. Components are written to four decimal places, which is enough to recover an 8-bit channel exactly and no more than the source can support. The count is untouched again: one custom property against one leaf token, whatever shape the value takes.

The JSON above is shaped to [version 2025.10](https://www.designtokens.org/TR/2025.10/format/) of the format throughout.

```
Source: palette, typography, spacing, radii, and shadows from https://northwind-analytics.example (computed styles; type scale authored in rem, root font size 16px, --text-xl fluid); motion not extracted - the fetched CSS gives the accent a hover color but declares no transition or animation.
```

A screenshot changes one thing about a color it reads through a translucent layer. Say the same homepage arrives as an image with a frosted sticky header over a light section: the header pixels are a blend of the header's color and whatever sits behind it, and one blended pixel cannot be split back into a color and an alpha. So the token carries the blend, opaque, and says what it is:

```json
"header-surface": {
  "$value": { "colorSpace": "srgb", "components": [0.9333, 0.9451, 0.9647], "hex": "#EEF1F6" },
  "$type": "color",
  "$description": "blended value read through a translucent header on a screenshot - not the authored color"
}
```

```
Source: palette, typography, spacing and radii read visually from a screenshot of https://northwind-analytics.example; header-surface is a blend seen through a translucent layer - send the header's CSS to recover its real color and alpha.
```

No `alpha` appears, because none was measured. Guessing one, say `rgba(255, 255, 255, 0.8)` over a light grey, would make the token look authored and be wrong over every other background the header scrolls across.

## How it works

- **Fixed capture order.** Palette, typography, spacing, radii, shadows, motion, every run, so nothing gets skipped by accident.
- **Role-first naming.** Tokens are named for what they do (`--bg-primary`), not what they equal (`--slate-900`), so a rebrand is a value swap, not a rename across the codebase.
- **A palette range, not a quota.** The main palette holds the colors carrying a clear structural role, usually 5 to 8. Everything past that goes to a flagged long tail; a source with fewer returns fewer, since a color derived to fill out the range is still a color the source never had.
- **No invented values, ever.** A group with no usable source data is marked not extracted in both the CSS and the JSON, per group - and never dropped, because a missing group reads as a claim that the design has none. The marker takes the shape each format preserves: a CSS comment, since bare prose in a `:root` block is a parse error that also deletes the declaration after it, and an empty JSON group carrying `$description`, since 2025.10 requires every token's `$value` to match its `$type`.
- **Two outputs, always.** A `:root` CSS block for immediate use, and JSON in Design Tokens Format Module 2025.10 for tooling - `$value` and `$type` per token, with the `$value` in the shape that version requires of its type.
- **A source footer on every answer.** Each group traces back to a URL, a named screenshot file, or a CSS file, and names the root font size whenever the set contains `rem` values.
- **Authored units survive.** A computed value settles which declaration wins, not what the token says. Storing the pixel a `rem` resolved to hard-codes the browser default and drops the reader's own font-size setting; storing a `clamp()` as one number produces a value no other viewport agrees with.
- **Complete-set re-emission.** Updating one token means re-emitting the whole set - a partial answer would silently delete every token left out.
- **Gradients are preserved whole**, not flattened to a single color and not split into one token per stop. Stops alone are not enough to rebuild one either, so the JSON token carries the full CSS expression in its `$description` - a stop array has nowhere to put the gradient's direction, and without it a linear and a radial gradient over the same stops are the same token.
- **Themes are conditions, not conflicts.** A source declaring light and dark gets a second block keyed to its own mechanism, with the same token names and only the tokens that differ - because a computed value resolves under one color scheme, and one fetch silently returns half of a two-theme design.

## How is this different from just asking the model?

A bare prompt like "extract the colors from this site" tends to return a rounded, plausible palette padded to a tidy number, with values invented where the model could not confirm them. It rarely distinguishes a value it read from one it estimated, and a follow-up edit ("add a warning color") often returns just the new line, dropping the rest of the set. This skill pins the capture order, the role-based naming, and the rule that every update re-emits the complete set. The judgment calls - which color deserves which role - still come from the model; the skill fixes the structure around them.

## FAQ

**How do I extract design tokens from a website?**
Give Claude the URL and ask it to extract design tokens. With this skill installed, it reads computed styles and linked CSS, then returns a `:root` CSS block plus a JSON file, grouped into palette, typography, spacing, radii, shadows, and motion.

**Can AI create a design system from screenshots?**
It can extract a starting token set from screenshots, with colors, spacing, and type read visually and marked as estimates. Pairing a screenshot with the live URL or CSS, when available, gives higher-confidence values.

**What format should design tokens be in?**
CSS custom properties for immediate use, plus JSON in the shape [Design Tokens Format Module 2025.10](https://www.designtokens.org/TR/2025.10/format/) gives it, the format most token-consuming build tools expect. Every token carries a `$value` and a `$type`, and the version matters because the `$value` has to follow the rules for that type: a `dimension` and a `duration` are a number and a unit in their own keys, a `color` is a `colorSpace` with a `components` array, a `cubicBezier` is four numbers in an array, and a `fontFamily` is one font name as a string or a stack as an array of single names rather than the comma-joined CSS value. Where the source pairs a duration with a timing function in one `transition` declaration, that pairing is emitted as a `transition` composite whose sub-values reference the two tokens rather than copying them, so the pairing is carried and each number keeps one home.

**How many colors should a design system have?**
There is no fixed number, but a palette past 8 structural colors usually signals drift, not intentional variety. This skill expects 5-8 roles and flags the rest as a long tail for cleanup. The range runs both ways: a three-color design comes back as three tokens, because reaching five would mean inventing two.

**What if the site only uses three colors?**
You get three tokens and a footer line saying that is the whole set. The temptation at this end is to derive the missing roles - a secondary text color at 60% opacity of the text, a border grey mixed between background and text - which produces values that look measured and are not in the source at all. A derived color is harder to spot afterwards than a guessed one, which is why the rule names it. Where one hex genuinely serves two roles, the second token aliases the first (`--surface: var(--bg-primary)`) instead of repeating the value, so the source's one decision stays one decision.

**Can I re-run this after the design changes?**
Yes. Give it the updated URL, screenshot, or CSS and ask for an update. It re-emits the complete token set with the new values folded in, not just what changed.

**Does this work with Figma files directly?**
Not directly - it reads rendered output (a URL, a screenshot) or raw CSS, not the Figma file format. Export or screenshot the relevant frames first.

**What about a site with a dark mode?**
Both themes come back. A theme is a condition the source declares - a `prefers-color-scheme` block, a `[data-theme]` selector, a visible switch - so both values are correct and neither is dropped. The dark set is emitted as a second CSS block keyed to the source's own mechanism and a sibling JSON group, carrying only the tokens that actually differ, with the token names unchanged, since the role is the same and only the condition moved. This matters more than it sounds: a computed style resolves under one scheme, so a single fetch of a themed site returns one palette with nothing to indicate the other exists.

**What happens if a value cannot be confirmed?**
It is marked not extracted rather than estimated, and the marker tells you exactly what to supply to complete the set. It survives in both outputs: a comment in the CSS block, and a group with a `$description` and no tokens in the JSON. The group is never left out - an absent `motion` key would say the design has no motion, which is a different claim from "we could not read it".

**Should design tokens be in px or rem?**
In whatever unit the source authored them. A type scale written in `rem` stays in `rem`, because storing the pixel it computed to hard-codes the browser default and drops the reader's own font-size setting (WCAG 2.2, SC 1.4.4 Resize text). Pixels are right where the source wrote pixels - hairline borders, radii and shadow offsets are often fixed on purpose - so nothing gets converted either way. A fluid `clamp()` stays one expression in the CSS block and becomes a floor and a ceiling in the JSON, since a `dimension` holds one number and one unit, with the full expression in `$description`. Whenever the set contains `rem` values, the source footer names the root font size, because a site using the `font-size: 62.5%` trick makes `1rem` equal 10px. A screenshot cannot show a unit at all, so every length read off one is a pixel estimate and the footer says so.

**Does it extract font weights, line heights or letter spacing?**
Not yet. The typography group carries font families and a font-size scale, and nothing else. That is also why the JSON has no `typography` composite: the format defines it as exactly five sub-values, and emitting one from a family and a size would mean inventing a weight, a letter spacing and a line height. A screenshot could not supply them honestly anyway - a weight read off stroke thickness is a guess, and a line height measured in pixels is an estimate. The `typography` key in the output is a group that holds the tokens, not a token type.

## Related skills

Part of a 10-skill open-source kit for design teams by Humbleteam.

- [design-review](https://github.com/humbleteam/design-review) - structured UX critique with a 0-4 score, Before/After/Why fixes, and a citation for every claim.
- [ascii-wireframes](https://github.com/humbleteam/ascii-wireframes) - three distinct layout hypotheses as ASCII wireframes before any hi-fi work.
- [html-mockup](https://github.com/humbleteam/html-mockup) - census-first HTML mockups that match a reference screenshot: exact palette, item counts, component states.
- [audit-design-tokens](https://github.com/humbleteam/audit-design-tokens) - find token drift in a codebase: raw hex values, off-scale spacing, near-duplicate colors.
- [design-qa](https://github.com/humbleteam/design-qa) - a pre-ship design QA gate: states, contrast, touch targets, breakpoints, keyboard paths.
- [design-handoff](https://github.com/humbleteam/design-handoff) - turn a finished mockup into a dev-ready spec: tokens, states, accessibility annotations, open questions.
- [accessibility-audit](https://github.com/humbleteam/accessibility-audit) - WCAG 2.2-grounded accessibility review with success-criterion citations and severity levels.
- [ux-writing](https://github.com/humbleteam/ux-writing) - interface copy that reads human: plain-verb microcopy rules and an AI-tell strip pass.
- [design-brief](https://github.com/humbleteam/design-brief) - extract a 5-bullet design brief from messy project inputs, with a gap report for what is missing.

## Who maintains this

[Humbleteam](https://humbleteam.com/) is a digital product design and AI-engineering studio: founded in 2017, working from Prague and Dubai, with 80+ digital awards to the name, including 14 Awwwards wins, a Webby, and a Red Dot. We design digital products for startups and enterprises in fintech, healthtech, sports, and AI, and we build AI infrastructure for design teams - agents, workflows, and skills like this one.

This skill is distilled from the internal playbooks we run on client work: the same checklists behind the case studies at [humbleteam.com/work](https://humbleteam.com/work), for clients like Tinder and Acronis.

- The full 10-skill kit: [Related skills](#related-skills) above, or all repos at [github.com/humbleteam](https://github.com/humbleteam)
- What we do with AI for design teams: [humbleteam.com/ai](https://humbleteam.com/ai)
- Design and AI writing: [humbleteam.com/blog](https://humbleteam.com/blog)
- LinkedIn: [linkedin.com/company/humbleteam](https://www.linkedin.com/company/humbleteam/)
- Talk to us: [hi@humbleteam.com](mailto:hi@humbleteam.com)

Issues and PRs welcome.

MIT - see [LICENSE](LICENSE).
