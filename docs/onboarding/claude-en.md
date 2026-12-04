# Install CandidacyKit with Claude

**Recommended starting point · v0.2.1 · tested import with replacement and explicit native CV-text invocation on Claude Free (Desktop chat, Sonnet 5.5 High, 4 Dec 2026).** A clean-account first installation has not been tested; other models, automatic activation and full PDF workflows are not certified.

## Install

1. On the [v0.2.1 release page](https://github.com/timomc/candidacykit/releases/tag/v0.2.1), download [`CandidacyKit_v0.2.1_Claude_Install.zip`](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_Claude_Install.zip) from Assets. Do not select the original flat-root source ZIP or any review archive. Keep the ZIP intact. SHA-256: `1a3b3a1226c8f35f76f8c4f5fe310e767093150125485c3208c6e17f3157f771` (32,312 bytes). If the asset is absent or differs, stop.
2. In your existing Claude account, open Settings → Capabilities and check that **Create and edit files** is available and enabled. Account/organization rules and quotas apply. Do not grant unrelated permissions or purchase an upgrade for this guide.
3. Open **Plugins** in the sidebar and choose the upload option (**Upload a plugin** in the observed interface). Select the ZIP. Check that the preview identifies `candidacy-kit` before clicking Upload. Interfaces may vary.
4. Check for Added/ready-to-use confirmation and the skill detail. If the interface exposes Files, check SKILL.md metadata version 0.2.1, six references and LICENSE. The host may wrap the skill in a plugin manifest; its plugin revision is separate from the skill version.
5. Choose **Try in chat**, or explicitly select `/candidacy-kit` in a new chat. The activity trace may show Loaded skill and reference reads. A readiness sentence alone is not native evidence.

## Already installed?

Back up the existing plugin using its download control if available. Compare its version and keep the backup; disable it if appropriate. In the observed test, Upload still requested Replace despite disabling. Only confirm replacement if you intend to replace the existing installation. Do not delete it to force import. The separate Upload a new version dialog may restrict formats; do not upload SKILL.md alone or rename the ZIP to evade restrictions. Backup restoration was not tested.

## Try it (fictional)

> Use CandidacyKit to draft two concise CV bullets in English. My supplied evidence: I conducted operator interviews and coordinated API requirements with Engineering. No launch, measured impact or additional ownership is established. Use only these facts and include the required review record.

Expect two evidence-bound bullets and a compact human-review record; check all facts before use. If skill loading is not observable, do not claim native activation. No personal data needed for this example.

## Troubleshooting

If the ZIP is rejected, the asset is missing, a conflict is unexpected, or a permission/payment prompt appears, stop and inspect the issue; do not edit the instructions to bypass it. Disable via the host's plugin controls if needed. No extra API, scripts or credentials are required by the skill itself; host policies and prices are separate. See the [README](../../README.md) for all acceptance boundaries and privacy guidance. Do not provide confidential data without understanding host policies.

Official references: [Claude Skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude), [Plugins page](https://support.claude.com/en/articles/17740565-manage-plugins-skills-and-connectors-from-one-plugins-page), [custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
