# Qualité du code

[Explication des conventions de codage, description des outils de "linting" et de tout ce qui a été mis en place pour s'assurer de la qualité du code produit.]

# Bilan global de la réalisation

## Historique des fonctionnalités

[Descriptions des fonctionnalités réalisées aux différentes étapes du projet (ex : MVP, sprint 1, ...), type "release notes"]

## Historique de conception

[Explications de l'évolution éventuelle des choix de conception au cours du projet.  Par ex : Changement d'architecture, modification de certains choix technologiques, refactoring approfondi, ... ]

## Bugs résiduels / dette technique

[Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées.]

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
