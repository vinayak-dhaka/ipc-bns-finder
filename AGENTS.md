# Repository Guidelines

## Project

IPC → BNS Finder is a planned reference tool for lawyers, police, and students who encounter Indian Penal Code (IPC) citations. It will let readers search either Act, find Bharatiya Nyaya Sanhita (BNS) counterparts in pasted text, and see what changed. The CAPT and UP Police tables supply the evidence. `docs/01-understand.md` documents where their readings differ.

## Stack

The plan calls for static HTML, CSS, and JavaScript (ES modules) on GitHub Pages, with no runtime dependencies. Use Node 24 for scripts and tests, with `node:test` as the test runner. The sole allowed dev dependency is `pdfjs-dist`, for PDF extraction only.

## Module map

| Purpose | Files |
| --- | --- |
| Project docs and original tables | `README.md`, `AGENTS.md`, `docs/PLAN.md`, `docs/01-understand.md`, `data/source/*.pdf` |
| Interface (planned) | `index.html`, `styles.css`, `js/app.js` |
| Parsing and lookup (planned) | `js/citations.js`, `js/lookup.js` |
| Source metadata and extraction (planned) | `data/sources.json`, `scripts/extract.mjs` |
| Reviewed corrections and generated mappings (planned) | `data/review.json`, `data/mappings.json` |
| Fixtures and tests (planned) | `test/fixtures/golden.json`, `test/{lookup,citations,integrity}.test.mjs` |
| Dependencies and deployment (planned) | `package.json`, `package-lock.json`, `.github/workflows/pages.yml` |
| Mapping verification procedure (planned) | `.agents/skills/verify-mapping/SKILL.md` |

## Commands

Project commands are planned until `package.json` exists.

- (planned) `node scripts/extract.mjs` regenerates mapping data.
- (planned) `node --test` runs the test suite.

## Rules

- Read `docs/PLAN.md` before every task. Stay within its scope.
- Never modify anything in `data/source/`.
- Generate `data/mappings.json` only through the extractor. Never hand-edit it. Record manual corrections in `data/review.json` and cite the source PDF and page.
- For every mapping, keep the relationship type, source PDF, one-based page, and exact citation text from each available side. Preserve conflicting readings separately.
- Write or update tests before changing behaviour. All tests must pass before every commit.
- Never present a mapping as legal advice. Keep the plan’s disclaimer visible beside results.
- Ask before adding any dependency other than `pdfjs-dist`.
- Prefix commits with `stage(<stage>):`. Use `understand`, `plan`, `build`, `test`, `review`, `document`, `ship`, or `automate`.
- Never commit secrets, tokens, or personal email addresses.
