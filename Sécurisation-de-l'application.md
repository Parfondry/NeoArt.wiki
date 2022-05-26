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

### DB

* DDos est une catégorie d'attaque générale (Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.)  Par exemple, le déni de service peut être obtenu en profitant de la vulnérabilité d'une plate-forme de bases de données pour faire tomber un serveur. D'autres techniques communes de déni de service incluent la corruption de données, l'engorgement du réseau, et la surcharge en ressources du serveur (mémoire, unité centrale, etc.). La surcharge des ressources es très commune dans les environnements de bases de données

* Injection SQL : Fait d'injecter des instructions SQL dans le code de la base de données pour pouvoir soit falsifier des identités ou soit divulguer des informations confidentiel de la base de données. 


Classez ces menaces en fonction du risque.]

## Contre-mesures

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
