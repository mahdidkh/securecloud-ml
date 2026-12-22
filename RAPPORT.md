# Baseline et protocole d'évaluation — Module ML SecureCloud AI

*Jeu de données synthétique (graine 42). Résultats = ensemble de test, non utilisé pour les réglages. Source : `metrics.json`.*

## Protocole
- **Données** : fenêtres de 5 min, 7 variables ; train 4 971 normaux ; validation 1 367 (13,2 % d'attaques) ; test 1 356 (13,3 % d'attaques). 66 doublons supprimés dans et entre ensembles, vérification automatique d'absence de recouvrement.
- **Entraînement** sur événements normaux uniquement ; étiquettes jamais utilisées pour entraîner (hors expérience de contamination, où des attaques sont injectées sans leur étiquette).
- **Validation** : choix des hyperparamètres (PR-AUC) et du seuil (F1 maximal). **Test** : évaluation finale, sans réglage à partir de ses résultats.
- **Métriques** : précision, rappel, F1, PR-AUC, ROC-AUC, matrice de confusion, alertes pour 10 000 événements, rappel par famille, temps d'exécution.

## Résultats (test)
| Détecteur | P | R | F1 | PR-AUC | Alertes/10 000 |
| --- | --- | --- | --- | --- | --- |
| Baseline Mahalanobis | 0,778 | 0,878 | 0,825 | 0,923 | 1 497 |
| **Isolation Forest (retenu)** | 0,903 | 0,883 | 0,893 | 0,952 | 1 298 |
| One-Class SVM | 0,903 | 0,883 | 0,893 | 0,959 | 1 298 |
| LOF (novelty) | 0,740 | 0,744 | 0,742 | 0,848 | 1 335 |
| IF + règle métier (max_severity ≥ 6,4, choisi sur validation) | 0,903 | 0,883 | 0,893 | — | 1 298 |

Matrice de confusion de l'Isolation Forest : 1 159 vrais négatifs, 17 faux positifs, 21 faux négatifs, 159 vrais positifs.

## Analyse
- **Par rapport à la baseline**, l'Isolation Forest gagne environ 7 points de F1 et 3 points de PR-AUC, avec 17 faux positifs au lieu de 45. Garde-fou F1 ≥ 0,80 et rappel ≥ 0,85 : **atteint**.
- **Choix du modèle** : l'Isolation Forest, modèle principal prévu, est retenu. Le One-Class SVM obtient le même F1 et une PR-AUC légèrement supérieure (validation : 0,959 contre 0,955 ; test : 0,959 contre 0,952). Il constitue une alternative valable.
- **Règle métier** : elle ne change aucun résultat sur le test et n'apporte pas de gain mesurable.

## Rappel par famille d'attaque (test)
| Famille | Baseline | Isolation Forest | One-Class SVM | LOF |
| --- | --- | --- | --- | --- |
| critical_single | 0,926 | 0,889 | 0,852 | 0,370 |
| guardduty_burst | 0,981 | 1,000 | 0,963 | 0,852 |
| mixed | 0,913 | 1,000 | 0,978 | 0,870 |
| sg_tampering | 0,717 | 0,660 | 0,736 | 0,717 |

Point faible de l'Isolation Forest : la famille `sg_tampering` (rappel 0,66).

## Contamination de l'entraînement (F1 test)
| Taux d'attaques dans le train | 0 % | 1 % | 5 % |
| --- | --- | --- | --- |
| Isolation Forest | 0,897 | 0,886 ± 0,007 | 0,855 ± 0,010 |
| Baseline Mahalanobis | 0,825 | 0,822 ± 0,002 | 0,808 ± 0,007 |

5 tirages pour 1 % et 5 %, un seul pour 0 %. Le F1 à 0 % (0,897) diffère légèrement du résultat principal (0,893), car l'expérience réentraîne le modèle sur des données mélangées. Dégradation modérée à 5 %.

## Corrections par rapport à la version initiale
1. Baseline statistique ajoutée ; deux détecteurs de comparaison (LOF, One-Class SVM).
2. Doublons : 4 941 → 66 supprimés ; plus aucune ligne commune entre ensembles (auparavant 835/1 150 lignes de test identiques à l'entraînement).
3. Jeu de données rendu non trivial (look-alikes bénins, attaques qui chevauchent le normal) : la baseline ne fait plus 100 %.
4. Règle `max_severity ≥ 7` circulaire supprimée du protocole principal ; la règle métier est désormais un seuil choisi sur la validation, présenté séparément.
5. Ajout de PR-AUC, courbes PR, alertes/10 000, rappel par famille, temps, expérience de contamination, interface d'inférence.

## Limites
- Données synthétiques : les résultats évaluent la méthode, pas la performance sur de vrais journaux AWS.
- La variable `mean_event_gap_s` doit être calculée côté backend.
- La prévalence d'attaques (13 %) est probablement bien supérieure à la réalité : la précision réelle serait plus faible.
