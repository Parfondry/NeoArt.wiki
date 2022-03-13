# Architecture 

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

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

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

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

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : MySql

1. Justification du choix 

Tout d’abord, MySQL est un système de gestion de base de données relationnelles. Nous avions besoin du relationnel pour la structure de notre base de données. En effet, Nous avons besoin de faire des liens entre nos tables pour lier les utilisateurs et les images qu'ils postent ainsi que les réactions(like,...).

De plus, Node.js possède des packages qui permettent d'utiliser facilement MySQL avec une API.

Nous aurions pu utiliser d'autre base de données comme LiteSQL qui est plus légère a utiliser que ce soit en terme de ressource ou de management et qui est directement intégré à l'application et non à un serveur (pas de relation client-serveur) mais nous estimons que cela ne serait pas suffisant car nous devons stocker des images qui sont plus volumineuse que des données "normale" et nous estimons aussi que cela pourraient ralentir notre application.

Comme indiqué plus haut, il existe aussi des bases de données non relationnel souvent appelé NoSQL comme MongoDB. Les données y sont enregistré sous forme d'une paire clé-document, les documents correspondant aux données enregistrées sous certains langage comme le JSON. La base de donnée n'ayant pas une structure aussi strict que celle d'une base de donnée relationnel cela la rend plus flexible au changement.

Nous avons aussi pensé à PostgreSQL qui est reconnu pour être meilleur que sql dans bien des aspects

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

**[Technologie(s) choisie(s)]**

1. Justification du choix du framework JS

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]