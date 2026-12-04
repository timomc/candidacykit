# Application Playbook — Opportunity-to-application, with a human gate

**Read when:** the user requests an end-to-end application review, apply/no-apply advice, CV tailoring plus screening questions, a concise recruiter message, compensation positioning, or an application preparation pack. This is an optional reference shared by [CV quality](cv-quality.md) and [application strategy](application-strategy.md), not an autonomous job agent.

## Contract and scope

Work only from supplied, current job requirements, candidate evidence and stated constraints. A complete evidence-based comparison requires a sufficiently specific posting and claim/reference IDs; source authentication requires actual underlying source records, not a text label that says VERIFIED. An incomplete opportunity supports a **partial** recommendation, not a fictitious eligibility PASS.

If a pre-existing eligibility/MATCH decision is supplied, carry it forward with its original scope, status and basis. Do not secretly recompute it, convert a preferred criterion into a requirement or override an upstream deterministic decision. A new qualitative mapping may be produced when no such result is supplied but must be labeled advisory.

## Stage 1 — Opportunity triage

Make a compact mapping, one row per *distinct* requirement:

`requirementId | exact requirement | mandatory/preferred/unknown | evidenceId | direct/adjacent/unsupported/unknown | consequence`.

Preserve the wording used by the actual vacancy. Mandatory availability, location, authorization, language or credential conflicts are decision barriers when genuinely supported by the posting and user facts. Preferred tenure gaps are risks, not eligibility blockers. Missing evidence is unknown, not proof of absence; when an essential condition is unknown, do not claim complete eligibility.

Provide:
- Relevant strengths: distinct, traceable contributions across career episodes, including prior roles when pertinent.
- Explicit blockers, risks, unknowns and questions worth verifying with the recruiter.
- `APPLY`, `CONSIDER`, `DO_NOT_APPLY`, or `INSUFFICIENT_INFORMATION` as a **recommendation**, not a submission decision or an objective success score.
- Reasonable counterfactuals: what fact or constraint would change the recommendation. Do not recommend concealing a mandatory mismatch.

## Stage 2 — Evidence-ranked application story

Select 2–4 distinctive proof pillars that match actual requirements. Prefer verified responsibility and impact, then transparent collaboration and adjacent experience. Use **problem → applicant's action → collaboration → supported evidence/outcome** when the source provides those elements. An impressive verb must reflect actual ownership, not upgrade coordination to leadership.

Build the document in the requested language using the applicable source-language rules in [CV quality](cv-quality.md). For a **requested one-page ATS-oriented CV**, optimize distinct contributions, relevance and white space within one page, while retaining truthful dates, titles, education, meaningful skills and language ability. If it cannot fit readably, **flag a length/coverage trade-off** rather than omit essential evidence, shrink illegibly or claim the rendered PDF passed.

Offer a short personalized message only when asked: select nonduplicative evidence, show a real connection to the role and preserve confirmed motivation, availability and compensation. Never invent employer research or personal enthusiasm. Do not insert internal claim IDs, source notes or audit status vocabulary into the actual CV/message.

## Stage 3 — Screening-form answers

When the user provides screening questions:
1. Copy the exact question, requested language, any word/character limit and whether a binary condition needs an evidence-backed yes/no.
2. Draft a first-person answer that directly answers the question, with one or two strongest supported examples; use specific actions instead of generic skills labels.
3. Respect the **actual** length and format constraints, checking counts only when measured. If a qualification, salary, eligibility condition, degree, tool proficiency, date or ownership is unknown, flag it for human input instead of guessing.
4. Present one polished answer with an optional shorter alternative if it would help. Distinguish the submission-ready phrasing from reviewer caveats.
5. Never enter the responses in an external form, submit, click Apply or send the message.

## Stage 4 — Compensation and contract positioning (only when requested)

Distinguish a fixed salary range, contract day rate, compensation structure and location/currency. The user can supply targets and constraints; observed market ranges require explicitly authorized, dated sources or host-enabled research. Without those, provide a **negotiation framing**, not invented market rates or numerical guarantees. Label gross/net and annual/monthly units; never silently convert a freelance rate to salary without assumptions.

## Stage 5 — Pre-use review and owner tracking

Check factual fidelity, source language, job criterion classification, distinct contribution coverage, personal versus team scope, numbers/units, grammar/idiom and the given format. For a CV PDF, execute separate real-byte [PDF checks](pdf-ats-review.md) only when requested or genuinely performed on the produced artifact. A visually pleasing preview is not evidence of native ATS extraction order.

Supply an **owner decision summary**: `recommendation`, `why`, `blockers`, `risks`, `unknowns`, `requiredHumanCorrections`, `artifactsActuallyCreated`, `submissionAllowed: false`. Human approval remains required. The candidate alone submits the application. If the user subsequently reports applying, an optional conversational tracking summary may mark it `OWNER_REPORTED_APPLIED`; do not imply independent platform verification, account writes, or autonomous reminders.

## Outcome learning (only from supplied records)

Later review should distinguish no response/pending, screening, interview, rejection and offer; show exact denominators and avoid labeling an interview as a final hire. A small selected sample cannot demonstrate a causal CV or wording improvement. Suggest a user-approved follow-up message only if asked; never send it.

## Synthetic miniature

Fictional role: discovery and API coordination required, three days in Paris mandatory, seven PM years preferred. Fictional candidate: five PM years, interview experience, API coordination, **remote-only** availability.

- Mandatory onsite condition conflicts with supplied availability: **blocker**.
- Five versus seven preferred years: **risk**, not a blocker.
- API coordination is direct evidence of coordination, **not** proof of API product ownership.
- Recommendation: `DO_NOT_APPLY` on the given facts, revisitable if the employer waives the onsite condition or the user changes their constraint. Do not invent an agreement.
- No PDF checks, external research or submission merely because the review took place.

**Return:** an actionable recommendation and supported material, with the shared [human-review output contract](output-contract.md), truthful unknowns and no external action.
