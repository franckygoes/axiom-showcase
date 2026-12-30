# AXIOM — Gouverner l'intelligence artificielle

**Projet de Franck Melka / TechToolGeek** · Présentation du 30 décembre 2026

[Retour à la vitrine publique (English)](../README.md)

## Pourquoi AXIOM ?

Une intelligence artificielle peut proposer une solution, écrire du code ou
accomplir une tâche. Mais la qualité apparente d'une réponse ne suffit pas à
prouver qu'elle respecte les contraintes, qu'elle est correcte ou qu'une
exécution est autorisée.

AXIOM est une architecture de gouvernance des agents IA, conçue pour transformer
une demande humaine en mission contrôlée, vérifiable et traçable. Ce n'est pas
un nouveau modèle de langage : c'est une couche de gouvernance qui encadre son
utilisation.

L'objectif est de séparer ce que l'IA propose, ce qu'elle exécute, ce qui est
vérifié et ce que l'humain autorise.

## La métaphore de la ruche

Franck se représente comme l'apiculteur. La Ruche est l'environnement de travail
commun ; chaque agent est une abeille spécialisée qui accomplit une mission
définie. L'intelligence vient de la complémentarité des rôles et non d'une
autonomie illimitée. L'apiculteur fixe les règles et garde la décision finale.

```mermaid
flowchart TD
  A[Humain : objectif et contraintes] --> B[AXIOM ELITE : analyse de la demande]
  B --> C[Prompty : plan de mission encadré]
  C --> D[Ruche : agents spécialisés]
  D --> E[Validation et revue contradictoire]
  E --> F[Gouvernance : ALLOW / REVIEW / BLOCK]
  F --> G[Mission Control : preuves et journal]
  G --> H[Décision humaine selon le contrat]
```

Ce schéma pédagogique résume les rôles ; la carte détaillée de l'architecture
est disponible [ici](ARCHITECTURE.md).

| Étape | Fonction |
| --- | --- |
| Cadrage | Clarifier le besoin, le périmètre et les actions autorisées. |
| Planification | Préparer une mission, avec des rôles et des contraintes explicites. |
| Exécution | Confier les tâches aux agents enregistrés. |
| Validation | Vérifier les résultats, les preuves et les limites ; rechercher les contradictions. |
| Décision | Autoriser, demander une revue ou bloquer selon les règles de la mission. |
| Traçabilité | Conserver l'historique et les éléments utiles à une reprise contrôlée. |

## Un exemple concret

Imaginons un projet de recherche où un assistant construit une méthode
prédictive et un autre intervient comme consultant contradictoire. Le second
questionne les hypothèses, les données admissibles et le protocole de validation.
Les résultats sont comparés selon des critères définis à l'avance, dans des
conditions reproductibles. Les preuves sont conservées et toute action finale
soumise à autorisation reste bloquée tant que cette autorisation manque.

Il ne s'agit pas de faire voter deux IA pour décider de la vérité. La séparation
des rôles favorise la critique ; elle ne garantit pas l'indépendance scientifique
ni l'absence d'erreurs. Cet exemple est un principe de travail et non une
présentation d'un modèle de recherche validé.

## Les éléments de preuve publiés

La base de référence vérifiée le 8 novembre 2026 est conservée dans cette vitrine.

| Élément | Résultat documenté |
| --- | --- |
| AXIOM Suite | v1.2.0 |
| AXIOM Platform | v1.1.0 |
| Tests de la plateforme privée | 406 |
| Scénarios emblématiques | 16 |
| Scénarios de persistance et reprise | 10 |
| Compétences de gouvernance | 5 |

Cette mise à jour est documentaire : elle ne constitue pas une annonce de nouvelle
version ni une nouvelle validation de la plateforme privée.

- [Matrice des scénarios](../evidence/SCENARIO_MATRIX.md)
- [Synthèse structurée de la vérification](../evidence/verification-summary.json)
- [Périmètre public et limites](PUBLIC_BOUNDARY.md)

Le script `verify_showcase.py` vérifie les empreintes SHA-256 et la cohérence des
preuves publiques. Il ne réexécute pas les tests de la plateforme privée.

## Ce que cette vitrine ne prétend pas démontrer

AXIOM ne garantit ni l'exactitude de toutes les réponses d'une IA, ni la sécurité
absolue, ni la validité clinique d'un modèle. C'est une architecture de contrôle
et d'évaluation dont les propriétés doivent être vérifiées dans chaque périmètre.

Le moteur privé, les politiques internes, les prompts, les secrets, les travaux
confidentiels et les données de recherche ne sont pas distribués. Cette vitrine
n'est pas une distribution open source ; aucun droit de réutilisation n'est
accordé par sa publication (voir [NOTICE](../NOTICE.md)).

**La philosophie d'AXIOM : faire de l'IA une force de travail gouvernée, sans
abandonner la responsabilité humaine.**
