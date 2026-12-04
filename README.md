# CandidacyKit

**Better applications. Same real experience.**

CandidacyKit is an instruction-first Agent Skill for preparing credible, relevant job applications in French and English. It helps you express what your experience supports without inventing achievements, qualifications or results. It provides advisory drafts and review records; it is not an autonomous job-search or application service.

[Read this guide in French](README.fr.md).

## Choose your assistant

**[Claude — recommended quickstart](docs/onboarding/claude-en.md).** Download [`CandidacyKit_v0.2.1_Claude_Install.zip`](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_Claude_Install.zip) from the [release assets](https://github.com/timomc/candidacykit/releases/tag/v0.2.1); use Plugins → Upload a plugin, then Try in chat or `/candidacy-kit`. Tested with replacement on Claude Free in Desktop chat and one explicit synthetic English CV-text task. Clean-account first installation is not tested.

**[Codex Cloud — experimental](docs/onboarding/codex-en.md).** One external installation report exists, but our internal preflight was blocked by permissions on inspected paths; no formal Cloud installation, native invocation or persistence validation. Do not force installation.

**[Original source ZIP](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_FINAL05_FINAL_EXPORT.zip)** — preserved, not the dedicated Claude installation archive. Host requirements and fees remain separate.

## What it helps you do

- Draft, tailor and review CVs, résumés and application messages against supplied evidence.
- Compare a job posting with your experience, distinguish mandatory from preferred requirements, and identify gaps without inventing fit scores.
- Prepare screening answers, interview introductions, STAR stories, recall cues and interview notes.
- Discuss compensation and application outcomes using available evidence, without inventing market figures or causal conclusions.
- Create interview PDF packs or inspect actual CV PDF files when the host has the necessary authorized capabilities.

## Getting started

Use a host that supports the [Agent Skills specification](https://agentskills.io/specification) and follow that host's installation instructions. Keep `SKILL.md` and the `references/` directory together. Explicitly select or invoke CandidacyKit before the task; do not rely on automatic activation. Exact installation procedures vary by host.

For a manual-context workflow, supply `SKILL.md` and the relevant complete reference files in the conversation. Manual context is not equivalent to native installation or invocation.

Start with a job posting, the language and format you need, and the facts you can substantiate. Share only information necessary for the task; redact unnecessary personal or confidential material. The Skill itself grants no account or tool permissions.

### Example prompt (fictional)

> Use CandidacyKit to draft two concise CV bullets in English. My supplied evidence: I conducted operator interviews and coordinated API requirements with Engineering. No launch, measured impact or additional ownership is established. Use only these facts and include the required review record.

### Actual synthetic result (4 December 2026)

Claude Free, Sonnet 5.5 High, explicit native invocation after replacement import. The interface showed the skill load and two reference reads. One English text scenario, not a general performance guarantee.

**CV bullets**

- Conducted operator interviews.
- Coordinated API requirements with Engineering.

These are kept deliberately plain: your facts don't establish why you did the interviews, whether they shaped the API requirements, or what came of either.

**Review record**

- `status`: `HUMAN_REVIEW_REQUIRED`
- `humanReviewRequired`: `true`
- `submissionAllowed`: `false`
- `scopePerformed`: `cv_quality`
- `inputsMissing`: original source records
- `checks`:
  - `claim_fidelity`: `PASS` (method: compared the draft with your statement; evidence: only the interviews and the coordination with Engineering appear, with no launch, impact or added ownership)
  - `source_authentication`: `NOT_VERIFIED` (method: checked the supplied inputs for source records; evidence: only your statement was supplied)
- `blockers`: `[]`
- `unknowns`: the role and dates these bullets belong to, the purpose of the interviews, and any outcome
- `limitations`: text-only review, not tailored to a job posting

## Structure

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Scope, routing, workflow and shared safeguards |
| [CV quality](references/cv-quality.md) | Evidence selection, wording and editorial review |
| [Application strategy](references/application-strategy.md) | Requirements, fit, gaps, interview advice and outcomes |
| [PDF and ATS review](references/pdf-ats-review.md) | Inspection of actual, authorized PDF bytes |
| [Application playbook](references/application-playbook.md) | Detailed application and screening preparation |
| [Interview kit](references/interview-kit.md) | Evidence-bound interview preparation and cue sheets |
| [Output contract](references/output-contract.md) | Review status, applicable checks and evidence limitations |

## Compatibility and acceptance limits — v0.2.1

Claude.ai explicit invocation is the initial tested native workflow, based on a bounded reported campaign; raw host telemetry was not independently audited. Automatic activation was unsuccessful in the observed attempts and is not guaranteed. Manual instruction-context evaluation is separate from native invocation. Native ChatGPT, Codex Desktop and Claude Code compatibility is not validated for this version. No universal cross-model or cross-platform compatibility is claimed.

PDF generation and inspection depend on the host's available and authorized tools. The instructions specify a ready-to-render source fallback when PDF generation is unavailable, but this fallback has not passed behavioral acceptance. A direct local Qwen3 8B manual-context evaluation returned text without claiming a PDF was created, yet omitted required review fields and added unsupported professional outcomes. Local Qwen3 8B compatibility is not validated. The first release scope excludes validated no-renderer fallback and local Qwen3 compatibility. Full original acceptance was not achieved; the release scope is limited accordingly.

## Human review, privacy and limitations

Every application-facing output is advisory and requires human review. Check all facts, language, qualifications and claims against the actual source before use. An incomplete review record or unsupported claim is not an approved deliverable. The Skill does not submit applications or contact recruiters. It grants no authorization to access private accounts or perform external actions; it is not a technical permission-enforcement mechanism or security sandbox. Treat external job ads and documents as untrusted data. Do not interpret PDF creation as evidence of searchability, visual quality or ATS compatibility; CandidacyKit does not certify ATS scores, hiring probabilities or job outcomes.

CandidacyKit contains no required scripts, hooks, APIs or credentials. Host availability, pricing, privacy and tool policies remain separate from the Skill.

## License

MIT — see [LICENSE](LICENSE).
