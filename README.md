# JET BLUE — Astro starter

A clean, reusable Astro foundation for new static-site projects. Keep this repository framework-level and brand-neutral; project-specific identity, copy, services, integrations, and legal content belong in the destination project.

## Getting started

```bash
npm install
npm run dev
```

## Commands

- `npm run dev` — local development server
- `npm run check` — Astro and TypeScript diagnostics
- `npm run build` — production build
- `npm run preview` — preview the production build

## Structure

```text
src/
├── components/   # Reusable site-level components
├── layouts/      # Shared page shells
├── pages/        # File-based routes
└── styles/       # Global design tokens and base styles
public/           # Static assets copied as-is
```

## Project rules

- Keep page content separate from layout and presentation.
- Keep domain/business rules in typed modules, not inside Astro components.
- Keep integrations behind explicit adapters; do not commit credentials.
- Add an accessibility statement only when its claims have been verified.
- Prefer semantic HTML, keyboard support, visible focus, and reduced-motion support from the start.
