# Modèles d’apprentissage profond pour la classification d’images

**Application à la classification des déchets ménagers et assimilés à Moroni**

**Auteur :** Abdallah Houmadi SOIRFANE  
**Diplôme :** Master en Probabilités, Analyse, Statistique et Applications  
**Établissement :** Université des Comores  
**Année universitaire :** 2024–2025  
**Mention :** Très bien

---

## 1. Présentation du projet

Ce dépôt présente mon travail de recherche réalisé dans le cadre de mon mémoire de Master en Probabilités, Analyse, Statistique et Applications à l'Université des Comores.

Ce travail porte sur l'utilisation des méthodes d'apprentissage profond pour la classification automatique d'images, avec une application à la reconnaissance des déchets ménagers et assimilés dans la ville de Moroni, aux Comores.

La gestion des déchets constitue un enjeu environnemental important, particulièrement dans les territoires où les moyens de collecte, de tri et de traitement restent limités. Dans ce contexte, les approches fondées sur la vision par ordinateur peuvent contribuer au développement de systèmes d'aide à l'identification et au tri des déchets.

L'objectif de ce travail est d'étudier dans quelle mesure les réseaux de neurones profonds peuvent apprendre à distinguer différentes catégories de déchets à partir d'images, tout en examinant leur capacité de généralisation à des données issues du contexte local de Moroni.

## 2. Problématique scientifique

Les modèles de classification d'images obtiennent souvent de bonnes performances lorsqu'ils sont entraînés et évalués sur des données provenant de distributions similaires.

Cependant, leur comportement peut changer lorsque les images proviennent d'un environnement différent de celui représenté dans les données d'entraînement.

Cette difficulté est particulièrement importante dans le contexte de la classification des déchets. Les caractéristiques visuelles des objets, les conditions de prise de vue, les arrière-plans et les types de déchets rencontrés peuvent varier selon les environnements.

La problématique centrale de ce travail consiste donc à étudier la capacité des modèles d'apprentissage profond à classifier différentes catégories de déchets et à évaluer leur adaptation à des images collectées localement à Moroni.

## 3. Objectifs

Les principaux objectifs de ce travail sont :

- Étudier les méthodes d'apprentissage profond appliquées à la classification d'images.
- Constituer un jeu de données regroupant plusieurs catégories de déchets.
- Exploiter des architectures de réseaux de neurones pour apprendre les caractéristiques visuelles des objets.
- Évaluer les performances des modèles sur des données issues de sources publiques.
- Examiner les difficultés de généralisation sur des images collectées dans le contexte local de Moroni.
- Étudier l'intérêt du transfert d'apprentissage pour améliorer les performances sur les données locales.

## 4. Jeu de données

Le jeu de données utilisé dans ce travail regroupe **12 138 images**, issues de plusieurs bases de données publiques et d'une collecte locale réalisée à Moroni.

Les images sont réparties en cinq catégories :

| Catégorie | Nombre d'images |
|---|---:|
| Canette | 1 792 |
| Organique | 2 342 |
| Plastique | 2 583 |
| Textile | 2 665 |
| Verre | 2 756 |
| **Total** | **12 138** |

La constitution du jeu de données repose sur cinq sources :

- TrashNet ;
- Waste Classification Data ;
- Garbage Classification ;
- Recyclable and Household Waste ;
- Une collecte locale d'images réalisée à Moroni.

La collecte locale comprend 792 images. Elle permet notamment d'examiner les différences entre les données publiques et les images issues de l'environnement étudié.

## 5. Approche méthodologique

Le travail s'appuie sur les méthodes d'apprentissage profond pour extraire des représentations visuelles et réaliser la classification des images.

La démarche expérimentale comprend plusieurs étapes :

1. Collecte et regroupement des images provenant de différentes sources.
2. Préparation et organisation des données selon les cinq catégories.
3. Entraînement et évaluation des modèles de classification.
4. Analyse des performances sur les données publiques.
5. Évaluation de la généralisation sur les images locales.
6. Exploration du transfert d'apprentissage afin d'adapter les modèles au contexte local.

Une attention particulière est accordée à la différence entre les performances obtenues sur les données publiques et celles observées sur les données locales.

## 6. Résultats expérimentaux

Les expériences réalisées montrent que les modèles peuvent obtenir de bonnes performances sur les données issues des bases publiques.

Toutefois, l'évaluation sur les images locales met en évidence des difficultés de généralisation liées aux différences entre les distributions de données.

L'utilisation du transfert d'apprentissage permet ensuite d'améliorer l'adaptation du modèle au contexte local.

Sur l'évaluation locale retenue, le modèle sélectionné obtient les résultats suivants :

| Indicateur | Résultat |
|---|---:|
| Accuracy | 86,47 % |
| Macro F1-score | 86,08 % |
| Weighted F1-score | 86,49 % |
| Nombre de paramètres | 3 806 525 |
| Vitesse d'inférence | 62,55 FPS |

Ces résultats illustrent l'intérêt de l'adaptation des modèles préentraînés lorsque les données de déploiement présentent des caractéristiques différentes de celles des données d'entraînement.

## 7. Contributions du travail

Ce mémoire présente plusieurs contributions expérimentales :

- La constitution d'un jeu de données de classification regroupant plusieurs sources publiques et des images locales de Moroni.
- L'étude expérimentale de modèles d'apprentissage profond appliqués à la classification de cinq catégories de déchets.
- L'analyse des difficultés de généralisation entre des données publiques et des données locales.
- L'exploration du transfert d'apprentissage pour adapter les modèles à un environnement spécifique.
- L'évaluation conjointe des performances de classification et de certains aspects liés à l'efficacité du modèle.

Au-delà de la classification, ce travail m'a permis d'approfondir les problématiques liées à l'apprentissage des représentations visuelles, à la généralisation des modèles et à l'adaptation aux changements de distribution des données.

## 8. Structure du dépôt

```text
Projet-de-master/
│
├── image/
│   └── Images utilisées dans le mémoire
│
├── projet de master.pdf
│   └── Version complète du mémoire
│
├── projet de master.tex
│   └── Source LaTeX du mémoire
│
└── README.md
    └── Présentation du projet
```

## 9. Consulter le mémoire

Le mémoire complet est disponible au format PDF :

[Consulter le mémoire de Master](./projet%20de%20master.pdf)

La source LaTeX est également disponible dans ce dépôt.

## 10. Perspectives de recherche

Ce travail constitue une première exploration des possibilités offertes par l'apprentissage profond pour la classification d'images dans un contexte environnemental local.

Il ouvre plusieurs perspectives de recherche, notamment :

- L'amélioration de la généralisation des modèles à des environnements différents.
- L'étude de méthodes d'apprentissage par transfert et d'apprentissage auto-supervisé.
- L'utilisation de modèles de représentation visuelle préentraînés.
- L'étude de l'adaptation des modèles lorsque les distributions de données évoluent.
- L'exploration de stratégies d'apprentissage continu permettant d'intégrer de nouvelles connaissances sans dégrader excessivement les performances sur les catégories précédemment apprises.

Ces perspectives prolongent mon intérêt pour l'apprentissage des représentations, la vision par ordinateur et les mécanismes d'adaptation des modèles d'apprentissage profond.

---

## Auteur

**Abdallah Houmadi SOIRFANE**

Master en Probabilités, Analyse, Statistique et Applications  
Université des Comores

- GitHub : [soirfaneabdallah](https://github.com/soirfaneabdallah)
- Dépôt du mémoire : [Projet-de-master](https://github.com/soirfaneabdallah/Projet-de-master)

