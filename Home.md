## Présentation des interfaces visuelles :
Nous avons créé deux popups pour deux cas différents. Dans un premier temps, si le site sur lequel est l'utilisateur n'est pas le bon lien officiel alors il peut être redirigé sur celui-ci s’il le désire.  
Dans l'autre cas l'utilisateur peut signaler le site et obtenir plus d'information.


## Technique :
Nous avons effectué des appels à l'api afin de récupérer le pourcentage, lien, stats, id utilisateur.
Le pourcentage permet à l'utilisateur de pouvoir constater si le site est fiable. Plus le site est fiable et plus le pourcentage sera élevé. De plus nous avons ajouté un code couleurs en fonction du pourcentage.
Pour les Stats nous récupérons plusieurs informations relative aux fuites de données.

Pour la récupération des données au près de l'api nous avons utilisé la méthode Fetch() qui prend en paramètre une URL.



## Difficulté : 
Nous avons rencontré quelques difficultés liés à la partie front notamment sur le placement de la popup. En effet, celle-ci étant rattachée à l'extension chrome nous ne sommes pas parvenu à afficher une modale au milieu de l'écran.
Pour gérer et crée une extension chrome nous avons activé la partie développeur. Cela permet d'avoir un visuel sur l'extension qu'on développe. Nous pouvons entre autre visualiser les différentes erreurs pendant la phase de développement.  



