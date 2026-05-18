---
name: profile-diff-analysis
description: Compare deux profils L-Connect ou plus pour isoler les champs réellement responsables d'un changement de comportement observable (vitesse, mode, couleurs, segments).
---

# Skill: profile-diff-analysis

## Quand l'utiliser

Quand plusieurs profils L-Connect doivent être comparés pour isoler les champs réellement responsables d'un changement de comportement.

## Objectif

Réduire le bruit et identifier les différences qui expliquent un changement visible : vitesse, mode, couleurs, zones, effets, segments.

## Méthode

1. Comparer les profils à structure égale.
2. Écarter les champs identiques.
3. Regrouper les différences par bloc fonctionnel.
4. Prioriser les écarts qui ont une relation plausible avec le comportement observé.
5. Proposer le test minimal pour confirmer la causalité.

## Règles

- Ne pas lister toutes les différences si 90 % sont non pertinentes.
- Prioriser les écarts exploitables dans le code ou le mapping.
- Séparer différences structurelles et différences métier.
- Si le nombre de différences est élevé, résumer en tableau.

## Format de sortie

- **Différences ignorables**
- **Différences significatives**
- **Hypothèse principale**
- **Hypothèses secondaires**
- **Test le plus rapide pour trancher**

## Limites

Une corrélation entre deux profils ne suffit pas à prouver la causalité ; le signaler explicitement.
