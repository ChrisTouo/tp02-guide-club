# TP 2 — Versionner le guide du club : observations

Projet : `tp-cicd/tp02-guide-club` · Exécuté le 10/12/2026 · Christian Touoyim

- Dépôt : https://github.com/ChrisTouo/tp02-guide-club
- Pull request : https://github.com/ChrisTouo/tp02-guide-club/pull/1
- Tag : https://github.com/ChrisTouo/tp02-guide-club/releases/tag/v1.0.0

> Identité Git : les commits sont signés avec l'adresse `noreply` du compte GitHub
> (156022993+ChrisTouo@users.noreply.github.com), car l'adresse e-mail du compte est
> réglée en « privée » et le dépôt est public.

## Exercice 0 — Créer le guide

- Manipulation : création de `README.md` et `salle.txt` (« Salle A »), `git init -b main`, `git add .`, `git status`, `git commit -m "Initialiser le projet"`, ajout du remote, `git push -u origin main`.
- Attendu : les deux fichiers dans l'index, puis le premier commit publié sur GitHub.
- Observé : `git status` liste `new file: README.md` et `new file: salle.txt` ; commit `e5f5931` ; branche `main` visible sur GitHub.
- Explication : `git add` place les fichiers dans l'index, `git commit` les enregistre dans l'historique local, et seul `git push` les envoie sur GitHub.
- Preuve : https://github.com/ChrisTouo/tp02-guide-club/commit/e5f5931

## Exercice 1 — Suivre une modification jusqu'au commit

| Étape | Commande | Sortie observée | Où est la modification ? |
|---|---|---|---|
| 1 | `git switch -c feature/horaires`, ajout de la phrase | — | dossier de travail |
| 2 | `git status --short` | ` M README.md` (M en **2ᵉ** colonne) | dossier de travail, pas encore indexée |
| 3 | `git add README.md` puis `git status --short` | `M  README.md` (M en **1ʳᵉ** colonne) | index (prête pour le commit) |
| 4 | `git commit -m "Préciser l'heure de réunion"` puis `git log -1 --oneline` | `5b4c1ca Préciser l'heure de réunion` | historique |
| 5 | `git status --short` | (rien) | dossier propre |

- Explication : `git diff` montre la différence entre le dossier de travail et l'index ; `git diff --staged` montre la différence entre l'index et le dernier commit. Les deux ont affiché la ligne `+La réunion commence à 15 h.`, chacune au moment où la modification se trouvait dans la zone qu'elle compare.

## Exercice 2 — Faire relire et fusionner une branche

- Manipulation : `git push -u origin feature/horaires`, ouverture de la pull request n°1, relecture de *Files changed*, fusion, puis `git switch main`, `git pull --ff-only`, `git log --oneline --graph --all`.
- Attendu : la phrase « La réunion commence à 15 h. » présente sur `main`.
- Observé : *Files changed* montre une seule ligne ajoutée dans `README.md`. Après la fusion, `git pull --ff-only` affiche `Updating e5f5931..9ff623b  Fast-forward` et le README contient la phrase. Graphe :
  ```
  *   9ff623b Merge pull request #1 from ChrisTouo/feature/horaires
  |\
  | * 5b4c1ca Préciser l'heure de réunion
  |/
  * e5f5931 Initialiser le projet
  ```
- Preuve : https://github.com/ChrisTouo/tp02-guide-club/pull/1

**Point de contrôle.**
- Branche source : `feature/horaires`. Branche cible : `main`.
- Flux à branches courtes : chaque branche contient une petite modification, vit peu de temps et est intégrée rapidement à `main` après relecture. Les écarts avec `main` restent faibles, donc les conflits sont rares et faciles à régler, et on peut intégrer (et tester) très souvent. C'est ce que demande la CI.
- GitFlow ajoute des branches longues, en particulier **`develop`**, la branche d'intégration permanente à côté de `main` (avec aussi des branches `release/*` et `hotfix/*`). Les modifications y restent plus longtemps avant d'arriver en production, ce qui espace les intégrations.

## Exercice 3 — Produire et résoudre un conflit

- Manipulation : branches `atelier/salle-b` (« Salle B ») et `atelier/salle-c` (« Salle C ») créées depuis le même commit de `main` (`9ff623b`), puis `git merge --ff-only atelier/salle-b` et `git merge --no-ff atelier/salle-c`.
- Attendu : un message `CONFLICT`.
- Observé :
  ```
  Auto-merging salle.txt
  CONFLICT (content): Merge conflict in salle.txt
  Automatic merge failed; fix conflicts and then commit the result.
  ```
  `git status` indique `both modified: salle.txt` et le fichier contient :
  ```
  <<<<<<< HEAD
  Salle B
  =======
  Salle C
  >>>>>>> atelier/salle-c
  ```
