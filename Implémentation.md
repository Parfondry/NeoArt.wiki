# Qualité du code

## Extension utilisé

* ESLint

## Convention de codage

Variables & fonction : Les variables sont écrite en camelCase et les fonction aussi sauf les fonction qui sont des composants qui on alors une majuscule pour première lettre.<br> <br>

Indentation du code : une tabulation pour indenter et un retour à la ligne après chaque fonction  <br> <br>


# Bilan global de la réalisation

## Historique des fonctionnalités

La première fonctionnalité disponible étais le connexion au site puis vient la recherche sur la barre de recherche , puis l'ajout d'image , puis l'affichage des images, les réactions sont ensuit arriver nous avions à ce moment la notre mvp puis d'autre fonctionnalité sont encore arriver tels que l'affichage et la modification des information de l'utilisateur , etc

## Historique de conception

La base de donné a été modifier en cours de projet car elle ne convenait plus tout à fait a nos besoin.
En ce qui concerne les fonctionnalités quelques une on été abandonné par manque de temps (Par exemple : un chat privé , modification des tags, ...)
La fonctionnalité du like n'as pas été totalement complété. (seulement en frontend)

## Bugs résiduels / dette technique

Ce n'est pas vraiment un bug mais l'affichage ne s'actualise pas lors de la recherche dans la barre de recherche et lors de la modification de donnée utilisateur nous devant refresh manuellement. Même problème pour l'ajout d'une Image , commentaire.

# Bilan des implémentations individuelles d'US

## Bilan Louis

[Description de l'US implémentée](https://github.com/Parfondry/NeoArt/wiki/Description-us#Nathan)

### Bilan de la réalisation de l'US 

La US que j'ai du réaliser concernait l'affichage des images sur le site.
Au début, je n'avais pas réellement d'idée de comment afficher les différentes images l'une à la suite des autres mais après plusieurs recherches, j'ai trouvé la possibilité de le faire grâce au "map".
La requête pour récupérer les informations dont l'image depuis la base de donnée a été assez simple à ajouter car nous en avions déjà eu besoin pour récupérer d'autres informations lors de la partie connexion.
Avec l'aide du reste du groupe, nous avons pu terminer la réalisation de cette user storie à temps.

## Bilan Nathan

[Description de l'US implémentée](https://github.com/Parfondry/NeoArt/wiki/Description-us#Louis)

### Bilan de la réalisation de l'US

La us que j'ai réalisée était l'intégration d'une description sous chaque image. Celle ci a donc été faite après que l'affichage des images ai été réalisé et, à partir de là, n'a pas été très compliqué à réaliser. En effet, ils suffisait de prendre le champ description de l'image et de l'afficher.

## Bilan Raphael

[Description de l'US implémentée](https://github.com/Parfondry/NeoArt/wiki/Description-us#Mickael)

L'US que j'ai du réalisée étais les filtre ou tags et j'ai réaliser par la même occasion la barre de recherche car les 2 sont liée.<br>
La conception de la barre de recherche et la récupération des donnée n'ont pas été spécialement difficile. C'est une fois les mots/filtre en mains
que cela a été un peu plus compliquer car il fallait récupérer les images concerné puis afficher seulement celle-ci.<br>
finalement je suis arriver a ce que cela fonction a 90% car malheureusement l'affiche ne se refresh pas tout seul.<br>
Il faut passer d'un page a l'autre pour refresh le composant, j'ai bien tenter de forcer le refresh mais cela refreshais toute la page ce qui effaçais donc la recherche entrée auparavant.<br>

## Bilan Mickael

[Description de l'US implémentée](https://github.com/Parfondry/NeoArt/wiki/Description-us#Raphael)

### Bilan de la réalisation de l'US 

La Us que je devais réaliser concernait les réactions à une image posté sur notre site.(Commentaires et likes)
Au début, je n'avais absolument aucune idée de comment faire; il m'as donc fallu pas mal de temps pour savoir dans quels directions allés. 
Après j 'ai essayé d'integrer les commentaires dans le code en suivant differents tutorial mais j'avais toujours une erreurs lié aux hook calls. Je n'arrivais pas trouver la solution cela m'as un peu decouragé et j'ai mis de coté l'US, jusqu'au blocus de fin de session. Grace à l'assistance des autres membres du groupe, on a fini par terminer l'Us du moins la partie commentaires. Les likes ont été implementer en frontend mais ne sont pas encore lier au backend.
