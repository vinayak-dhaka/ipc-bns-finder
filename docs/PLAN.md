# IPC → BNS Finder · Stage 2 release plan

**Ship all three tabs on GitHub Pages by 15 Dec 2026, targeting 20:00 IST.** Budget 12 working hours across all eight stages. Serve plain HTML, CSS, ES modules and checked-in JSON. Search and conversion run in the browser. The site needs no backend, API keys or runtime dependencies. Use Node 24 for every project script and test.

## 1. Mapping records and evidence

Index each relationship from **both** Acts. A record has an ID, searchable subject, comparison status and source readings. Each reading groups links (“legs”) by relationship kind. Its IPC and BNS keys retain subsections, suffixes and named parts. Whole-section searches include all parts. Qualified searches label any broader fallback.

| Kind | Lookup rule |
|---|---|
| `one` | One provision on each side, at the stated precision. IPC 420 → BNS 318(4). |
| `split` | Return the complementary legs with their roles. IPC 498A → 85 (offence) and its Explanation → 86 (definition). |
| `conditional` | Return the alternatives with **or**. IPC 506 → 351(2) or 351(3). Leave branch selection to the reader. |
| `consolidated` | Several IPC keys share one BNS target. Index all eleven members of BNS 179 individually and preserve the printed ranges. |
| `new` / `deleted` | Allow an empty IPC side for a new BNS provision, or an empty BNS side for an explicitly deleted IPC provision. Preserve the guide's marker or printed blank. “New” describes the provision. |

Evidence uses **[source, one-based PDF page, exact IPC citation text, exact BNS citation text]**. Preserve punctuation, ranges, qualifiers and wraps. For cross-page rows, store each page's fragments separately. `change` holds the CAPT comparison cell or a reviewed paraphrase, with `null` for an unavailable summary. Source keys identify the bundled guides. [C · CAPT](../data/source/bns-ipc-comparison-capt.pdf) · [U · UP Police](../data/source/bns-ipc-comparative-uppolice.pdf)

```json
[
  {
    "id": "ipc-498a", "subject": "Cruelty by husband or relative", "comparison": "agree",
    "readings": [{"kind": "split", "legs": [
      {"ipc": ["498A"], "bns": ["85"], "role": "offence", "change": "No change.",
       "evidence": [["C", 10, "498A", "85"], ["U", 6, "498A.", "85."]]},
      {"ipc": ["498A Explanation"], "bns": ["86"], "role": "definition", "change": "The IPC explanation becomes the definition in BNS 86.",
       "evidence": [["C", 10, "498A\nExplanat\nion", "86"], ["U", 6, "498A. Explanation", "86."]]}
    ]}]
  },
  {
    "id": "ipc-506", "subject": "Punishment for criminal intimidation", "comparison": "agree",
    "readings": [{"kind": "conditional", "legs": [
      {"ipc": ["506"], "bns": ["351(2)", "351(3)"], "change": "The IPC section is incorporated into BNS as subsections.",
       "evidence": [["C", 37, "506", "351 (2)/\n(3)"], ["U", 22, "506.", "351 (2), 351 (3)"]]}
    ]}]
  },
  {
    "id": "ipc-302", "subject": "Punishment for murder", "comparison": "precision",
    "readings": [
      {"kind": "one", "legs": [{"ipc": ["302"], "bns": ["103(1)"], "change": "The IPC section becomes a BNS subsection.",
       "evidence": [["C", 11, "302", "103\n(1)"]]}]},
      {"kind": "one", "legs": [{"ipc": ["302"], "bns": ["103"], "change": null,
       "evidence": [["U", 7, "302.", "103."]]}]}
    ]
  }
]
```

Use `conflict` for incompatible readings (IPC 29A) and `unlisted` for a missing link (IPC 232, 247 and 249 in UP). For omissions, record the source and pages searched. Track transcription review separately so both verified readings of a disagreement remain visible.

## 2. Extraction and reconciliation

