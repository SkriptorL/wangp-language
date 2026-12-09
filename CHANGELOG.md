# Changelog

## 0.2.1 — 2026-12-09

**Tested with WanGP 21.01 only**, upstream commit
`58c475d3f6b97bc7d1cc31c12b58a9091423954c`. Minimum declared to the plugin
manager remains 19.292; other versions are not certified for this release.

- Add 57 source phrases across all eight catalogs, now 5,405 entries each:
  cache controls and help, performance options, Deepy skills and generator controls.
- Correct Spanish “Unload” and French “Upload” to distinguish them from “Download”.
  This also lets browser-localized download labels return to English correctly.
- Add a regression check for browser-localized download text and accessibility labels.
- Prevent the host's model-status styles from displaying original and translated
  words together; restore the original words when translation is disabled.
- Update installation directions for the 21.01 app bar and record the precise
  compatibility target in the plugin card, panel and documentation.
- Declare the repository URL for WanGP's native update checker and document
  version notices, Git-based updates and the limits of manual ZIP installations.
- Keep language preferences, corrections, import/export formats and generation
  values unchanged. No WanGP core changes or new dependencies.

Validation: 6 Python tests, 59 browser checks and interactive checks in WanGP
21.01. See [the test report](docs/compatibility-21.01.md). This is an interface
compatibility check; no GPU generation or exhaustive linguistic review was performed.
Unknown strings and some new long guides can remain in English.

## 0.2.0 — 2026-11-14

First public release of WanGP Languages (`wangp-language`).

**Tested with WanGP 19.292 only.** Minimum declared to the plugin manager: 19.292.
Older and newer WanGP versions are unverified; see `compatibility.json`.

- Eight languages: Spanish, Catalan, original English, French, Italian, German,
  Russian and Simplified Chinese; 5,348 source entries per catalog.
- A dedicated Languages section with remembered preferences and immediate
  disable/re-enable controls, without a floating selector.
- Local translation corrections, additional languages, conflict previews,
  import/export and undo for the last import.
- Monolingual JSON exports prepared for a future Weblate connection.
- Installation through WanGP's **Install from URL** screen, documented with a screenshot.
- Tested on WanGP 19.292: 6 Python checks and 56 browser checks passed.

Catalogs were prepared with local model assistance and terminology corrections.
Native-speaker review is welcome. Unknown or external interface strings can stay
in English, and existing dropdown searches use the original English labels.

Original plugin code is MIT licensed. WanGP text and its translations retain the
upstream notices and terms in `THIRD_PARTY_NOTICES.txt` and `LICENSE.WanGP.txt`.
