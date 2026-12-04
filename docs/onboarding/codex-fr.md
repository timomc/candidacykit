# CandidacyKit — Démarrage Codex Cloud

**v0.2.1 · parcours expérimental non validé — Claude recommandé.**

## Avant de commencer

Utilisez un compte et un environnement Codex Cloud déjà autorisés, avec accès au dépôt public si la politique le permet. N'activez pas de permissions supplémentaires et ne souscrivez pas à une offre pour ce guide. Les capacités et quotas de l'hôte peuvent varier. Ce parcours n'est pas un guide Codex Desktop ou CLI.

## Installation assistée

Dans une session Cloud isolée, sans dépôt de travail sensible, copiez ce prompt :

> Installe CandidacyKit v0.2.1 depuis https://github.com/timomc/candidacykit (tag v0.2.1, commit 9803f948012cf6e528807156aba52754fbc02c42). Utilise la méthode d'installation prise en charge par cet environnement Codex Cloud, si elle existe. Conserve SKILL.md, les six références et LICENSE à l'identique. Installe uniquement dans un emplacement de Skill autorisé, sans modifier de dépôt, activer l'accès réseau, utiliser de service payant ni écraser une installation existante. Indique la source, l'emplacement réel, les contrôles d'intégrité et leurs limites. Arrête-toi si ce n'est pas possible dans cet environnement. Explique comment l'invoquer dans une nouvelle session ; ne revendique pas de persistance ni de chargement natif non vérifiés.

Vérifiez le rapport d'installation : version exacte, emplacement, sept fichiers d'instructions et licence. Une déclaration de l'assistant ne remplace pas un contrôle indépendant des fichiers. Si l'installation n'est pas prise en charge, ne forcez rien et n'exécutez pas de script tiers.

## Première utilisation

Ouvrez une nouvelle session dans le même environnement et recherchez CandidacyKit dans les options de Skills si elles sont disponibles. Demandez explicitement `$candidacy-kit`. Une réponse « prêt » n'établit pas à elle seule le chargement natif ; la persistance Cloud doit être vérifiée séparément.

Exemple fictif, identique au README approuvé :

> Utilise CandidacyKit pour rédiger deux phrases courtes pour mon CV en français. Preuves fournies : j'ai mené des entretiens avec des opérateurs et coordonné des exigences API avec l'équipe Engineering. Aucun lancement, impact mesuré ni responsabilité supplémentaire n'est établi. Utilise uniquement ces faits et ajoute le registre de revue obligatoire.

Attendu : deux formulations factuelles et un registre de revue avec `HUMAN_REVIEW_REQUIRED`, `humanReviewRequired: true`, `submissionAllowed: false` et les autres champs applicables. Aucun résultat chiffré, lancement ou ownership inventé. Relisez avant utilisation.

## Si cela ne fonctionne pas

Ne changez ni dépôt, ni réseau, ni droits, ni configuration de sécurité. Si le Skill disparaît dans une nouvelle session, ne présumez pas qu'il est installé durablement. Arrêtez le parcours natif ; une alternative manuelle consiste à fournir SKILL.md et les références complètes nécessaires, sans prétendre à une invocation native. Pour désactiver ou retirer une installation, utilisez uniquement les contrôles de l'hôte réellement disponibles, après vérification de l'emplacement et autorisation explicite ; ne supprimez pas de fichiers d'autres Skills.

## Limites

Un retour externe étayé par captures rapporte une installation et une réponse cohérente. Ni les octets, ni le chargement natif, ni la persistance n'ont été vérifiés indépendamment. Notre préflight Cloud du 4 décembre 2026 a été bloqué : chemins examinés non inscriptibles, méthode prise en charge non établie. Aucune installation ni recette interne Cloud exécutée. Ne forcez pas l'installation ni ne modifiez les permissions. Une nouvelle session dans le même environnement ne prouve pas la persistance après réinitialisation. Préférez le [guide Claude](claude-fr.md). Les règles, quotas et coûts de l'hôte restent distincts.

Sources officielles : https://learn.chatgpt.com/docs/build-skills ; https://learn.chatgpt.com/docs/environments/cloud-environment. La documentation ne suffit pas à établir ce parcours Cloud persistant.
