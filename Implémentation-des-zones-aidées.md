Comme expliqué sur la page [zones aidées](https://github.com/sgmap/cout-embauche/wiki/Zones-aid%C3%A9es), il y a aujourd'hui 3 types de zones ouvrant droit à des exonérations sur les cotisations sociales : ZRR, BER, ZRD. 

Ces zones correspondent à des communes, listées sur légifrance (les liens vers les données sont sur la page citée ci-dessus). 

1) Pour chaque zone, **construire un fichier exploitable listant les codes des communes éligibles**.
Ces fichiers exploitables ainsi que les scripts permettant de les compiler (en prévision d'une évolution de la loi) pourraient être **hébergées sur un dépot github autonome**. 

2) Ajouter à l'API carto (dépot [ici](https://github.com/sgmap/apicarto)) un *endpoint* (sur le serveur express) avec en entrée le code commune et le type de zone, et en réponse l'éligibilité à l'aide de cette zone.  

3) Ajouter à l'API un second *endpoint* similaire à celui utilisé par la démonstration http://apicarto.coremaps.com/paie-carto, permettant de récupérer les zones en geoJSON incluses dans un rectangle géographique, permettant l’exploration ludique des zones sur une carte. 
Il faut pour cette étape, disposer d'un accès aux géométries des communes françaises, et donc grâce à 1) au géométries des zones aidées, et de lancer une requête d'intersection du rectangle d'entrée avec ces zones.

Ressources : 
- https://github.com/sgmap/apicarto-zoneville (semble correspondre à l'API des zones anciennement hébergé sur *coremaps.com*)
- https://github.com/sgmap/paie-carto/ (la démonstration simulateur d'embauche - API zones)
