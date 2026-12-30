# Projet 1 : Classification du cancer du sein par réseau de neurones (ANN)

## Contenu
| Fichier | Rôle |
|---|---|
| `projet_ANN_WDBC.ipynb` | Le notebook complet : exploration, préparation, réseau de neurones, réglage, évaluation |
| `wdbc.data` | Le jeu de données (UCI), à placer **dans le même dossier** que le notebook |
| `wdbc.names` | La description des variables (UCI) |
| `README.md` | Ce fichier |

## Jeu de données
Wisconsin Diagnostic Breast Cancer (WDBC), UCI Machine Learning Repository :
https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
569 patients, 30 variables, 357 bénignes et 212 malignes, aucune valeur manquante.

## Installation
```bash
pip3 install numpy pandas matplotlib seaborn scikit-learn tensorflow notebook
```

## Exécution
```bash
jupyter notebook projet_ANN_WDBC.ipynb
```
Puis exécuter toutes les cellules dans l'ordre (*Run All*). Le réglage des hyperparamètres (27 configurations) et les 30 exécutions prennent quelques minutes.

## Méthode
- Découpage stratifié **70 / 15 / 15** (entraînement / validation / test), comme dans l'article.
- Standardisation (`StandardScaler`) apprise sur l'entraînement uniquement.
- Réseau : 30 entrées → 1 couche cachée → 1 neurone de sortie sigmoïde.
- Perte : entropie croisée binaire. Optimiseur : descente de gradient (SGD). 100 époques, batch de 32.
- Réglage sur la validation : activation (sigmoïde, tanh, ReLU) × neurones (10, 15, 20) × taux d'apprentissage (0,01 ; 0,1 ; 0,3).
- Meilleure configuration : **sigmoïde, 15 neurones, taux 0,1**.

## Résultats
| | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Test (un découpage, 86 patients) | 98,8 % | 100 % | 96,9 % | 98,4 % |
| Moyenne sur 30 exécutions | 97,4 % | 97,8 % | 95,2 % | 96,5 % |
| Article (moyenne sur 30 exécutions) | 98,8 % | – | – | 98,8 % |
| Article (figure 10, 170 patients) | 98,8 % | 98,4 % | 98,4 % | 98,4 % |

## Reproductibilité
Graines fixées : `random_state=42` pour le découpage et `tf.keras.utils.set_random_seed(42)` pour les poids de départ. Les 30 exécutions utilisent les graines 0 à 29.

## Références
- Rahman, M. A., Muniyandi, R. C., Albashish, D., Rahman, M. M., & Usman, O. L. (2021). *Artificial neural network with Taguchi method for robust classification model to improve classification accuracy of breast cancer*. PeerJ Computer Science, 7, e344. https://doi.org/10.7717/peerj-cs.344
- Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1995). *Breast Cancer Wisconsin (Diagnostic)*. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B
