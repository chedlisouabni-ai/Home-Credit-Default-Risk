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
| 6. Dossiers + Git | Terminée (structure, ignores et push vérifiés ; dépôt privé confirmé par Afif, API anonyme en 404) |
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

- Demander aux TA comment citer les sessions Claude Code, qui n'ont pas forcément d'URL partageable.
- Compléter `00_env_check.ipynb` (facultatif).
- Aucun code de `src/` ne sera inclus dans le ZIP du tutoriel tel quel : à garder en tête si `src/` est utilisé.

## Audit Claude Code – étape 7

### Audit du 2026-11-07 (commit `c799817`)

Verdict : étape partiellement terminée. Vérification faite sur une copie du notebook relancée hors du projet, sans rien modifier.

- Exécution : compteurs 1 à 38 dans l'ordre, 0 erreur.
- `EXT_SOURCE_2` : NaN train 369 → 0, test 130 → 0, test rempli avec la moyenne du train (0,51450826).
- `NAME_CONTRACT_TYPE` : valeurs 0 et 1 correctes, mais dtype `object` (aucun `astype` dans le code). **Bloquant.**
- `output/submission.csv` : 61 500 lignes, `SK_ID_CURR,TARGET`, ID dans l'ordre du test, 0 NaN. Reproductible à l'octet près (SHA256 `705fff88…`).
- `tutorial.zip` : code identique au commit, mais 14 cellules sans trace d'exécution (ZIP créé avant l'enregistrement). **Bloquant.**
- `exp000` : 0,6688 correspond au notebook (0,66877), mais c'est un découpage unique 70/30, pas une CV. Hash du commit à reporter.
- Git : local = `origin/main`, aucune donnée ni ZIP versionnés.
- Scores (validation 70/30) : régression logistique 0,6631 ; forêt aléatoire 0,6688 (train 0,7356, écart de 0,067 à surveiller) ; moyenne des deux 0,6686. Écart validation/public : 0,0006, sur un seul découpage.
- Conformité : pas de données externes, pas de règle manuelle, graines fixées. Le code écrit par Claude Code se limite aux chemins (cellules de chemins, de sortie et du ZIP), à la demande d'Afif, sans toucher à la méthode.
- Restent pour M1 : scaler ajusté avant le découpage (fuite légère), modèle soumis entraîné sur 70 % du train, pas de CV.

### Contrôle final du 2026-11-08 (commits `c23cb55` et `d2e0bea`)

Verdict : **étape 7 validée.**

| Point | Résultat |
| --- | --- |
| dtype | Cellule `NAME_CONTRACT_TYPE` : `.astype("int64")` présent ; sortie enregistrée : valeurs `[0 1]` dans le train et le test, dtype `int64` |
| Exécution | 38 cellules de code, compteurs 1 à 38 dans l'ordre, 0 erreur, 0 sortie stderr ; les 12 cellules sans sortie sont des affectations ou des imports |
| CSV | SHA256 `705fff881c62fa15e0d5e7ef84e51cfcb40b73ac9e617246eea2deacb8da42e6`, identique au CSV déjà soumis : pas de nouvelle soumission nécessaire. 61 500 lignes, ID dans l'ordre du test, 0 NaN, valeurs dans [0, 1] |
| ZIP | Contient uniquement `01_tutorial.ipynb`, identique octet pour octet à la version commitée (SHA256 `d7e9f290…`), sorties et scores compris |
| `exp000` | Hash `c23cb55` = dernier commit qui modifie le notebook (`d2e0bea` ne touche que `experiments.csv`) ; description « single 70/30 holdout not CV » ; 0,6688 et 0,66819 cohérents avec le notebook. Score public non vérifiable par Claude Code (pas d'accès à Omnicampus) |
| Git | Arbre propre, local = `origin/main` ; seul CSV versionné : `experiments.csv` ; aucun ZIP versionné |

Points de vigilance (non bloquants) :

- La cellule 1 contient `warnings.filterwarnings('ignore')` : elle masque aussi `ChainedAssignmentError`. L'absence d'avertissement ne prouve donc rien ; la correction de `fillna` est prouvée par les comptes de NaN à 0. À retirer, ou à cibler, dans les prochains notebooks.
- `experiments.csv` ne finit pas par un retour à la ligne : la prochaine ligne ajoutée risque d'être collée à `exp000`.
- Le ZIP déposé sur Omnicampus n'est pas vérifiable par Claude Code ; seul le dernier dépôt, cohérent avec le dernier CSV, comptera.
- Les trois questions de compréhension de l'audit du 7 nov. (`fillna(inplace=True)` sous pandas 3, moyenne du train pour le test, écart train/validation) n'ont pas encore reçu de réponse.

Progression estimée : environ 10 % du projet (estimation). Étapes 1 à 7 terminées ; prochaine étape : M1 (9 nov.), CV stratifiée à 5 plis reproductible, prétraitement dans chaque pli, écart CV/public.
