# Préparation à la soutenance — Bloc 2 : Speed Dating with Tinder (EDA)

> Certification Jedha CDSD — RNCP35288 — Bloc 2 : Exploration, analyse et représentation des données
> Auteur : Aymeric Lahonde — promotion CDSD 2026

Ce document sert de support de révision avant le passage devant le jury. Il reprend
le contexte, les 5 questions d'analyse, les chiffres réellement obtenus dans le
notebook `notebooks/01_Speed_Dating_Analysis.ipynb`, et les questions/réponses
probables du jury.

---

## 1. Rappel du contexte business

L'équipe marketing de Tinder constate une baisse du nombre de matchs. Pour comprendre
**ce qui rend deux personnes attirées l'une par l'autre**, on exploite un jeu de données
d'expériences de speed dating menées à la Columbia Business School (2002-2004).

- **1 ligne = 1 speed date de 4 minutes** entre deux personnes.
- **8 378 dates**, **195 colonnes**, **551 participants uniques**, **21 sessions (waves)**.
- Variable cible : `match` (= 1 si les deux personnes veulent se revoir).
- **Taux de match global : 16,5 %** (environ 1 date sur 6).

---

## 2. Démarche EDA

1. Chargement du CSV (`encoding='latin-1'` car présence d'accents).
2. Exploration initiale : dimensions, variable cible, valeurs manquantes.
3. Nettoyage : sélection des colonnes clés, label lisible du genre, colonnes de préférences déclarées.
4. Vue d'ensemble des comportements de décision.
5. Réponse aux 5 questions via statistiques descriptives, corrélations et visualisations.
6. Synthèse (heatmap de corrélation + résumé exécutif).

Stack : pandas, numpy, matplotlib, seaborn, scipy.

---

## 3. Les 5 questions et leurs réponses chiffrées

### Q1 — Quels attributs sont les moins désirables, et diffèrent-ils entre hommes et femmes ?

Méthode : préférences **déclarées** avant le date (`attr1_1`, `sinc1_1`, ... : 100 points à répartir).

Points moyens déclarés :

| Attribut          | Femmes | Hommes |
|-------------------|:------:|:------:|
| Attractivité      | 18,1   | 26,9   |
| Sincérité         | 18,3   | 16,5   |
| Intelligence      | 21,0   | 19,5   |
| Fun               | 17,1   | 17,8   |
| Ambition          | 12,8   | 8,6    |
| Intérêts communs  | 12,7   | 11,0   |

- **L'ambition est l'attribut le moins valorisé** par les deux genres (surtout par les hommes : 8,6 pts).
- **Les hommes surpondèrent l'attractivité** (26,9 vs 18,1 pts).
- **Les femmes valorisent plus l'intelligence et la sincérité.**

### Q2 — L'attractivité : importance perçue vs impact réel ?

Impact **réel** = corrélation des notes données pendant le date avec `match` :

| Attribut          | Corrélation r | Niveau |
|-------------------|:------------:|--------|
| Fun               | 0,278        | Fort   |
| Intérêts communs  | 0,271        | Fort   |
| Attractivité      | 0,261        | Fort   |
| Intelligence      | 0,170        | Moyen  |
| Sincérité         | 0,164        | Moyen  |
| Ambition          | 0,140        | Faible |

- L'attractivité est l'attribut **le plus cité** (surtout par les hommes) mais son impact réel
  (r=0,26) est **inférieur** à celui du Fun (r=0,28) et des intérêts communs (r=0,27).
- **Conclusion : écart entre le discours et le comportement** — on surestime l'attractivité.

### Q3 — Intérêts communs vs même origine ethnique : qu'est-ce qui compte le plus ?

- Corrélation `shar` (intérêts communs) ↔ match : **0,271**.
- Corrélation `samerace` (même origine) ↔ match : **0,013** (quasi nulle).
- **Les intérêts communs pèsent ~20x plus** que l'origine ethnique.
- **T-test** samerace vs match : t=1,19, **p-value = 0,233** → pas de différence significative (seuil 5 %).

### Q4 — Les participants évaluent-ils correctement leur propre valeur ?

Méthode : écart entre auto-évaluation (`attr3_s`, ...) et notes réellement reçues (`attr_o`, ...) — 3 619 entrées.

| Attribut       | Écart (auto − reçu) | Sens          |
|----------------|:-------------------:|---------------|
| Fun            | +1,26               | Surestimation |
| Attractivité   | +1,00               | Surestimation |
| Sincérité      | +0,88               | Surestimation |
| Intelligence   | +0,83               | Surestimation |
| Ambition       | +0,73               | Surestimation |

- **Surestimation systématique** de soi sur tous les attributs.
- Phénomène connu en psychologie : **effet de supériorité illusoire** (*above-average effect*).

### Q5 — Être le premier ou le dernier date de la soirée est-il avantageux ?

Taux de match selon la position (`order`) :

| Moment           | Taux de match |
|------------------|:-------------:|
| Début de soirée  | 17,6 %        |
| Milieu de soirée | 16,2 %        |
| Fin de soirée    | 14,3 %        |
| **1ère position**| **23,0 %**    |

- **Léger effet de primauté** : les premiers dates matchent davantage (23 % vs 16,5 % en moyenne).
- Explications : évaluation sans point de comparaison préalable, et fatigue/sélectivité en fin de soirée.

---

## 4. Synthèse — Top drivers du match

1. Score « like » global : **r = 0,55** (le plus prédictif).
2. Probabilité perçue (`prob`) : **r = 0,44**.
3. Fun + intérêts communs : **r ≈ 0,27–0,28**.

Recommandations Tinder : mettre en avant les intérêts partagés, valoriser des profils authentiques
plutôt que des photos parfaites, afficher une probabilité de match, ne pas favoriser algorithmiquement
la même origine ethnique.

---

## 5. Questions/Réponses probables du jury

**Q : Pourquoi `encoding='latin-1'` au chargement ?**
R : Le CSV contient des caractères accentués/spéciaux qui ne sont pas en UTF-8 pur ; latin-1 évite
les erreurs de décodage tout en lisant l'intégralité des 8 378 lignes.

**Q : Corrélation ne veut pas dire causalité — comment le gérez-vous ?**
R : Je le rappelle explicitement. Les corrélations mesurent une association linéaire, pas un lien
causal. Le protocole (speed dating en labo, échantillon d'étudiants) limite aussi la généralisation.
Pour aller plus loin il faudrait un modèle prédictif et des tests contrôlés.

**Q : Pourquoi le coefficient de Pearson sur une cible binaire (`match`) ?**
R : Sur une variable binaire, Pearson équivaut à une corrélation point-bisériale ; c'est valide pour
classer l'importance relative des attributs. J'aurais aussi pu utiliser un test t ou une régression
logistique — c'est la perspective de mise en production.

**Q : Comment avez-vous traité les valeurs manquantes ?**
R : J'ai identifié les colonnes les plus lacunaires (intérêts communs et ambition), puis pour chaque
analyse j'ai utilisé un `dropna` ciblé sur les colonnes concernées afin de ne pas biaiser les moyennes,
plutôt qu'une imputation globale qui aurait masqué le signal.

**Q : Le biais d'auto-évaluation, est-il significatif ?**
R : L'écart est positif et systématique sur les 5 attributs (de +0,73 à +1,26 point), calculé sur
3 619 observations, ce qui va clairement dans le sens de l'effet de supériorité illusoire.

**Q : L'effet de primauté (Q5) est-il robuste ?**
R : La tendance est nette (23 % en 1ère position vs 14,3 % en fin de soirée), mais les premières
positions ont moins d'observations : je filtre à > 50 observations et je présente le résultat comme
une **tendance**, pas une preuve statistique forte.

**Q : Pourquoi conclure que l'origine ethnique n'a pas d'impact ?**
R : Deux éléments convergent : une corrélation quasi nulle (r=0,013) et un t-test non significatif
(p=0,233). L'écart de taux de match entre « même origine » et « origines différentes » est dans le
bruit statistique.

**Q : Quel est le lien avec le problème business de Tinder ?**
R : La baisse des matchs peut venir d'une survalorisation de l'apparence dans les profils. Mes résultats
suggèrent de rééquilibrer vers les intérêts communs et l'authenticité, ce qui est directement actionnable
côté algorithme de recommandation et design de l'app.

---

## 6. Limites et pistes

- Échantillon daté (2002-2004) et non représentatif (étudiants Columbia).
- EDA descriptive : pas de modèle prédictif (piste : régression logistique / classifieur du `match`).
- Auto-déclaratif : biais de désirabilité sociale possible dans les préférences déclarées.
