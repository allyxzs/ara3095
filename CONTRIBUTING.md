# Contributing to ARA 3095 — Dreamer

Thanks for helping the Dreamer branch better parallel worlds.

## Ground rules
- **Local-first, always.** No accounts, trackers, analytics, or network calls. User work stays in `localStorage` under `ara3095:` keys; never add code that sends dream text anywhere.
- **Trilingual parity (EN/PT/ES).** Every user-facing string, README change, guide section, and scenario summary must exist in English, Portuguese, and Spanish with equivalent meaning. If you add a key in one language, add it in all three in the same change.
- **Single page, no build.** Keep `index.html` self-contained; do not add bundlers or dependencies.
- **Creative, not predictive.** Copy must frame branches as hypothesis and fiction, never as prophecy, diagnosis, or advice.

## Before you commit
1. Run the test suite: `node tests/run.mjs` — it must pass with no failures.
2. Open `index.html` locally and switch through EN, PT, and ES, checking for missing or untranslated strings.
3. Verify saved branches survive a reload and that clearing site data is the only way they disappear.

## Changes we welcome
New divergence prompts, recurring-symbol ideas, accessibility fixes, translation improvements, and documentation in any of the three languages (with the other two updated to match).

## Português
Contribua mantendo o princípio local-first, a paridade trilíngue EN/PT/ES e a página única sem build. Antes de enviar, rode `node tests/run.mjs` e confira os três idiomas no navegador.

## Español
Contribuye manteniendo el principio local-first, la paridad trilingüe EN/PT/ES y la página única sin compilación. Antes de enviar, ejecuta `node tests/run.mjs` y revisa los tres idiomas en el navegador.
