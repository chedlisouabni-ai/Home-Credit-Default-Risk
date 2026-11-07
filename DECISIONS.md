# Journal du projet

Les sections « Audit Claude Code » sont écrites par Claude Code. Les décisions d'Afif sont écrites par Afif.

## Audit Claude Code – 2026-11-07

Audit initial réalisé sur le commit `c7ee277`, puis configuration du projet sur autorisation d'Afif.

### État des étapes

| Étape | État |
| --- | --- |
| 1. Outils | Déclarée faite ; versions de VS Code et du pilote NVIDIA non revérifiées |
| 2. Python + venv | Terminée (Python 3.12.10) |
| 3. Bibliothèques | Terminée (`pip check` sans problème) |
| 4. Jupyter | Terminée (notebook exécuté avec le Python du venv) |
| 5. Test de l'environnement | Terminée, portée limitée (xgboost, catboost, optuna, shap et GPU non testés) |
| 6. Dossiers + Git | Partielle : visibilité privée du dépôt et push à confirmer |
| 7. Tutoriel + 1re soumission | Non commencée |

Avancement estimé : environ 5 % du projet (estimation). Aucun des 8 jalons n'est atteint.

### Faits validés

- Train : 171 202 lignes, 32 variables + `SK_ID_CURR` + `TARGET`.
- Test et `sample_submission` : 61 500 lignes, mêmes ID dans le même ordre.
- ID : uniques, aucun commun entre train et test, ceux du test suivent ceux du train (0 → 232 701).
- Taux de `TARGET=1` : 8,07 %, sans valeur manquante.
- Copies des 5 fichiers de données identiques aux originaux (SHA256).
- Les données, `output/`, `*.zip`, `catboost_info/` et `submissions/*.csv` sont ignorés par Git (`git check-ignore`).
- pandas 3.1.1 : sur un exemple jouet, `df["a"].fillna(x, inplace=True)` ne lève pas d'exception, émet `ChainedAssignmentError` et laisse le NaN en place.
- `OWN_CAR_AGE // 10` : mêmes groupes dans le train et le test.

### Règles officielles vérifiées

- Compétition : limite au 20 nov. 01:00 UTC ; le dernier fichier soumis compte ; pas de données externes ; pas de hand-labeling ; graines obligatoires ; citation du code repris (`Competition/README.ipynb`).
- Honors/Outstanding : ZIP du code à déposer séparément (`competition_tutorial.pdf`, slides 17-18 ; `tutorial.ipynb`, section 6.3).
- Citations : obligatoires même pour une méthode reprise sans copier-coller (`Guidelines on the Use of Generative AI…pdf`).
- Devoir final : limite au 28 nov. 11:30 UTC ; 15 slides maximum en PDF de 10 Mo maximum ; environ 40 % de citations au maximum ; URL des conversations IA dans les références ; tous les fichiers à joindre à chaque nouvelle soumission (`Final Assignment/README.docx`).
- Voyage au Japon : invitation des Outstanding Students, sélection non garantie, anciens participants non éligibles (https://weblab.t.u-tokyo.ac.jp/en/lecture/gci/).

### Points de vigilance du tutoriel

- `fillna(..., inplace=True)` sur une colonne : sans effet sous pandas 3. Correction à faire par Afif.
- `StandardScaler` ajusté sur tout le train avant le découpage : fuite légère.
- Un seul découpage 70/30, et le modèle soumis n'a vu que 70 % des données.
- `get_dummies` appliqué séparément au train et au test : fragile si d'autres variables sont ajoutées.
- `SK_ID_CURR` ne doit pas servir de variable.

### Hypothèses non vérifiées

- Avec les NaN restants, la régression logistique du tutoriel plante probablement, tandis que la forêt aléatoire pourrait continuer sans le signaler.
- Une transformation automatique de `DAYS_EMPLOYED` relève du prétraitement, et non du hand-labeling. À confirmer sur Slack en cas de doute.

### Problèmes ouverts

- Confirmer que le dépôt GitHub est privé (Afif).
- Demander aux TA comment citer les sessions Claude Code, qui n'ont pas forcément d'URL partageable.
- Compléter `00_env_check.ipynb` (facultatif).
- Aucun code de `src/` ne sera inclus dans le ZIP du tutoriel tel quel : à garder en tête si `src/` est utilisé.
