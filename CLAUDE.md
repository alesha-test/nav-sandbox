# nav-sandbox

## What is this?

A vanilla JavaScript sandbox project built with Vite. The name "nav-sandbox" suggests the goal is to explore and build out navigation/routing patterns without a framework.

## Tech stack

- **Build tool**: Vite 8.0.1
- **Language**: Vanilla JS (ES modules)
- **Styling**: CSS with custom properties, nesting, light/dark media queries
- **No framework** — intentionally minimal

## What's built

- `index.html` — single-page entry point with `#app` mount point
- `src/main.js` — renders the UI as an HTML template string
- `src/counter.js` — simple click counter component (increments on click, updates DOM)
- `src/style.css` — full styling system with CSS variables, responsive layout (1024px breakpoint), and system font stack
- `src/assets/` — hero image, SVGs for branding

The current UI is a Vite starter landing page: logo, counter button, and "next steps" links.

## Next steps

- Build out actual navigation — the project name implies this is the real goal
- No navigation component exists yet; likely the first meaningful thing to add
- No tests configured
- No routing logic yet