1. Pin PDF hashes and page counts. Node 24 has no built-in PDF layout reader. Pin a Node-24-compatible **`pdfjs-dist` as the sole dev dependency** for its page-level text and coordinates. Commit the JSON and keep the extractor out of the site. [Node 24 APIs](https://nodejs.org/docs/latest-v24.x/api/) · [PDF.js text items](https://mozilla.github.io/pdf.js/api/draft/api.js.html)
2. Extract CAPT first, pp. 1–37 (p. 38 is attribution). Separate all four columns by position. Join wrapped identifiers within their cell and keep raw fragments. For “Ditto”, cite the preceding substantive summary or flag the row. Cross-check against all 23 UP pages, including deletions after BNS 358. Strip repeated headers, retain change labels and group IPC entries sharing a BNS cell.
3. Join rows across pages only when column alignment and section boundaries agree. Check UP's theft row on pp. 17–18 and preserve **Explanation** as the parent of the numbered items under 178 on p. 11. Compare qualifiers and individual range members. Start with the [Stage 1 discrepancies](01-understand.md).
4. Queue ambiguous joins, unexplained blanks, malformed ranges, orphan qualifiers, source differences and section gaps with a reason and page links. Inspect the PDF, key corrections to its hash and row, then regenerate. Count each BNS section 1–358 and UP deletion row as covered, partial or pending. Withhold unverified links.

## 3. Planned files

| File(s) | Responsibility |
|---|---|
| `index.html`, `styles.css`, `js/app.js` | Three accessible tabs, input handling and one shared renderer for mappings, summaries and evidence. |
| `js/citations.js`, `js/lookup.js` | Parse citation spans and normalize keys. Build forward, reverse and keyword indexes over the same records. |
| `data/source/*.pdf`, `data/sources.json` | Original PDFs, source IDs, relative paths, hashes and page counts. |
| `scripts/extract.mjs`, `data/review.json`, `data/mappings.json` | Reconstruct and compare rows, apply reviewed corrections, emit deterministic release data and coverage counts. |
| `test/fixtures/golden.json`, `test/{lookup,citations,integrity}.test.mjs` | Independent hand-transcribed expectations, parser cases and release gates using `node:test`. |
| `package.json`, `package-lock.json`, `.github/workflows/pages.yml` | Pin the extractor, run Node 24 checks on PRs and deploy passing main revisions. |
| `README.md`, `AGENTS.md`, `.agents/skills/verify-mapping/SKILL.md` | Publish usage and coverage, record project rules, and capture the repeatable PDF-check procedure. |

## 4. Citation parser

Parse a group, bind its Act, then look up each member. Keep the original spans, offsets, order, duplicates and group membership. Recognize full Act names and abbreviations.

| Input | Required behavior |
|---|---|
| `u/s 420/34 IPC` | Trailing IPC governs both slash-separated members. Return 420 → 318(4) and 34 → 3(5). |
| `S. 498-A IPC` | Match markers case-insensitively. Normalize `498-A`, `498‑A` and `498A` to one key. Show offence and definition. |
| `Sec. 302 of the IPC` | Accept optional punctuation and “of the”. Show CAPT 103(1) and the UP precision note. |
| `sections 323, 504 and 506 IPC` | Bind the entire list to IPC. Return 115(2), 352, and the two alternatives for 506 respectively. |
| `IPC 304-A`, `sections 323–326 IPC`, `s. 318(4) BNS` | A dash before a letter marks a suffix. A dash between whole numbers marks an inclusive range. Preserve the range span and report each member, including uncovered ones. Parentheses stay attached to the citation. |
| `s. 304 Part II IPC`, `498A Explanation IPC`, `s. 420 r/w 34 IPC` | Keep part and explanation qualifiers. Preserve “read with” as the link between two citations. |
| `s. 420 IPC / s. 318(4) BNS` | Bind prefix or suffix Act names within their own group. Stop scope at a new Act, sentence or unrelated prose. Annotate only the IPC span. |
| `302`, `s. 302`, `FIR No. 420/2023`, a year | Bare numbers, FIR IDs and dates stay untouched. Mark an explicit section with no identifiable Act as “Act unclear”. An identified IPC citation without a published mapping gets “No verified mapping”. |

## 5. Tests and golden set

Hand-transcribe these **20 lookup cases** from the cited pages, independently of extraction. Freeze targets, roles, comparison status and literal evidence. Check every BNS target in reverse and every IPC input through both search and conversion.

| Golden lookups and expected result | CAPT | UP |
|---|---:|---:|
| IPC 420 → 318(4), 421 → 320, 422 → 321 | 32 | 19 |
| IPC 34 → 3(5) | 4 | 2 |
| IPC 498A → 85 and Explanation → 86 | 10 | 6 |
| IPC 506 → 351(2) or 351(3), 504 → 352 | 37 | 22 |
| IPC 323 → 115(2), 320 → 116 (CAPT reports the grievous-hurt threshold falling from twenty days to fifteen) | 13 | 7 |
| IPC 302 → 103(1) / UP 103 | 11 | 7 |
| IPC 29A → 2(8) and 2(39) / UP pairs 2(8) with 29, marks 29A deleted and 2(39) new | 2–3 | 1–2 |
| IPC 232, 247 and 249 → 178, each unlisted by UP in that row | 19 | 11 |
| BNS 179 ← IPC 237–241, 250, 251, 254, 258, 260, 489B (all eleven) | 19 | 11 |
| IPC 378 → 303(1), with the UP continuation on the following page | 30 | 17–18 |
| BNS 304 new (snatching) | 30 | 18 |
| IPC 497 deleted, IPC 309 deleted | — | 6, 23 respectively |
| BNS 226 new (public-servant purpose). Reject an automatic IPC 309 → 226 link. | 24 | 14 |

Run `node --test` on Node 24. Parser tests assert exact spans, groups and alternatives for §4, including repeats, line breaks and an FIR/year beside a genuine citation. Integrity tests check IDs for uniqueness, valid keys and cardinality, evidence per leg, PDF paths and page bounds, CAPT provenance for summaries, and evidence for new/deleted status. Regeneration must match the committed data. Reconcile coverage against the page inventory and exclude pending links from both indexes.

## 6. Three-tab interface

- **Search** accepts IPC, BNS or a keyword across headings and CAPT summaries. Rank exact identifiers first. For an unqualified number found in both Acts, show two labelled result groups.
- **Citation converter** accepts pasted FIRs, judgments or notes. Display one result per occurrence beside the original excerpt, retaining ambiguity and source links. Keep pasted text in memory only.
- **What changed** opens from each result and also supports lookup. Show the CAPT comparison at the selected provision, including “No change” when CAPT says so. For a UP-only deletion, say “No CAPT summary available” and link the UP row.

Each result names the relationship, quotes the citations and links every supporting PDF page via `#page=N`. Use a single column on phones, labelled controls, visible focus, arrow-key tab navigation and a live result count. Test at 320 px. Display coverage and the following notice beside results.

> For study and reference only. Verify the official provision and commencement notification before relying on a mapping. The IPC may still govern earlier matters under BNS section 358.

Keep commencement separate from correspondence. Leave BNS 106(2) commencement unspecified until independently checked against a notification. [Official BNS text, §358](https://www.indiacode.nic.in/bitstream/123456789/20062/1/a2023-45.pdf#page=108)

## 7. Lifecycle and time budget

| Stage | Minutes | Codex surface or feature | Recommended reasoning effort and reason |
|---|---:|---|---|
| Understand · 14 Dec | 30 | App, completed Stage 1 | Medium — compare page layouts and identify cases that change a lookup. |
| Plan · 14 Dec | 45 | App, this plan | High — settle evidence, ambiguity and the release threshold before implementation. |
| Build · 15 Dec | 330 | CLI, `/init` and `AGENTS.md` | High — row reconstruction (165 min) and Act binding (90 min) carry most correctness risk. Reserve 75 min for UI. |
| Test | 105 | CLI and GitHub Actions | High — check the independent fixtures first, then parser boundaries and data integrity. |
| Review | 60 | CLI `/review`, then `@codex review` on the PR if connected | High — inspect disputed readings and false conversions against the linked pages. |
| Document | 30 | App and project skill `verify-mapping` | Medium — record how to verify a row, regenerate data and interpret gaps. |
| Ship | 60 | CLI and GitHub Actions → Pages | Low — deploy the tested revision and exercise all three tabs at the public project URL. |
| Automate | 15 | Codex app automation | Low — schedule a post-launch check for source revisions and queue changes for human review. |

Reserve **45 minutes** for recovery (720 minutes total). At the start of Build, verify Pages settings and test the extraction on the three example records. Run CI on pull requests. On main, deploy only passing static assets, data and PDFs using project-relative URLs. [GitHub Pages workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

## 8. Risks and cut order

1. **Review time runs short.** Drop visual polish, fuzzy matching and optional filters first. Retain plain keyword search. Defer scheduling the post-launch automation before taking time from deployment.
2. **PDF alignment consumes the data budget.** If joins still fail halfway through extraction, enter the golden relationships in the review file and verify them against the PDFs. At 165 minutes, freeze all verified records. The release floor is the 20 golden cases with published coverage counts. Keep test fixtures independent of manual entries.
3. **A mapping or qualifier is unclear.** Publish verified alternative readings side by side or return “No verified mapping”. Keep original citations, page evidence, CAPT change text, accessibility checks and the public smoke test in scope.

## 9. Definition of done

- [ ] All three tabs work on the public GitHub Pages project URL by 15 Dec 2026. On a phone and with keyboard alone, find IPC 420, reverse-search BNS 179, search “cruelty”, convert a mixed-Act list and open a CAPT change summary.
- [ ] Every published leg has page-linked evidence and exact citation text on each available side. New, deleted, conditional and disputed results display their status. Coverage and the legal notice are visible.
- [ ] All 20 golden cases, parser cases and integrity checks pass under Node 24 locally and in CI. Pasted text stays in the browser. A clean checkout reproduces the published data.
- [ ] Open a PDF link from the live site, verify its page and printed citations, and record the public URL, release revision, dataset coverage and remaining review items in the README.
