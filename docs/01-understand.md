# Stage 1 – Understand · Model: GPT-6.2 Astra · Effort: Medium (analysis) · Date: 2026-12-14

**I’d use CAPT as the primary extraction source and UP Police to check coverage, especially deleted IPC sections.** Both PDFs are BNS-first and text-extractable. The main data-design decision is to store a relationship between *parts of provisions*. A dictionary with one BNS number per IPC number would already give incomplete answers for IPC 498A and 506.

## I am sure

### 1. How the PDFs are structured

Page references below count from the first PDF page.

| Source | Structure and ordering | Page layout and extraction |
|---|---|---|
| CAPT Bhopal | Four columns in BNS order from 1 through 358. They contain the BNS section/subsection, subject, IPC section, and comparison summary. The summary often explains what moved or changed. | 38 portrait US Letter pages. The table ends on p. 37. Page 38 contains only the attribution. Text extracts directly without OCR. Narrow identifier columns wrap, sometimes putting `103` and `(1)` on separate lines. |
| UP Police | Two main columns in BNS order from 1 through 358. Each side combines the citation with its heading. Chapter bands, change labels, new provisions and deleted IPC rows are interspersed. Further deletions appear after BNS 358. | 23 portrait A4 pages with repeated column headings. Text extracts directly without OCR. One BNS cell can face several IPC entries, and a row can continue on the next page. The final note identifies NCRB’s Sankalan table as its source and describes the table as reference material. |

[CAPT source](../data/source/bns-ipc-comparison-capt.pdf)

[UP Police source](../data/source/bns-ipc-comparative-uppolice.pdf)

### 2. Mapping patterns and agreements

| Pattern, read IPC → BNS | What the two PDFs show | CAPT / UP Police |
|---|---|---|
| One-to-one at subsection level | **420 → 318(4)** for cheating and dishonestly inducing delivery of property. Returning only `318` loses the distinction from the other cheating provisions. | p. 32 / p. 19 |
| One IPC section split by function | **498A → 85** for the offence and **498A Explanation → 86** for the definition of cruelty. A search for the whole IPC section should surface both and label their roles. | p. 10 / p. 6 |
| One IPC citation with conditional alternatives | **506 → 351(2) or 351(3)**. A bare `506` does not say which punishment branch applies. | p. 37 / p. 22 |
| Several IPC sections consolidated | **237–241, 250, 251, 254, 258, 260 and 489B → 179**. CAPT groups the eleven citations. UP Police lists them individually. | p. 19 / p. 11 |
| New BNS section | Both mark **BNS 304, snatching**, as new. `New` describes the standalone section. It does not establish that the underlying conduct was previously lawful. | p. 30 / p. 18 |
| Deleted IPC section | UP Police explicitly marks **IPC 497, adultery**, as deleted on p. 6 and **IPC 309, attempt to commit suicide**, as deleted on p. 23. Both tables separately mark **BNS 226**, which requires the purpose of compelling or restraining a public servant, as new. An automatic `309 → 226` would discard that condition. | BNS 226 on p. 24 / p. 14 |

### 3. Three differences that would change a lookup result

| Lookup | CAPT | UP Police |
|---|---|---|
| **IPC 29A, electronic record** | Treats IPC 29 and 29A as incorporated into **BNS 2(8)**. It also links 29A to **2(39)** and explains the broadened scope. pp. 2–3 | Pairs **2(8)** with IPC 29, marks **29A deleted**, and labels **2(39) new**. pp. 1–2 |
| **IPC 302, punishment for murder** | Gives **103(1)** and separately identifies **103(2)** as an addition. p. 11 | Gives **103** against IPC 302, with a change label. It omits the subsection distinction in this row. p. 7 |
| **IPC 232, 247 and 249, coin offences** | Includes all three in the ranges assigned to **BNS 178**. p. 19 | Its BNS 178 entry lists related IPC provisions, including 231, 246 and 248, but omits 232, 247 and 249. p. 11 |

These differences have distinct consequences. For 29A, the sources classify the relationship differently. For 302, they agree on the parent section but differ in precision. For the coin offences, one source supplies links the other leaves unlisted. An unlisted link should retain the status **unlisted in this source**.

### 4. Which source to use

**CAPT is the better starting point for an IPC → BNS dataset.** Its dedicated identifier columns make extraction easier to audit, and its commentary explains distinctions the finder needs to display, such as the offence versus the explanation in IPC 498A. UP Police is particularly valuable for explicit deletions and for checking CAPT’s compressed IPC ranges against individually named provisions.

I’d retain the source, PDF page, exact citation on each side, and relationship for every mapping. That permits separate results for `498A` and `498A Explanation` and preserves both readings of `29A`. For disputed entries, verify the provision text before presenting a definitive result. [Official BNS text on India Code](https://www.indiacode.nic.in/bitstream/123456789/20062/1/a2023-45.pdf)

### 5. Citation-parser edge cases

| Input | Expected interpretation |
|---|---|
| `u/s 420/34 IPC` | Two IPC citations, **420 → 318(4)** and **34 → 3(5)**. Apply the trailing `IPC` to both. Preserve that they were cited together. |
| `S. 498-A IPC` | Normalize `498-A`, `498A` and `498‑A` to the same identifier. Return **85** for the offence and **86** for its definition. |
| `Sec. 302 of the IPC` | Accept the intervening words `of the`. Return **103(1)**. |
| `sections 323, 504 and 506 IPC` | Apply `IPC` to the entire list. Return **323 → 115(2)**, **504 → 352**, and **506 → 351(2) or 351(3)**. Preserve the uncertainty on the last item. |

Also distinguish a suffix (`304-A`), a range (`323–326`), and a subsection (`318(4)`). Preserve qualifiers such as `Part II`, `Explanation`, and `r/w` (“read with”). In mixed text such as `s. 420 IPC / s. 318(4) BNS`, bind each citation to its own Act. A bare `302`, an FIR number containing a slash, or a year needs context before conversion.

### 6. Risks that can make the data wrong

- **Extracting lines as rows.** In UP Police, `303. Theft` and IPC 378 appear on p. 17, while `303(1)` continues on p. 18. CAPT splits subsection identifiers across lines and puts other section numbers in the commentary. Use column positions and page continuity when reconstructing rows.
- **Confusing explanations with subsections.** UP Police places `178 (1)` through `178 (5)` under an **Explanation** label on p. 11. Flattening those labels into ordinary statutory subsections would manufacture misleading citations.
- **Treating correspondence as legal equivalence.** CAPT pairs IPC 320 with BNS 116 but records a change from twenty days to fifteen in the grievous-hurt definition (p. 13). A correct number can still produce a wrong answer if the app implies the legal test stayed the same.
- **Applying a lookup as a change of governing law.** Both guides predate 1 July 2024 and flag a commencement exception for BNS 106(2). Store commencement separately and verify it against notifications. BNS 358 also preserves specified IPC liabilities, penalties and proceedings. A historical citation should remain visible alongside its BNS correspondence. [BNS §358, repeal and savings](https://www.indiacode.nic.in/bitstream/123456789/20062/1/a2023-45.pdf#page=108)

## I suspect

The 29A discrepancy likely reflects two editorial questions. UP Police appears to track whether the old standalone provision survives, while CAPT tracks where its subject matter went. The PDFs establish the different labels. They do not establish the editors’ intent. I would retain both readings pending legal review. The three differences above are verified examples, not an exhaustive discrepancy count.

I changed no files.
