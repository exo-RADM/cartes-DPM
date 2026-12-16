# Cartes interactives

Ce dépôt contient les notebooks Python permettant de générer différentes cartes interactives avec Folium.

## 1. Installation

### Créer un environnement virtuel

```powershell
python -m venv .venv
```

### Activer l'environnement virtuel
**Cette étape est nécessaire seulement si vous exécutez dans PowerShell. Si vous utilisez Visual Studio Code, il devrait trouver l'environnement automatiquement**

```powershell
.\.venv\Scripts\Activate.ps1
```

### Installer les dépendances

```powershell
python -m pip install geopandas pandas folium sqlalchemy matplotlib jupyter openpyxl "psycopg[binary]" psycopg
```

## 2. Générer les cartes interactives

Ouvrir le notebook correspondant au type de carte souhaité et exécuter les cellules pour générer le fichier HTML.

- **Taxi collectif (hors GTFS)** : `carte_taxi_collectif_hors_GTFS/carte_interactive.ipynb`
- **Refontes de réseau** : `cartes_refontes/cartes_interactives_refonte.ipynb`

## 3. Publier les cartes sur GitHub Pages

Une fois le fichier HTML généré :

1. Accéder au [dépôt GitHub cartes-DPM](https://github.com/exo-RADM/cartes-DPM).
2. Sélectionner la branche **`gh-pages`**.
3. Cliquer sur **Add file > Upload files**.
4. Téléverser le fichier HTML généré.
5. Cliquer sur **Commit changes** pour publier les modifications.

### Consulter la carte

La carte sera accessible après environ **5 à 10 minutes** à l'adresse suivante (exemple) :

https://exo-radm.github.io/cartes-DPM/refonte_secteur_tm_asso.html

Le nom du fichier dans l'URL doit correspondre au nom du fichier HTML téléversé.

**Important :** Si les modifications ne sont pas visibles, effectuer une actualisation forcée avec **Ctrl + Shift + R** pour vider le cache du navigateur.

Il serait également possible de pousser les mise à jour de cartes directement sur GitHub pages. Demandez à Copilot pour savoir comment faire.