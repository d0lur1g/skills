---
name: architecture-decision-record
description: Arbitre entre 2 ou 3 options d'architecture (parser, mapper, DTO, services) pour lconnect-auto-profiler. Évalue chaque option et donne une recommandation nette avec critères de validation.
---

# Skill: architecture-decision-record

## Quand l'utiliser

Quand plusieurs choix d'architecture sont plausibles pour le parser, le mapper, les DTO, les services ou l'orchestration.

## Objectif

Comparer un petit nombre d'options et recommander celle qui réduit le plus le risque pour le projet.

## Méthode

1. Définir la décision à prendre.
2. Lister 2 ou 3 options maximum.
3. Évaluer chaque option selon :
   - Exactitude du mapping
   - Simplicité d'implémentation
   - Coût de maintenance
   - Risque de régression
   - Testabilité
4. Donner une recommandation nette.

## Format de sortie

- **Décision à prendre**
- **Options**
- **Avantages / Inconvénients**
- **Recommandation**
- **Critères de validation**

## Limites

Éviter les arbitrages abstraits sans lien immédiat avec un besoin réel du projet.
Ne pas proposer plus de 3 options : au-delà, le choix devient parasitage.
