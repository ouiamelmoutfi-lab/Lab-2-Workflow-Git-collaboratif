# Lab 2 — Workflow Git collaboratif : De la branche au Pull Request

Réalisation complète du Lab 2 à partir des consignes originales : initialisation Git, branches `feature/*`, simulation à deux développeurs, résolution de conflit, Pull Requests, revue de code, fusion et nettoyage.

## Résultats et captures

**Figure 01 — Initialisation et configuration locale.** Vérification de l’identité Git et création de la branche principale `main`.

![Initialisation et configuration locale](captures/01-init-config.png)

**Figure 02 — Création du dépôt GitHub et premier push.** Liaison du dépôt distant `origin`, récupération du `README.md`, ajout de `app.js` et premier push.

![Création du dépôt GitHub et premier push](captures/02-remote-premier-push.png)

**Figure 03 — Historique initial.** Visualisation de la branche `main` avant la création des branches de fonctionnalités.

![Historique initial](captures/03-historique-initial.png)

**Figure 04 — Branche `feature/salutation` (Dév 1).** Ajout de la fonction `saluer(nom)` sur une branche dédiée.

![Branche feature/salutation](captures/04-feature-salutation.png)

**Figure 05 — Simulation Dév 2 (`feature/compteur`).** Second clone local, ajout de la fonction `compterMots(texte)` et push de la branche.

![Simulation Dév 2](captures/05-dev2-feature-compteur.png)

**Figure 06 — Synchronisation (`git fetch` / `git pull`) et conflit.** Fusion de la PR #1 (`feature/compteur`) dans `main`, puis détection du conflit lors de `git merge main` dans `feature/salutation`.

![Synchronisation et conflit](captures/06-fetch-pull-conflit.png)

**Figure 07 — Résolution du conflit de fusion.** Conservation des deux fonctions (`saluer` et `compterMots`), test avec `node app.js` et commit `merge:`.

![Résolution du conflit de fusion](captures/07-resolution-conflit.png)

**Figure 08 — Pull Request #2 et revue de code.** Création de la PR `feature/salutation` → `main`, commentaire de revue, ajout du commentaire dans `app.js` (`docs:`) et push.

![Pull Request et revue de code](captures/08-pr-et-revue.png)

**Figure 09 — Fusion, nettoyage et historique final.** Merge commit de la PR #2, suppression des branches fusionnées, mise à jour de `main` et état final des PR.

![Fusion et nettoyage final](captures/09-merge-nettoyage-final.png)

## Exécution

```bash
node app.js
```

## Pull Requests réalisées

- PR #1 : https://github.com/ouiamelmoutfi-lab/Lab-2-Workflow-Git-collaboratif/pull/1 (`feature/compteur` → `main`, fusionnée)
- PR #2 : https://github.com/ouiamelmoutfi-lab/Lab-2-Workflow-Git-collaboratif/pull/2 (`feature/salutation` → `main`, fusionnée)

> **Remarque :** GitHub n’autorise pas l’auto-approbation d’une Pull Request depuis le même compte. La revue de code a donc été enregistrée sous forme de commentaire de revue sur la PR #2 avant la fusion.

## Captures GitHub réelles

**Figure 10 — Page principale du dépôt GitHub.** Dépôt `Lab-2-Workflow-Git-collaboratif` publié avec ses fichiers et son historique.

![Dépôt GitHub Lab 2](captures/10-github-repo.png)

**Figure 11 — Pull Request #1 fusionnée (`feature/compteur` → `main`).**

![PR #1 fusionnée](captures/13-github-pr1-merged.png)

**Figure 12 — Pull Request #2 fusionnée (`feature/salutation` → `main`).**

![PR #2 fusionnée](captures/11-github-pr2-merged.png)

**Figure 13 — Modifications (Diff) de la Pull Request #2.** Vue `Files changed` montrant `app.js` avec les deux fonctions conservées après résolution du conflit.

![Diff PR #2](captures/12-github-pr2-diff.png)
