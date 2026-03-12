# Changelog

All notable changes to `create-o-town` are documented here.

---

## [7.0.0] — 2026-03-13

### Added
- **Landing Page** template — dark hero, gradient headline, features grid, waitlist form, scroll-reveal animations
- **Chat** template — real-time chat rooms (polling), multiple rooms, online presence, message bubbles
- `--template` / `-t` CLI flag now listed in end-of-scaffold tip
- Spinner animation while scaffolding files
- File tree printed after scaffold completes
- All HTML/CSS/JS files contain `/* CUSTOMIZE: ... */` comments so other developers can easily modify them

### Fixed
- **Critical:** Nested template literal bug in Fullstack (Kanban) `buildTaskHTML()` — rewrote with safe string concatenation (was breaking on Node.js v18–v24)
- Fullstack `app.js` now uses `var` declarations and explicit `function` style throughout for maximum compatibility

### Changed
- All 9 templates now use consistent `CUSTOMIZE` comment markers in HTML, CSS, and JS
- CSS variables consolidated in `:root` block at top of every `style.css` with inline comments
- Powered-by badge HTML extracted to shared constant — easier to remove from any template
- CLI banner updated to v6.0.0

---

## [5.0.0] — 2026-03-12

### Fixed
- Published above registry 4.1.0 to ensure `@latest` resolves to the fixed build

---

## [2.0.0] — 2026-03-12

### Added
- 7 templates: `minimal`, `api`, `fullstack`, `typescript`, `blog`, `dashboard`, `auth`
- `--template` / `-t` CLI flag
- TypeScript support with `tsx` runner
- Powered-by Node.js + Claude badge on all templates

---

## [1.0.4] — 2026-03-11

### Fixed
- `bin` field pointed to `./bin/create-o-town.js` — failed on Windows, moved to root `index.js`

---

## [1.0.0] — 2026-03-11

### Added
- Initial release: 3 templates (`minimal`, `api`, `fullstack`), interactive CLI