- Explication : la première fusion est une avance rapide (`main` passe sur « Salle B »). La seconde branche modifie **la même ligne** depuis le même point de départ, donc Git ne peut pas choisir seul : il marque les deux versions (`HEAD` = Salle B, `atelier/salle-c` = Salle C) et attend une décision humaine.
- Arbitrage retenu : le fichier est remplacé par une seule ligne `Salle C`, puis `git add salle.txt` et `git commit -m "Retenir la salle C après arbitrage"` (commit `3ab6856`).

**Point de contrôle.** `salle.txt` ne contient plus que `Salle C`, et le graphe conserve les deux travaux :
```
*   3ab6856 Retenir la salle C après arbitrage
|\
| * 4f162b2 Proposer la salle C
* | 8a7f5fc Proposer la salle B
|/
*   9ff623b Merge pull request #1 from ChrisTouo/feature/horaires
```

## Exercice 4 — Tester un contrôle local et marquer une version

Script du hook `.git/hooks/pre-commit` (rendu exécutable avec `chmod +x`) :
```sh
#!/bin/sh
if ! git show :README.md | grep -q '^# Guide du club$'; then
  echo 'Commit refusé. Titre attendu : # Guide du club'
  exit 1
fi
```
`git config --get core.hooksPath` ne renvoie rien : Git lit bien les hooks dans `.git/hooks`.

### Commit refusé
- Manipulation : titre remplacé par `# Guide modifié`, `git add README.md`, `git commit -m "Essayer un titre invalide"`, puis `git status --short` et `git log -1 --oneline`.
- Attendu : le hook refuse le commit.
- Observé :
  ```
  Commit refusé. Titre attendu : # Guide du club
  code de sortie: 1
  $ git status --short
  M  README.md
  $ git log -1 --oneline
  5376cc7 Ajouter les observations du TP 2
  ```
- Explication : `git show :README.md` lit la version **indexée** du README, celle qui partirait dans le commit. Le titre attendu est absent, donc le hook sort avec le code 1 et Git annule le commit. La modification reste dans l'index (M en 1ʳᵉ colonne), mais l'historique ne bouge pas : le dernier commit est toujours `5376cc7`.

### Commit accepté et tag
- Manipulation : titre `# Guide du club` rétabli, ajout de « Contactez le bureau du club. », `git add README.md`, `git commit -m "Ajouter une consigne de contact"`, `git push`, `git tag -a v1.0.0 -m "Première version du guide"`, `git push origin v1.0.0`, `git show --no-patch v1.0.0`.
- Attendu : le hook laisse passer le commit ; le tag est créé puis visible sur GitHub.
- Observé : `[main c978c19] Ajouter une consigne de contact` (code 0). `git show --no-patch v1.0.0` affiche :
  ```
  tag v1.0.0
  Tagger: Christian Touoyim <156022993+ChrisTouo@users.noreply.github.com>

  Première version du guide

  commit c978c199737d76f7e57f256284d6f90b231aa661
      Ajouter une consigne de contact
  ```
- Explication : le titre indexé correspond à la règle, donc le hook se termine sans erreur et le commit est enregistré. Le tag annoté `v1.0.0` marque ce commit comme première version du guide.
- Preuve : https://github.com/ChrisTouo/tp02-guide-club/releases/tag/v1.0.0

**Point de contrôle.**
- Dans un second clone du dépôt, `ls .git/hooks/pre-commit` répond `No such file or directory`, et le hook n'apparaît nulle part sur GitHub. Le dossier `.git/hooks` n'est pas versionné : il n'est ni envoyé par `git push`, ni copié par `git clone`. Chaque poste qui veut ce contrôle doit donc installer le hook lui-même, et un développeur peut le contourner avec `git commit --no-verify`.
- Contrôle distant choisi : un **workflow GitHub Actions** qui vérifie le titre du README à chaque push et pull request, associé à une **règle de protection de la branche `main`** (*Require status checks to pass before merging*). La règle s'applique alors à toute l'équipe, côté serveur, et aucune fusion ne passe si le contrôle échoue.

## Ce que Git a dans l'index à chaque étape (grille de validation)
- Après une modification non indexée : l'index contient encore l'ancienne version ; la nouvelle est seulement dans le dossier de travail (` M`).
- Après `git add` : l'index contient la nouvelle version, prête pour le commit (`M `).
- Après `git commit` : l'index et l'historique sont identiques ; `git status --short` est vide.
- Pendant le conflit : l'index marque `salle.txt` comme non fusionné (`both modified`) jusqu'au `git add` de la version arbitrée.
- Après un commit refusé par le hook : l'index garde la modification, mais l'historique n'a pas changé.
