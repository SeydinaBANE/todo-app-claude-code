# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server with HMR (http://localhost:5173)
npm run build     # Production build → dist/
npm run preview   # Preview the production build locally
```

## Architecture

This is a **Vue 3 + Vite** single-page application using the Composition API with `<script setup>`.

- `src/main.js` — entry point; mounts the Vue app to `#app`
- `src/App.vue` — root component; currently renders `<HelloWorld />`
- `src/components/` — place new components here
- `src/style.css` — global styles with CSS custom properties for theming (light/dark via `prefers-color-scheme`)
- `public/` — static assets served as-is (icons.svg referenced via `<use href="/icons.svg#...">`)

## Conventions

- All components use `<script setup>` (Composition API).
- CSS uses native nesting and custom properties (`--accent`, `--bg`, `--text`, etc.) defined on `:root` in `style.css`. Dark mode is handled via a `@media (prefers-color-scheme: dark)` block that overrides those variables — no JS theming logic.
- No router, state manager, or test framework is configured yet. Add them as needed.
