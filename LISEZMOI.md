# TP de programmation — Deep Learning 

**TP01 à TP08 — Révision des chapitres étudiés en cours.** Chaque TP reprend les notions du chapitre correspondant à travers trois exercices. Pour chaque TP, vous disposez d’un notebook d’exercices et de son corrigé.

**TP12 — Exemple guidé sur Iris.** Pour illustrer le projet TP12 qui vous a déjà été présenté, les six exercices et leur corrigé montrent, étape par étape, comment passer d’un modèle entraîné à une application locale. Vous pouvez reprendre cet exemple avec un jeu de données de votre choix pour vous entraîner.

Les étoiles indiquent la difficulté des exercices (★ facile, ★★ moyen, ★★★ difficile). Les notebooks s’exécutent sur CPU dans Jupyter ou Colab, sans téléchargement de données. Ils utilisent NumPy, PyTorch, scikit-learn, pandas et Matplotlib. Pour le TP12, prévoyez également Gradio et psutil. Le bonus facultatif utilise onnx, onnxscript et onnxruntime.

## Organisation du travail

- **Utiliser les corrigés.** Lisez la consigne, essayez de compléter la cellule marquée `# TODO`, puis exécutez la cellule de tests. Si une étape est nouvelle pour vous, consultez le corrigé, puis revenez dans votre notebook pour refaire l’étape et expliquer le résultat. Pour le TP12, vous pouvez ouvrir `TP12_inference.ipynb` et `TP12_inference_corrige.ipynb` côte à côte.
- **Vérifier sa compréhension.** Le symbole ✅ indique que votre code a réussi les cas testés. Relisez votre solution et répondez aussi aux questions posées dans l’exercice.
- **Travailler seul ou en groupe.** Les deux modalités sont possibles. Chaque membre du groupe doit pouvoir expliquer le code réalisé ensemble.
- **Consulter des ressources.** Vous pouvez utiliser le cours, la documentation de NumPy, PyTorch ou scikit-learn, des forums et toute autre ressource en ligne.

## TP01 : Introduction
- Exercice 1 ★ : un modèle linéaire, avec et sans boucle
- Exercice 2 ★★ : le perceptron de Rosenblatt
- Exercice 3 ★★★ : pourquoi des couches cachées ?

## TP02 : Prérequis mathématiques
- Exercice 1 ★ : le gradient par différences finies
- Exercice 2 ★★ : la descente de gradient et le choix du pas
- Exercice 3 ★★★ : gradient à la main contre autograd

## TP03 : Préparation des données
- Exercice 1 ★ : un standardiseur « fait maison »
- Exercice 2 ★★ : one-hot et découpage stratifié
- Exercice 3 ★★★ : un pipeline complet, sans fuite
- Bonus ★★ : le même pipeline avec scikit-learn

## TP04 : Briques des réseaux de neurones
- Exercice 1 ★ : les activations et un softmax stable
- Exercice 2 ★★ : un MLP en NumPy
- Exercice 3 ★★★ : XOR, à la main puis appris

## TP05 : Apprentissage des réseaux
- Exercice 1 ★ : l'entropie croisée
- Exercice 2 ★★ : la rétropropagation à la main
- Exercice 3 ★★★ : la descente par mini-lots

## TP06 : Mise en pratique avec PyTorch
- Exercice 1 ★ : un `Dataset` personnalisé
- Exercice 2 ★★ : un `nn.Module` et la boucle d'entraînement
- Exercice 3 ★★★ : arrêt précoce et sauvegarde du meilleur modèle

## TP07 : Évaluation et analyse des performances
- Exercice 1 ★ : les métriques binaires à la main
- Exercice 2 ★★ : le cas multiclasse
- Exercice 3 ★★★ : choisir un seuil, calculer l'AUC

## TP08 : Régularisation et entraînement
- Exercice 1 ★ : pénalité L2 et `weight_decay`
- Exercice 2 ★★ : le dropout inversé
- Exercice 3 ★★★ : BatchNorm à la main


## TP12 : Inférence et application
- Exercice 1 ★ : de l'entraînement à l'inférence
- Exercice 2 ★★ : prédire sur une nouvelle fleur, et refuser les mauvaises entrées
- Exercice 3 ★★ : organiser le code en application
- Exercice 4 ★ : une interface locale avec Gradio
- Exercice 5 ★★ : latence et ressources
- Exercice 6 ★★ : documenter le modèle et ses limites
- Bonus ★★★ (facultatif) : déployer sans PyTorch avec ONNX Runtime
