# Project Context

This file is the single source of truth for the repository. Before making any code, asset, folder, or documentation change, read this file completely. After every successful repository change, update this file immediately in the same task.

## Project Overview

This workspace currently contains a static ecommerce website project named **Serene**, generated from the Stitch MCP project **Serene Premium Material Ecommerce**. The site is a premium clothing storefront focused on calm navigation, minimal product presentation, responsive layouts, local demo cart behavior, and a light/dark visual theme.

The active website is packaged inside the `serene/` folder for GitHub upload. Upload the contents of `serene/` as the repository contents when creating the GitHub repository. Older Stitch/export artifacts are preserved in `serene/archive/`.

## Current Goals

- Build a polished static ecommerce storefront from the first Stitch project.
- Keep the code understandable for HTML, CSS, and Vanilla JavaScript learning.
- Maintain `PROJECT_CONTEXT.md` as the living source of truth.
- Improve the Serene UI iteratively based on browser review.
- Preserve a premium, quiet, minimal brand feel while adding useful interactions.

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`
- Local SVG image assets
- Google Fonts: Hanken Grotesk
- No build system
- No package manager
- No backend

## Folder Structure

```text
.
`-- serene/
    |-- index.html
    |-- login.html
    |-- products.html
    |-- product.html
    |-- cart.html
    |-- profile.html
    |-- README.md
    |-- PROJECT_CONTEXT.md
    |-- .gitignore
    |-- css/
    |   |-- style.css
    |   |-- login.css
    |   |-- products.css
    |   |-- components.css
    |   `-- responsive.css
    |-- js/
    |   |-- main.js
    |   |-- login.js
    |   |-- products.js
    |   |-- cart.js
    |   `-- profile.js
    |-- assets/
    |   `-- images/
    |       |-- campaign.svg
    |       |-- canvas-tote.svg
    |       |-- cotton-shell.svg
    |       |-- linen-overshirt.svg
    |       |-- ribbed-tank.svg
    |       |-- soft-knit-cardigan.svg
    |       `-- wide-leg-trouser.svg
    `-- archive/
        |-- main.html
        |-- stitch-main.html
        |-- stitch-main-screenshot.png
        `-- A-ECOMMERCE-WEBSITE-notes/
            `-- README.md
```

## Architecture

Serene is a multi-page static site packaged inside `serene/`. Each HTML page loads shared CSS and shared JavaScript, then page-specific CSS or JavaScript as needed.

- `js/main.js` owns shared product data, cart helpers, price formatting, theme persistence, add-to-cart behavior, and dock header scroll behavior.
- `js/products.js` renders product listing cards, featured products, product details, category filters, sorting, and size selection.
- `js/cart.js` renders cart state from `localStorage`, quantity updates, item removal, totals, and demo checkout.
- `js/login.js` saves a demo user to `localStorage` and redirects to profile.
- `js/profile.js` loads and saves demo profile information.
- CSS is split by role: global styles, reusable components, login page, product pages, and responsive overrides.

There is no routing framework. Navigation is regular links between static HTML files. Product details use `product.html?id=...`.

## UI/UX Philosophy

- Calm, premium, minimal ecommerce interface.
- Product imagery and typography should lead the experience.
- Navigation should be compact, predictable, and unobtrusive.
- Avoid decorative clutter.
- Responsive layouts should remain usable on desktop and mobile.
- The header is a floating dock that minimizes on scroll and expands on hover or keyboard focus.
- Dark mode should feel intentionally designed, not like a simple inversion.

## Design System

The design is based on the Stitch project theme:

- Font: Hanken Grotesk
- Light surface: `#fbf8fc`
- Ink: `#1a1c1a`
- Muted text: `#444748`
- Sage accent: `#657362`
- Rounded base: `8px`
- Larger rounded cards: `16px` to `24px`
- Spacing uses an 8px-based rhythm.
- UI surfaces use subtle borders and soft tonal separation.
- Product cards use stable aspect ratios.
- Buttons use filled primary and outlined/white secondary styles.

Dark mode uses custom CSS variables:

- Dark surface: `#111312`
- Dark containers: `#181b19`, `#222622`
- Light text: `#f4f1f4`
- Muted dark text: `#c4c9c2`
- Sage accent: `#a9b9a5`

## Brand Information

Brand name: **Serene**

Brand personality:

- Minimal
- Modern
- Calm
- Premium
- Practical
- Quietly confident

Product direction:

- Everyday clothing essentials
- Refined cotton layers
- Soft silhouettes
- Neutral wardrobe pieces
- Premium basics without visual noise

