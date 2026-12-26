# Prédire le départ des clients d'un opérateur télécom

Examen de Méthode Supervisée Avancée (M. SEKONGO Kadjolohouele), Master 2 DATA-IA, Université Polytechnique de Bingerville.

Un opérateur télécom perd des clients et s'en rend compte trop tard. Dans ce projet, je construis un modèle qui repère à l'avance ceux qui risquent de résilier, pour que l'entreprise puisse agir avant leur départ. Le travail couvre toute la démarche : exploration des données, préparation, comparaison de six modèles, optimisation, puis sauvegarde du modèle retenu.

## Auteur

YAO Miézan Sam William, Master 2 DATA-IA, Université Polytechnique de Bingerville

## Outils

- Python 3.13 et JupyterLab
- pandas et NumPy pour les données, matplotlib et seaborn pour les graphiques
- scikit-learn, imbalanced-learn et XGBoost pour les modèles
- Git et GitHub pour suivre l'avancement partie par partie

## Avancement

- [x] Étape 0 : environnement
- [x] Partie A : définition du problème
- [x] Partie B : exploration des données
- [x] Partie C : prétraitement
- [x] Partie D : séparation des données
- [x] Partie E : modélisation
- [x] Partie F : évaluation
- [x] Partie G : optimisation
- [x] Partie H : sauvegarde et déploiement
- [x] Rapport technique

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
- **Garder le jeu de test pour la fin.** Le modèle, ses réglages et le seuil de décision sont choisis par validation croisée sur les données d'entraînement.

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

Le modèle retenu est **XGBoost**, avec un seuil de décision de 0,521. Voici ses résultats sur les 1409 clients du jeu de test, jamais utilisés pour faire un choix :

| Métrique | Valeur |
|---|---|
| ROC-AUC | 0,847 |
| Recall | 79,7 % (298 départs détectés sur 374) |
| Precision | 51,1 % |
| F1-score | 0,623 |
| Accuracy | 74,4 % |

Après optimisation, les six modèles obtiennent des ROC-AUC très proches en validation croisée (de 0,843 à 0,850). L'avance de XGBoost est donc très faible.

Les variables qui comptent le plus pour le modèle sont l'ancienneté, le type de contrat et le type de connexion internet.

## Organisation du dépôt

- `models/modele_churn.joblib` : le modèle final sauvegardé, avec son seuil de décision
- `notebooks/churn_telcom.ipynb` : le notebook, de la partie A à la partie H
- `rapport/` : le rapport technique au format pdf
- `requirements.txt` : bibliothèques et versions utilisées