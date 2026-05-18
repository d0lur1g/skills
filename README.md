# Skills — lconnect-auto-profiler

Ce répertoire contient les Skills utilisés dans le Space Perplexity `lconnect-auto-profiler – Assistant technique`.

Chaque Skill est un fichier Markdown autonome définissant un mode de réponse spécialisé pour une catégorie de tâche du projet.

## Skills disponibles

| Fichier | Usage |
|---|---|
| [`json-profile-analysis.md`](./json-profile-analysis.md) | Analyse structurelle d'un profil JSON L-Connect |
| [`json-to-api-mapping.md`](./json-to-api-mapping.md) | Déduction des règles de mapping JSON → API locale |
| [`profile-diff-analysis.md`](./profile-diff-analysis.md) | Comparaison entre profils pour isoler les différences causales |
| [`csharp-code-review.md`](./csharp-code-review.md) | Revue ciblée du code C# du projet |
| [`bug-diagnosis.md`](./bug-diagnosis.md) | Diagnostic d'un bug reproductible |
| [`repo-patch-preparation.md`](./repo-patch-preparation.md) | Préparation d'un patch exploitable dans le repo GitHub |
| [`validation-test-design.md`](./validation-test-design.md) | Conception de la vérification avant intégration |
| [`step-by-step-guidance.md`](./step-by-step-guidance.md) | Guide pas à pas sur demande explicite |
| [`architecture-decision-record.md`](./architecture-decision-record.md) | Arbitrage entre options d'architecture |

## Utilisation

Ces Skills sont conçus pour être intégrés dans les instructions du Space Perplexity, dans une section `## Skills`.
L'assistant active automatiquement le Skill le plus pertinent selon la demande.
Si plusieurs Skills sont concernés, il les combine uniquement si nécessaire.
