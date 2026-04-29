# Bloc 2 — Speed Dating with Tinder

> Projet de la **Certification Jedha — Concepteur Développeur en Science des Données (CDSD)**
> [RNCP35288 — France Compétences](https://www.francecompetences.fr/recherche/rncp/35288/)
> **Bloc 2** : Exploration, analyse et représentation des données — EDA

## Objectif du projet

L'équipe marketing de Tinder constate une baisse du nombre de matchs et veut comprendre **ce qui rend deux personnes attirées l'une par l'autre**. On analyse un dataset d'expériences de speed dating réalisées entre 2002 et 2004.

Chaque ligne du dataset = un speed date de 4 minutes entre 2 personnes, avec :
- 6 attributs notés : Attractiveness, Sincerity, Intelligence, Fun, Ambition, Shared Interests
- Préférences déclarées **avant** le speed dating
- Démographie (âge, ethnicité, métier, etc.)
- Variable cible : `match` (1 si les 2 personnes veulent se revoir)

## Livrable

Un notebook EDA qui répond à la question business à travers :
- Statistiques descriptives
- Visualisations (matplotlib + seaborn)
- Interprétations en français

## Structure du projet

```
Bloc_2_Tinder_Speed_Dating/
├── notebooks/
│   ├── 00_Speed_Dating_enonce.ipynb       (énoncé Jedha original)
│   └── 01_Speed_Dating_Analysis.ipynb     (analyse EDA complète — livrable)
├── data/
│   ├── Speed_Dating_Data.csv              (5 MB, ~8 400 dates)
│   └── Speed_Dating_Data_Key.doc          (description des 195 colonnes)
├── requirements.txt
└── README.md
```

## Comment rejouer le projet

```bash
cd Bloc_2_Tinder_Speed_Dating
pip install -r requirements.txt
```

Puis ouvrir `notebooks/01_Speed_Dating_Analysis.ipynb` dans Jupyter ou VS Code.

## Auteur

[Aymeric Lahonde](https://github.com/aymericlahonde-dotcom) — promotion Jedha CDSD 2026.

## Source dataset

- [Speed+Dating+Data.csv](https://full-stack-assets.s3.eu-west-3.amazonaws.com/M03-EDA/Speed+Dating+Data.csv) (Jedha)
- [Speed+Dating+Data+Key.doc](https://full-stack-assets.s3.eu-west-3.amazonaws.com/M03-EDA/Speed+Dating+Data+Key.doc) (Jedha)
