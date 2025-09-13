🌐 Language: [EN](Docs-Language-Bar) | [IT](it-Docs-Language-Bar) | [DE](de-Docs-Language-Bar) | [简体中文](zh-CN-Docs-Language-Bar)
---

<h1><p align='center'>Wiki Language Bar — How To</p></h1>

Use this pattern to add the language switch to wiki pages and keep naming consistent across translations.

Guidelines
- Filenames: base EN page, then prefix for other languages: `it-`, `de-`, `zh-CN-` (e.g., `HUE Light.md`, `it-HUE Light.md`).
- First line (required): add the language bar with the globe icon and links to the four variants.
- Separator: add `---` on the next line, then a blank line, then the page content.
- Titles in links: use the exact wiki page titles (spaces included), e.g. `HUE Light`, not URL‑encoded.
- New pages: if a translation is not yet available, you may temporarily keep only the EN page published; add other files when ready.

Snippet
- Put this at the very top of each page, replacing `Page Title` with the wiki filename without extension:
  - `🌐 Language: [EN](Page Title) | [IT](it-Page Title) | [DE](de-Page Title) | [简体中文](zh-CN-Page Title)`
  - `---`

Conventions
- HUE node pages: sections should follow `General`, `Mapping`, `Outputs`, `Details`.
- Use consistent DPT notations (e.g., `DPT 3.007`, `DPT 5.001`, `DPT 9.001`).
- Keep product names and brands unchanged (e.g., HUE, KNX).

