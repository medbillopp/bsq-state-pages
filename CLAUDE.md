# State Pages Project

## What This Project Does
Updates Elementor JSON templates for each U.S. state page using state-specific copy files.

## Files
- `template.json` — Base Elementor JSON (Florida). Contains the JSON-LD schema embedded inside an HTML widget (id `75c60c4b`). Never modify this.
- `florida.md` — Master copy reference. Shows which label maps to which widget and (for `SCHEMA_*` keys) which schema field.
- `florida-schema.html` — Standalone, readable copy of the JSON-LD schema script. The same content is embedded inside HTML widget id `75c60c4b` in `template.json`. Edit this file first when changing schema structure, then mirror the change into the template.
- `copy/[state].md` — State-specific copy using the same keys as florida.md
- `output/[state].json` — Final Elementor JSON output per state

## How to Run
When given a new state copy file, replace all Florida-specific content in `template.json` with the new state values and save to `output/[state].json`. The output must include the updated JSON-LD schema (state name, slug, MAC/Medicaid references, descriptions, HowTo step 2, etc.) — generating a state page without updating the schema is incomplete.

## Rules
- Never modify `template.json`
- Never modify `florida-schema.html` except to make a deliberate schema-structure change, in which case re-embed the updated script into `template.json`'s HTML widget (id `75c60c4b`) in the same edit
- Keep all JSON structure, IDs, and styles intact
- Only replace text content values
- **Never invent, rename, add, or remove keys (labels).** The keys defined in `florida.md` are the contract between the copy files and the template. A `copy/[state].md` file must use the exact same keys as `florida.md` — only the value to the right of the `:` changes per state. If a state copy file is missing a key that exists in `florida.md`, stop and ask the user rather than guessing a value. If a state copy file contains a key that does not exist in `florida.md`, stop and ask — do not silently add new keys to the template.
- Treat `florida.md` as the single source of truth for which keys exist and what each one maps to in the template. Do not introduce new keys without first updating `florida.md`.
- Each state has its own uploaded images. Update the two state-specific image URLs (`HERO_IMAGE_URL` and `STATE_BADGE_IMAGE_URL`) from the state's copy file. The Tim Daniels headshot is shared across all states and must NOT be changed.
- Output must be valid importable Elementor JSON

## Implementation Notes
- Always use Python (not PowerShell) to read/write JSON files. PowerShell 5.1 writes UTF-8 with a BOM, which makes the file invalid for Elementor import.
- Text in the JSON often contains embedded HTML markup (e.g. `<strong>`, `<em>`) and escaped slashes (e.g. `<\/strong>`, `95\/GT`). Replacements must match the actual raw file content including these characters, not just the plain-text version from the copy files.
- After generating each output file, validate it parses as JSON before saving (`json.loads(content)`).
- The state dropdown widget contains a list of all 50 states — "Florida" appearing there is correct and should not be replaced.
- Do not leave any helper or temporary scripts (e.g. `.py` files) in the project folder. Run logic in-memory and clean up after.