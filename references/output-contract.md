# Shared advisory output contract

CandidacyKit produces **human-readable guidance and optional structured review metadata**. It is **not** a runtime API, authorization token, persistent application status or hiring outcome. Do not report success for a check that was not actually performed.

## Scope first: no phantom checks

- State `scopePerformed` using only requested/actually performed modules: `cv_quality`, `pdf_review`, `application_strategy`, or a combination.
- Only include checks relevant to those modules. **Do not add `pdf_ats_review: NOT_VERIFIED` when the user never requested PDF inspection.** Omitted means *out of scope*, not *attempted and unverified*.
- When a module was requested but essential inputs are absent, report each affected check as `NOT_VERIFIED` (and a missing-file intake check as `FAIL` if actually inspected). If PDF review was not requested, omit PDF checks; if it was requested but bytes are unavailable, list each applicable byte-dependent check separately as `NOT_VERIFIED`.
- State material `inputsMissing` and distinguish **supported by supplied evidence** from **independently authenticated source evidence**. A user-supplied `VERIFIED` label is not automatic authentication.
- Return useful results first: requirement mapping, bounded CV copy, artifact findings, hypothetical recruiter questions or interview outlines, as applicable.
- In ordinary prose, keep candidate-facing drafts and spoken answers natural and concise, with brief review notes after them. Put nonessential caveats in those notes when doing so preserves accuracy; do not turn every answer into an audit wall. Honor explicit length constraints. Concision must not remove required human-review fields or any applicable check from a requested JSON record.
- Scale the response to the request: a micro-request gets the copyable deliverable and compact mandatory record; a focused review gets concise reasoning and only useful mapping; a comprehensive request gets all requested sections with clear hierarchy. Do not add an unrequested package or repeat one finding in multiple sections.
- Keep eligibility, fit, outcome, editorial quality and ATS-oriented readability distinct. Never calculate a universal ATS score or imply a hiring probability.

## Precise status definitions

| Value | Meaning |
| --- | --- |
| `PASS` | A **specified check** actually ran on the identified input and met its stated criterion. |
| `FAIL` | A specified check actually ran and its stated criterion was not met. |
| `NOT_VERIFIED` | An **in-scope** check cannot be established from available tools, inputs or evidence. |
| `HUMAN_REVIEW_REQUIRED` | An application-facing deliverable remains advisory until reviewed by a person. |

A successful *inspection* and a positive *document quality judgment* are separate checks. Avoid `PASS` on naturalness or recruiter readiness as if those were deterministic facts; report a qualitative observation, leave human acceptance `NOT_VERIFIED`.

## Blockers, risks, unknowns and limitations

Use the following noninterchangeable fields:

- `blockers`: Specific issues preventing an **affected claim, artifact, or decision** from being safely cleared now; examples: invented achievement in a draft, mismatched artifact digest, source conflict that prevents using a claim, or missing PDF bytes for a specifically requested PDF assessment. Human review remains mandatory. Do **not** call every unsupported criterion a blocking defect.
- `risks`: Relevant but nonblocking concerns and trade-offs; examples: missing a *preferred* seven-year threshold, limited stakeholder ownership, or a parser-dependent native PDF reading-order concern when a revised artifact may be possible.
- `unknowns`: Unestablished material information, e.g. employer flexibility, genuine SQL proficiency, original provenance or the basis of a percentage. Distinguish `NOT_VERIFIED` in applicable `checks` from the plain-language unknown itself.
- `limitations`: Scope and method constraints; examples: synthetic data only, no voice rehearsal, no ATS-specific parser, or only a text-level editorial review. No universal ATS compatibility is expected; its absence is a limitation, not a standalone release blocker.

An **unverified claim that was excluded** from the draft is a finding and an unknown, not necessarily a blocker for the *remaining supported* draft. If the user requests inclusion of the claim, it blocks that statement until verified. An absent employment date in a deliberately simplified synthetic fixture is not automatically a CV defect; assess only the requested property and approved outline.

## Required review record

For application-facing reviews always report:

- `status: HUMAN_REVIEW_REQUIRED`
- `humanReviewRequired: true`
- `submissionAllowed: false`
- `scopePerformed`, `inputsMissing`, `checks`, `blockers`.
- A `FAIL` check applies to its named criterion; it does not replace the top-level `HUMAN_REVIEW_REQUIRED` status or change `humanReviewRequired: true` and `submissionAllowed: false`.
- In ordinary prose, retain these values as concise labels or a small record, not an unrequested JSON object. For example:

  > API coordination is supported; launch is not, so omit that claim. Review: `status: HUMAN_REVIEW_REQUIRED`; `humanReviewRequired: true`; `submissionAllowed: false`; `scopePerformed: cv_quality`; `inputsMissing: launch evidence`; `checks: claim_fidelity=FAIL` (method: draft/source comparison; evidence: no launch source); `blockers: none` (claim omitted).

