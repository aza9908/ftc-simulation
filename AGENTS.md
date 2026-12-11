# AGENTS.md

## What this is
FTC Field Lab: a browser simulator for FIRST Tech Challenge driver practice. The root route `/` is the 2026-27 BIOBUZZ season, `/decode` is the 2025-26 DECODE season. Unofficial training approximation, local multiplayer only.

## Stack and layout
- React 19 + TypeScript, built with vinext (Next-style app router on Vite) and the Cloudflare Vite plugin. Physics: Rapier 3D (`@dimforge/rapier3d-compat`), rendering: three.js. Node >= 22.13.
- `app/` routes and simulation code: `page.tsx` + `biobuzz-*.ts(x)` (BIOBUZZ), `decode/page.tsx` + `decode-game.tsx` (DECODE), shared `physics.ts`, `simulator.ts`, `robot-model.ts`, `robot-library.ts`, `field-tags.ts`.
- `components/ui/` shadcn components, `lib/utils.ts`, `hooks/`.
- `public/models/` bundled robot GLBs with their licenses and `CREDITS.md`.
- `scripts/` offline CAD conversion (`convert-robot-cad.py`, `optimize-robot-model.py`, `stamp-robot-model.mjs`). Not part of the build.
- `tests/` plain Node scripts using `node:assert` (`physics.mjs`, `models.mjs`, `biobuzz.mjs`).

## Commands
```bash
npm ci            # install from package-lock.json
npm run dev       # vinext dev server
npm run build     # vinext build into dist/
npm run lint      # oxlint
npm run format    # oxfmt (rewrites files)
npm test          # node tests/physics.mjs && node tests/models.mjs && node tests/biobuzz.mjs
```
Run `npm run lint` and `npm test` before committing. There is no typecheck script.

## Conventions
- The tests transpile `app/*.ts` into `work/` with the TypeScript API. `tests/models.mjs` imports modules that `tests/physics.mjs` writes, so run the full `npm test` chain in order, not `models.mjs` alone.
- Keep README physics and scoring claims in sync with the code when you change rules or constants.
- Bundled GLBs must stay under 10 MB and between 10k and 300k triangles (checked in `tests/models.mjs`).
- Sideswipe robot assets are non-commercial only; keep attribution and license files next to any model you add or change.

## Do not
- Do not commit `node_modules/`, `dist/`, `work/`, `outputs/`, `.wrangler/` or any `.env*` file (all gitignored).
- Do not edit `.openai/hosting.json` or the Cloudflare/sites plugin setup in `vite.config.ts` unless asked; they control hosting bindings.
- Do not run `npm start` (wrangler) or any deploy command unless the owner asks.
- Do not replace files in `public/models/` without updating `CREDITS.md` and the license files.