## User Flow

1. User lands on `index.html`.
2. User reviews the hero, featured products, collections, and journal band.
3. User opens `products.html` to browse the catalog.
4. User filters or sorts products.
5. User opens `product.html?id=...` for detail view.
6. User selects a size and adds items to bag.
7. User opens `cart.html`, adjusts quantities, removes items, or uses demo checkout.
8. User may log in through `login.html`, which stores a demo user.
9. User may edit saved local profile details in `profile.html`.

## Implemented Features

- Homepage with hero, featured products, collection links, and journal section.
- Login page with demo local sign-in.
- Product listing page with category filters and sorting.
- Product detail page using query string product IDs.
- Cart page using `localStorage`.
- Profile page using `localStorage`.
- Shared product data in JavaScript.
- Add-to-cart interactions across cards and product details.
- Cart count in header/dock.
- Light/dark theme toggle with `localStorage` persistence.
- Local SVG product/campaign image assets to avoid broken remote image loading.
- Floating dock-style navigation.
- Dock minimizes when scrolling down.
- Dock expands on hover and focus when minimized.
- Responsive CSS for tablet and mobile layouts.
- GitHub-ready root project layout with historical exports moved to `archive/`.
- Root `README.md` and `.gitignore`.
- GitHub upload package moved under `serene/`.

## Planned Features

- Replace placeholder SVG product art with final product photography or generated bitmap assets.
- Add mobile-friendly icon navigation for the dock.
- Add search.
- Add wishlist/saved items.
- Add product color selection.
- Add real authentication later if backend is introduced.
- Add checkout flow screens.
- Add accessibility pass for focus order, contrast, labels, and reduced motion.
- Add automated browser checks if the project gets a dev server or test setup.

## Coding Standards

- Use plain HTML, CSS, and Vanilla JavaScript unless a clear project decision changes the stack.
- Keep files organized by page and shared responsibility.
- Prefer CSS variables for theme colors and repeated design tokens.
- Keep JavaScript readable and small.
- Do not add a build step without a documented decision.
- Use local assets when possible for reliability.
- Preserve responsive behavior after each UI change.
- Avoid unrelated refactors.
- Update this file immediately after every successful repository change.

## Important Decisions

- The project began as a static website to keep fundamentals clear.
- Product and account state are local demo state via `localStorage`.
- Local SVG assets replaced remote product image URLs to prevent broken image loading from `file://` usage or third-party host issues.
- The header is treated as a floating dock rather than a traditional top bar.
- Dark mode is implemented with CSS variables and persistent user preference.
- The active site files were moved from `serene/` to the repository root for simpler GitHub Pages deployment.
- The upload package was then moved back under `serene/` at the user's request.

## Known Issues

- The site still depends on Google Fonts; if offline, the font falls back to Arial.
- Product imagery is placeholder SVG artwork, not real product photography.
- Cart, login, profile, and checkout are demo-only and not connected to a backend.
- The dock may need further tuning for very narrow screens and browser zoom levels.
- No automated tests are configured.
- Files in `archive/` are historical exports and not maintained as part of the active site.

## Future Improvements

- Add a small local font fallback strategy or self-hosted font files.
- Replace text labels in minimized mobile dock with icons.
- Add an active-page state for all navigation items.
- Add image loading polish and real alt text once final assets exist.
- Add a static server workflow for easier preview.
- Add visual QA screenshots for desktop and mobile.

## AI Instructions

- Read `PROJECT_CONTEXT.md` completely before any code, asset, folder, or documentation change.
- After every successful repository change, update `PROJECT_CONTEXT.md` immediately before finishing the task.
- Do not postpone documentation.
- Never overwrite or remove previous development log or decision log entries.
- Append new development log entries for completed tasks.
- Append new decision log entries for important decisions.
- Keep current-state sections accurate when the project changes.
- Treat this file as the living source of truth.

# Development Log

## Version 0.0.1

Date: 2026-07-15

Time: 21:52

Files Modified:

- `PROJECT_CONTEXT.md`

Changes:

- Created the project context file.
- Documented the current Serene ecommerce implementation.
- Added project overview, goals, stack, structure, architecture, design system, brand, user flow, implemented features, planned features, coding standards, decisions, known issues, future improvements, AI instructions, development log, decision log, and change history.

Reason:

The project needs a single source of truth that stays synchronized with repository changes.

Important Implementation Details:

- This file is now mandatory reading before future code changes.
- Every successful future change must append a development log entry and update current-state sections when needed.

