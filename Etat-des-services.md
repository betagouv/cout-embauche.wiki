Pour faire tourner le simulateur de coût d'embauche, nous avons : 

### En résumé
- Site de présentation : http://embauche.beta.gouv.fr
- Le js du module à intégrer : http://embauche.beta.gouv.fr/modules/pointe/cout-embauche-widget.js
- Le moteur de calcul : https://embauche.beta.gouv.fr/openfisca

### En détail

- le site de présentation générale, d'intégration du module Web : `http://embauche.beta.gouv.fr`. C'est un serveur nginx autonome qui dispatche entre divers morceaux hébergés sur ce serveur; la page d'accueil est servie par un serveur Node qui fait tourner https://github.com/sgmap/syso

- le module Web en .js, développé sur le dépôt [cout-embauche](https://github.com/sgmap/cout-embauche)
  - distribué sans limite à l'adresse : http://embauche.beta.gouv.fr/modules/pointe/cout-embauche-widget.js

- un petit serveur qui écoute le dépôt [cout-embauche](https://github.com/sgmap/cout-embauche) et réagit aux push sur gh-pages en compilant et distribuant le module avec nginx : dépôt [static-server-hook](https://github.com/laem/static-server-hook)

- une autre instance qui écoute le dépôt [syso](https://github.com/sgmap/syso) et réagit aux push sur master en compilant et distribuant le module avec nginx

- l'API Web OpenFisca servie à l'adresse https://embauche.beta.gouv.fr/openfisca , presque exclusivement utilisée pour le point d'entrée `/formula`, mis à jour régulièrement. 
Un cache a été mis en place grâce à nginx pour ne pas recalculer les situations. 

Voir aussi les ressources propres à OpenFisca, dont la [doc](http://doc.openfisca.fr) et [l'explorateur de législation](http://legislation.openfisca.fr/)