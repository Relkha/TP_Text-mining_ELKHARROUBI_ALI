# Exercice 3 : Similarité entre critiques de films (Python)

Fichier : `exercice3.py` | Corpus : 2000 critiques de films (1000 positives `pos`, 1000 négatives `neg`)

---

## 1. L'idée en une phrase

On transforme chaque critique en un vecteur de nombres (TF-IDF), on définit des mesures pour dire "deux critiques se ressemblent", puis on s'en sert pour deviner si une **nouvelle** critique est positive ou négative en regardant ses voisins les plus proches.

```
Texte brut -> tokens -> mots nettoyés/lemmatisés/stemmés -> vocabulaire (fréquence >= 5)
          -> matrice TF-IDF (2000 x ~9900) -> mesures de similarité -> classification par voisins
```

---

## 2. Installation et lancement

```
pip3 install nltk numpy
python3 -c "import nltk; [nltk.download(r) for r in ['punkt_tab', 'stopwords', 'averaged_perceptron_tagger_eng', 'wordnet']]"
python3 exercice3.py
```

À lancer depuis le dossier du TP (le script lit `data/txt_sentoken/pos` et `data/txt_sentoken/neg`).

| Ressource NLTK | Sert à |
|---|---|
| `punkt_tab` | `word_tokenize` (découper en mots) |
| `stopwords` | liste des mots vides anglais |
| `averaged_perceptron_tagger_eng` | `pos_tag` (nature grammaticale) |
| `wordnet` | `WordNetLemmatizer` (lemmatisation) |

Librairies utilisées : `os`, `numpy`, `collections.Counter`, `nltk`.

---

## 3. Explication détaillée, question par question

### Q1 : Lire et tokeniser

**Ce que fait le code**
- Pour `pos` puis `neg`, il lit chaque fichier (triés par nom avec `sorted`, donc résultat reproductible).
- Il remplit deux listes en parallèle : `textes` (le contenu) et `classes` (`'pos'` ou `'neg'`).
- `errors='ignore'` évite de planter sur un caractère mal encodé.
- Ensuite `word_tokenize(t.lower())` : on passe tout en minuscules (pour que "Film" et "film" soient le même mot), puis on découpe chaque texte en une liste de tokens (mots, ponctuation, morceaux comme `'re`).

**À retenir pour l'oral**
- Comme on lit `pos` avant `neg`, **les documents 0 à 999 sont positifs et 1000 à 1999 sont négatifs**. C'est pour ça qu'on regarde plus tard les documents 0, 1 (pos) et 1000, 1001 (neg).
- Un token n'est pas forcément un mot : la ponctuation en est un aussi, d'où le nettoyage ensuite.

### Q2 : Nettoyage, lemmatisation, stemming

**La fonction `nettoyer`** prend la liste de tokens d'un document et fait 3 étapes :

1. **Filtrage** : on garde un mot seulement si
   - `mot.isalpha()` : il ne contient que des lettres (on enlève ponctuation, chiffres, `'re`...),
   - `mot not in stw` : ce n'est pas un mot vide anglais (the, and, of, is...),
   - `len(mot) > 3` : il fait plus de 3 lettres (choix de notre part pour enlever les petits mots peu informatifs).
2. **Étiquetage grammatical** : `pos_tag` donne à chaque mot sa nature (nom `NN...`, verbe `VB...`, autre). On traduit en `'n'`, `'v'` ou `'a'` (adjectif par défaut) pour le lemmatiseur.
3. **Lemmatisation puis stemming** :
   - **Lemmatisation** : ramener un mot à sa forme du dictionnaire (*movies* -> *movie*, *acted* -> *act*). Elle a besoin de la nature du mot, d'où le `pos_tag`.
   - **Stemming** (Porter) : couper les suffixes pour garder une racine (*beautifully* -> *beauti*). La racine n'est pas forcément un vrai mot, mais deux formes proches donnent la même racine.

