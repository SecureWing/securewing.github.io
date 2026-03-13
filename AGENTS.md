# AGENTS.md — Project context for AI assistants

This file gives AI agents context about the **securewingio** codebase so they can make consistent, correct edits.

## Project overview

- **Purpose**: Marketing/landing site for **SecureWing** — “Secure Data Sharing, Simplified.” It explains the product (lockers, request flows, workspace) 
- **Codebase origin**: Built on the **Fresh** template (Astro + Bulma + Alpine.js by cssninjaStudio). The app is customized for SecureWing branding, flows, and copy.
- **Type**: Static site. No backend in this repo; deployment is static build.

## Tech stack

| Layer      | Technology |
|-----------|------------|
| Framework | Astro 4.x  |
| CSS       | Bulma 0.9.x, bulma-css-vars, SASS |
| JS        | Alpine.js 3.x (collapse, intersect, persist), vanilla JS |
| Icons     | iconify-icon |
| Fonts     | @fontsource-variable/nunito, roboto-flex, material-icons |
| Package manager | pnpm (>=8), Node >=18 |

## Repository structure

```
src/
  layouts/       # Default.astro (main), Minimal.astro
  pages/         # index.astro, technical-details.astro (file-based routes)
  components/    # Astro components (Navbar, Footer, FlowSelector, *Flow.astro, etc.)
  styles/        # main.scss; abstracts/, layout/, components/, utilities/
  js/            # main.js (Alpine + plugins, store); libs/ (utils, components)
public/          # Static assets, favicon, site.webmanifest
.astro/          # Astro/Vite cache and settings
.github/workflows/ # deploy.yml, release.yml, standard-version.yml
```

- **Pages**: Use `Default.astro` layout; pass `title` and compose Navbar/NavbarClone, sections, and flow showcases.
- **Components**: `.astro` files with optional `<style>` (scoped) and minimal inline JS; flow selection and UX often use Alpine or `CustomEvent` (e.g. `FlowSelector` emits `change` with `detail`).
- **Styles**: SASS partials under `abstracts/`, `layout/`, `components/`; `main.scss` imports them. Bulma classes used throughout (e.g. `hero`, `section`, `container`, `columns`, `box`, `button`).
- **JS**: Alpine store in `main.js` (`Alpine.store("app", { ... })`) with `$persist` for theme/sidebar state. No separate bundler; Astro/Vite handles the entry.

## Key conventions

1. **Astro**
   - Use the layout (e.g. `Default.astro`) for global shell, fonts, and `main.js`.
   - Prefer components for reusable UI (flows, navbar, footer). Pass props and use slots where needed.

2. **Styling**
   - Prefer Bulma utility and component classes; add custom SCSS in the appropriate partial (e.g. `_lockerflow.scss` for flow UIs) and keep component-specific styles in `<style>` in the component when it’s the only consumer.

3. **Icons**
   - Use `<iconify-icon icon="mdi:..." />` with consistent width/height where needed.

4. **Copy and links**
   - Product/CTA links point to `https://github.com/SecureWing/securewing`. Keep branding “SecureWing” and messaging aligned with “secure data sharing” (lockers, request, workspace).

5. **Accessibility**
   - Use semantic HTML and ARIA where relevant (e.g. `FlowSelector` uses `role="tablist"`, `aria-selected`, `aria-controls`).

## Scripts and tooling

- `pnpm dev` / `pnpm start` — Astro dev server
- `pnpm build` — runs `build:astro` (Astro production build)
- `pnpm preview` — preview production build locally

Build output is static; no server-side rendering in this repo.

## CI/CD

- **Deploy** (`.github/workflows/deploy.yml`): On push to `main` (excluding docs-only paths), build with Astro and deploy to **GitHub Pages** via the official `withastro/action` and `actions/deploy-pages`. Enable in repo Settings → Pages → Source: “GitHub Actions”.
- **Release / standard-version**: Handled by other workflows; versioning is separate from deploy.

## Do’s and don’ts for agents

- **Do** keep new pages and components in `src/` and follow existing patterns (layout, Bulma, Alpine store, SCSS partials).
- **Do** use existing flow components (`FlowSelector`, `LockerFlow`, `LockerRequestFlow`, `WorkspaceFlow`, `FileEncryptionFlow`, `TechnicalFlowShowcase`) when adding or changing flow UX.
- **Don’t** add a backend or API in this repo; this is the static landing site only.
- **Don’t** remove or rename the Alpine store or main entry (`src/js/main.js`) without updating every consumer.
- **Don’t** change the deploy workflow’s GitHub Pages source or environment without good reason.

## Files to read first when changing behavior

- `src/layouts/Default.astro` — global layout and scripts
- `src/pages/index.astro` — main landing structure and sections
- `src/js/main.js` — Alpine setup and store
- `src/styles/main.scss` — SCSS entry and imports
- `package.json` — scripts and dependencies
