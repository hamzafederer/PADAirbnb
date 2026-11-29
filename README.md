# Analyse des annonces Airbnb — New York 2019

*Projet Analyse de données* (La Cité collégiale)

## Objectif

Comprendre comment les prix et la disponibilité des annonces Airbnb varient selon l'arrondissement, le quartier et le type de logement à New York en 2019.

## Avancement

- **Sprint 1** : cadrage, audit de qualité, nettoyage (fichier socle), questions analytiques.
- **Sprint 2** : Q1 (prix médian par arrondissement et type de logement) et Q2 (top 10 des quartiers).
- **Sprint 3** : Q3 (type de logement ou arrondissement), Q4 (disponibilité annuelle), Q5 (prix et disponibilité) et Q6 facultative (profils d'annonces par ACP et clustering).
- **Sprint 4** : tableau de bord, rapport et présentation finale.

## Structure

```
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/          Données originales (non versionnées)
│   └── processed/    Fichiers propres générés par le notebook (non versionnés)
└── notebooks/
    └── analyse_airbnb_simple.ipynb
```

## Source des données

*New York City Airbnb Open Data*, Kaggle, d'après Inside Airbnb.
