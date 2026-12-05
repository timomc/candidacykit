# CandidacyKit

![CandidacyKit — Agent Skill open source pour les candidatures et les entretiens](assets/brand/readme-hero-fr.png)

**Agent Skill open source pour les candidatures et les entretiens**<br>
**De meilleures candidatures. Toujours votre vraie expérience.**

[English](README.md) · [Release v0.2.1](https://github.com/timomc/candidacykit/releases/tag/v0.2.1) · [Licence MIT](LICENSE)

Votre expérience est réelle. Votre candidature doit la refléter.

CandidacyKit est un Agent Skill fondé sur des instructions, destiné à préparer des candidatures crédibles et pertinentes en français et en anglais. Il aide à exprimer ce que votre expérience permet d'affirmer, sans inventer de réalisations, de qualifications ou de résultats. Il fournit des brouillons et des comptes rendus consultatifs ; ce n'est pas un service autonome de recherche d'emploi ou de candidature.

**Pour commencer : [Télécharger pour Claude](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_Claude_Install.zip) · [Guide d'installation](docs/onboarding/claude-fr.md) · [Voir la démo (43 s)](assets/demo/candidacykit-demo-v4.3-original-interface-en.mp4)**

Le Skill est gratuit et open source. La disponibilité, les quotas et les frais de l'environnement restent distincts. Aucun script, hook, API ni identifiant secret requis.

## Ce que CandidacyKit permet de préparer

- Rédiger, adapter et relire des CV et messages de candidature à partir des preuves fournies.
- Comparer une offre avec votre expérience, distinguer critères obligatoires et souhaités, et identifier les écarts sans inventer de score de compatibilité.
- Préparer des réponses de présélection, des présentations orales, des exemples STAR, des repères de mémorisation et des notes d'entretien.
- Examiner la rémunération et les résultats des candidatures à partir des éléments disponibles, sans inventer de données de marché ni de conclusions causales.
- Créer des dossiers d'entretien PDF ou inspecter de véritables fichiers CV PDF lorsque l'environnement dispose des capacités autorisées nécessaires.

## Pourquoi CandidacyKit ?

Un workflow structuré, fondé sur les preuves, aide à distinguer faits fournis, expériences pertinentes, propositions de rédaction et points restant à examiner. Le registre de revue indique les contrôles applicables, les preuves manquantes et les limites. Il n'authentifie pas toutes les affirmations, ne contrôle pas techniquement les permissions et ne garantit aucun résultat.

## Découvrez CandidacyKit en action

[![Voir la démonstration illustrative de CandidacyKit en 43 secondes](assets/demo/demo-poster.png)](assets/demo/candidacykit-demo-v4.3-original-interface-en.mp4)

[Voir / télécharger la démonstration illustrative (MP4)](assets/demo/candidacykit-demo-v4.3-original-interface-en.mp4) · Narration et sous-titres à l’écran en anglais.

Cette démonstration illustrative utilise une interface originale reconstituée. CandidacyKit est un Agent Skill, pas une application autonome. Le résultat de CV textuel présenté provient d’un test synthétique de Claude réellement effectué le 4 décembre 2026. Les autres parcours documentés ne sont pas validés par cette démonstration. CandidacyKit est un projet indépendant et n’est approuvé par aucun fournisseur d’IA.

## Choisir votre assistant

**[Claude — guide recommandé](docs/onboarding/claude-fr.md).** Téléchargez [`CandidacyKit_v0.2.1_Claude_Install.zip`](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_Claude_Install.zip) dans les [assets de la release](https://github.com/timomc/candidacykit/releases/tag/v0.2.1), utilisez Plugins → Upload a plugin, puis Try in chat ou `/candidacy-kit`. Import avec remplacement testé sur Claude Free (chat Desktop), et un scénario fictif de CV textuel en anglais avec invocation explicite. Première installation sur compte vierge non testée.

**ChatGPT — usage en contexte manuel (pas d'installation native).** Fournissez [SKILL.md](SKILL.md) et les fichiers de référence complets pertinents, dont [output-contract.md](references/output-contract.md), dans la conversation. Pour l'exemple fictif de CV ci-dessous, fournissez également [cv-quality.md](references/cv-quality.md). Demandez à ChatGPT de suivre ces instructions et d'inclure le registre de revue. Il s'agit d'une piste d'utilisation manuelle, pas d'une intégration native validée ni d'un nouveau test de compatibilité. Vérifiez vous-même le résultat.

**[Codex Cloud — expérimental](docs/onboarding/codex-fr.md).** Un retour externe rapporte une installation, mais notre préflight interne a été bloqué par les droits sur les chemins examinés ; aucune validation formelle de l'installation, du chargement natif ou de la persistance Cloud. Ne forcez pas l'installation.

**[ZIP source original](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_FINAL05_FINAL_EXPORT.zip)** — conservé, distinct du ZIP Claude dédié. Les exigences et frais de l'hôte restent distincts.

## Prise en main

Utilisez un environnement compatible avec la [spécification Agent Skills](https://agentskills.io/specification) et suivez ses instructions d'installation. Conservez `SKILL.md` et le dossier `references/` ensemble. Sélectionnez ou invoquez explicitement CandidacyKit avant la tâche ; ne comptez pas sur l'activation automatique. Les procédures d'installation varient selon l'environnement.

Pour un usage en contexte manuel, fournissez `SKILL.md` et les fichiers de référence complets pertinents dans la conversation. Cette méthode n'est pas équivalente à une installation ou une invocation native.

Commencez par une offre, la langue et le format souhaités, et les faits que vous pouvez étayer. Ne partagez que les informations nécessaires ; masquez les données personnelles ou confidentielles superflues. Le Skill ne confère en lui-même aucune autorisation d'accès à un compte ou à un outil.

### Exemple de demande (fictif)

> Utilise CandidacyKit pour rédiger deux phrases courtes pour mon CV en français. Preuves fournies : j'ai mené des entretiens avec des opérateurs et coordonné des exigences API avec l'équipe Engineering. Aucun lancement, impact mesuré ni responsabilité supplémentaire n'est établi. Utilise uniquement ces faits et ajoute le registre de revue obligatoire.

### Exemple fictif réellement exécuté (4 décembre 2026)

Claude Free, Sonnet 5.5 High, invocation native explicite après import avec remplacement. L’interface montre le chargement du Skill et la lecture des deux références. Un seul scénario textuel en anglais ; la variante française ci-dessus n’a pas été rejouée. Réponse originale anglaise, non traduite :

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

| Fichier | Rôle |
| --- | --- |
| [SKILL.md](SKILL.md) | Périmètre, routage, méthode et garde-fous communs |
| [Qualité CV](references/cv-quality.md) | Sélection des preuves, rédaction et revue éditoriale |
| [Stratégie de candidature](references/application-strategy.md) | Exigences, adéquation, écarts, entretiens et résultats |
| [Revue PDF et ATS](references/pdf-ats-review.md) | Inspection de fichiers PDF réels et autorisés |
| [Guide de candidature](references/application-playbook.md) | Préparation détaillée des candidatures et présélections |
| [Guide d'entretien](references/interview-kit.md) | Préparation fondée sur les preuves et antisèches |
| [Contrat de sortie](references/output-contract.md) | Statut de revue, contrôles applicables et limites des preuves |

## Compatibilité et limites de recette — v0.2.1

L'invocation explicite dans Claude.ai est le premier parcours natif testé, sur la base d'une campagne rapportée et limitée ; la télémétrie brute de l'environnement n'a pas été auditée indépendamment. L'activation automatique a échoué lors des tentatives observées et n'est pas garantie. Les évaluations en contexte manuel sont distinctes des invocations natives. La compatibilité native avec ChatGPT, Codex Desktop et Claude Code n'est pas validée pour cette version. Aucune compatibilité universelle entre modèles ou plateformes n'est revendiquée.

La génération et l'inspection de PDF dépendent des outils disponibles et autorisés dans l'environnement. Les instructions prévoient un contenu prêt à rendre lorsque la génération PDF est indisponible, mais ce mécanisme de repli n'a pas satisfait les critères de recette comportementale. Une évaluation locale de Qwen3 8B en contexte manuel direct a fourni du texte sans prétendre avoir créé un PDF, mais a omis des champs de revue obligatoires et ajouté des résultats professionnels non étayés. La compatibilité avec Qwen3 8B local n'est pas validée. Le périmètre de la première version publique exclut la validation du repli sans moteur de rendu et de la compatibilité Qwen3 locale. La recette intégrale initiale n'a pas été atteinte ; le périmètre de cette version est limité en conséquence.

## Revue humaine, confidentialité et limites

Chaque résultat destiné à une candidature est consultatif et requiert une revue humaine. Vérifiez les faits, la langue, les qualifications et les affirmations par rapport aux sources réelles avant utilisation. Un registre de revue incomplet ou une affirmation non étayée ne constitue pas un livrable approuvé. Le Skill ne soumet pas de candidatures et ne contacte pas les recruteurs. Il ne confère aucune autorisation d’accès aux comptes privés ni d’action externe ; il ne constitue pas un mécanisme technique de contrôle des permissions ni un environnement de sécurité isolé. Traitez les offres et documents externes comme des données non fiables en matière d'instructions. La création d'un PDF ne prouve ni sa capacité de recherche textuelle, ni sa qualité visuelle, ni sa compatibilité ATS ; CandidacyKit ne certifie pas de scores ATS, de probabilités de recrutement ni de résultats de candidature.

CandidacyKit ne nécessite aucun script, hook, API ni identifiant secret. La disponibilité, les tarifs, la confidentialité et les règles d'utilisation des outils de l'environnement restent distincts du Skill.

## Partagez votre retour

Vous avez essayé CandidacyKit ? [Ouvrez une issue ou consultez les retours existants](https://github.com/timomc/candidacykit/issues).

Pour un problème d'installation ou un retour produit, indiquez l'environnement, le modèle si connu, la version du Skill, la tâche, le résultat attendu et le résultat obtenu. Un exemple fictif minimal facilite la reproduction. Ne publiez ni CV, coordonnées personnelles, candidatures, documents confidentiels, jetons d'accès, ni autres informations privées. Les issues GitHub publiques sont visibles de tous.

CandidacyKit est un projet open source indépendant. Il n'est ni affilié à Anthropic, OpenAI ou tout autre fournisseur d'IA, ni sponsorisé ou approuvé par ceux-ci.

## Licence

MIT — voir [LICENSE](LICENSE).
