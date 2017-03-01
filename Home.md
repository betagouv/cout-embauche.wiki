Le simulateur est un module Web de calcul simple du prix d'une embauche intégré sur une trentaine de sites publics et privés. 

Il est constitué de 2 briques : 

- le serveur de calcul, OpenFisca, en python. 
Il dispose d'un [site de présentation](http://openfisca.fr), [le code](https://github.com/openfisca/openfisca-france) est sur github, une [documentation](http://doc.openfisca.fr/)

- le module Web, une interface au calculateur codée en Javascript. 
Le code est [ici](https://github.com/sgmap/cout-embauche), il possède une [documentation d'architecture générale](https://github.com/sgmap/cout-embauche/blob/master/README.md), un wiki (où vous êtes actuellement) expliquant notamment certains sujet complexes du calcul, une [base tickets](https://github.com/sgmap/cout-embauche/issues) représentant les anomalies ou évolutions envisagées, un [historique](https://github.com/sgmap/cout-embauche/releases) détaillé des versions du projet.

Des retours utilisateurs sont captés et envoyés sur le tableur en ligne airtable.com pour des questions de simplicité. Ce n'est pas une fonctionnalité critique. 

L'installation du simulateur sur un serveur se fait très simplement (de façon presque automatisée) grâce à un script Ansible. 

Le site de présentation du projet, destiné principalement aux intégrateurs et potentiels contributeurs : http://embauche.beta.gouv.fr

Une démonstration du simulateur qui représente aujourd'hui presque la moitié du trafic http://embauche.beta.gouv.fr/simulateur


Ressource intéressante : [rapport de la cour des comptes sur les prélèvements obligatoires des entreprises](https://www.ccomptes.fr/Publications/Publications/Simplifier-la-collecte-des-prelevements-verses-par-les-entreprises) [PDF](https://www.ccomptes.fr/content/download/93513/2178010/version/1/file/20160720-rapport-collecte-prelevements-entreprises.pdf). Voir notamment l'annexe qui liste les 233 prélèvements identifiés. 