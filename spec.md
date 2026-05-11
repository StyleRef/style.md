# STYLE.md Specification

> Version 1.0

## Overview

A STYLE.md file is a portable creative style specification stored as Markdown with YAML front matter. It describes how AI-generated content should look, sound, and feel — across any creative discipline.

The format has two layers:

1. **YAML front matter** — Machine-readable metadata: the style name, a section index, and an optional set of key-value signals for quick routing.
2. **Markdown body** — The full style specification organized into `##` sections. The body is authoritative; the front matter is a summary.

## YAML Front Matter

The front matter block begins and ends with a line containing exactly `---`. The YAML content between these delimiters follows the schema below.

### Schema

```yaml
name: <string>              # required — human-readable style name
description: <string>       # optional — one-line summary
generator: <string>         # optional — tool that produced this file
sections:                   # required — section IDs present in the body
  - <section-id>            # kebab-case identifiers
signals:                    # optional — key-value pairs for quick routing
  <key>: <string>           # identifier → formatted value
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Human-readable style name |
| `description` | string | No | One-line summary |
| `generator` | string | No | Tool or person that produced this file |
| `sections` | list of strings | Yes | Section IDs present in the Markdown body (kebab-case) |
| `signals` | map of string → string | No | High-signal style values for quick agent routing |

## Signals

The `signals` block provides a compact machine-readable surface for tools that need to branch on style attributes without parsing the full prose body.

### Design Principles

1. **Dynamic, not fixed.** Signal keys are derived from the style's actual content. Different styles produce different keys depending on which attributes are populated. There is no required set of signal keys.

2. **For routing, not application.** Signals let a consumer quickly determine the *kind* of style (e.g., "photography, muted palette, soft lighting") without reading the entire document. The Markdown body remains authoritative for all style rules.

3. **Token budget: ~150 tokens.** Typically 6–10 key-value pairs. Keep signals concise.

## Sections

STYLE.md defines 20 creative domains. Files should include only the sections relevant to the style. Sections that are present should appear in the order listed below. All sections use `##` headings.

### Section Registry

| # | Section ID | Markdown Heading | Description |
|---|-----------|-----------------|-------------|
| 1 | `output-format` | Output Format | Medium, platform, aspect ratio, resolution, creative discipline |
| 2 | `mood-and-personality` | Mood & Personality | Mood keywords, energy, emotional bias, humor, representation, narrative |
| 3 | `colors` | Colors | Palette (hex + roles + weights), temperature, contrast, saturation, gradients |
| 4 | `typography` | Typography | Font family, weights, hierarchy, case, pairing, scale, text role |
| 5 | `light-and-shadow` | Light & Shadow | Lighting mood, key light, direction, shadows, atmosphere, grading |
| 6 | `voice-and-language` | Voice & Language | Formality, vocabulary, directness, sentence length, perspective, pacing |
| 7 | `spatial-structure` | Spatial Structure & Hierarchy | Perspective, focal structure, layout axis, symmetry, grid, density |
| 8 | `camera-and-motion` | Camera & Motion | Shot size, angle, DOF, lens, film stock, movement, animation, transitions |
| 9 | `shape-language` | Shape Language | Shape basis, primitives, edges, silhouette, negative space |
| 10 | `container-and-boundary` | Container & Boundary | Container presence/shape, corners, padding, edge behavior |
| 11 | `stroke-system` | Line & Stroke System | Stroke usage, weight, consistency, color, joins |
| 12 | `surface-and-material` | Surface, Material & Detail | Texture, material simulation, imperfection, patterns, micro-detail |
| 13 | `post-processing` | Post-processing & Render Style | Tone curve, grain, sharpening, halation, render engine |
| 14 | `background-and-environment` | Background & Environment | Background type, environment mood, complexity, props |
| 15 | `artistic-mediums` | Artistic Mediums & Techniques | Physical medium, illustrative technique |
| 16 | `ui-and-web` | UI & Web | Color theme, elevation, buttons, icons, navigation, animation |
| 17 | `references` | References | Cultural references, temporal era, reference brands |
| 18 | `inspiration` | Inspiration | Reference image URLs |
| 19 | `guardrails` | Guardrails | Avoided visuals, colors, words, layouts, legal constraints, conditional logic |
| 20 | `custom` | Custom Style Items | Free-form key-value pairs for rules that don't fit elsewhere |

### Section ID Conventions

- Section IDs use **kebab-case** (e.g., `light-and-shadow`)
- Section IDs are URL-safe and filesystem-safe
- Sections not in the registry above are treated as custom extensions and should be preserved by consumers

## Markdown Body

### Document Structure

```
# <Style Name>

> Preamble — describes the file's purpose and how to apply it.

## <Section Heading>

<Prose rules for this domain.>

## <Section Heading>

<Prose rules for this domain.>

---

<Enforcement rule.>
```

### Title

The document begins with a `# Style Name` heading matching the `name` field in the front matter.

### Preamble

A blockquote immediately after the title that establishes context for AI consumers:

```markdown
> This file defines a creative style specification for AI-generated content.
> Apply all rules below to every generated image, text, video, or design.
> The signals block in the YAML front matter is a summary for routing only —
> all style rules below must be read and applied in full.
```

Generators may append attribution (e.g., `> Generated by [ToolName](https://example.com)`).

### Section Content

Each `##` section contains style rules as flowing prose — period-separated sentences describing the attributes for that domain.

### Enforcement Footer

The file ends with a horizontal rule and an enforcement instruction:

```markdown
---

ENFORCEMENT RULE: Before finalizing the output, internally verify that ALL elements
comply with the style definition above. If compliance is uncertain, simplify or soften
the output until it fully matches the style.
```

Generators may append an attribution line after the enforcement rule.

## Consumer Behavior

Tools that read STYLE.md files should handle edge cases as follows:

| Scenario | Expected behavior |
|----------|-------------------|
| Unknown section heading | Preserve and apply; do not error |
| Unknown signal key | Accept if value is a string |
| Missing `signals` block | Valid; signals are optional |
| Missing `description` | Valid |
| Missing `generator` | Valid |
| Duplicate section heading | Error; reject the file |
| Empty section body | Valid; no rules for this domain |

## Token Budget

| Component | Estimated tokens |
|-----------|-----------------|
| YAML front matter | 80–150 |
| Preamble + enforcement footer | 60–80 |
| Body (sparse, 5–8 sections) | 500–1,500 |
| Body (rich, 15–20 sections) | 2,000–4,000 |
| **Total range** | **640–5,230** |

Well within all major AI model context windows.
