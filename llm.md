# Project Guide

## What This Repo Is

This repository is a very small static website served from the repo root.

It currently contains:

- A minimal landing page at `/` (`index.html`) for `w5y.me`
- A self-contained endurance fueling planner at `/fuel/`
- A wedding save-the-date page at `/wedding/save-the-date/` with its own optional Worker backend
- A static privacy-policy page at `/privacy/eng-threads.html`

The frontend has no build step, package manager, or framework. Everything served by GitHub Pages is plain HTML, CSS, and vanilla JavaScript. The optional wedding backend has a separate npm development setup under `wedding/backend/`; it does not change frontend hosting.

## Domain / Hosting

- Custom domain: `w5y.me` via [`CNAME`](/Users/adw/dev/alxdw.github.io/CNAME)
- The repo layout strongly suggests GitHub Pages-style static hosting
- Deployment is effectively “ship static files in place”

If you add new pages, keep paths static-hosting-friendly:

- Prefer relative links
- Do not assume server-side routing
- Do not introduce a build pipeline unless explicitly asked

## Repo Structure

- [`index.html`](/Users/adw/dev/alxdw.github.io/index.html): root landing page
- [`fuel/index.html`](/Users/adw/dev/alxdw.github.io/fuel/index.html): fueling planner UI
- [`fuel/styles.css`](/Users/adw/dev/alxdw.github.io/fuel/styles.css): all planner styles
- [`fuel/script.js`](/Users/adw/dev/alxdw.github.io/fuel/script.js): all planner logic
- [`fuel/README.md`](/Users/adw/dev/alxdw.github.io/fuel/README.md): planner-specific notes and formulas
- [`privacy/eng-threads.html`](/Users/adw/dev/alxdw.github.io/privacy/eng-threads.html): static privacy policy page
- [`test.md`](/Users/adw/dev/alxdw.github.io/test.md): trivial test file for Pages

## Root Landing Page

[`index.html`](/Users/adw/dev/alxdw.github.io/index.html) is intentionally tiny:

- Inline CSS only
- One centered `w5y` button
- Clicking opens a modal contact form
- Form posts to Formspree: `https://formspree.io/f/mpwvrbng`

Implications:

- Keep it lightweight and dependency-free
- If you change form behavior, preserve or consciously replace the Formspree integration
- There is no separate stylesheet or script file for the root page

## Fuel App

The `/fuel/` app is a standalone static app with no tooling.

### Main behavior

- Planner tab calculates carbs, water, electrolyte mix, and pouch count
- Recipes tab scales recipe ingredients by servings
- Amazon links are localized for US users
- Some links are affiliate links

### Key implementation details

- Core constants live at the top of [`fuel/script.js`](/Users/adw/dev/alxdw.github.io/fuel/script.js)
- The carb-mix yield constant is `MIX_CARB_YIELD = 0.875`
- Default carb guidance is duration-based in `recommendationFromDuration()`
- Recipe rendering is fully client-side via template strings in `renderRecipes()`
- Geo detection uses client-side fetches to `ipapi.co` and `ipwho.is`
- Country lookup is cached in `localStorage`

### Editing guidance

- Keep the app static and browser-only
- Prefer modifying the constants and small helper functions instead of rewriting the structure
- If you touch recipes, update both UI behavior and [`fuel/README.md`](/Users/adw/dev/alxdw.github.io/fuel/README.md) when needed
- If you change affiliate behavior, audit both recipe ingredient links and the gear links

## Privacy Page

[`privacy/eng-threads.html`](/Users/adw/dev/alxdw.github.io/privacy/eng-threads.html) is a plain static HTML document.

- No shared layout system
- No CSS bundle
- Treat it as a standalone legal page unless asked to redesign it

## Local Development

No install is required.

Options:

1. Open the HTML files directly in a browser.
2. Or run a simple static server from the repo root:

```bash
python3 -m http.server 8000
```

Then visit:

- `http://localhost:8000/`
- `http://localhost:8000/fuel/`

Using a local server is better for checking client-side fetch behavior in the fuel app.

## Testing / Verification

There is no automated test suite in this repo right now.

Expected verification is manual:

- Load the root page and verify modal open/close behavior
- Submit-path sanity check for the Formspree form markup
- Load `/fuel/` and exercise both tabs
- Check slider/input sync and recipe scaling
- Check responsive layout on mobile width
- Confirm external links still point where intended

If you make logic changes in the fuel app, manually test at least:

- Short duration with `0 g/h`
- Mid-duration default (`60 g/h`)
- Long-duration default (`90 g/h`)
- Electrolytes on/off
- Sodium mode vs electrolyte mode
- A pouch-capacity warning case

## Project Conventions

- Keep things simple: plain static files first
- Avoid adding frameworks, bundlers, or npm unless explicitly requested
- Preserve the existing direct-edit style unless there is a strong reason not to
- Favor small, readable changes over abstraction

## If You’re Making Changes

- Start by deciding whether the change belongs in `/`, `/fuel/`, or `/privacy/`
- Assume every page is independently served as static HTML
- Preserve relative paths and static hosting compatibility
- Update this file if the repo structure or operating assumptions change
