Pour faire tourner le simulateur de coût d'embauche, nous avons : 

### En résumé
- Site de présentation : http://embauche.beta.gouv.fr
- Le js du module à intégrer : http://embauche.beta.gouv.fr/modules/pointe/cout-embauche-widget.js
- Le moteur de calcul : https://openfisca-embauche.sgmap.fr

### En détail

- le site de présentation générale, d'intégration du module Web : `http://embauche.beta.gouv.fr`. C'est une redirection nginx de embauche.sgmap.fr vers le gh-pages de [paie-www](https://github.com/sgmap/paie-www)

- Une page d'introduction à l'[API cotisations sociales](http://embauche.beta.gouv.fr/api-cotisations-sociales.html).

- une description complète de l'API accessible par la page d'introduction à l'API, qui est l'UI fournie par Swagger : http://embauche.beta.gouv.fr/api/doc/

- le module Web en .js, développé sur le dépôt [cout-embauche](https://github.com/sgmap/cout-embauche)
  - distribué en version de test (à partir de github) sur rawgit.com, avec des limites de traffic (déjà atteintes en février 2016).
  - distribué sans limite à l'adresse : http://embauche.beta.gouv.fr/modules/pointe/cout-embauche-widget.js

- un petit serveur qui écoute le dépôt [cout-embauche](https://github.com/sgmap/cout-embauche) et réagit aux push sur gh-pages en compilant et distribuant le module avec nginx : dépôt [static-server-hook](https://github.com/laem/static-server-hook)

- l'API Web OpenFisca servie à l'adresse https://openfisca-embauche.sgmap.fr, presque exclusivement utilisée pour le point d'entrée `/formula`, mis à jour régulièrement. 
Un cache a été mis en place grâce à nginx pour ne pas recalculer les situations. 

Voir aussi les ressources propres à OpenFisca, dont la [doc](http://doc.openfisca.fr) et [l'explorateur de législation](http://legislation.openfisca.fr/)