# Dossier projet — Bloc 2 : Speed Dating with Tinder

**Certification Jedha — Concepteur Développeur en Science des Données (CDSD)**
RNCP35288 — Bloc 2 : Exploration, analyse et représentation des données (EDA)
Auteur : Aymeric Lahonde — promotion Jedha CDSD 2026

---

## 1. Problématique métier

L'équipe marketing de Tinder observe une **baisse du nombre de matchs**. La question posée
est : **qu'est-ce qui fait que deux personnes s'attirent et souhaitent se revoir ?**

Pour y répondre, on analyse un jeu de données d'expériences de speed dating conduites à la
Columbia Business School entre 2002 et 2004. Chaque participant enchaîne une série de
rendez-vous de 4 minutes, note son partenaire sur 6 attributs, et déclare s'il souhaite le revoir.

## 2. Données

| Élément                | Valeur                                            |
|------------------------|---------------------------------------------------|
| Fichier                | `data/Speed_Dating_Data.csv`                      |
| Volumétrie             | 8 378 lignes × 195 colonnes                       |
| Granularité            | 1 ligne = 1 speed date de 4 min                   |
| Participants uniques   | 551                                               |
| Sessions (waves)       | 21                                                |
| Variable cible         | `match` (0/1)                                      |
| Taux de match global   | 16,5 %                                             |

Familles de variables :
- **Notes données au partenaire** : `attr`, `sinc`, `intel`, `fun`, `amb`, `shar`.
- **Préférences déclarées avant le date** : `attr1_1`, `sinc1_1`, ... (100 points à répartir).
- **Auto-évaluation** : `attr3_s`, ... — **notes reçues** : `attr_o`, ...
- **Démographie & contexte** : `age`, `gender`, `race`, `samerace`, `order`, `wave`.

## 3. Méthodologie

1. **Chargement** du CSV en `latin-1` (accents).
2. **Exploration** : dimensions, cible, valeurs manquantes.
3. **Nettoyage** : sélection de 21 colonnes clés, label de genre lisible, préparation des colonnes de préférences.
4. **Analyse** en 5 questions (statistiques descriptives, corrélations de Pearson, t-test).
5. **Visualisations** avec matplotlib + seaborn (thème `RdPu`).
6. **Synthèse** : heatmap de corrélation + résumé exécutif.

Stack technique : pandas, numpy, matplotlib, seaborn, scipy.

## 4. Résultats clés

### Comportements globaux
- Taux de match global : **16,5 %**.
- Les **hommes disent « oui » 47,4 %** du temps contre **36,5 % pour les femmes** → les femmes sont plus sélectives.

### Q1 — Attributs les moins désirables
- L'**ambition** est l'attribut le moins valorisé (8,6 pts chez les hommes, 12,8 pts chez les femmes).
- Les hommes surpondèrent l'**attractivité** (26,9 vs 18,1) ; les femmes valorisent plus l'**intelligence**.

### Q2 — Attractivité : perçu vs réel
- L'attractivité est la plus citée mais son impact réel (r=0,26) est **inférieur** au Fun (r=0,28) et aux intérêts communs (r=0,27).

### Q3 — Intérêts communs vs origine ethnique
- `shar` ↔ match : **r=0,271** ; `samerace` ↔ match : **r=0,013**.
- T-test non significatif (p=0,233) : **l'origine ethnique n'a pas d'impact** sur le match.

### Q4 — Biais d'auto-évaluation
- **Surestimation systématique** sur les 5 attributs (écart de +0,73 à +1,26 point) → effet de supériorité illusoire.

### Q5 — Effet de l'ordre de passage
- **Léger effet de primauté** : 23,0 % de match en 1ère position vs 14,3 % en fin de soirée (16,5 % en moyenne).

### Top 3 des prédicteurs du match
1. Score « like » global — **r=0,55**.
2. Probabilité perçue (`prob`) — **r=0,44**.
3. Fun + intérêts communs — **r≈0,27–0,28**.

## 5. Recommandations pour Tinder

1. Mettre en avant les **intérêts communs** dans les profils et l'algorithme de recommandation.
2. Encourager des profils **fun et authentiques** plutôt que des photos « parfaites ».
3. Afficher une **probabilité de match** avant le swipe (gamification).
4. **Ne pas** favoriser algorithmiquement la même origine ethnique (aucun impact réel).
5. **Recalibrer les attentes** des utilisateurs (biais de surestimation de soi).

## 6. Limites

- Données anciennes (2002-2004) et non représentatives (étudiants Columbia).
- Analyse descriptive : pas de modèle prédictif (piste : régression logistique sur `match`).
- Variables auto-déclaratives : biais de désirabilité sociale possible.

## 7. Livrables

| Fichier                                    | Contenu                                      |
|--------------------------------------------|----------------------------------------------|
| `notebooks/01_Speed_Dating_Analysis.ipynb` | Notebook EDA complet, exécuté (stats + figures) |
| `Presentation_Tinder.pptx`                 | Support de soutenance (10 slides, 3 visuels)  |
| `PREPARE_JURY.md`                          | Q&A jury et fiche de révision                 |
| `dossier_projet.md`                        | Ce rapport                                    |
| `assets/`                                  | Captures PNG des graphes clés                 |
