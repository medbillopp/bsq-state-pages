# State Pages Generator

Generate state-specific Elementor landing pages for medical billing service quote matching, with embedded JSON-LD schema for SEO.

## Overview

This project produces customized, importable Elementor JSON templates for U.S. state landing pages. A single Florida-based master template is paired with per-state copy files to produce final per-state JSON outputs that can be imported directly into WordPress.

There is no standalone build script — generation is driven by an LLM-capable assistant (typically [Claude Code](https://docs.claude.com/en/docs/claude-code)) following the workflow defined in `CLAUDE.md`. The assistant reads `template.json` plus a state's `copy/[state].md`, performs a deterministic set of in-memory string replacements, validates the result as JSON, and writes the output. No temporary scripts are left in the repo.

**Use Case:** [Billing Service Quotes](https://www.billingservicequotes.com) — a matching service that connects medical practices with vetted billing companies across the country.

## How It Works

1. **Base Template** (`template.json`) — Master Elementor JSON with Florida content and an embedded JSON-LD schema (Organization, Person, Service, HowTo) inside an HTML widget (id `75c60c4b`).
2. **Copy Mapping Reference** (`florida.md`) — Defines every replaceable key (label) and shows which widget or schema field each one maps to. Treated as the single source of truth for the key set.
3. **Reference Schema** (`florida-schema.html`) — Standalone, readable copy of the JSON-LD schema script. Mirrors what's embedded in the template's HTML widget.
4. **State Copy Files** (`copy/[state].md`) — Per-state values. Must use the **exact same keys** as `florida.md` — only the values change.
5. **Output** (`output/[state].json`) — Final Elementor JSON, ready for import into WordPress.

### Process

```
template.json + copy/[state].md → output/[state].json
```

All Florida-specific content — text, image URLs, payer references, city lists, page metadata, **and every state-specific JSON-LD schema field** — is replaced with state-specific content. JSON structure, widget IDs, and styles stay intact.

## Project Structure

```
.
├── README.md                 # This file
├── CLAUDE.md                 # Instructions the LLM follows when generating outputs
├── template.json             # Base Elementor template (Florida + JSON-LD schema). Never modify.
├── florida.md                # Master copy + schema key reference. Single source of truth.
├── florida-schema.html       # Standalone JSON-LD schema (mirror of HTML widget id 75c60c4b)
├── notes.txt                 # Sample prompt to send to the assistant
├── copy/
│   └── [state].md            # State-specific copy files, one per state
└── output/
    └── [state].json          # Generated Elementor JSON outputs
```

## Key Features

- **State-Specific Content** — Hero, overview, payer information (Medicare MAC, state Medicaid agency, dominant commercial payers), cities, FAQs, CTAs, page title metadata
- **JSON-LD SEO Schema** — Organization, Person (Tim Daniels), Service, and HowTo schema, all state-aware (URL slug, `areaServed`, descriptions, `knowsAbout`)
- **Image URL Management** — Per-state hero and badge images; shared Tim Daniels headshot preserved across all states
- **Strict Key Contract** — Copy files must use exactly the keys defined in `florida.md`. The assistant is instructed to stop and ask rather than invent values for missing keys or silently add unknown ones.
- **Content Preservation** — Maintains HTML markup (`<strong>`, `<em>`), escaped slashes (`<\/strong>`, `95\/GT`), unicode escapes (en-dashes `–`, emoji surrogate pairs)
- **JSON Validation** — Output is validated as parseable JSON before being saved; files are written as UTF-8 without BOM (Elementor rejects BOM-prefixed JSON)

## Creating a New State Page

1. Copy `florida.md` to `copy/[state].md`.
2. Replace every value (right side of `:`) with the new state's copy. **Never rename, add, or remove keys.**
3. Include the two state-specific image URLs at the top:
   - `HERO_IMAGE_URL` — Main hero section image
   - `STATE_BADGE_IMAGE_URL` — State service badge image
4. Update the **SCHEMA SECTION (JSON-LD)** values: state name, URL slug, MAC name, Medicaid program name, and the Organization/Service/HowTo strings. The 16 cities in the schema's `areaServed` array reuse `COVERAGE_CITY_1`–`COVERAGE_CITY_16`.
5. Hand the assistant a prompt like:
   > Using `template.json` as the base and `florida.md` as the copy mapping reference, replace all Florida-specific content with the [State] copy from `copy/[state].md` and save the output as `output/[state].json`.
6. Import `output/[state].json` into Elementor in WordPress.

## Important Rules

- **Never modify** `template.json` — it's the single source of truth.
- **Never modify** `florida-schema.html` except to make a deliberate schema-structure change, in which case re-embed the updated script into `template.json`'s HTML widget (id `75c60c4b`) in the same change.
- **Preserve all JSON structure** — IDs, styling, and widget hierarchy must stay intact.
- **Strict key contract** — State copy files must use the exact same keys as `florida.md`. If a key is missing or extra, the generation stops and asks rather than guessing.
- **Handle special characters** — JSON contains escaped HTML (`<\/strong>`), escaped slashes (`95\/GT`), unicode escapes (`–`, `🌴`) that must survive replacements unchanged.
- **Tim Daniels headshot URL** is shared across all states and must NOT be changed.
- **Use Python (not PowerShell)** for file I/O — PowerShell 5.1 writes UTF-8 with a BOM, which breaks Elementor imports.
- **No leftover scripts** — generation logic runs in-memory; do not leave helper `.py` files in the project folder.

## Technical Notes

- Built for the [Elementor page builder](https://elementor.com/) for WordPress
- JSON-LD schema follows [schema.org](https://schema.org/) conventions and is consumed by search engines for rich-result eligibility
- State-specific content covers regional payer information: Medicare Administrative Contractor (MAC) by jurisdiction, the state Medicaid program/agency, and dominant commercial payers
- Outputs are written as UTF-8 without BOM, with all JSON-LD escape sequences preserved (`\/`, `\r\n`, surrogate pairs)

## Sample State Content

The Florida reference (`florida.md`) is organized in sections that mirror the page layout, followed by a final SCHEMA SECTION for the JSON-LD payload:

- **IMAGES** — hero and badge URLs
- **HERO SECTION** — eyebrow, heading, subheading
- **QUICK OVERVIEW SECTION** — 4 summary cards
- **WHAT'S INCLUDED SECTION** — intro, body, 12 bullets, in-house vs. partner comparison table
- **OUR PROCESS SECTION** — 5-step bottom timeline
- **MEDICAL BILLING SECTION** — state deep dive (MAC, Medicaid, coding/modifier issues, callout)
- **REVENUE CYCLE MANAGEMENT SECTION** — coding, AR recovery, reporting, CTA
- **MEET TIM DANIELS SECTION** — team intro
- **WHO WE HELP SECTION** — 5 audience cards
- **COVERAGE AREAS SECTION** — intro, 16 cities, disclaimer
- **RELATED SERVICES SECTION** — 6 supporting services
- **WHY CHOOSE US SECTION** — 4 cards, info callout, CTA
- **FAQs SECTION** — 9 Q&A pairs
- **BOTTOM CTA SECTION** — heading + body
- **SCHEMA SECTION (JSON-LD)** — state name, slug, MAC, Medicaid program, Organization/Service/HowTo strings

See `florida.md` for the complete content structure and key mappings.

---

**Created by** [Raven](https://www.rjsnavarette.com)
