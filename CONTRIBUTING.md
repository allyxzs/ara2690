# Contributing to ARA 2690 · Mountaineer · Horizons

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions of facts, translations, accessibility fixes, calculator precision and documentation are all welcome.

## Ground rules

- **Local-first, always.** No accounts, telemetry, trackers, cloud sync or network calls for core features. User data (notes, favourites, quiz progress) stays in the browser.
- **Trilingual parity (i18n).** Every user-facing string, fact, quiz question and document section must exist in English, Portuguese (pt-BR) and Spanish (es) with the same meaning. If you add a fact in one language, add it in all three; update `README.md`, `README.pt-BR.md` and `README.es.md` together.
- **Single-page spirit.** The agent ships as `index.html` plus docs and tests. Avoid build steps and heavy dependencies; plain HTML, CSS and JavaScript only.
- **Accuracy with humility.** Horizon distance, dip and refraction values must state their assumptions (eye height, geometric vs. refraction-adjusted). Never present estimates as safety guarantees for real mountaineering.

## Development

```bash
# Run the test suite (Node 20+)
node tests/run.mjs

# Open the agent locally
# Just open index.html in a browser — no server required.
```

The tests check that the page, the three READMEs, `docs/guide.md`, `examples/scenarios.md`, this file and `docs/banner.svg` exist, and that EN/PT/ES markers stay in parity. CI (`.github/workflows/ci.yml`) runs the same command on every push and pull request; GitHub Pages deploys from `main` via `.github/workflows/pages.yml`.

## Making a change

1. Fork and create a branch with a descriptive name, e.g. `feat/refraction-note` or `fix/pt-br-quiz-typo`.
2. Make the smallest change that solves the problem; keep the three languages in sync in the same commit when possible.
3. Run `node tests/run.mjs` and confirm it passes.
4. Open `index.html` and manually check EN, PT and ES: search, quiz, challenge, favourites and notes.
5. Write a clear commit message in the imperative ("Add refraction fact in EN/PT/ES") and open a pull request describing what changed and why.

## Content guidelines

- Facts should be specific, verifiable and about mountains, horizons, altitude, exposure or climate.
- Cite sources in the pull request description when adding scientific claims.
- Keep tone friendly and educational; include safety context for anything route-related.
- Translations should read naturally, not word-for-word; keep numbers and units identical across languages.

## Português (resumo)

Contribuições são bem-vindas mantendo três regras: **local-first** (sem contas, telemetria ou rede para o núcleo), **paridade trilíngue EN/PT/ES** em cada texto, fato e documento, e testes verdes com `node tests/run.mjs` antes do pull request. Abra `index.html` no navegador para testar manualmente os três idiomas.

## Español (resumen)

Las contribuciones son bienvenidas manteniendo tres reglas: **local-first** (sin cuentas, telemetría ni red para el núcleo), **paridad trilingüe EN/PT/ES** en cada texto, dato y documento, y pruebas en verde con `node tests/run.mjs` antes del pull request. Abre `index.html` en el navegador para probar manualmente los tres idiomas.
