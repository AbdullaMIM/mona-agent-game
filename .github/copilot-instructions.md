# GitHub Copilot Instructions for soc-ops (mona-agent-game)

## Project overview
- App: Social bingo game for in-person mixers.
- Stack: React 19 + TypeScript + Vite + Tailwind CSS 4 (via @tailwindcss/vite).
- Purpose: lightweight frontend workshop content for multi-agent development.
- No backend/API in this repo (static SPA + client game logic in `src`).

## Key directories
- `src/` - app source.
  - `App.tsx` - main app router toggles Start/Game screens.
  - `components/` - UI components (BingoBoard, GameScreen, StartScreen, modal, squares).
  - `hooks/useBingoGame.ts` - bingo game state + move logic.
  - `utils/bingoLogic.ts` - row/col/diag win detection / tests.
  - `data/questions.ts` - bingo question list.
- `test/` - test setup.
- `workshop/` - lab guide content, can be ignored for code implementation.

## Build/dev/test commands
- `npm install`
- `npm run dev` - start Vite dev server
- `npm run build` - run `tsc -b` + `vite build`
- `npm run lint` - ESLint check
- `npm run test` - vitest run

## CI and deployment
- GitHub Pages deploy currently configured via `main` branch push (in README).

## Coding conventions
- TypeScript strict (as close to default Vite React TS template).
- No class-stateful components; functional components only.
- Tailwind utility-first CSS used via `index.css` and component class names.
- Use existing hooks (`useBingoGame`) and data shape from `types/`.

## Agent workflow guidance
1. Check if the task is UI behavior (JSX/state) vs game rules (utils/hooks).
2. For UI changes, update components in `src/components` and ensure `src/App.tsx` still toggles correctly.
3. For game rules, prefer `src/utils/bingoLogic.ts` and `src/hooks/useBingoGame.ts`; keep logic testable.
4. Run relevant tests in `src/utils/bingoLogic.test.ts`.

## Astro best practices notes (project is React/Vite)
- This repo is not Astro; no Astro config files exist.
- If you migrate to Astro:
  - use `astro add react` and `astro.config.mjs`
  - keep UI logic in `src/components` as islands (`.astro` files can import React)
  - migrate route-based pages to `src/pages` and use `astro build`.
  - use `npm run dev` as Vite front-end is still anchor of dev experience.

## Quick issues to watch
- Bingo board indexing off-by-one (common in win-check loops).
- `useEffect` dependency array in `useBingoGame`.
- consistency between question set size (25) and board grid (5x5).

## `ignore-workshop`
- Responders can mostly ignore `workshop/` files unless asked for docs content.

## Example Copilot prompts (run from this repo)
- "Refactor bingo win detection in `src/utils/bingoLogic.ts` to return winning line indexes and add tests."
- "Add a new game mode to `useBingoGame` for `freeCenter` behavior and expose toggle in `GameScreen`."
- "Implement accessible keyboard nav on bingo squares using arrow keys and space/enter activation."

## Next agent customization ideas
- `/create-agent bingo-rules-validator`: validate bingo state and score by rule set.
- `/create-hook use-bingo-history`: persist board states in localStorage.
- `/create-instruction pager-instructions`: add docs for QA engineers for manual playtest flows.
- `/create-prompt refactor-helper`: scaffold tasks (identify components, write tests) for a refactor run.