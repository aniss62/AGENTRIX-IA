# SOP 07 — Produce loop (réapprovisionnement de la file)

**Objectif :** garantir qu'il reste toujours au moins une ligne au statut `intake` dans
Airtable *Content Pipeline* (base `agentrix`, `appcoqhKXGbCttULR`), pour que le cycle
hebdomadaire AIBlogs ne retombe jamais silencieusement à vide.

**Déclencheur :** le cycle hebdomadaire AIBlogs interroge *Content Pipeline*
(`tblZzPYzfxEiWlcnb`) et ne trouve aucune ligne au statut `intake`.

**Responsable :** Claude, à partir de `blog-blueprint/calendar.md`, et des tables Airtable
*Keyword Universe* (`tblBsm1OSggXw44wN`) et *Content Pipeline* (`tblZzPYzfxEiWlcnb`).

## Étapes

1. **Relire `blog-blueprint/calendar.md`** — reprendre les 4 piliers et leurs satellites
   listés dans le tableau "Clusters de sujets".
2. **Faire l'inventaire de ce qui est déjà couvert** — lister les `Slug` existants dans
   *Content Pipeline* et les `Query` existantes dans *Keyword Universe* (tous statuts
   confondus), puis comparer chaque satellite du calendrier à cet inventaire pour isoler
   les sujets jamais saisis.
3. **Choisir les sujets à regarnir** — prendre au moins assez de satellites non couverts
   pour tenir plusieurs semaines de cycle (viser un batch plutôt qu'un seul sujet, pour ne
   pas revenir ici chaque semaine).
4. **Auditer chaque sujet retenu** — 2 recherches WebSearch reformulées différemment par
   sujet, pour juger la concurrence SERP classique (`SERP Difficulty`) et la probabilité
   d'être repris par les moteurs IA (`GEO Winnability`). En déduire le `Quadrant`
   (🟢 Write-first / 🔵 GEO-play / 🟡 SEO-play / 🔴 Defer), selon la grille : SERP
   difficulté faible + GEO élevé → Write-first ; SERP élevé + GEO élevé → GEO-play ;
   SERP faible + GEO faible → SEO-play ; SERP élevé + GEO faible → Defer.
5. **Créer les lignes Airtable liées entre elles** :
   - une ligne dans *Keyword Universe* par sujet (`Query`, `Cluster`, `Pillar`,
     `Spoke Role` = `Spoke` pour un satellite, `SERP Difficulty`, `GEO Winnability`,
     `Quadrant`, `SERP Notes` résumant l'audit, `Last Scanned` = date du jour) ;
   - une ligne liée dans *Content Pipeline* (`Slug` kebab-case unique, `Title`
     provisoire, `Status` = `intake`, lien `Keyword Universe` vers la ligne créée).
6. **Si tous les satellites de `calendar.md` sont déjà couverts** — ne jamais inventer de
   sujet hors calendrier. Signaler le fait à l'utilisateur et proposer d'enrichir
   `calendar.md` avec de nouveaux clusters ou satellites avant de continuer.

## Sortie
- Au moins une ligne *Content Pipeline* au statut `intake`, liée à une ligne *Keyword
  Universe* avec un `Quadrant` renseigné, disponible pour le prochain cycle AIBlogs.

## Terminé quand
Le batch de sujets choisi est entièrement saisi dans Airtable (lignes liées,
`Last Scanned` à jour) et prêt à être consommé par le cycle hebdomadaire.

## Contrôle qualité
- Pas de doublon : chaque nouveau `Slug` / `Query` est vérifié contre l'existant pour
  éviter la cannibalisation avec un article déjà publié, en cours, ou déjà en file.
- Le `Quadrant` est toujours renseigné avant de laisser une ligne en `intake` ; une ligne
  sans `SERP Difficulty` / `GEO Winnability` / `Quadrant` n'est pas exploitable par le
  cycle suivant.
- Les descriptions des tables *Keyword Universe* et *Content Pipeline* dans Airtable
  renvoient à ce fichier (`blueprints/sops/07-produce-loop.md`, chemin historique avant la
  création de ce SOP) : ce document est la version de référence.
