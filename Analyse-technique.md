# Architecture 

![](https://i.goopics.net/wwb2xj.png)

Un utilisateur connecté interagit depuis son pc ou son téléphone avec la base de données en postant une image (qui sera stocké sur la base de données) ou bien en postant un commentaire, … Il récupère les posts déjà stockés en base de données lorsqu’il navigue dans le site. Un utilisateur non connecté ne peut que voir les posts des autres utilisateurs, donc voir les données qui ont été écrites dans la base de données (requête GET)
Seul un utilisateur connecté peut donc ‘écrire’ (requête POST) dans la base de données.


# Backend

**NODE.js**

1. Justification du choix 

Pour le back-end, nous avons choisi NodeJS car cette environnement possède une communauté immense et très présente, elle est également codé en javascript ce qui nous permet de ne pas apprendre un langage supplémentaire et d'utiliser le même langage pour le backend que le front end. Énormément de site utilise NodeJS et elle s'allie très bien avec React.

NodeJs est un système single thread non bloquant ce qui veut dire qu'il va traiter les requêtes qu'il reçoit une à la fois mais vu qu'il n'est pas bloquant il n'attend pas qu'une requête soit finie pour commencer à traiter la suivante.

Pour finir, le nombre conséquent de package nous permet d'avoir accès a de nombreuses fonctionnalité facilement pour réaliser notre application.

Nous l'avons préféré à d'autre technologie comme PHP ou python, premièrement car nous voulions travailler dans un seul language, pour éviter au membre de groupe de devoir faire plusieurs formations.

Nous connaissons les avantages du PHP par exemple la prise en charge du PHP par tous les services d'hébergement internet, ou même sa prise en charge de frameworks et de CMS (wordpress,  drupal, framework symphony) plus importante que NodeJs. Cependant PHP ne favorisent pas les intéractions entre les utilisateurs et le serveur, NodeJs peut remplir cette fonction. 

Au niveau de python, nous avons vu que flask et django existe, les performances et la sécurité de python sont meilleures en générales que celles de NodeJs, mais Django est plus complexe et offre moins de liberté au développeur.  


2. Organisation du code

```
>  Backend
   * middleware
       * authenticateToken.js
   * node_modules
   * routes
       * Comment.js
       * Description.js
       * Image.js
       * Reaction.js
       * User.js
   * services
       * Comment.js
       * description.js
       * Image.js
       * Reaction.js
       * User.js
       * db.js
   * .env
   * config.js
   * helper.js
   * index.js
   * package-lock.json
   * package.json
```

![](https://i.goopics.net/6b8u0g.jpg)

## texte explicatif:

L'utilisateur interagis avec un ordinateur. Sur celui-ci, l'utilisateur retrouve le frontend qui communique avec le backend grâce à des APIs. Le backend permet de communiquer les informations qui se trouvent en base de données et sur un serveur web.

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]
##  API GET

### Get user by mail

L'api Get user by mail est conçue pour renvoyer toutes les informations d'un utilisateur en fonction de son mail, cela nous permettre par exemple de faire la fonction connexion car nous aurons besoin de vérifier le mot de passe en fonction de son mail.

L'url ressemblerait à 127.0.0.1:3000/user?mail=[mail]

### Get images 

l'api Get images permet de récupérer toutes les informations de toutes les images présentes sur la db, cela nous permettra de faire des test ainsi que d'autres api get en partant de celles ci comme point de départ


l'url ressemblerait à 127.0.0.1:3000/images

### GET images by id_image

Cette api nous permettra de récupérer toutes les informations sur une images en fonction de son id 

L'url ressemblerait à 127.0.0.1:3000/images?id=[id]


### GET likes, coms by id_image

Ici nous rassemblons les deux Get en un ensemble car ils ont la même fonction. Ils permettent l'affichage des likes ou des commentaires sur une image en fonction de son id.
 
Nous avons séparer ces deux fonction de la catégorie get images car nous pensons qu'il vaut mieux stocker les commentaires et les likes sur des tables différentes au tableau des images pour éviter de devoir faire une update sur le tableau à chaque commentaire ou chaque like.
chaque like et commentaire auront leur id ce qui nous permettra de pouvoir les supprimer ou de pouvoir les modifier facilement. 

Leurs url respective seront: 127.0.0.1:3000/like?idImg=[id] et 127.0.0.1:3000/com?idImg=[id]
 
### GET categorie 

Cette api nous permettra de récupérer toutes les noms de catégories disponible dans la base de donnée, cela nous permettra de pouvoir construire le filtre pour trier les images en fonction de leur catégorie. 

L'url ressemblerait à 127.0.0.1:3000/categorie

-------------------------------------

## API POST

### POST inscription

Cette api récupérera les informations du formulaire d'inscription c'est à dire nom, prénom, mail, mot de passe (et pour plus d'information on verra plus tard) et les stockera dans la base de donné.

L'url ressemblerait à 127.0.0.1:3000/inscription et devra recevoir en paramètre:
- nomUtilsateur
- prenomUtilsateur 
- mailUtilisateur 
- mdpUtilsateur
- et plus si nécéssaire

### POST image

Cette api nous permettra de stocker l'image dans la base de donnée ainsi que des informations complémentaire comme sa catégorie, description ainsi que l'id de l'utilisateur qui veut poster cette image

L'url ressemblerait à 127.0.0.1:3000/image et aura besoin de recevoir en paramètre:
- idUtilisateur
- [image] , la photo littérallement
- idCategorie, pour savoir dans quelle catégorie on doit la placer 


### POST categorie 

Cette api permettra aux utilisateurs de pouvoir envoyer des nouvelles catégories qui pourraient manquer dans notre application.
cette api devra être surveillé afin que le utilisateurs ne rentre pas n'importe quoi.  

L'url ressemblerait à 127.0.0.1:3000/image et aura besoin de recevoir en paramètre:
- tag ou nomCategorie, en fonction de son appellation dans la base de donnée 

-------------------------------------

[Lien vers la liste des endpoints documentés](https://github.com/Parfondry/NeoArt/wiki/Documentation-de-l'API)

# Base de données : MySql

1. Justification du choix 

Tout d’abord, MySQL est un système de gestion de base de données relationnelles. Nous avions besoin du relationnel pour la structure de notre base de données. En effet, Nous avons besoin de faire des liens entre nos tables pour lier les utilisateurs et les images qu'ils postent ainsi que les réactions(like,...).

De plus, Node.js possède des packages qui permettent d'utiliser facilement MySQL avec une API.

Nous aurions pu utiliser d'autre base de données comme LiteSQL qui est plus légère a utiliser que ce soit en terme de ressource ou de management et qui est directement intégré à l'application et non à un serveur (pas de relation client-serveur) mais nous estimons que cela ne serait pas suffisant car nous devons stocker des images qui sont plus volumineuse que des données "normale" et nous estimons aussi que cela pourraient ralentir notre application.

Comme indiqué plus haut, il existe aussi des bases de données non relationnel souvent appelé NoSQL comme MongoDB. Les données y sont enregistré sous forme d'une paire clé-document, les documents correspondant aux données enregistrées sous certains langage comme le JSON. La base de donnée n'ayant pas une structure aussi strict que celle d'une base de donnée relationnel cela la rend plus flexible au changement.

Nous avons aussi pensé à PostgreSQL qui est reconnu pour être meilleur que sql dans bien des aspects

2. Diagrammes

![](https://i.goopics.net/cqjwct.png)
<br>
![](https://i.goopics.net/2eld5z.png)
<br>


# Frontend 

**React**

1. Justification du choix du framework JS

## Comparatif 

<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b>Avantage</b></td>
<td><b>Inconvénient</b></td>
</tr>
</thead>

<tbody>
<tr>
<td>A. Angular</td>
<td> 
  - Un framework complet avec une architecture élégante<br>
  - Une documentation très étoffée qui permet aux développeurs de trouver toutes les informations nécessaires rapidement<br>
  - Une grande communauté, qui permet toujours de pouvoir poser des questions en cas de blocage<br>
  - Des améliorations constantes et régulières (compilation inférieure à 3 secondes pour Angular 5)<br>
  - L’association bidirectionnelle de données, qui répercute les effets de chaque modification mineure des données, supprime le besoin de synchronisation 
    supplémentaire des données de la vue et du modèle, et minimise les risques d’erreurs<br>
  - Modèle MVVM (Model – View- View Model), qui permet aux développeurs de travailler séparément sur la même section d’application en utilisant le même 
    ensemble de données<br>
  - Un moteur de DI (injection de dépendances)<br>
  - Les avantages du TypeScript : vérification statique et opérationnelle de la saisie, fonctions de saisie très performantes<br>

<td>
 - Lourdeur du langage, complexité de la syntaxe<br>
 - Spécificités du TypeScript, qui a une courbe d’apprentissage difficile<br>
 - L’impossibilité de changer de framework en cours de route : une application doit être développée en Angular du début à la fin<br>
 - Problèmes de migration d’une version à une autre. Les montées en version sont particulièrement difficiles (bien que Angular 4, 5 et 6 soient désormais 
   rétro-compatibles)<br>
</td>

</tr>
<tr>
<td>B. React</td>

<td>
 - Beaucoup plus facile à apprendre qu’Angular. React exige de bien revoir ses bases en HTML et ne réclame pas de syntaxe complexe comme l’apprentissage 
   du TypeScript<br>
 - Malgré cela, React est centré sur JavaScript en encapsulant le HTML dans JS. Angular est plus centré sur HTML, qui est moins robuste<br>
 - Flexibilité et responsiveness (intégration très rapide pour mobile via React Native)<br>
 - Une véritable boîte à outils offrant un très large choix aux développeurs
   100% Open Source, beaucoup d’améliorations et de contributions régulières de la communauté des développeurs<br>
 - Réduction du nombre d’opérations sur le DOM (Document Object Model), optimisation et accélération du processus de mises à jour (très utile pour les 
   grosses bases de données)<br>
</td>

<td> 
 - Très peu de documentation officielle<br>
 - Pas de moteur pour injection de dépendances<br>
 - Malgré la légèreté de la syntaxe, React requiert une connaissance approfondie pour intégrer l’interface utilisateur au framework MVC.<br>
</td>

</tr>
<tr>
<td>C. Vue</td>
<td>
 - HTML optimisé. Vue.js a de nombreuses caractéristiques similaires avec Angular et cela peut aider à optimiser la gestion des blocs HTML avec une 
  utilisation de différents composants.<br>
 - Documentation détaillée<br>
 - Adaptabilité. Il fournit une période de transition rapide d’un autre framework à Vue.js, en raison de la similitude avec Angular et React en termes de 
   conception et d’architecture.<br>
 - Intégration impressionnante<br>
 - Grande échelle. Vue.js peut aider à développer de très grands gabarits réutilisables qui peuvent être réalisés sans temps supplémentaire<br>
 - Petite taille. Vue.js peut peser environ 30Ko en gardant sa vitesse et sa flexibilité qui permet d’atteindre de bien meilleures performances par 
   rapport aux autres frameworks.<br>
 - Ne nécessite aucune connaissance supplémentaire : HTML et JavaScript feront le travail.<br>
</td>
<td>
 - Manque de ressources<br>
 - Il peut y avoir des problèmes d’intégration dans d’énormes projets<br>
 - Antécédents chinois. Dans la mesure où Vue.js a un peu d’historiques chinois, beaucoup d’éléments et de descriptions sont encore en chinois, 
   néanmoins, de plus en plus de matériaux sont traduits en anglais.<br>
 - Étant donné que Vue est relativement plus récent, il n’y a pas autant de développeurs qui ont beaucoup d’expérience avec ce framework. Les mises à 
   jour fréquentes obligent les développeurs à réapprendre.<br>
 - Vue dispose de moins de plugins que React ou Angular. Vue n’a pas beaucoup de plugins communs sur lesquels s’appuient de nombreux développeurs.<br>
</td>


</tbody>
</table>

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

```
>  Frontend
   * node_modules
   * public
       * favicon.ico
       * index.html
       * logo192.png
       * logo512.png
       * manifest.json
       * robots.txt
   * src
       * assets
           * CSS
               * App.css
               * Contenu.css
               * Navbar.css
               * footer.css
               * index.css
           * Composants
               * AffichageRecherche.js
               * Navbar.js
               * affichage_image.js
               * connexion.js
               * connexion.test.js
               * contenuMention.js
               * contenueContact.js
               * del_compte.js
               * footer.js
               * getComment.js
               * getProfil.js
               * inscription.js
               * inscription.test.js
               * likes.js
               * post_comment.js
               * upload_image.js
           * Pages
               * Connexion.js
               * Contact.js
               * Home.js
               * Inscription.js
               * Mention_legal.js
               * PostImage.js
               * Profil.js
               * Supr_compte.js
           * images
               * default.png
               * image.png
               * logo.png
               * loupe.png
           * services
               * auth-header.js
       * App.js
       * App.test.js
       * index.js
       * logo.svg
       * reportWebVitals.js
       * setupTests.js
   * .gitignore
   * package-lock.json
   * package.json
```

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]