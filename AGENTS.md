# AGENTS.md

Rules for AI assistants working on this project.

## Language Policy

- **All source code must be written in English**: function names, variable names, parameter names, comments, and fallback/internal user-facing strings.
- UI strings must go through the i18n system (see below) — never hardcode translated text.

## Technical Stack

- **HTML5 + CSS3 + JavaScript (vanilla)** — no frameworks, no dependencies, no build step.
- Single-file architecture: everything lives in `Gym-Workout-Planner.html`.
- Persistence via `localStorage` (keys: `gymPlans` for data, `gymPlansLang` for language preference).
- Target: **mobile-first, offline-first**.

## i18n System

- Translations live in the `TRANSLATIONS` object inside `Gym-Workout-Planner.html`.
- Supported languages: `it` (Italian, default for backward compatibility) and `en` (English).
- Use `t('key')` or `t('key', { param: value })` for dynamic strings.
- Use `data-i18n`, `data-i18n-placeholder`, `data-i18n-title`, and `data-i18n-aria-label` attributes for static HTML.
- Whenever you add a new translatable string, add its key to **both** `it` and `en` in `TRANSLATIONS`.

## Backward Compatibility

- **Never change** the `localStorage` keys (`gymPlans`, `gymPlansLang`) or the existing data schema.
- Existing user data in `localStorage` must continue to work without requiring migration.
- Exported JSON backups must remain compatible with the import function.
- The data structure (`workouts`, `days`, `exercises`, `settings`) must not change.

## Code Style

- Vanilla JS, ES6+ (arrow functions, template literals, destructuring, etc.).
- Function and variable names: `camelCase`.
- CSS classes and HTML IDs: keep existing naming (`kebab-case` or `camelCase`, in English).
- Use `const` / `let`; avoid `var`.
- Maintain the single-file constraint: no external JS or CSS files.

## Testing

- After any change, verify: rendering, timer, supersets, backup/restore, and language switching.
- Test with both `it` and `en` languages active.
