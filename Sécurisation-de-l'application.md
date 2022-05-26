# Analyse de la sécurité

## Biens à protéger






[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

## Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace. 
### Serveur Web

* Une attaque DDoS :
Une attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Cela serais catastrophique pour notre site de vente B2B qui bloquerais l'activité de ventes en ligne de l'entreprise.

* Le cross-site scripting (abrégé XSS) : c'est un type de faille de sécurité des sites web permettant d'injecter du contenu dans une page, provoquant ainsi des actions sur les navigateurs web visitant la page. Les possibilités des XSS sont très larges puisque l'attaquant peut utiliser tous les langages pris en charge par le navigateur (JavaScript, Java...) et de nouvelles possibilités sont régulièrement découvertes notamment avec l'arrivée de nouvelles technologies comme HTML5. Il est par exemple possible de rediriger vers un autre site pour de l'hameçonnage ou encore de voler la session en récupérant les cookies.

* La communication entre le client et serveur :
La consultation de pages sur nos sites web est un moment ou les informations échangée peuvent être espionnées (confidentialité) ou modifiées (intégrité).

* CyberSquattage : Le cybersquattage consiste à enregistrer, vendre ou utiliser un nom de domaine dans le but de profiter de la bonne volonté de la marque de quelqu'un d'autre. Il fait généralement référence à la pratique consistant à acheter des noms de domaine qui utilisent les noms d' entreprises existantes dans le but de vendre les noms dans un but lucratif à ces entreprises.



### DB

* DDos est une catégorie d'attaque générale (Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.)  Par exemple, le déni de service peut être obtenu en profitant de la vulnérabilité d'une plate-forme de bases de données pour faire tomber un serveur. D'autres techniques communes de déni de service incluent la corruption de données, l'engorgement du réseau, et la surcharge en ressources du serveur (mémoire, unité centrale, etc.). La surcharge des ressources es très commune dans les environnements de bases de données

* Injection SQL : Fait d'injecter des instructions SQL dans le code de la base de données pour pouvoir soit falsifier des identités ou soit divulguer des informations confidentiel de la base de données. 


Classez ces menaces en fonction du risque.]

## Contre-mesures

### Serveur Web

* Pour contrer et limiter l'impact d'une attaque Ddos de notre serveur web, cela se passe dans la configuration de notre infrastructures réseaux(pour une entreprise) les mesures effectue donc de la structure réseaux. (Ajout de pare-feu, restriction des connexion, mise en place serveur tampon, etc).

* Pour contrer le Cross-site scripting : 

     * Pour protéger vos applications Web d’attaques XSS, il vous faut considérer que tous les éléments Internet ne sont pas sécurisés. Il faut les 
       vérifier avant que le serveur Web ne puisse les recevoir. La méthode la plus sûre est de l’insérer sur une liste blanche (comme dans le module de 
       navigateur NoScript). Le fait de scanner les ressources arrivant sur votre site Internet et d’autoriser l’accès seulement aux contenus fiables 
       constitue un excellent moyen de protection contre le type de faille de sécurité cross-site scripting.

     * En plus de ces données entrantes, il faut penser à sécuriser les données sortantes. Il est pour cela nécessaire de remplacer les caractères 
       spéciaux HTML qui posent problème par leurs référents. Ainsi, ces éléments sont interprétés comme normaux et les scripts malveillants ne peuvent 
       démarrer.  La plupart des langages de programmation et de script tels que Perl, JavaScript ou PFP disposent de fonctions déjà prédéfinies pour 
       substituer ou masquer ces caractères que vous utilisez sans le savoir. Vous pouvez également vous défendre contre ces attaques XSS aussi en 
       utilisant des pare-feu.  

* Communication client-serveur : 

     * Pour les données échangées entre le navigateur de l’internaute et les sites web, nous utiliserons un certificat SSL/TLS .


* Pour contrer le CyberSquattage : 
     * Les recherches d'antériorité se font au minimum pour les marques enregistrées sur votre zone géographique. Pensez également à regarder ce qui se 
       fait à l’international afin de ne pas être lésé lors d’un projet de développement à l’international. Dans le domaine du dépôt des marques, c’est 
       au premier arrivé qui sera le premier servi ! Pensez surtout à procéder à vos recherches tant sur le nom, son orthographe, mais aussi aux visuels 
       qui sont attachés à votre identité.

     * La réservation de nom de domaine et la protection de votre marque par son dépôt auprès de l’administration compétente sont des procédures 
       courantes. Cependant, dans la rédaction des contrats qui vous lient à des partenaires sur l’usage de votre marque, ou encore pour vous assurer que 
       vous avez évalué tous les périmètres à risques pour votre image, le conseil d’un avocat spécialisé est indispensable.

### DB

* Pour contrer les injection SQL (stratégie préventives) : 

     * Utilisation d’instructions préparées, de requêtes paramétrées ou de procédures stockées visant à s’assurer que les éléments SQL des champs de 
      saisie utilisateur ne soient jamais traités comme des requêtes réelles.

     * Inscription en liste blanche de la validation des saisies afin d’éviter que des données indésirables ne soient envoyées à votre base de données.

     * Affichage de messages d’erreur uniquement génériques pour les utilisateurs. En effet, les pirates peuvent obtenir de nombreuses informations à 
       partir de messages d’erreur spécifiques liés à des requêtes ayant échoué.

     * Restriction des privilèges d’administrateur de base de données, en particulier pour les comptes des applications.

     * Stockage sécurisé des données sensibles (par exemple avec hachage des mots de passe) afin de limiter l’impact en cas de fuite de données.

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
