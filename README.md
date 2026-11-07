# GCI World 2026

Dépôt privé : le code de la compétition et le devoir final ne doivent pas être partagés.

## Objectif

- **Compétition** (à la racine) : prédire la probabilité de défaut de paiement (Home Credit), métrique AUC ROC.
- **Devoir final** (`final_assignment/`) : proposition business chiffrée à partir des données télécom.

## Installation

Python 3.12, sous PowerShell :

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Copie des données

Les données ne sont pas versionnées. Les copier depuis les documents officiels, sans modifier ces derniers :

```powershell
$src = "C:\Medtech\GCI World 2026"
Copy-Item "$src\04. Competition (due Nov 20)\Competition\input\*.csv" data\raw\
Copy-Item "$src\05. Final Assignment (due Nov 28)\Final Assignment\telecom\*.csv" final_assignment\data\raw\
```
