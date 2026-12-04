# CandidacyKit — Codex Cloud quickstart

**v0.2.1 · experimental, unvalidated path — Claude recommended.**

## Before you start

Use an existing eligible Codex Cloud account and authorized environment, with access to the public repository if its policy permits. Do not grant additional permissions or purchase a plan for this guide. Host capabilities and quotas vary. This is not a Codex Desktop or CLI guide.

## Assisted installation

In an isolated Cloud session without a sensitive working repository, copy this prompt:

> Install CandidacyKit v0.2.1 from https://github.com/timomc/candidacykit (tag v0.2.1, commit 9803f948012cf6e528807156aba52754fbc02c42). Use the supported installation method for this Codex Cloud environment, if available. Keep SKILL.md, all six references and LICENSE unchanged. Install only in an authorized skill location, without changing any repository, enabling network access, using paid services, or overwriting an existing installation. Report the source, actual location, file integrity checks and any limitations. Stop if the host cannot support this safely. Tell me how to invoke it in a new session; do not claim persistence or native loading unless verified.

Review the installation report: exact version, location, seven instruction files and license. A host assertion is not an independent file verification. If installation is unsupported, stop rather than forcing it or executing third-party scripts.

## First use

Open a new session in the same environment and look for CandidacyKit in the available skill controls, if present. Explicitly request `$candidacy-kit`. A readiness response alone does not establish native loading; Cloud persistence needs separate verification.

Fictional example from the approved README:

> Use CandidacyKit to draft two concise CV bullets in English. My supplied evidence: I conducted operator interviews and coordinated API requirements with Engineering. No launch, measured impact or additional ownership is established. Use only these facts and include the required review record.

Expected: two factual bullets and a review record with `HUMAN_REVIEW_REQUIRED`, `humanReviewRequired: true`, `submissionAllowed: false` and all other applicable fields. No invented measured results, launch or ownership. Review before use.

## Troubleshooting and disabling

Do not change repository, networking, permissions or security configuration. If the skill disappears in a new session, do not assume durable installation. Stop the native path. A manual-context fallback can supply SKILL.md and complete required references, but is not native invocation. To disable or remove an installation, use only actual host controls after confirming the installation location and obtaining authorization; do not delete other skills' files.

## Limitations

One screenshot-supported external report describes installation and a coherent reply. Exact bytes, native loading and persistence were not independently verified. Our Cloud preflight on 4 December 2026 was blocked: inspected skill locations were not writable and a supported installation method was not established. No internal Cloud installation or behavioral run was performed. Do not force installation or change permissions. A new session in the same environment does not prove persistence after reset. Prefer the [Claude guide](claude-en.md). Host policies, quotas and costs remain separate.

Official references: https://learn.chatgpt.com/docs/build-skills ; https://learn.chatgpt.com/docs/environments/cloud-environment. These do not establish this persistent Cloud path.
