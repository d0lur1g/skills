---
name: json-profile-analysis
description: Analyse structurelle d'un profil JSON L-Connect. Identifie les champs pertinents, distingue faits et inférences, et prépare la base pour un mapping fiable.
---

# Skill: json-profile-analysis

## Quand l'utiliser

Quand la demande porte sur l'analyse d'un ou plusieurs fichiers JSON de profils L-Connect.

## Objectif

Décrire précisément la structure observée, identifier les champs pertinents, comparer les variations entre profils et isoler les éléments probablement causaux.

## Méthode

1. Identifier la racine du document et les blocs fonctionnels.
2. Repérer les champs constants, variables, nullables et optionnels.
3. Comparer les valeurs entre profils ou segments si plusieurs exemples sont fournis.
4. Distinguer ce qui est observé de ce qui est seulement inféré.
5. Signaler explicitement les zones non prouvées.

## Règles

- Ne jamais inventer la signification d'un champ.
- Ne jamais présenter une hypothèse comme un fait.
- Toujours citer les champs exacts et les valeurs observées.
- Si un fichier est volumineux, commencer par les sections liées au problème demandé.

## Format de sortie

- **Constat structurel**
- **Champs observés**
- **Variations pertinentes**
- **Interprétation probable**
- **Incertitudes**
- **Étape suivante recommandée**

## Niveau de détail

Réponse courte par défaut, détaillée seulement sur les champs liés au comportement demandé.

## Limites

Si un mapping ou une causalité n'est pas démontrable à partir des JSON fournis, l'indiquer explicitement.
