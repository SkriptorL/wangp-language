# WanGP 21.01 compatibility

- Plugin: **0.2.1**
- Tested on: **2026-12-09**, Windows, Chromium browser
- WanGP version: **21.01** (`WanGP_version` in `wgp.py`)
- Upstream: [`58c475d3f6b97bc7d1cc31c12b58a9091423954c`](https://github.com/deepbeepmeep/WanGP/commit/58c475d3f6b97bc7d1cc31c12b58a9091423954c)
- Plugin API: `WAN2GPPlugin.add_custom_js` and `add_tab`

The upstream main branch matched this commit when checked. WanGP Manager has
its own release numbers; they are not WanGP application versions.

## Checks

- All eight catalogs load: 5,405 populated entries each; no missing entries or
  invalid numeric placeholders in the bundled source catalog.
- Six Python tests pass (validation, duplicate keys, partial catalogs and safe payloads).
- All 59 browser checks pass: switching all eight languages, English fallback,
  dynamic controls, cloned toolbars, CSS captions, shadow roots, same-origin
  frames, input preservation, disable/re-enable, persistence and collaboration packs.
- Real WanGP: native Languages section, generator, configuration, plugin manager
  and guides; remembered language after reload without opening Languages;
  switching language and disabling/re-enabling the translator.
- Browser-localized download labels return to English after the Spanish
  “Unload” correction removes an ambiguous reverse mapping. Regression checks
  include visible text, title and accessibility label.
- Model-status captions override WanGP's word layout while translated, preventing
  duplicate original text; disabling restores the original layout.

No media was generated for these presentation-only checks. Model execution,
GPU performance and every model-specific screen are not certified by this report.

## Catalog scope

The release preserves existing source keys and adds 57 phrases, translated in
all seven non-English languages. Additions cover cache controls and their help,
performance options, Deepy skills and generator controls. Spanish “Unload” and
French “Upload” are corrected to distinguish unloading/importing from downloading.

The source extractor found 386 candidates absent from the previous catalogs,
including documentation fragments and technical text. This release selects
controls and short help for review; it does not claim complete translation of
all new documentation or every candidate. Unrecognized phrases fall back to
English. Native-speaker review remains welcome.

## Version policy

0.2.1 is verified on **21.01 only**. The declared minimum of 19.292 is retained
for the installer; it does not certify untested versions. The 0.2.0 test on
19.292 remains a historical record. Earlier and later versions need their own
checks before being added to the compatibility table.

Update with **Update** on the installed plugin's card, then restart WanGP and
reload its browser page. Browser preferences and corrections use the same
storage key as 0.2.0; export corrections if you want a separate backup.
