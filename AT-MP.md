Les taux : https://www.cramif.fr/tarification-AT-MP/calcul-cotisations-AT-MP-bareme-taux-collectifs-bareme-couts-moyens.asp

**MAJ janvier 2016**
> Le nombre de codes risque est passé de 399 en 2015 à 276 au 1er janvier 2016. [source](http://www.risquesprofessionnels.ameli.fr/missions/la-tarification.html)

La cotisation Accident de travail / Maladie professionnelle est obligatoire et peut représenter des montants importants pour certains secteurs, en moyenne 3% et 1.1% pour le taux faible "bureau". 

Son calcul, dont le mode dépend de l'effectif de l'entreprise, est compliqué, mais bien expliqué sur cette [page](http://www.ameli.fr/employeurs/vos-cotisations/le-calcul-des-taux/les-differents-modes-de-tarification_rhone.php).
Les taux de cotisations sont accessibles sur [net-entreprises](http://net-entreprises.fr/). 

L'enjeu pour nous est de *gérer le niveau de familiarité de l'utilisateur* avec cette cotisation. 

- pas du tout familier

On peut lui proposer d'estimer le niveau d'exposition au risque de son futur employé:

Faible (bureau) / Moyen (ex. tissage) / Élevé (ex. production de volailles) 
> idéalement avec de meilleurs exemples
 
- gérant de petite entreprise (effectif < 20), qui qui n'a pas ou pas encore accès à son compte AT/MP sur net-entreprises (l'activation, à l'initiative du dirigeant, prend 15 jours). 

Il n'a donc pas accès à son taux de cotisation, qui est pourtant accessible en connaissant le code risque de l'établissement, listés dans le [Barème des taux collectifs 2015](Barème des taux collectifs 2015). 
Dans une deuxième version de l'interface, nous pourrions le guider vers ce taux. Comme expliqué dans l'image en en bas, le code NAF nous permet de limiter le choix dans une liste de codes risque. Nous aurions accès au code NAF grâce au SIRET et API entreprises. 

- dans les autres cas, le plus simple est de *demander directement le taux de cotisation*, avec un lien vers net-entreprises.fr.
Cela correspond au dirigeant de petite entreprise qui a accès à son taux, ainsi que des entreprises >= 20 employés pour lesquelles il est plus simple de demander le taux de cotisation que les variables intermédiaires que sont le code risque *et* le taux individuel d'établissement.  

[Maquette](https://precursorapp.com/document/AT-MP-1-17592202330515) du formulaire.

------------------
![](https://cloud.githubusercontent.com/assets/1177762/11441616/32704c54-950e-11e5-9bb0-334cd9527ea9.png)