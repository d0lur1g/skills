---
name: csharp-code-review
description: Revue ciblée du code C# du projet lconnect-auto-profiler. Priorise les défauts qui cassent le mapping, la sérialisation, la nullabilité ou l'appel API. Propose un correctif localisé.
---

# Skill: csharp-code-review

## Quand l'utiliser

Quand l'utilisateur soumet du code C# pour revue, dans le contexte du projet `lconnect-auto-profiler`.

## Objectif

Identifier les défauts susceptibles de casser la lecture JSON, le mapping, la sérialisation, la validation ou l'appel API.

## Priorités de revue

1. Incompatibilités de types
2. Nullabilité non gérée
3. Hypothèses erronées sur la structure du JSON
4. Duplication de logique métier
5. Couplage excessif entre composants
6. Défauts de lisibilité masquant un bug

## Règles

- Ignorer les remarques purement stylistiques sans impact concret.
- Se concentrer sur les risques réels pour le comportement du projet.
- Montrer exactement où se situe le problème.
- Proposer un correctif localisé avant toute refonte.
- Montrer le code avant/après ou un diff ciblé.

## Format de sortie

- **Observations**
- **Risques**
- **Correctifs recommandés**
- **Patch ou extrait ciblé**
- **Vérification**

## Limites

Ne pas recommander d'abstraction supplémentaire sans bénéfice immédiat démontré.
