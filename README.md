# CandidacyKit

![CandidacyKit — Open-source Agent Skill for Job Applications & Interviews](assets/brand/readme-hero-en.png)

**Open-source Agent Skill for Job Applications & Interviews**<br>
**Better applications. Same real experience.**

[Français](README.fr.md) · [Release v0.2.1](https://github.com/timomc/candidacykit/releases/tag/v0.2.1) · [MIT License](LICENSE)

Your experience is real. Your application should reflect it.

CandidacyKit is an instruction-first Agent Skill for preparing credible, relevant job applications in French and English. It helps you express what your experience supports without inventing achievements, qualifications or results. It provides advisory drafts and review records; it is not an autonomous job-search or application service.

**Start here: [Download for Claude](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_Claude_Install.zip) · [Installation guide](docs/onboarding/claude-en.md) · [Watch the demo (43 s)](assets/demo/candidacykit-demo-v4.3-original-interface-en.mp4)**

The Skill is free and open source. Host availability, quotas and fees are separate. No required scripts, hooks, APIs or credentials.

## What it helps you do

- Draft, tailor and review CVs, résumés and application messages against supplied evidence.
- Compare a job posting with your experience, distinguish mandatory from preferred requirements, and identify gaps without inventing fit scores.
- Prepare screening answers, interview introductions, STAR stories, recall cues and interview notes.
- Discuss compensation and application outcomes using available evidence, without inventing market figures or causal conclusions.
- Create interview PDF packs or inspect actual CV PDF files when the host has the necessary authorized capabilities.

## Why CandidacyKit?

A structured, evidence-first workflow helps you distinguish supplied facts, relevant experience, draft wording and what still needs human review. The review record reports applicable checks, missing evidence and limitations. It does not authenticate every claim, enforce permissions or guarantee outcomes.

## See CandidacyKit in action

[![Watch the 43-second illustrative CandidacyKit walkthrough](assets/demo/demo-poster.png)](assets/demo/candidacykit-demo-v4.3-original-interface-en.mp4)

[Watch / download the illustrative demo (MP4)](assets/demo/candidacykit-demo-v4.3-original-interface-en.mp4) · English narration and on-screen captions.

This illustrative walkthrough uses an original reconstructed interface. CandidacyKit is an Agent Skill, not a standalone application. The CV-text result shown comes from an actual synthetic Claude test conducted on December 4, 2026. Other documented workflows are not validated by this demonstration. CandidacyKit is an independent project and is not endorsed by any AI provider.

## Choose your assistant

**[Claude — recommended quickstart](docs/onboarding/claude-en.md).** Download [`CandidacyKit_v0.2.1_Claude_Install.zip`](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_Claude_Install.zip) from the [release assets](https://github.com/timomc/candidacykit/releases/tag/v0.2.1); use Plugins → Upload a plugin, then Try in chat or `/candidacy-kit`. Tested with replacement on Claude Free in Desktop chat and one explicit synthetic English CV-text task. Clean-account first installation is not tested.

**ChatGPT — manual-context workflow (not native installation).** Provide [SKILL.md](SKILL.md) and the complete relevant reference files, including [output-contract.md](references/output-contract.md), in the conversation. For the fictional CV example below, also provide [cv-quality.md](references/cv-quality.md). Ask ChatGPT to follow those instructions and include the review record. This is a proposed manual usage path, not a validated native integration or a new compatibility test. Check the result yourself.

**[Codex Cloud — experimental](docs/onboarding/codex-en.md).** One external installation report exists, but our internal preflight was blocked by permissions on inspected paths; no formal Cloud installation, native invocation or persistence validation. Do not force installation.

**[Original source ZIP](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_FINAL05_FINAL_EXPORT.zip)** — preserved, not the dedicated Claude installation archive. Host requirements and fees remain separate.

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

## Share feedback

Tried CandidacyKit? [Open an issue or browse existing feedback](https://github.com/timomc/candidacykit/issues).

For installation issues or product feedback, tell us the host, model if known, Skill version, task, expected result and actual result. A minimal fictional example helps us reproduce a problem. Do not post CVs, personal contact details, job applications, confidential documents, tokens or other private information. Public GitHub issues are visible to everyone.

CandidacyKit is an independent open-source project. It is not affiliated with, sponsored by, or endorsed by Anthropic, OpenAI, or any other AI provider.

## License

MIT — see [LICENSE](LICENSE).
