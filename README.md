# Analyse des sentiments des avis clients (NLP)

Classification automatique d'avis clients en français : **positif, négatif ou neutre**.

## Démo en ligne
**[Essayer l'interface](https://houdazaouali.github.io/sentiment-analysis-reviews/)** : écrivez un avis, le modèle donne sa polarité avec les probabilités.
Le modèle tourne entièrement dans le navigateur : le texte saisi n'est envoyé nulle part.

<!-- Ajoutez ici une capture : ![Interface](assets/interface.png) -->

## Approche
1. **Prétraitement** : nettoyage du texte, gestion des emojis (positifs / négatifs / neutres), suppression des mots vides, racinisation (stemming).
2. **Gestion de la négation** : les mots situés après une négation (« pas », « jamais », « rien »…) sont marqués, pour distinguer « bon » de « pas bon ».
3. **Représentation** : TF-IDF sur unigrammes et bigrammes.
4. **Classification** : régression logistique à 3 classes.

## Données
Corpus du projet : 3 200 avis générés. [Préciser comment il a été construit et la répartition des classes.]

## Résultats
| Évaluation | Résultat |
|---|---|
| Jeu de test du corpus | [accuracy / F1 macro] |
| Avis réels écrits à la main | environ 86 % de précision |

Les avis réels étant plus variés que le corpus d'entraînement, la précision y est plus basse : c'est la limite principale du projet. [Ajouter une courte analyse d'erreurs : négations complexes, phrases mitigées, ironie.]

## Utilisation
- **En ligne** : ouvrez le lien de démo ci-dessus.
- **En local** : ouvrez `index.html` dans un navigateur.
- **Notebook** : `NOM_DU_NOTEBOOK.ipynb` contient l'entraînement et l'évaluation du modèle.

## Pistes d'amélioration
- Corpus d'avis réels plus large
- Comparaison avec d'autres modèles (SVM, Naive Bayes, transformers en français)
- Meilleure gestion de l'ironie et des avis mitigés

## Technologies
Python, scikit-learn, NLP (TF-IDF, négation, stemming), JavaScript (démo dans le navigateur)
