# Protocole d'évaluation

Binôme : … — Fixé le : 15 décembre 2026

## Découpage dans le temps

- Données de développement : arrivées quotidiennes du 1er juillet 2021 au
  30 juin 2025. Les valeurs manquantes, dates absentes ou dupliquées et valeurs
  non finies ou négatives provoquent une erreur : pas d'imputation automatique.
- Validation chronologique à fenêtre croissante, sans mélange aléatoire :

| Pli | Historique à la première origine | Période de validation |
|---|---|---|
| 2023–2024 | 01/07/2021–30/06/2023 | Juillet 2023–juin 2024 |
| 2024–2025 | 01/07/2021–30/06/2024 | Juillet 2024–juin 2025 |

Deux années initiales permettent de construire des retards annuels. Chaque pli
couvre les saisons ; le second inclut notamment la rupture candidate de septembre
2024 signalée dans l'exploration, sans la considérer comme démontrée.

L'historique est enrichi à chaque origine avec les observations devenues
disponibles. Le modèle est réentraîné, mais ses hyperparamètres restent fixes
pendant l'évaluation d'une configuration.

L'exploration ayant déjà porté sur 2021–2025, ces scores servent au développement.
L'évaluation finale porte sur juillet 2025–juin 2026, une seule fois après gel des
variables, hyperparamètres et règles d'évaluation. Elle conserve le même rythme
de réentraînement et n'ajoute les observations qu'une fois disponibles ; aucun
réglage ne dépend de ses scores. Ce jeu final n'est pas chargé par l'évaluateur
de développement.

## Prévision demandée

- Fréquence des données et des prédictions : quotidienne, sans agrégation.
- Origine : fin du jour `t`, après observation des arrivées de ce jour.
- Horizon : les 14 jours `t+1` à `t+14`.
- Cadence : une origine tous les 14 jours, soit 26 par pli et 52 au total.

| Pli | Première origine | Dernière origine | Première fenêtre prévue | Dernière fenêtre prévue |
|---|---|---|---|---|
| 2023–2024 | 30/06/2023 | 14/06/2024 | 01/07/2023–14/07/2023 | 15/06/2024–28/06/2024 |
| 2024–2025 | 30/06/2024 | 15/06/2025 | 01/07/2024–14/07/2024 | 16/06/2025–29/06/2025 |

Les fenêtres sont complètes et sans chevauchement : 364 cibles par pli, soit
728 par hôtel et par modèle. Les 29 et 30 juin 2024 et le 30 juin 2025 ne sont pas
scorés. La campagne finale appliquera la même règle des 26 fenêtres, du
1er juillet 2025 au 29 juin 2026 inclus, en laissant le 30 juin hors score.

### Informations disponibles et interface commune

L'implémentation se trouve dans la tâche 3 de
[00_exploration.ipynb](notebooks/00_exploration.ipynb).
`evaluer_prevision(prevoir)` appelle à chaque origine :

```python
prevoir(historique, dates_cibles, calendrier_futur)
```

- `historique` contient uniquement les arrivées du 01/07/2021 à `t` inclus.
- `dates_cibles` contient exactement les 14 dates futures.
- `calendrier_futur` contient les indicateurs connus à l'avance sur ces dates.
- La fonction renvoie un DataFrame fini et non négatif, indexé exactement par
  `dates_cibles`, avec les colonnes `centre`, `ocean`, dans cet ordre. Les
  prévisions fractionnaires sont autorisées : pas d'arrondi avant le score.
- Pour l'apprentissage, le calendrier passé peut être sélectionné sur les dates
  de l'historique. Toute cible d'entraînement doit être connue au plus tard à `t`,
  notamment pour les modèles directs à J+14.
- Retards et statistiques mobiles utilisent uniquement le passé. Les moyennes
  centrées sont exclues. Imputation, normalisation et sélection de variables sont
  ajustées uniquement sur l'historique ; une éventuelle validation interne reste
  chronologique à l'intérieur de celui-ci.
- Les arrivées réelles de J+1 à J+14 ne servent pas à mettre à jour une prévision
  déjà émise.

Le résultat contient les prédictions et erreurs individuelles (`predictions`),
ainsi que les métriques par hôtel (`global`), par pli (`par_pli`) et par horizon
(`par_horizon`). Tous les modèles utilisent les mêmes origines.

## Références naïves

| Référence | Définition | MAE Centre | MAE Océan |
|---|---|---|---|
| Semaine répétée | Répéter deux fois les 7 dernières arrivées quotidiennes connues | 30,482 | 18,842 |
| Année à 364 jours | Pour chaque date cible, reprendre sa valeur 364 jours avant | 30,113 | 18,772 |

La semaine répétée ne consulte pas les vraies arrivées de la première semaine
future pour prévoir la seconde. La référence à 364 jours préserve le jour de
semaine, mais pas la date civile ni les fêtes mobiles. Les deux références
ignorent les événements du calendrier.

Scores de développement vérifiés sur les 52 origines, en arrivées par jour :

| Référence | RMSE Centre | Biais Centre | RMSE Océan | Biais Océan |
|---|---:|---:|---:|---:|
| Semaine répétée | 40,219 | +0,441 | 25,796 | +1,361 |
| Année à 364 jours | 40,216 | -0,549 | 25,129 | -0,926 |

## Métriques

| Métrique | Définition | Pourquoi |
|---|---|---|
| MAE, principale | Moyenne de la valeur absolue de prévision moins réel | Erreur lisible en nombre d'arrivées par jour |
| RMSE, secondaire | Racine de la moyenne des erreurs au carré | Sensibilité aux grosses erreurs lors des pics |
| Biais, diagnostic | Moyenne de prévision moins réel | Positif : surestimation ; négatif : sous-estimation |

Les métriques sont calculées sur les erreurs individuelles, séparément par hôtel,
par pli et par horizon J+1 à J+14. La RMSE globale n'est pas une moyenne des RMSE
des fenêtres. Les tableaux affichent aussi le nombre de cibles.

Pour sélectionner une configuration commune, minimiser la moyenne non pondérée
des MAE globales des deux hôtels : même coefficient par hôtel, sans normalisation
par le volume d'arrivées. La MAPE n'est pas principale, car les faibles volumes
amplifient les pourcentages d'erreur.

La MAE moyenne de référence est de **24,442** pour l'annuel contre **24,662** pour
l'hebdomadaire. L'avantage est faible et s'inverse dans le second pli :

| Pli | Référence | MAE Centre | MAE Océan |
|---|---|---:|---:|
| 2023–2024 | Semaine répétée | 31,214 | 18,929 |
| 2023–2024 | Année à 364 jours | 30,212 | 18,324 |
| 2024–2025 | Semaine répétée | 29,750 | 18,755 |
| 2024–2025 | Année à 364 jours | 30,014 | 19,220 |

Conserver les deux références dans les comparaisons. Ces résultats n'établissent
ni une supériorité statistique ni les performances sur l'année finale.


