Voici la feuille de route actuelle du développement de notre simulateur de coût d'embauche. 

# Fiabilisations

La fin d'année 2015 et notamment ses LFSS et LF ont donné lieu à un certain nombre de changements de taux et de règles de calcul des cotisations sociales. 
Une petite partie est déjà prise en compte, une autre est listée [ici](https://github.com/sgmap/cout-embauche/issues/144). 
Ces modifications ne devraient pas impacter l'interface, seulement fiabiliser les calculs. 

# Nouvelles saisies primaires

Nous envisageons d'ajouter au simulateur les saisies suivantes, permettant des calculs plus pratiques ou précis du coût d'embauche. 

- Permettre le calcul d'un **temps partiel**

Il est actuellement peu probable qu'un utilisateur utilise le simulateur pour un emploi en temps partiel, en l'absence d'incitation. Certains résultats de cotisations ou d'aides peuvent être aberrants si cet usage survient. 
*Cette évolution ajoutera un champ ou deux au bloc de texte-formulaire.*

- Permettre le choix du **CDD**

Ce choix apporte des coûts en plus par rapport au CDI, que nous devons inclure. Dans un premier temps, le champ de saisie `salarié` aura simplement un choix en plus, *l'interface ne sera donc pas modifiée*. Dans un deuxième temps, d'autres paramètres devront être capturés dans l'interface secondaire (voir plus bas). 

- Permettre le calcul du coût en partant du **salaire net** à verser au nouvel employé. 

Cet élément demande un travail technique potentiellement long. *Il ne devrait pas modifier l'interface*.


> L'ensemble de ces éléments, ainsi qu'un certain nombre d'autres améliorations, mèneront à la version 1.0 du simulateur (voir (bientôt) l'ensemble de l'étape `v1.0`)

# Interface d'affinage

Nous prévoyons d'intégrer au simulateur une seconde interface d'affinage de la simulation, qui nous permettra de capturer des paramètres d'entrée qui alourdiraient l'interface simple actuelle de saisie.

Cela nécessitera une *évolution de l'interface actuelle de résultat*, expliquée [ici](https://github.com/sgmap/cout-embauche/wiki/Evolution-de-l'interface-de-saisie). Le bloc texte-formulaire, globalement, ne changera pas. 

Le calcul de l'AT/MP (qui peut énormément impacter le coût d'embauche), le choix jeune entreprise innovante, ainsi que beaucoup d'autres paramètres pourront être saisis et le calcul largement affiné.

Point important : *il sera toujours possible d'utiliser le module dans son étendue actuelle* (bloc de texte-saisies primaires seulement), sans intégrer le bloc de saisie secondaire. 

> Ceci est l'étape principale vers une version 2, modulaire, du simulateur. 

