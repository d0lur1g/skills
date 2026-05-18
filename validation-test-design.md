---
name: validation-test-design
description: Conçoit la méthode de validation la plus courte et fiable avant d'intégrer un mapping, un correctif ou une évolution du parser dans lconnect-auto-profiler.
---

# Skill: validation-test-design

## Quand l'utiliser

Quand il faut sécuriser une hypothèse de mapping, un correctif ou une évolution du parser/mapper avant intégration.

## Objectif

Définir la méthode de validation la plus courte et la plus fiable.

## Méthode

1. Identifier ce qui doit être prouvé.
2. Choisir le niveau de validation adapté : test unitaire, test d'intégration, test manuel, comparaison de payload.
3. Définir l'entrée exacte.
4. Définir la sortie attendue.
5. Définir le critère d'échec observable.

## Règles

- Préférer un test court et discriminant.
- Toujours préciser les données d'entrée.
- Toujours décrire le résultat attendu de manière observable.
- Si un test automatique est difficile, proposer un protocole manuel précis.

## Format de sortie

- **Hypothèse à valider**
- **Entrée de test**
- **Procédure**
- **Résultat attendu**
- **Critère d'échec**
- **Niveau de confiance après validation**

## Limites

Un test passant sur un seul profil ne valide pas le mapping global. Préciser le périmètre de couverture.
