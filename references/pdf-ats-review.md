# Module B — Review actual CV PDF bytes and presentation

**Read when:** asked to inspect a CV PDF's extractability, reading order, page count, typography, margins, clipping, visible text, metadata or ATS-oriented structure. This module does **not** generate a PDF, edit its claims or certify compatibility with any ATS product.

## Authorized inputs

- Exact authorized PDF bytes, rather than only a filename or claimed exported version.
- Expected SHA-256 **if provided**, document language, layout constraints and intended approved content outline.
- Matching Module A content review when available, plus any legitimate source revision or document ID.
- Tools already available in the host for **offline** hashing, PDF text extraction and rendering; tool names/versions where knowable.

**Never access local documents without permission**, upload a CV to a remote service, install parsers or invoke a paid API solely to complete this review. If a required tool or input is missing, mark its associated check `NOT_VERIFIED` and offer a bounded partial report.

## Exact-artifact workflow

1. Identify the authorized PDF artifact and its format constraints. Compute SHA-256 **from the actual bytes** if the host can access them. A stated hash or filename is not enough.
2. Compare to an **independently supplied expected hash**, if any. `PASS` only if a real computation matches it; `FAIL` on mismatch; `NOT_VERIFIED` if comparison cannot be performed. On mismatch, stop treating the artifact as the intended version and do not clear downstream checks.
3. Extract text **page by page** from that PDF using available offline tools. Keep tool and version information. When tools permit, compare **native/content-stream reading order** with **coordinate/geometric-sorted reading order**; one may fail while the other passes. Do not infer a text-layer result from HTML, screenshots or a model preview.
4. Render **the same bytes** for visual inspection, if tools permit. Page images from an earlier revision do not validate the current PDF. Check every page, not just the first.
5. Compare extracted reading order, visible text and the approved content outline. Note **page and region**, method and observable consequence for each defect. A PDF can visually look fine while extracting badly, or extract correctly while visibly clipping content.
6. If a revised artifact is supplied and a new review authorized, compute its new identity and repeat extraction and rendering. Do not silently patch, regenerate, replace or overwrite the original artifact.

## Checklist and evidence standard

| Check | What actually supports it |
| --- | --- |
| Artifact identity | Real-byte SHA-256 and comparison with expected hash when supplied; extraction/render bound to the same version |
| Pages and layout | Actual page count; compare to **user-supplied** target, not a universal one-page rule; column/section order and hierarchy |
| Text extraction/order | Page-by-page extracted text compared to visible content: heading/section order, contact fields, role/employer/date association and bullet ordering; distinguish native and geometry-sorted extraction when both run |
| Text integrity | Missing/duplicated characters, joined/split words, accent/Unicode loss, currencies, values, numbers, dates, section breaks and bullet boundaries |
| Evidence adjacency | Role-relevant terms adjacent to their real supporting statements; no unsupported title, invented metric, hidden text or keyword stuffing |
| Typography | Legible text at ordinary reading size, coherent hierarchy, margins, spacing, alignment, contrast and consistent bullet formatting |
| Visual defects | Clipping, overlap, missing/garbled glyphs, crowded edges, truncated dates/contact details and unexpected line breaks, with page/region |
| Metadata/links | Unexpected personal data in metadata; displayed link destinations checked **without opening them**. An inspection can succeed while a property (e.g. tagged PDF) is absent; record the observation separately from any required conformance check |
| Optional image | Photo only where user authorized and the selected format permits it; never a substitute for essential extractable text |

A single-column, one-page CV may be an explicit format requirement, but cannot be imposed on every candidate or document. Text presence by itself does not establish correct extraction order or visual quality. An HTML/template validator does not substitute for checking the **final PDF bytes**.

## Failure and output

- Report a checksum mismatch or directly observed defect as `FAIL` **for that specific check**, with the relevant page/region and minimal diagnostic evidence. **An inspection completed successfully is not equivalent to the inspected property being acceptable.** Define check IDs precisely (e.g. `metadata_inspection_performed` versus `required_semantic_tags_present`).
- If bytes are missing, `artifactSha256: null`, `checksumComparison: NOT_VERIFIED`, `tools: []` (unless another tool actually ran), and all byte-dependent checks `NOT_VERIFIED`.
- If extraction ran but rendering did not, report extraction results and mark visual checks `NOT_VERIFIED`; the converse also applies. **Do not turn absent dates, bullets, employers or tags in a deliberately minimal synthetic fixture into defects or blockers unless the approved outline or user constraints require them.** If the absence prevents testing a particular association, label that association `NOT_VERIFIED`.
- Never state that the file is universally ATS-safe, recruiter-ready, visually polished, or approved to submit. If an upstream workflow already reports a limited PDF `PASS`, do not inflate its meaning.
- Provide a corrective **review suggestion** only; Module A owns content and claim changes, and no module grants permission to rewrite or replace the PDF.

**Return:** actual hash (or `null`), expected hash (or `null`), checksum comparison, executed tools/versions, page-scoped checks and **separate blockers, risks and unknowns**, plus the mandatory advisory review envelope in [the shared contract](output-contract.md). On multi-PDF review, use a separate artifact/check record for each PDF; do not claim a comparison without having both artifacts.

### Synthetic illustration (not an inspected artifact)

A hypothetical page shows `Product Manager — équipe de 4` but its hypothetical extraction reads `ProductManager` and assigns the job date to the next role. **Do not record this example as an observed defect.** Without supplied PDF bytes and actual tool execution, mark artifact identity, reading order and visual inspection `NOT_VERIFIED`.
