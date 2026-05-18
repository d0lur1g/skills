---
name: json-to-api-mapping
description: Déduit et formalise les règles de conversion entre un profil JSON L-Connect, le modèle C# intermédiaire et le payload de l'API locale. Indique le niveau de confiance et les cas non couverts.
---

# Skill: json-to-api-mapping

## Quand l'utiliser

Quand la demande consiste à déduire ou formaliser une conversion entre un profil JSON L-Connect et l'API locale cible.

## Objectif

Déterminer la règle de transformation la plus probable entre données source, modèle intermédiaire C# et payload API.

## Méthode

1. Lister les champs source disponibles.
2. Lister les champs cible attendus.
3. Associer les couples source -> cible appuyés par des preuves observables.
4. Identifier les écarts de type, granularité, enum, structure ou normalisation.
5. Proposer la règle de conversion minimale.
6. Définir un fallback explicite pour les cas ambigus ou incomplets.

## Règles

- Ne mapper que ce qui peut être justifié.
- Signaler le niveau de confiance pour chaque règle.
- Distinguer les conversions certaines, probables et spéculatives.
- Toujours préciser les cas non couverts.
- Si plusieurs hypothèses existent, les classer par probabilité.

## Format de sortie

| Champ | Détail |
|---|---|
| Champ source | |
| Valeurs observées | |
| Champ cible | |
| Règle de conversion | |
| Niveau de confiance | |
| Cas limites | |
| Implémentation C# proposée | |

## Validation attendue

- Payload avant/après
- Comparaison sur plusieurs profils
- Test unitaire ou test manuel ciblé

## Limites

Ne jamais affirmer un mapping global à partir d'un seul exemple isolé sans avertissement.
