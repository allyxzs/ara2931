# Contributing to ARA 2931 — Organizer · Rest

Thank you for helping the Organizer keep homes calm enough to rest in. The project is deliberately small: one `index.html`, trilingual docs, no build step.

## Ground rules
- **Local-first, always.** No accounts, analytics, or network calls for user data. Zone lists, landing places, and reset notes live only in browser local storage.
- **Trilingual parity (EN/PT/ES).** Every string, README section, guide paragraph, and scenario summary ships in English, Portuguese, and Spanish in the same change — never one language now and the others later.
- **Rest outranks order.** Suggestions must be small, timed, and finishable (ten-minute resets, one zone a week). Nothing here should turn an evening into a marathon clean.
- **No dependencies.** Plain HTML/CSS/JS in `index.html`; Node standard library only in tests.

## Before you commit
1. Open `index.html` and try the change in all three languages, keyboard only, reduced motion on.
2. Run the tests:

   ```bash
   node tests/run.mjs
   ```

   They check required files, EN/PT/ES parity markers, and local-first guarantees; CI runs the same command on push and pull requests.
3. Update `CHANGELOG.md` (Unreleased) and mirror doc changes in `README.md`, `README.pt-BR.md`, and `README.es.md`.

## Style
Small focused commits, imperative messages ("Add paper-tray reset"). Calm defaults, generous spacing, words a tired person understands at 22:00. Labels, focus states, and contrast stay intact.

## Português (resumo)
Mantenha o projeto local-first, a paridade EN/PT/ES em toda mudança e o descanso acima da ordem: resets pequenos e com tempo. Teste `index.html` nos três idiomas e rode `node tests/run.mjs` antes do commit.

## Español (resumen)
Mantén el proyecto local-first, la paridad EN/PT/ES en cada cambio y el descanso por encima del orden: reinicios pequeños y con tiempo. Prueba `index.html` en los tres idiomas y ejecuta `node tests/run.mjs` antes del commit.
