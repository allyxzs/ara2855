# Contributing to ARA 2855 — Historian · Inventions

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** notes and research stay on the user's device. Do not add accounts, trackers, analytics, or server dependencies without discussion.
- **Evidence first:** historical claims about inventions need sources — patents, archives, museum records, or peer-reviewed work. Mark contested attribution honestly.
- **i18n parity:** every user-facing string, README section, guide paragraph, and scenario must exist in English, Português (pt-BR), and Español with the same facts. Never update one language alone.
- **Accessibility:** keyboard navigation, ordered headings, sufficient contrast, and alt text for artefact images.

## Development
1. Open `index.html` directly in a browser — no build step.
2. Make focused changes; keep the single-page, offline-friendly design.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

4. Check the page in all three languages and at mobile width.
5. Update `CHANGELOG.md` and, when behaviour changes, `docs/guide.md` and `examples/scenarios.md` in EN/PT/ES.

## Pull requests
- Use a clear title and explain the historical sources behind content changes.
- Keep commits small and topical.
- Confirm `node tests/run.mjs` passes and CI is green.

## Content guidance
Prefer primary sources, distinguish inventor from improver and manufacturer, give dates with context, and avoid lone-genius myths. When evidence is thin, say so.
