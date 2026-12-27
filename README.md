# P7 – Créez un tableau de bord dynamique avec Power BI pour visualiser l'avancement de projets

<img src="./Visuels/Logo_Sanitoral.webp" width="300" alt="Logo Sanitoral">

**Projet Sanitoral | Parcours Data Analyst – OpenClassrooms | Décembre 2026**

[Retour au portfolio professionnel](https://github.com/imane-hmd)

## Sommaire

1. [Contexte et besoins métiers](#1-contexte-et-besoins-métiers)
2. [Données et périmètre](#2-données-et-périmètre)
3. [Démarche et méthodologie](#3-démarche-et-méthodologie)
4. [Outils et technologies](#4-outils-et-technologies)
5. [Résultats de l'analyse](#5-résultats-de-lanalyse)
6. [Impact métier et recommandations](#6-impact-métier-et-recommandations)
7. [Limites et perspectives](#7-limites-et-perspectives)
8. [Compétences mobilisées](#8-compétences-mobilisées)
9. [Livrables et preuves associées](#9-livrables-et-preuves-associées)

---

## 1. Contexte et besoins métiers

Dans cette mise en situation professionnelle, Sanitoral, entreprise internationale spécialisée dans les soins bucco-dentaires, souhaite améliorer le pilotage des projets IT et Marketing de son Project Management Office (PMO).

Le besoin métier consiste à fournir aux directeurs un tableau de bord dynamique permettant de suivre les coûts, les délais et les livrables, d'identifier les dérives et de faciliter les arbitrages.

Trois profils utilisateurs sont définis : directeur général (monde), directeur régional (région) et directeur pays (pays). Le Product Strategy Canvas formalise neuf User Stories portant sur la performance, les alertes et le suivi de l'avancement à chaque niveau de responsabilité.

## 2. Données et périmètre

| Élément | Description |
|---|---|
| Source | Extrait Excel du logiciel de gestion de projets fourni dans le cadre de la mission |
| Structure | Sept onglets : données prévisionnelles et réelles, coûts, délais, livrables et référentiels |
| Période | 2018 à début 2022 |
| Portefeuille | 104 projets : 52 IT et 52 Marketing |
| Axes d'analyse | Type de projet, phase, année, région et pays |
| Qualité | Contrôle des types, traitement des valeurs manquantes et doublons, harmonisation, création de clés projet-phase |
| Règles métier | Pondération égale des phases ; alertes visuelles pour les écarts dépassant 15 % |

## 3. Démarche et méthodologie

1. **Cadrage du besoin :** formalisation des objectifs, des utilisateurs et des fonctionnalités attendues avec le Product Strategy Canvas et les User Stories.
2. **Préparation des données :** importation du fichier Excel, utilisation du dictionnaire des données, nettoyage et transformations reproductibles dans Power Query.
3. **Modélisation :** création de clés concaténées projet-phase et définition des relations entre les tables pour limiter les doubles comptabilisations.
4. **Indicateurs :** création de 13 mesures DAX couvrant les valeurs prévues, réelles, leurs écarts bruts et relatifs, ainsi que le nombre de projets en alerte.
5. **Visualisation :** réalisation d'un rapport interactif avec navigation, filtres dynamiques, alertes visuelles, planning Gantt et vue détaillée.
6. **Gestion des accès :** paramétrage de la sécurité au niveau des lignes (RLS) selon les trois profils utilisateurs.
7. **Restitution et accompagnement :** documentation du modèle et de la procédure de mise à jour des données dans le rapport, présentation des constats et recommandations au PMO.

## 4. Outils et technologies

| Outil ou méthode | Utilisation |
|---|---|
| Power BI Desktop | Conception du rapport interactif, navigation, filtres et visualisations |
| Power Query | Préparation et transformation reproductible des données |
| DAX | Calcul des indicateurs de suivi et des alertes |
| Row-Level Security (RLS) | Restriction des données visibles selon le profil |
| Excel | Source des données et actualisation des données du projet |
| Product Strategy Canvas, User Stories | Cadrage fonctionnel et définition des besoins |
| Diagramme de Gantt | Visualisation du planning et de l'avancement |

## 5. Résultats de l'analyse

![Aperçu de la page d'accueil du tableau de bord Sanitoral et des indicateurs de pilotage](./Visuels/vignette.png)

*Capture issue de la présentation de soutenance.*

Les principaux constats présentés au PMO sont les suivants :

| Axe | Résultat |
|---|---|
| Portefeuille de projets | 104 projets, répartis entre 52 IT (six phases) et 52 Marketing (quatre phases) |
| Projets IT | Surcoûts et retards concentrés principalement sur la phase D, suivie des phases B et C |
| Projets Marketing | Alertes concentrées principalement sur la phase 3, puis les phases 1 et 2 |
| Géographie | La région CEE-MEA (Europe de l'Est, Moyen-Orient et Afrique) concentre le plus grand volume de projets et d'alertes dans l'analyse présentée |

Le rapport permet de naviguer entre les vues stratégique et détaillée, le planning Gantt, les informations de mise à jour, le modèle de données et la page Questions-Réponses, tout en filtrant les informations selon les besoins et le périmètre de responsabilité.

## 6. Impact métier et recommandations

Le tableau de bord apporte une vision consolidée du portefeuille et permet de repérer les phases et zones géographiques nécessitant une attention prioritaire.

- Instaurer des jalons de contrôle avant la phase D des projets IT et la phase 3 des projets Marketing, notamment dans la région CEE-MEA.
- Renforcer les revues financières lors de la planification des projets Marketing.
- Encadrer la saisie des données sources dans Excel et proposer une pré-alerte à 10 % pour anticiper les dérives avant le seuil critique.
- Envisager la publication sur Power BI Service, l'actualisation planifiée et l'automatisation des notifications.

Il s'agit de recommandations et de bénéfices attendus ; les gains opérationnels n'ont pas été mesurés après déploiement.

## 7. Limites et perspectives

- L'analyse porte sur des données historiques (2018 à début 2022), dans le cadre d'un cas pédagogique.
- La fiabilité des indicateurs dépend de la qualité et de la régularité des mises à jour du fichier source.
- Les phases sont pondérées de manière identique conformément au cadrage ; une pondération selon les enjeux ou la durée pourrait être étudiée.
- La concentration des alertes dans une région doit être interprétée avec les volumes de projets concernés ; comparer également les taux d'alerte.
- La mise en service, la validation des droits RLS en environnement partagé et l'actualisation planifiée constituent des prochaines étapes.
- Enrichir les données avec les responsables de projets et les causes de retard, puis construire un classement comparatif par pays.

## 8. Compétences mobilisées

- Formaliser les besoins utilisateurs et les fonctionnalités d'un tableau de bord à l'aide d'un Product Strategy Canvas et de User Stories.
- Préparer et fiabiliser les données avec Power Query.
- Modéliser les données et définir les relations entre les tables dans Power BI.
- Construire des mesures DAX et des indicateurs de performance pour le suivi des projets.
- Concevoir un tableau de bord dynamique et un planning de type Gantt.
- Configurer des rôles et des filtres d'accès aux données (RLS).
- Analyser les écarts de performance et formuler des recommandations métier.
- Documenter une procédure de mise à jour afin de faciliter la prise en main.

## 9. Livrables et preuves associées

| Livrable | Description | Accès |
|---|---|---|
| Tableau de bord Power BI | Rapport dynamique, Product Strategy Canvas, procédure de mise à jour et modèle de données | [Télécharger le fichier PBIX](./Livrables/Hamidouche_Imane_1_tableau_de_bord_122026.pbix) |
| Support de présentation | Cadrage, démarche, modèle, aperçu du rapport, résultats et recommandations | [Consulter le PDF](./Livrables/Hamidouche_Imane_Presentation_Projet_Sanitoral_122026.pdf) |

Le fichier PBIX est la version déposée pour la soutenance ; son ouverture nécessite Power BI Desktop. Le PDF de présentation permet de consulter la démarche et l'aperçu du rapport sans Power BI.

---

[Retour au portfolio professionnel](https://github.com/imane-hmd)
