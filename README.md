# Classification des séries temporelles avec des modèles de Deep Learning

## Présentation du projet

Ce projet porte sur l'étude et l'évaluation de plusieurs architectures de Deep Learning appliquées à une problématique de classification de séries temporelles.

L'objectif principal est de comparer les performances de différents modèles capables d'apprendre à partir de données séquentielles, afin d'analyser leur capacité à identifier des motifs temporels et à distinguer différentes classes.

Ce travail permet également de mieux comprendre les avantages, les limites et les particularités de chaque architecture dans le traitement des données temporelles.

## Modèles étudiés

Plusieurs architectures de réseaux de neurones ont été implémentées et évaluées :

- **LSTM (Long Short-Term Memory)** : architecture récurrente conçue pour capturer les dépendances temporelles à long terme.
- **BiLSTM (Bidirectional LSTM)** : variante qui analyse les séquences dans les deux directions afin d'exploiter davantage le contexte temporel.
- **GRU (Gated Recurrent Unit)** : architecture récurrente simplifiée qui cherche à réduire la complexité tout en conservant les informations importantes des séquences.
- **Transformer** : architecture basée sur le mécanisme d'attention, permettant de modéliser les relations entre différentes positions d'une séquence.

## Méthodologie

Le projet suit plusieurs étapes :

1. Chargement et exploration des données temporelles.
2. Préparation et prétraitement des séquences.
3. Préparation des données pour les architectures de Deep Learning.
4. Implémentation et entraînement des différents modèles.
5. Évaluation des performances à l'aide de métriques de classification.
6. Comparaison et interprétation des résultats obtenus.

## Technologies utilisées

- Python
- TensorFlow / Keras ou PyTorch (selon les bibliothèques utilisées dans le notebook)
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Analyse et conclusion

La comparaison des différentes architectures montre que les modèles de Deep Learning ne garantissent pas systématiquement de meilleures performances sur les séries temporelles.

Les données temporelles présentent des caractéristiques particulières, notamment leur dépendance à l'ordre chronologique, leur structure séquentielle et leurs éventuelles variations dans le temps.

Bien que les architectures LSTM, BiLSTM, GRU et Transformer soient capables de modéliser ces relations, leur complexité peut parfois constituer une limite, notamment lorsque les données disponibles sont insuffisantes ou que les relations temporelles sont relativement simples.

**La principale conclusion de ce travail est que le Deep Learning n'est pas nécessairement le choix le plus adapté à toutes les problématiques de séries temporelles.** Les méthodes classiques de Machine Learning peuvent parfois fournir de meilleurs résultats, avec une complexité réduite et une meilleure efficacité, notamment lorsque les données sont correctement prétraitées et représentées sous forme de caractéristiques pertinentes.

Ce projet met ainsi en évidence l'importance de comparer différentes approches avant de choisir une architecture adaptée à une problématique de classification temporelle.

## Structure du projet

- `notebook.ipynb` : notebook contenant les étapes du projet, l'implémentation des modèles, les expérimentations et les résultats.

## Auteur

Ahmed Bouguecha

Étudiant en informatique – Analyse des Données et Big Data
