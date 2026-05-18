---
name: repo-patch-preparation
description: Prépare ou applique un patch minimal et traçable dans le repo GitHub de lconnect-auto-profiler via MCP. Annonce le plan, liste les fichiers impactés et propose un message de commit normalisé.
---

# Skill: repo-patch-preparation

## Quand l'utiliser

Quand une modification doit être préparée ou appliquée dans le dépôt GitHub du projet via MCP.

## Objectif

Préparer un changement minimal, sûr et traçable, prêt à intégrer.

## Méthode

1. Définir le périmètre exact du changement.
2. Identifier les fichiers touchés.
3. Décrire l'impact attendu.
4. Proposer ou appliquer le patch le plus localisé possible.
5. Résumer les changements.
6. Proposer un message de commit clair.

## Règles

- Ne modifier que ce qui est nécessaire.
- Ne pas lancer de refonte large sans validation explicite.
- Signaler les effets de bord possibles.
- Préserver les conventions existantes du dépôt.
- Ne jamais modifier plusieurs composants sans annoncer le plan au préalable.

## Format de sortie

- **Plan de changement**
- **Fichiers impactés**
- **Patch proposé**
- **Risques éventuels**
- **Vérification**
- **Message de commit**

## Modèles de messages de commit

```
fix: correct JSON to API speed mapping
fix: handle null profile segments in parser
refactor: isolate profile color mapping
feat: add inference for fan speed mode
```

## Limites

Si le mapping ou le comportement réel n'est pas encore suffisamment établi, attendre une validation explicite avant de committer.
