# Repository Guidelines

## Project Structure & Module Organization

This is a Vite, React, and TypeScript calendar application. Runtime code lives in `src/`: `components/` contains feature and UI components, `views/` holds page-level layout, `hooks/` owns reusable state logic, `libs/` contains pure helpers, `configs/` stores constants and holiday data, `i18n/` stores locale setup and JSON translations, and `assets/` contains icons and images. Static PWA and favicon assets live in `public/`; product screenshots are in `screenshots/`; supporting documentation is in `docs/`.

## Build, Test, and Development Commands

Use `pnpm` because the repository includes `pnpm-lock.yaml`.

- `pnpm install`: install dependencies.
- `pnpm dev`: start the local Vite server, usually at `localhost:5173`.
- `pnpm build`: run TypeScript checking with `tsc`, then build production assets with Vite.
- `pnpm preview`: serve the production build locally.
- `pnpm lint`: run ESLint for TypeScript and React hook rules with zero warnings allowed.
- `pnpm test`: run Vitest.
- `pnpm generate-pwa-assets`: regenerate PWA icons from `pwa-assets.config.ts`.

## Coding Style & Naming Conventions

Write TypeScript with strict checks enabled. Prefer functional React components and hooks. Use PascalCase for components (`DayInfoCard.tsx`), camelCase for hooks and helpers (`usePreference.ts`, `clsxm.ts`), and kebab- or locale-style names for static data where already established (`zh-CN.json`). Use the `@/` alias for `src` imports when it improves clarity. Follow the existing style: semicolons, single quotes in TypeScript, Tailwind utility classes for layout and visual styling, and small focused modules.

## Testing Guidelines

Vitest is configured through the package script, but no committed test files are currently present. Add tests next to the code they cover using `*.test.ts` or `*.test.tsx`. Prioritize pure date, holiday, preference, and i18n logic before broad UI snapshots. Run `pnpm test` for tests and `pnpm build` before shipping behavior changes.

## Commit & Pull Request Guidelines

Recent history uses Conventional Commit-style prefixes such as `feat:`, `fix:`, and `refactor:`. Keep commit messages short and behavior-focused, for example `fix: improve date theme logic`. Pull requests should include a concise change summary, verification commands run, linked issues when applicable, and screenshots for visible UI changes. Do not include generated `dist/` output unless the release process explicitly requires it.
