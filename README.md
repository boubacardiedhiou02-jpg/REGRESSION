# Régression linéaire – Jeu de données Tips

## Présentation du projet

Ce projet porte sur l'analyse de régression linéaire à partir du jeu de données `Tips`.

L'objectif est d'étudier la relation entre les pourboires laissés au restaurant et différentes variables explicatives, notamment la taille du groupe de clients et le moment du repas (déjeuner ou dîner).

## Outils et bibliothèques utilisés

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook

## Analyse réalisée

Ce notebook présente les différentes étapes de l'analyse :

- Analyse exploratoire des données (Exploratory Data Analysis).
- Visualisation des données.
- Estimation d'un modèle de régression linéaire par la méthode des moindres carrés ordinaires (OLS).
- Interprétation des coefficients et des résultats statistiques.
- Réalisation de prédictions à partir du modèle estimé.
- Analyse des résidus.
- Test de Breusch-Pagan pour détecter une éventuelle hétéroscédasticité.

## Jeu de données

Le projet utilise le jeu de données `Tips`, accessible directement depuis la bibliothèque Seaborn.

Chargement des données :

```python
import seaborn as sns

data = sns.load_dataset("tips")
```

## Notebook

Le projet contient le notebook suivant :

`04regression-linear-tips.ipynb`

Il regroupe les différentes étapes de l'analyse statistique et économétrique.

## Installation des bibliothèques

Pour installer les bibliothèques nécessaires à l'exécution du projet, utilisez la commande suivante :

```bash
pip install -r requirements.txt
```

## Exécution du projet

1. Télécharger ou cloner le dépôt GitHub.
2. Installer les bibliothèques nécessaires.
3. Ouvrir le notebook avec Jupyter Notebook ou Visual Studio Code.
4. Exécuter les cellules du notebook pour reproduire l'analyse.

## Auteur

Projet d'analyse de données et d'économétrie.