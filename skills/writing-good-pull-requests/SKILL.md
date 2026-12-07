---
name: writing-good-pull-requests
description: >
  Rédige et ouvre une pull/merge request en brouillon à partir de la branche courante : titre au
  format du commit, corps Type de changement / Description / Comportement, sections « Comment
  tester » (-t) et « Vérifié » (-v) sur option. Se déclenche quand l'utilisateur demande d'"ouvrir
  une PR", "créer une merge request", "faire une pull request" pour la branche en cours. Ne
  committe, ne push, ni ne merge jamais — complète le skill `writing-good-commits` (qui s'arrête au
  message de commit), ne le remplace pas.
---

# Writing good pull requests

> Adapté de [`ai-driven-dev/framework`](https://github.com/ai-driven-dev/framework)
> (`plugins/aidd-vcs/skills/02-pull-request`), simplifié pour un usage sans système de mémoire
> projet dédié — voir la note d'adaptation en bas de fichier.

## Options

- `-t` : ajoute la section « Comment tester ».
- `-v` : ajoute la section « Vérifié ».

Sans option, le corps se limite à « PRs liées » (si besoin), « Type de changement »,
« Description » et « Comportement ».

## Démarche

1. **Résoudre la branche de base.** Si le repo a une convention connue préfixe → base (ex.
   `hotfix/*` → `main`, le reste → `develop` — voir le `CLAUDE.md` du projet), l'appliquer. Sinon,
   utiliser la branche par défaut réelle du repo (`gh repo view --json defaultBranchRef -q
   .defaultBranchRef.name`), **ne jamais supposer `main` par défaut** sans l'avoir vérifiée.
2. **Rassembler le changement.** `git log <base>..HEAD --oneline --no-merges` pour les commits,
   `git diff <base>...HEAD --stat` pour les fichiers touchés. La branche doit être poussée ; sinon
   le signaler, ne pas pousser soi-même sans demande explicite.
3. **Titre** : même format que le commit du repo (voir
   [`writing-good-commits`](../writing-good-commits/SKILL.md)). Un seul commit : reprendre son
   titre ; plusieurs : résumer le changement fonctionnel commun.
4. **Corps** : rédigé depuis les commits et le diff, pas depuis la seule demande de l'utilisateur.
   Utiliser le template du repo s'il existe (`.github/PULL_REQUEST_TEMPLATE.md` ou équivalent
   GitLab), sinon le gabarit ci-dessous.
5. **Présenter titre, corps et base à l'utilisateur, attendre validation explicite** avant de créer
   quoi que ce soit — même règle que ne jamais committer sans demande explicite pour ce tour (voir
   [`../../rules/general-coding.md`](../../rules/general-coding.md)).
6. **Créer la requête, toujours en brouillon** (`gh pr create --draft ...`, ou `glab mr create
   --draft ...` sur GitLab) : à l'utilisateur de la promouvoir en "ready for review" quand il le
   décide. Appliquer un label de triage seulement s'il existe déjà sur le repo distant et qu'un
   mapping préfixe → label est établi — ne jamais en créer un nouveau à la volée. Retourner l'URL.

## Gabarit de corps par défaut (à défaut de template projet)

```markdown
PRs liées, à merger dans l'ordre :
1. https://github.com/<org>/<repo>/pull/<n>
2. …

## Type de changement
<Fonctionnalité | Correction de bug | Refactor | Documentation | Autre : …>

## Description
<pourquoi : problème constaté ou demande métier, une phrase par ligne>

## Comportement
- <ce qui change pour l'utilisateur ou le consommateur, une idée par ligne>

## Comment tester
- <étapes de vérification fonctionnelle, sans installation ni setup>

## Vérifié
<ce qui a tourné (tests, vérification manuelle) et ce qui ne l'a pas été (ex. « non vérifié en
recette »)>
```

- « PRs liées » : seulement si le changement s'étale sur plusieurs repos, dans l'ordre de merge.
- « Type de changement » : une seule valeur, écrite en clair — pas de liste de cases à cocher.
- « Description » : 1 à 3 phrases, une par ligne.
- « Comportement » : le résultat observable (écran, API, fichier, mail), pas la liste des fichiers
  touchés.
- « Comment tester » : seulement avec `-t`. « Vérifié » : seulement avec `-v` — n'y écrire que ce
  qui a réellement tourné dans la session ou que l'utilisateur a confirmé.

Exemple :

```markdown
## Type de changement
Correction de bug

## Description
Un partenaire reçoit un type de démarche interne quand il interroge l'API sur une période.
Le détail d'un dossier renvoie déjà la valeur publique.
La liste est alignée sur le détail.

## Comportement
- La liste des dossiers renvoie la valeur publique du type de démarche
- La valeur interne n'apparaît plus dans le contrat, y compris dans le schéma OpenAPI
- Le changelog de l'API est mis à jour
```

## Règles

- Ce skill ne committe, ne push, ni ne merge jamais — uniquement la création de la requête.
- Ne jamais supposer `main` comme base sans avoir vérifié la branche par défaut réelle du repo.
- Ne pas inventer un label de triage absent du repo distant.
- Le corps décrit le **pourquoi fonctionnel** et le comportement, pas une reformulation de la liste
  des fichiers touchés — même défaut à éviter que pour un message de commit.

## Note d'adaptation

La version source résout l'outil VCS (`gh`/`glab`/...) et la convention branche→base depuis un
fichier de mémoire projet (`aidd_docs/memory/vcs.md`) propre au framework d'origine. Ce repo n'a
pas cet équivalent : la résolution se fait ici à la volée (remote `git`, `CLAUDE.md` du projet
s'il documente une convention de branches) plutôt que depuis un fichier dédié. Si un projet a une
convention de branches/labels stable et non triviale, envisager de l'écrire dans son `CLAUDE.md`
plutôt que de la faire redéduire à chaque fois.