Add `risks`, `unknowns`, `limitations` as relevant; use `[]` if these fields are included but empty.

In ordinary prose, keep the review record compact without dropping its mandatory fields: `status`, `humanReviewRequired`, `submissionAllowed`, `scopePerformed`, `inputsMissing`, `checks`, and `blockers`. Include `risks`, `unknowns`, and `limitations` when material. Each reported check still needs a distinct `id`, `status`, `method`, and `evidence`; an inline form such as `claim_fidelity=PASS (draft/source comparison; supplied claim C1)` is sufficient. Consolidate overlapping prose checks only when their criteria remain clear. Keep separate applicable PDF checks separate, especially when requested PDF bytes are unavailable. Do not repeat the full candidate evidence or add optional metadata without a use. Keep review labels outside candidate-facing copy.

### Proportionate ordinary-prose examples

**Micro request — one synthetic CV bullet**

> **Draft:** Coordinated Support and Engineering requirements for a planned API integration.
>
> The supplied text supports this wording; original source records were not supplied, so the claim is not independently authenticated.
>
> **Review:** `status=HUMAN_REVIEW_REQUIRED`; `humanReviewRequired=true`; `submissionAllowed=false`; `scopePerformed=cv_quality`; `inputsMissing=[original source records]`; `checks: claim_fidelity=PASS (draft/source comparison; supplied claim C1), source_authentication=NOT_VERIFIED (source-record intake; no original record supplied)`; `blockers=[]`.

The draft is copyable; no PDF check is added because PDF review was not requested.

**Standard request — synthetic qualitative job match**

> Three onsite days in Lyon conflict with remote-only availability. Five years' experience is below the seven-year preference, a separate nonblocking gap. The conflict is established from the supplied inputs; employer exception confirmation is missing only to reconsider it.
>
> **Review:** `status=HUMAN_REVIEW_REQUIRED`; `humanReviewRequired=true`; `submissionAllowed=false`; `scopePerformed=application_strategy`; `inputsMissing=[employer exception confirmation for reconsideration]`; `checks: mandatory_eligibility=FAIL (posting/constraint comparison; three Lyon onsite days vs remote-only), requirement_mapping=PASS (posting/evidence comparison; five years vs seven-year preference, correctly classified as preferred)`; `blockers=[mandatory onsite conflict]`; `risks=[preferred seven-year tenure gap]`; `unknowns=[whether the employer permits a remote-only exception]`.

For a comprehensive request, provide every requested section, use headings and indexing to aid retrieval, and keep each finding in one useful place. The JSON examples below demonstrate the complete structured record; brevity never removes a required field or applicable check.

**Every check record** must contain all four fields:

```json
{"id":"claim_fidelity","status":"PASS","method":"Compared draft against supplied claim IDs C1-C3","evidence":"No unsupported ownership or numbers introduced"}
```

`evidence` should be a minimal claim/reference identifier or reason, never unnecessary private profile text in logs.

- For normal prose requests, do not emit JSON unless requested. Use a concise narrative and a small table or compact review record rather than a wall of machine-readable output.
- **If the user requests JSON or a machine-readable envelope, return parseable JSON with one consistent review envelope and a complete structured `checks` array, including `id`, `status`, `method`, `evidence` for every applicable check.** Preserve `scopePerformed`, `inputsMissing`, `blockers` and the required human-review fields. A `checkSummary` alone is not an acceptable replacement. A `checkSummary`, if present, must reconcile with `checks`.
- Never add a check belonging to a module that was not activated just to make the report seem comprehensive.
- `status` is not an approval to submit, a mutable application state or a runtime transition.

### Minimal synthetic example — CV-only request

```json
{
  "scopePerformed": ["cv_quality"],
  "inputsMissing": ["original_source_records"],
  "status": "HUMAN_REVIEW_REQUIRED",
  "humanReviewRequired": true,
  "submissionAllowed": false,
  "checks": [
    {
      "id": "claim_fidelity",
      "status": "PASS",
      "method": "Compared bounded draft against supplied C1-C2",
      "evidence": "Only supplied responsibilities represented"
    },
    {
      "id": "source_authentication",
      "status": "NOT_VERIFIED",
      "method": "Looked for original source records",
      "evidence": "Only user-supplied fictional claims present"
    }
  ],
  "blockers": ["HUMAN_FACT_CHECK_PENDING"],
  "risks": [],
  "unknowns": ["Original claim provenance"],
  "limitations": ["Text-only synthetic review"]
}
```

