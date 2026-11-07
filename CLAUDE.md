# GCI World 2026 — Contexte de travail (Afif)

Ce fichier assure la continuité entre la session de planification (Claude, projet « GCI World 2026 ») et Claude Code dans VS Code. Rédigé le 7 nov. 2026.

Plan stratégique complet (document partagé) : https://claude.ai/artifact/ACittKxTxoFJ1KrWKk5S1A

## 0. Règles de travail (à respecter impérativement)

- **Politique IA du cours** (`01. Student Guide/Guidelines on the Use of Generative AI…pdf`) : il est demandé de ne pas reprendre directement du code généré par une IA. Le code de la compétition ne doit pas être partagé, le devoir final non plus.
- Donc, rôle de Claude Code = **mentor exigeant** : expliquer les concepts, proposer la démarche et des indices, relire le code d'Afif, aider à déboguer et à interpréter. **Ne pas écrire le code des notebooks à sa place** ni faire les exercices automatiquement. Les commandes d'installation/configuration peuvent être données directement, avec explication.
- Analyser les fichiers avant toute modification. Procéder étape par étape et attendre le retour d'Afif.
- Afif écrit en français. Il est étudiant en Software Engineering (MedTech Tunis, heure de Tunis = UTC+1), bases en programmation, en apprentissage de Python/pandas/ML : ne pas supposer de maîtrise.
- Distinguer faits (documents officiels), hypothèses et recommandations. Ne jamais inventer de règle.

## 1. Étapes 1 à 5 : état

| Étape | État | Détail |
| --- | --- | --- |
| 1. Vérifier les outils | Fait | Git 2.53.0, VS Code 1.145.0, pilote NVIDIA 581.86 (CUDA 13.0), RTX 4050 6 Go |
| 2. Python + venv | Fait | `C:\Medtech\gci2026\.venv`, créé avec `py -3.12 -m venv .venv`, Python 3.12.10, pip 26.3 |
| 3. Bibliothèques | Fait | Installées sans erreur (versions ci-dessous). `requirements.txt` généré via `pip freeze` (présent dans le dossier) |
| 4. Jupyter dans VS Code | Fait | Extensions `ms-python.python` 2026.10.0 et `ms-toolsai.jupyter` (mise à jour demandée depuis 2025.9.1) |
| 5. Test de l'environnement | Déclaré fait par Afif | Notebook `00_env_check.ipynb` (versions + chemin Python, écrit par Afif). Sortie pas encore relue. Au 7 nov. 12:45, le fichier n'apparaissait pas dans `C:\Medtech\gci2026` : vérifier qu'il est enregistré à cet endroit |

## 2. Versions installées (venv)

Python 3.12.10 · numpy 2.5.4 · pandas 3.1.1 · scikit-learn 1.9.1 · scipy 1.18.1 · lightgbm 4.7.0 · xgboost 3.4.1 · catboost 1.2.10 · optuna 5.0.0 · shap 0.54.1 · matplotlib 3.11.2 · seaborn 0.13.2 · plotly 7.1.0 · openpyxl 3.1.5 · jupyter 1.1.1 · ipykernel 7.4.0 · jupyterlab 4.6.6 · notebook 7.6.5.

PyTorch volontairement **non installé** (2–3 Go) : seulement si un MLP le justifie (prévu le 15 nov.).

## 3. Configuration

- Dossier de travail : `C:\Medtech\gci2026` (sans espaces). Les documents officiels restent intacts dans `C:\Medtech\GCI World 2026` (archive, ne pas modifier).
- Activation du venv (PowerShell) : `.\.venv\Scripts\Activate.ps1`. Kernel Jupyter à sélectionner : `.venv (Python 3.12.10)`.
- Colab uniquement en secours (24 Go de RAM suffisent pour ~60 Mo de données).

## 4. Problèmes rencontrés et solutions

- **Plusieurs Python** installés (3.12, 3.13, 3.14 ; `py` prend 3.14 par défaut, plus un raccourci WindowsApps) → venv créé explicitement en 3.12 (meilleur support des libs de boosting).
- **Extension Jupyter ancienne** (2025.9.1) → `code --install-extension ms-toolsai.jupyter --force`.
- **pandas 3** (version majeure récente) alors que le tutoriel officiel est probablement écrit pour pandas 2 → s'attendre à des avertissements (Copy-on-Write, dtype string). En faire un sujet d'apprentissage ; revenir à pandas 2 seulement si bloquant.
- Si `Activate.ps1` est bloqué : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## 5. Prochaines étapes

