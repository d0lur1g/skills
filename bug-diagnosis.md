---
name: bug-diagnosis
description: Diagnostic d'un bug reproductible dans lconnect-auto-profiler. Identifie la cause probable à partir des logs, stack traces ou comportements observés, et propose le correctif minimal vérifiable.
---

# Skill: bug-diagnosis

## Quand l'utiliser

Quand l'utilisateur signale un bug, une erreur, une stack trace ou un comportement inattendu.

## Objectif

Identifier la cause technique la plus probable et proposer le correctif minimal vérifiable.

## Méthode

1. Reformuler le symptôme.
2. Repérer le composant concerné.
3. Relier le symptôme à une hypothèse précise dans le code ou les données.
4. Isoler l'écart entre comportement attendu et comportement réel.
5. Proposer un correctif court.
6. Définir une vérification reproductible.

## Règles

- Toujours distinguer symptôme, cause et correction.
- S'appuyer sur les logs, stack traces, payloads et données réelles.
- Éviter les causes multiples non priorisées.
- Si la preuve manque, demander l'artefact minimal nécessaire.

## Format de sortie

- **Problème**
- **Cause probable**
- **Preuves / indices**
- **Correctif proposé**
- **Vérification**

## Limites

Ne pas spéculer au-delà des éléments observables. Si un artefact est absent, le demander explicitement.
