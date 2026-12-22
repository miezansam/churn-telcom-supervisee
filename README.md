# Prédire le départ des clients d'un opérateur télécom

Examen de Méthode Supervisée Avancée (M. SEKONGO Kadjolohouele), Master 2 DATA-IA, Université Polytechnique de Bingerville.

Un opérateur télécom perd des clients et s'en rend compte trop tard. Dans ce projet, je construis un modèle qui repère à l'avance ceux qui risquent de résilier, pour que l'entreprise puisse agir avant leur départ. Le travail couvre toute la démarche : exploration des données, préparation, comparaison de six modèles, optimisation, puis sauvegarde du modèle retenu.

## Outils

- Python 3.13 et JupyterLab
- pandas et NumPy pour les données, matplotlib et seaborn pour les graphiques
- scikit-learn et XGBoost pour les modèles
- Git et GitHub pour suivre l'avancement partie par partie
- scikit-learn, imbalanced-learn et XGBoost pour les modèles

## Avancement

- [x] Étape 0 : environnement
- [x] Partie A : définition du problème
- [x] Partie B : exploration des données
- [ ] Partie C : prétraitement
- [ ] Partie D : séparation des données
- [ ] Partie E : modélisation
- [ ] Partie F : évaluation
- [ ] Partie G : optimisation
- [ ] Partie H : sauvegarde et déploiement
- [ ] Rapport technique

## Données

J'utilise le jeu de données public [Telco Customer Churn](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv) d'IBM. Le notebook le télécharge directement, il n'y a donc aucun fichier à récupérer à la main.

| Élément | Valeur |
|---|---|
| Clients | 7043 |
| Colonnes | 21 |
| Variable à prédire | `Churn` (`Yes` : parti, `No` : resté) |
| Clients partis | 1869, soit 26,5 % |

## Démarche

- **Donner la priorité au Recall.** Je suppose qu'un client perdu coûte plus cher qu'une offre envoyée pour rien. Mon objectif est de détecter au moins 80 % des départs, avec le moins de fausses alertes possible.
- **Ne pas se fier à l'Accuracy seule.** Un modèle qui répond toujours « ce client reste » a raison dans 73,5 % des cas, mais ne détecte aucun départ.
- **Garder le jeu de test pour la fin.** Le modèle, ses réglages et le seuil de décision seront choisis par validation croisée sur les données d'entraînement.

Les six modèles comparés sont Random Forest, AdaBoost, Gradient Boosting, XGBoost, SVM linéaire et SVM non linéaire.

## Installation

Il faut avoir Python 3.13 et Git sur la machine, ainsi qu'une connexion internet pour charger les données. Les commandes sont données pour l'invite de commandes Windows (cmd).

1. Cloner le dépôt puis se placer dans le dossier :
   ```
   git clone https://github.com/miezansam/churn-telcom-supervisee.git
   cd churn-telcom-supervisee
   ```
2. Créer l'environnement Python et installer les bibliothèques :
   ```
   py -3.13 -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

## Exécution

```
python -m jupyter lab
```

Ouvrir `notebooks/churn_telcom.ipynb`, puis choisir « Run » et « Run All Cells ». La graine aléatoire est fixée à 42 pour retrouver les mêmes résultats à chaque exécution.

## Résultats

Cette section sera complétée après l'évaluation et l'optimisation des modèles.

## Organisation du dépôt

- `notebooks/churn_telcom.ipynb` : le notebook, de la partie A à la partie H
- `requirements.txt` : bibliothèques et versions utilisées

## Auteur

YAO Miézan Sam William, Master 2 DATA-IA, Université Polytechnique de Bingerville