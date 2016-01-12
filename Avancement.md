Voici la feuille de route actuelle du développement de notre simulateur de coût d'embauche. 

# Fiabilisations

La fin d'année 2015 et notamment son PLFSS ont donné lieu à un certain nombre de changements de taux et de règles de calcul des cotisations sociales. 
Une partie est déjà prise en compte, une autre est listée [ici](https://github.com/sgmap/cout-embauche/issues/144). 
Ces modifications ne devraient pas impacter l'interface, seulement fiabiliser les calculs. 

# Nouvelles saisies

Nous envisageons d'ajouter au simulateur les saisies suivantes, permettant des calculs plus pratiques ou précis du coût d'embauche. 

- Permettre le calcul d'un **temps partiel**
Il est actuellement peu probable qu'un utilisateur utilise le simulateur pour un emploi en temps partiel. Certains résultats de cotisations ou d'aides peuvent être aberrants si cet usage survient. 
*Cette évolution ajoutera un champ ou deux au bloc de texte-formulaire.*

- Permettre le choix du **CDD**
Ce choix apporte des coûts en plus par rapport au CDI, que nous devons inclure. Dans un premier temps, le champ de saisie `salarié` aura un choix en plus. Dans un deuxième temps, d'autres paramètres devront être capturés dans l'interface complémentaire (voir plus loin). 

- 