6. **Organisation des dossiers + Git** (proposition à discuter avec Afif) :
   ```
   gci2026/
     competition/
       data/raw/        # train.csv, test.csv, sample_submission.csv (copiés depuis 04/Competition/input)
       notebooks/       # 01_tutorial, 02_eda, 03_cv_baseline, ...
       submissions/     # CSV soumis, nommés avec date + score CV
       experiments.csv  # journal d'expériences
     final_assignment/
       data/raw/        # telecom/Client.csv, Record.csv
       notebooks/
       slides/
     requirements.txt
     .gitignore         # .venv/, data/, submissions/, .ipynb_checkpoints/
   ```
   Git : `git init`, `.gitignore` avant le premier commit. Ne pas versionner les données. Dépôt GitHub **privé** obligatoire (le partage du code de compétition et du devoir final est interdit).
7. **Tutoriel officiel** (`04. Competition (due Nov 20)/Competition/tutorial.ipynb`) : l'exécuter en local (remplacer la partie Google Drive/`%cd` par des chemins locaux), comprendre chaque cellule, puis **première soumission** sur Omnicampus pour valider le format (`SK_ID_CURR,TARGET`, 61 500 lignes).

## 6. Stratégie et objectifs

### Faits officiels
- **Compétition** : Home Credit Default Risk (version réduite, 32 variables), prédire la probabilité de défaut. Métrique **AUC ROC**. Leaderboard public = sous-ensemble du test, privé = test complet. **Le dernier fichier soumis compte.** Limite **20 nov. 01:00 UTC (02:00 Tunis)**. Interdit : données externes, prédictions manuelles/règles (hand-labeling). Obligatoire : seeds, citation de tout code repris, code reproductible pour Honors/Outstanding.
- **Devoir final** : données télécom (Company A, churn), mission de conseil : EDA + au moins un modèle (nom, métrique, score écrits sur la slide) + proposition business chiffrée + étude de marché sourcée. ≤ 15 slides PDF + références (y compris liens des chats IA) + notebook reproductible, nommés avec le compte Omnicampus. Limite **28 nov. 11:30 UTC (12:30 Tunis)**, aucun retard.
- **Honors** (slide 3 des tutoriels) : présence 7+/14, devoirs 14+/24, **devoir final top 10 % ET compétition top 20 %**.
- **Outstanding** : sélection sur le score global (devoir final + compétition + présence + devoirs), pondération non publiée, détails annoncés sur Slack. Invitation à un voyage d'étude au Japon (page officielle GCI). Afif est à jour en présence et devoirs.

### Objectif
Viser **Outstanding Student** (voyage au Japon), pas seulement Honors : se classer le plus haut possible sur les deux évaluations, sans risque de conformité.

### Principes
- Décider uniquement sur la **validation croisée locale** (StratifiedKFold 5, OOF AUC), jamais sur le leaderboard public.
- Anti-leakage : imputation, scaling, target encoding ajustés **dans chaque fold**.
- Journal `experiments.csv` : date, changement, AUC CV moyenne ± écart-type, AUC publique, décision.
- Échelle de score : baseline 32 variables → features métier (ratios crédit/revenu, annuité/revenu, crédit/annuité, âge, emploi/âge, anomalie DAYS_EMPLOYED à vérifier) → EXT_SOURCE (moyenne, min, max, std, produit) et manquants → encodages catégoriels → Optuna → CatBoost/XGBoost GPU, modèle linéaire, MLP → ensemble (rangs, poids OOF, stacking, seeds).

### Planning et jalons
- 7–11 nov. : 100 % compétition. **M1** (9 nov.) CV reproductible + écart CV/public ; **M2** (11 nov.) gain de CV vs M1.
- 12–18 nov. : ~70 % compétition / ~30 % devoir final (EDA télécom, recherche de marché). **M3** (15 nov.) constats EDA télécom + 5 sources ; **M4** (16 nov.) ensemble > meilleur modèle seul.
- **M5 (18 nov.) : soumission finale de la compétition**, notebook relancé de zéro. 19 nov. = marge (resoumission seulement avant 18:00, gain CV net et reproductible).
- 19–27 nov. : 100 % devoir final. **M6** (21 nov.) modèle + impact chiffré ; **M7** (25 nov.) version complète ; 26–27 nov. deux tours de relecture ; **M8 (27 nov.) soumission**. 28 nov. = marge.
