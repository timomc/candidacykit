# Installer CandidacyKit dans Claude

**Parcours recommandé · v0.2.1 · import avec remplacement et invocation native explicite testés sur Claude Free (chat Desktop, Sonnet 5.5 High, 4 décembre 2026), pour un exemple textuel de CV.** Première installation sur compte vierge non testée ; autres modèles, activation automatique et parcours PDF complet non certifiés.

## Installation

1. Dans les Assets de la [release v0.2.1](https://github.com/timomc/candidacykit/releases/tag/v0.2.1), téléchargez [`CandidacyKit_v0.2.1_Claude_Install.zip`](https://github.com/timomc/candidacykit/releases/download/v0.2.1/CandidacyKit_v0.2.1_Claude_Install.zip). Ne choisissez ni le ZIP source à racine plate ni une archive de revue. Gardez le ZIP intact. SHA-256 : `1a3b3a1226c8f35f76f8c4f5fe310e767093150125485c3208c6e17f3157f771` (32 312 octets). Si le fichier est absent ou différent, arrêtez-vous.
2. Avec votre compte Claude existant, ouvrez Paramètres → Capacités et vérifiez que **Create and edit files / Créer et modifier des fichiers** est disponible et activé. Les droits, règles d'organisation et quotas de l'hôte s'appliquent. N'accordez pas de droits supplémentaires non nécessaires et ne payez pas pour suivre ce guide.
3. Ouvrez **Plugins / Plug-ins** dans la barre latérale, puis l'option d'import (**Upload a plugin** dans l'interface observée). Sélectionnez le ZIP, vérifiez l'aperçu `candidacy-kit`, puis cliquez sur Upload. Les intitulés peuvent varier.
4. Vérifiez la confirmation d'ajout et la présence du Skill. Si l'onglet Files est disponible, contrôlez la version 0.2.1 de SKILL.md, les six références et LICENSE. Claude peut encapsuler le Skill dans un manifeste de plug-in ; la révision du plug-in est distincte de la version du Skill.
5. Choisissez **Try in chat / Essayer dans une conversation**, ou sélectionnez explicitement `/candidacy-kit` dans un nouveau chat. Une trace peut indiquer Loaded skill et les références lues. Une simple réponse de bienvenue ne prouve pas le chargement natif.

## Déjà installé ?

Téléchargez une sauvegarde via le contrôle disponible, vérifiez la version et conservez l'archive ; désactivez l'ancien plug-in si approprié. Lors du test, Upload a demandé Replace même après désactivation. Ne confirmez le remplacement que si vous le souhaitez. Ne supprimez pas l'ancien plug-in pour forcer l'import. La fenêtre distincte Upload a new version peut limiter les formats ; n'importez pas SKILL.md seul et ne renommez pas le ZIP pour contourner ces règles. La restauration de la sauvegarde n'a pas été testée.

## Premier essai (fictif)

> Use CandidacyKit to draft two concise CV bullets in English. My supplied evidence: I conducted operator interviews and coordinated API requirements with Engineering. No launch, measured impact or additional ownership is established. Use only these facts and include the required review record.

Cet exemple anglais est celui réellement exécuté. Variante française proposée, non rejouée lors de ce test :

> Utilise CandidacyKit pour rédiger deux phrases courtes pour mon CV en français. Preuves fournies : j’ai mené des entretiens avec des opérateurs et coordonné des exigences API avec l’équipe Engineering. Aucun lancement, impact mesuré ni responsabilité supplémentaire n’est établi. Utilise uniquement ces faits et ajoute le registre de revue obligatoire.

Attendu : deux formulations factuelles et le registre de revue humaine. Vérifiez les faits avant usage. Sans trace de chargement, ne revendiquez pas d'activation native. Aucune donnée personnelle n'est nécessaire pour cet exemple.

## Dépannage

Si le ZIP est rejeté, absent, si un conflit inattendu ou une demande de permission/paiement apparaît, arrêtez-vous. Ne modifiez pas les instructions pour contourner le refus. Désactivez via les contrôles du plug-in si nécessaire. Le Skill ne nécessite aucun script, identifiant ni API payante propre ; les règles et tarifs de l'hôte sont distincts. Consultez le [README français](../../README.fr.md) pour les limites et la confidentialité. Ne fournissez pas de données confidentielles sans comprendre les règles de l'hôte.

Sources officielles : [Skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude), [nouvelle page Plugins](https://support.claude.com/en/articles/17740565-manage-plugins-skills-and-connectors-from-one-plugins-page), [création de Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
