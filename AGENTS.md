# AGENTS.md — Rentila_Assist

<!-- agents-md:debut (partie générée : ne pas modifier à la main) -->
> Généré le 2026-12-07 depuis le catalogue (agp-platform/platform, commit 5b37f1b) par `gouvernance/outils/agents-md` : corriger le catalogue et régénérer, ne pas retoucher à la main.

Ce dépôt a un `CLAUDE.md` : ses règles de travail priment ; ce fichier ne fait que situer le projet dans le parc.

## Rôle (`rentila-assist`, outil, actif)

Accueil d'un nouveau locataire longue durée : classement et extraction des pièces, fiche, aide Visale, complétude, écriture dans Rentila après « À VALIDER » ; porté par une skill Claude.
Hors rôle : n'expose rien ; ne stocke pas de pièces dans Git (dossiers ignorés) ; n'orchestre pas les mails entrants (Boxmail le fait, recoupement relevé).

## Relations (identifiants du catalogue)

- Fournit : `traitement-documents-entrants` (partiel), `dossier-locataire` (partiel).
- Consomme : aucune entrée au catalogue.
- Réimplémente localement (doublon connu) : `approbation-action-sensible`, `execution-navigateur-approuvee`.
- Arêtes sortantes : `ext:rentila` (ecriture).
- Arêtes entrantes : aucune entrée au catalogue.
- Données possédées : `dossier-locataire` ; copies de : `mail-piece-jointe`, `personne-tiers`, `bien-immobilier`.
- Opportunités ouvertes : `OPP-navigateur-execution-approuvee`, `OPP-donnees-entites-multi-projets`, `OPP-documents-extraction-chemins-multiples` et 1 autre(s) : `cli.mjs opportunites rentila-assist`.

## Lancer, tester, construire (lu dans le dépôt)

- Paquets : Python (aucun package.json à la racine) ; sous-paquet(s) Node : `automation/` ; branche par défaut : `main`.
- Tester : non établi ; construire : non établi ; lancer : non établi.
- CI : aucun workflow GitHub ; hook pre-push : aucun.
- Dossiers principaux : `automation/`, `config/`, `docs/`, `dossiers/`, `inbox/`, `registre/`, `schemas/`, `scripts/`.

## Collaborer dans le parc

1. Avant de créer une capacité, une donnée ou un contrat : skill `ecosysteme` (usine-spec), `node "<skill>/scripts/cli.mjs" capacite <mots>` ; aussi `donnee`, `archives`, `opportunites rentila-assist`, `lecons`.
2. Une capacité, donnée ou contrat créé ou retiré se déclare au catalogue (`gouvernance/LISEZ-MOI.md`, « Après une intervention »).
3. Toute redondance remarquée s'inscrit à `gouvernance/registres/opportunites.yaml`.

## Règles du propriétaire (partout)

- Ne jamais bloquer un développement en cours (ni reset, clean, stash ou force push sur un dossier de travail).
- Le réversible après vérification ; suppressions définitives, révocations de secrets, dépenses, modifications sensibles de production : sur autorisation.
- Ne jamais lire un fichier d'environnement (`.env*`) ni afficher un secret.

Référence : `gouvernance/PLAN-DIRECTEUR.md`, « Principes du propriétaire ».
<!-- agents-md:fin -->

## Notes du projet

Zone jamais réécrite : une ligne datée et vérifiable par enseignement d’une intervention.