Future Considerations:

- Keep version numbers chronological.
- Add decision entries only for meaningful architectural, design, or workflow choices.

## Version 0.0.2

Date: 2026-07-15

Time: 21:53

Files Modified:

- `PROJECT_CONTEXT.md`

Changes:

- Replaced non-ASCII folder tree characters with ASCII-safe tree characters.
- Kept the newly created project context accurate after verification.

Reason:

PowerShell displayed the original tree drawing characters as mojibake during read-back, so the documentation needed to be made portable and readable.

Important Implementation Details:

- The file now follows the repository preference for ASCII-safe documentation unless non-ASCII is clearly required.

Future Considerations:

- Continue using ASCII in future documentation unless the project explicitly needs another character set.

## Version 0.0.3

Date: 2026-07-15

Time: 22:13

Files Modified:

- `.gitignore`
- `README.md`
- `PROJECT_CONTEXT.md`
- `index.html`
- `login.html`
- `products.html`
- `product.html`
- `cart.html`
- `profile.html`
- `css/`
- `js/`
- `assets/`
- `archive/`

Changes:

- Moved the active Serene site from `serene/` to the repository root.
- Moved old Stitch/export files and notes into `archive/`.
- Added a GitHub-friendly root `.gitignore`.
- Promoted the Serene README to the root and added GitHub upload notes.
- Updated the project context folder structure, architecture references, implemented features, decisions, and known issues.

Reason:

The repository needed a cleaner, more efficient structure for GitHub upload and GitHub Pages hosting.

Important Implementation Details:

- Active page links continue to work because `css/`, `js/`, and `assets/` moved with the HTML files.
- The active site can now be opened from root `index.html`.
- Historical files were archived instead of deleted.

Future Considerations:

- If GitHub Pages is enabled, choose the repository root as the publishing source.
- Consider removing archived exports later if the repository should only contain production-ready files.

## Version 0.0.4

Date: 2026-07-15

Time: 22:23

Files Modified:

- `serene/`
- `serene/README.md`
- `serene/PROJECT_CONTEXT.md`

Changes:

- Created a top-level `serene/` folder.
- Moved all GitHub-uploadable project files into `serene/`.
- Updated README GitHub upload notes to explain that the contents of `serene/` should be uploaded as the repository contents.
- Updated project context folder structure, overview, implemented features, decisions, and development log.

Reason:

The user requested that the GitHub-uploadable files be placed under a folder named `serene`.

Important Implementation Details:

- Relative paths inside the HTML continue to work because `css/`, `js/`, and `assets/` moved with the HTML files.
- `PROJECT_CONTEXT.md` now lives at `serene/PROJECT_CONTEXT.md`.
- Future changes should read `serene/PROJECT_CONTEXT.md`.

Future Considerations:

- For GitHub Pages, upload the contents of `serene/` to the repo root for the simplest setup.
- If keeping `serene/` as a subfolder inside a larger repository, GitHub Pages may need additional configuration.

# Decision Log

## Decision #1

Date: 2026-07-15

Decision:

The repository will use `PROJECT_CONTEXT.md` as the single source of truth for project state, decisions, and development history.

Reason:

The user explicitly requested always-current documentation and a permanent change record.

## Decision #2

Date: 2026-07-15

Decision:

Future code, asset, folder, or documentation changes must read `PROJECT_CONTEXT.md` first and update it immediately after successful changes.

Reason:

This ensures the documentation remains accurate and prevents undocumented implementation drift.

## Decision #3

Date: 2026-07-15

Decision:

The active Serene site will live at the repository root, with older Stitch/export artifacts preserved under `archive/`.

Reason:

This creates a clean GitHub-friendly layout and lets GitHub Pages serve the static site from root `index.html` without extra configuration.

## Decision #4

Date: 2026-07-15

Decision:

The GitHub-uploadable package will be grouped under a top-level `serene/` folder.

Reason:

The user requested a named folder package, which makes the project easier to identify and upload as a unit.

# Change History

## v0.0.1

- Added `PROJECT_CONTEXT.md` as the living project source of truth.
- Captured the current Serene ecommerce site state and documentation rules.

## v0.0.2

- Converted the documented folder tree to ASCII-safe characters.

## v0.0.3

- Reorganized the repository for GitHub upload.
- Moved the active Serene site to the root.
- Archived older Stitch/export artifacts.
- Added `.gitignore` and root GitHub upload notes.

## v0.0.4

- Moved the GitHub-uploadable project package under `serene/`.
- Updated README and project context for the new folder location.