**Différence à savoir expliquer** : la lemmatisation est plus "propre" linguistiquement (elle s'appuie sur un dictionnaire), le stemming est plus brutal mais plus simple. On applique les deux à la suite, comme demandé par l'énoncé.

### Q3 : Taille du vocabulaire, moyenne, variance, maximum des fréquences

**Ce que fait le code**
- Un `Counter` compte, sur **tout le corpus**, combien de fois chaque mot apparaît.
- `freq` = le tableau de ces comptes. Taille du vocabulaire = nombre de mots différents.
- On affiche moyenne, variance et maximum de `freq`.

**Résultats (d'après nos commentaires dans le code)** : vocabulaire de 23855 mots, fréquence moyenne environ 26, variance environ 20204, maximum 11109 (le mot *film*).

**Interprétation** : la moyenne (26) est minuscule par rapport au maximum (11109), et la variance est énorme. Donc quelques mots sont ultra fréquents et une très grande majorité de mots apparaissent très peu. (Si c'est vu en cours : c'est le comportement typique des textes, loi de Zipf.)

> Attention : ici "fréquence" = nombre d'apparitions dans le corpus, **pas** le nombre de documents contenant le mot.

### Q4 : Supprimer les mots les moins fréquents

**Ce que fait le code**
- `seuil = 5` : on garde seulement les mots qui apparaissent **au moins 5 fois** dans le corpus.
- `vocab` = liste triée de ces mots. Elle passe de 23855 à environ 9924 mots.

**Pourquoi** : un mot qui apparaît 1 ou 2 fois (nom propre rare, faute de frappe) ne permet pas de comparer deux documents, et il ajoute juste des colonnes inutiles. On réduit donc la dimension et le bruit.

**À dire** : le seuil de 5 est un choix de notre part, pas une valeur imposée.

### Q5 : Définition et utilité de TF-IDF

- **TF** (term frequency) : nombre de fois où un mot apparaît dans **un** document.
- **IDF** (inverse document frequency) : `log(N / df)`, avec `N` le nombre de documents (2000) et `df` le nombre de documents qui contiennent le mot.
- **TF-IDF = TF x IDF**.

**Utilité** : un mot a un gros TF-IDF s'il est fréquent dans ce document **mais rare dans les autres**, donc il caractérise bien le document. Un mot présent presque partout (comme *film*) a un IDF proche de 0, donc il compte presque pour rien. Ça évite que les mots banals écrasent les mots informatifs.

### Q6 : Calcul des TF-IDF

**Ce que fait le code**
1. `indice` : dictionnaire mot -> numéro de colonne.
2. `tf` : matrice de zéros de taille 2000 x (taille du vocabulaire). Pour chaque document, on ajoute 1 à la case du mot à chaque apparition (si le mot est dans le vocabulaire gardé).
3. `df = (tf > 0).sum(axis=0)` : pour chaque mot, dans combien de documents il apparaît.
4. `idf = np.log(N / df)` puis `tfidf = tf * idf`.
5. On affiche pour les documents 0, 1, 1000, 1001 (2 pos, 2 neg) les 5 mots au plus gros TF-IDF.

**Interprétation** : ce sont surtout des mots très spécifiques à la critique (noms d'acteurs, de personnages), pas des mots courants. C'est exactement ce que fait TF-IDF.

**Détails techniques utiles**
- `float32` pour économiser la mémoire (2000 x ~9900 cases, environ 80 Mo).
- Le TF est un **comptage brut** (non divisé par la longueur du document). C'est important pour comprendre pourquoi la distance euclidienne dépend de la longueur (voir Q7).
- Pas de division par zéro dans l'IDF : tous les mots du vocabulaire apparaissent au moins 5 fois, donc `df >= 1`.

### Q7 : Les mesures de similarité

**Les 3 fonctions**
- `communs(i, j)` (**Mesure 1**) : nombre de mots **différents** présents dans les deux documents. Plus c'est grand, plus ils se ressemblent.
- `distance(i, j)` (**Mesure 2**) : distance euclidienne entre les vecteurs TF-IDF. Ici c'est **l'inverse** : plus c'est petit, plus ils se ressemblent.
- `cosinus(i, j)` (**ma proposition "encore meilleure"**) : cosinus de l'angle entre les deux vecteurs TF-IDF.

**Comparaison sur des exemples** (paires listées dans `paires`)
- Documents 0 et 1 (pos-pos) : 32 mots communs, distance 94.
- Documents 1 et 1001 (pos-neg) : 15 mots communs, distance 78.
- Les mots communs disent que 0 et 1 sont plus proches, la distance dit l'inverse. **Les deux mesures ne sont donc pas d'accord.**

**Test plus large** : 300 paires de même classe et 300 paires de classes différentes, tirées au hasard (`rng` avec graine 0, donc reproductible).
- Mots communs : 33.6 en moyenne (même classe) contre 33.5 (classes différentes).
- Distance : 108 contre 112.
- Conclusion : aucune des deux mesures ne sépare vraiment pos et neg. Normal : critiques positives et négatives parlent des mêmes films avec le même vocabulaire.

**Évaluation par classification** : 200 critiques servent de test, les 1800 autres de base. On prédit la classe avec le plus proche voisin (k = 1).
- Mots communs : environ 63 %.
- Distance : environ 58 %.
- Cosinus : environ 67 %.

**Défauts de chaque mesure**
- Mesure 1 : les longs documents ont mécaniquement plus de mots communs avec tout le monde, et un mot banal comme *film* compte autant qu'un nom d'acteur (pas de pondération).
- Mesure 2 : la distance dépend de la longueur. Un long document a un grand vecteur TF-IDF donc il est loin de tous les autres, alors que deux documents courts sont proches même s'ils n'ont presque rien en commun.

**Pourquoi le cosinus est meilleur** : il ne regarde que la **direction** du vecteur, donc il ne dépend pas de la longueur du document, et il utilise les poids TF-IDF (contrairement à la mesure 1).

### Q8 : Classer une nouvelle critique

**La fonction `classer(texte, mesure, k=1)`**
1. On nettoie la nouvelle critique comme les autres (minuscules, tokenisation, `nettoyer`) et on **garde seulement les mots du vocabulaire**.
2. On construit son vecteur `v` (comptages), puis `vt = v * idf`. On réutilise les **IDF du corpus** : l'IDF est une propriété du corpus, la nouvelle critique n'en fait pas partie.
3. On calcule un score avec chacun des 2000 documents selon la mesure :
   - `communs` : `binaire @ (v > 0)` = nombre de mots communs, on prend les plus grands scores,
   - `distance` : distance euclidienne, on prend les plus petites,
   - `cosinus` : similarité cosinus, on prend les plus grandes.
4. On garde les `k` plus proches voisins et on fait un **vote** sur leur classe (`Counter.most_common`). Avec `k = 1`, c'est la classe du document le plus proche.

**Mesure du résultat** : boucle sur k = 1, 5, 15 avec les 200 documents de test, en comparant la prédiction à la vraie classe. Les documents de test sont **retirés de la base** (`np.setdiff1d`), sinon un document serait son propre voisin et on tricherait.

**Conclusion à citer** : k = 1 ou 5 donne les meilleurs résultats, et plus k augmente, moins c'est bon (surtout pour la distance).

---

## 4. Questions que le prof peut poser (et quoi répondre)

**Pourquoi lemmatiser ET stemmer ?**
L'énoncé le demande. La lemmatisation donne des formes valides du dictionnaire, le stemming regroupe encore plus de variantes en coupant les suffixes. Les deux réduisent le nombre de mots différents.

**Pourquoi `len(mot) > 3` ?**
C'est un choix de notre part pour enlever les mots très courts peu informatifs. Limite à assumer : ça enlève aussi des mots porteurs de sens comme *bad* ou *fun*.

**Pourquoi ne pas enlever le mot "film" ?**
Pas besoin : TF-IDF le neutralise (IDF proche de 0). En revanche, il compte encore dans la mesure 1 (mots communs), ce qui est un de ses défauts.

**Pourquoi des accuracy si faibles (58 à 67 %) ?**
Un tirage au hasard donne 50 %. Le vocabulaire des critiques positives et négatives est très proche, et les mesures de similarité captent surtout le **sujet** (le film dont on parle), pas l'**opinion**.

**Est-ce que 63 % contre 58 %, c'est vraiment une différence ?**
Prudence : avec seulement 200 critiques de test, la marge d'erreur est d'environ plus ou moins 7 points. Donc l'écart entre mesure 1 et mesure 2 n'est pas très solide, et ça dépend du tirage (c'est déjà écrit dans nos commentaires). L'avantage du cosinus est plus plausible parce qu'il s'explique théoriquement (indépendant de la longueur).

**Pourquoi k impair (1, 5, 15) ?**
Avec deux classes, un k impair évite les égalités dans le vote.

**Pourquoi réutiliser l'IDF du corpus pour la nouvelle critique ?**
L'IDF mesure la rareté d'un mot dans le corpus de référence. On ne le recalcule pas sur un seul document, ça n'aurait aucun sens.

**Comment faire mieux pour classer pos/neg ?**
Un classifieur adapté plutôt qu'une simple similarité, par exemple le classifieur bayésien vu à l'exercice 5 du même examen.

---

## 5. Limites à reconnaître (mieux vaut les dire que se les faire demander)

- **Les mots de négation sont perdus** : "not", "no" sont dans la liste des stopwords NLTK. "not good" devient "good", ce qui est gênant pour de l'analyse d'opinion.
- **`pos_tag` après suppression des stopwords** : la phrase est "trouée", donc l'étiquetage grammatical est moins fiable.
- **TF brut non normalisé** : c'est ce qui rend la distance euclidienne sensible à la longueur du document.
- **Seuil de 5 et `len > 3` arbitraires** : on n'a pas testé d'autres valeurs.
- **Évaluation sur un seul tirage de 200 critiques** : pas de validation croisée.

---

## 6. Pitch de 2 minutes

> "Dans l'exercice 3, on a 2000 critiques de films, 1000 positives et 1000 négatives. On les lit et on les découpe en mots, puis on nettoie : on enlève ponctuation, mots vides et mots courts, puis on lemmatise et on stemme. Ça nous donne un vocabulaire d'environ 23 000 mots, dont la fréquence est très déséquilibrée : un mot comme *film* apparaît plus de 11 000 fois alors que la moyenne est de 26. On supprime donc les mots qui apparaissent moins de 5 fois, il reste environ 9 900 mots.
>
> Ensuite on transforme chaque critique en vecteur TF-IDF : un mot compte beaucoup s'il est fréquent dans la critique mais rare dans les autres. On compare deux mesures de similarité : le nombre de mots communs et la distance euclidienne. Elles ne sont pas d'accord entre elles, et ni l'une ni l'autre ne sépare nettement les critiques positives des négatives. On propose le cosinus, qui ne dépend pas de la longueur des documents.
>
> Pour classer une nouvelle critique, on la nettoie pareil, on calcule son TF-IDF avec les IDF du corpus, on cherche ses k plus proches voisins et on prend la classe majoritaire. Sur 200 critiques de test, on obtient environ 63 % avec les mots communs, 58 % avec la distance et 67 % avec le cosinus. C'est mieux que le hasard mais modeste, parce que les deux classes utilisent le même vocabulaire."

---

## 7. Avant l'oral : vérifie ces points

- Relance le script et **compare les chiffres de tes commentaires avec ce qui s'affiche** (taille du vocabulaire, moyenne, variance, maximum, 9924 mots gardés, 63 / 58 / 67 %). Les chiffres sont écrits en dur dans les commentaires, donc ils doivent correspondre à la dernière exécution.
- Vérifie surtout la phrase "k = 1 ou 5 donne les meilleurs résultats" avec la ligne `k = ...` affichée pour k = 1, 5, 15.
- Petites fautes dans les commentaires : "on obtiens" -> "on obtient", "Un gros defauts" -> "Un gros défaut", "les k document le plus proche" -> "les k documents les plus proches".