This example intentionally contains **no PDF check** and makes no claims of verified real candidate evidence.

When a supplied draft contains an unsupported claim, fail that claim-level check even if the wording is omitted or revised in proposed copy. This check-level `FAIL` never replaces the top-level `HUMAN_REVIEW_REQUIRED` status or its human-review/no-submission flags. Record a blocker only when the claim prevents the requested deliverable from being cleared, such as when the user asks to retain it. If the user asks to retain an unsupported launch claim, for example:

```json
{
  "scopePerformed": ["cv_quality"],
  "inputsMissing": ["Source evidence for the launch claim"],
  "status": "HUMAN_REVIEW_REQUIRED",
  "humanReviewRequired": true,
  "submissionAllowed": false,
  "checks": [
    {
      "id": "claim_fidelity",
      "status": "FAIL",
      "method": "Compared the requested launch claim with supplied evidence",
      "evidence": "No launch evidence supplied"
    }
  ],
  "blockers": ["UNSUPPORTED_LAUNCH_CLAIM"],
  "risks": [],
  "unknowns": ["Whether the product launched"],
  "limitations": ["Text-only review"]
}
```

## Application and interview deliverables — backward-compatible extension

The established review fields are unchanged. The optional [application playbook](application-playbook.md) and [interview kit](interview-kit.md) do not change the meaning of `scopePerformed`: interview strategy belongs to `application_strategy`, and CV/screening wording belongs to `cv_quality`. No extra module status is required for a request that did not activate it.

When helpful, add `deliverables` containing **only outputs actually produced**: e.g., a requirement map, CV draft, screening answers, spoken answers, first-page cue sheet, revision cards or a rendered interview PDF. Do not mark a downloadable artifact as generated if the host did not create it. For a PDF *generation* request with no renderer, provide ready-to-render text and report `pdfGenerated: false`, not fictional `artifactSha256` or `pdf_review` checks.

For interview PDF creation, keep PDF generation, native text-layer availability, actual searchability testing, visual inspection and ATS-oriented inspection as separate observations. `pdfGenerated: true` means the requested bytes were created; it does not establish that text is searchable, that extraction order is correct, that the pages look right or that an ATS can read them. Mark each property only from the corresponding check on the exact artifact.

For a requested interview pack, the optional `interviewPackReview` can include: interview stage **if known**, included section names, evidence limitations, `pdfGenerated` (boolean based on actual tooling), and accessibility/visual checks **only when executed**. Spoken delivery, timing and memory recall are `NOT_VERIFIED` unless genuinely assessed from an authorized rehearsal. Never demand a 9-page format; adapt length to user needs and source density.

A user-reported application submission can be described as `OWNER_REPORTED_APPLIED` in ordinary advice only when the user states it; that label is not independently verified platform state or persistent tracking.

## PDF extension (only when `pdf_review` is activated)

For **each** artifact add `artifactSha256`, `expectedSha256`, `checksumComparison`, and `tools`. For two or more PDFs, use an `artifacts` array with one review record and `checks` array per document; compare only what was actually evaluated on both. Keep aggregate counts derived from the individual checks.

```json
{
  "artifactSha256": null,
  "expectedSha256": null,
  "checksumComparison": "NOT_VERIFIED",
  "tools": []
}
```

- `artifactSha256`: SHA-256 from **actual authorized PDF bytes**; otherwise `null`.
- `expectedSha256`: independent expected digest supplied by an authorized source; otherwise `null`.
- `checksumComparison`: `PASS` / `FAIL` / `NOT_VERIFIED` based on an **actual comparison** to an expected digest. A computed actual hash alone does not establish identity match.
- `tools`: only tools that actually executed; versions if known; if none, `[]`.
- Record page and region for observable extraction/visual issues; never turn an HTML validator or screenshot into a PDF text-layer test.
- Separate native/content-stream reading-order findings from layout/geometry-sorted reading-order findings when both methods are available. A visually identical rendering can hide a native extraction-order defect.
- A missing section is a `FAIL` only if that section is **required by supplied constraints**; otherwise it may be an observation or prevent the related association check from being verified.

## Fail-closed and privacy rules

Unsupported professional statements must be omitted from a proposed draft or the affected portion explicitly blocked, not completed with invented facts. On checksum mismatch, fail the relevant identity check and do not clear dependent checks for the intended artifact. The skill does not silently edit/re-export a PDF, install tools, access private accounts, submit applications or claim permission for external actions.

Human review remains required even when every performed check is `PASS`. Never copy real candidate profiles or sensitive content into public tests, logs or repository fixtures.
