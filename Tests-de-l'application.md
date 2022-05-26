# Présentation globale des tests

Nous avons utilisé Jest, c'est un Framework javascript permettant d'effectuer des tests. Il est assez simple d'utilisation et très régulièrement utilisé pour tester des projets en React, Node.JS comme nous l'avons fait.
Jest permet d'effectuer plusieus types de tests comme les tests unitaires, les tests d'intégrations, les tests end-to-end, ...

## Tests unitaires : Bilan

- le nombre de test : 25
- la méthodologie pour le choix des valeurs d'input : Nous avons essayé de tester le plus de paramètres possibles pour chacune des fonctions.
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question : 
  - [Tests réalisé par Louis](https://github.com/Parfondry/NeoArt/blob/dev/Frontend/src/assets/Composants/inscription.test.js)
  - [Tests réalisé par Nathan](https://github.com/Parfondry/NeoArt/blob/dev/Frontend/src/assets/Composants/upload_image.test.js)
  - [Tests réalisé par Mickael](https://github.com/Parfondry/NeoArt/blob/dev/Frontend/src/assets/Composants/post_comment.test.js)
]

## Tests d'intégration : Bilan 

- le nombre de test : 7
- [Tests réalisé par Raphael](https://github.com/Parfondry/NeoArt/tree/dev/Frontend/test)

## Tests end-to-end : Bilan 

- le nombre de test : 0
- Nous n'avons malheureusement pas eu le temps de réaliser des tests end-to-end.

## Bilan général des tests

Tous les tests unitaires ont été écrits et sont fonctionnel. Les tests d'intégrations qui ont été écrit ne sont malheureusement pas fonctionnel du à une erreur inconnue actuellement. 

# Tests individuels

## Louis

J'ai effectuer mes test sur la fonctionnalité inscription. Ceux-ci consistent à tester la fonction qui vérifie si l'utilisateur reçoit bien une erreur si il ne remplis pas le formulaire d'inscription correctement (par exemple si il ne remplit pas tous les champs, ou si  il entre une adresse mail non valide). De même, on vérifie si, dans le cas où l'utilisateur entre des données valident, celles-ci s'envoient bien en db.
[Lien vers le code de test produit par l'étudiant](https://github.com/Parfondry/NeoArt/blob/dev/Frontend/src/assets/Composants/inscription.test.js)
pseudo       |       mdp     |     mail     |  Birth     |  output |
------------ | ------------- | ------------ | -----------| ------- |
| Louis      |    password   |Louis@test.be | 11/03/2001 |   true  |
| Louis      |               |Louis@test.be | 11/03/2001 |   false |
|            |    password   |Louis@test.be | 11/03/2001 |   false |
| ui         |    password   |Louis@test.be | 11/03/2001 |   false |
| Louis      |    pa         |Louis@test.be | 11/03/2001 |   false |
| Louis      |    password   |     @test.be | 11/03/2001 |   false |
| Louis      |    password   |Louis@te.beiee| 11/03/2001 |   false |
| Louis      |    password   |     @        | 11/03/2001 |   false |
| Louis      |    password   |     Louis    | 11/03/2001 |   false |

## Raphaël

J'ai fait des test sur affichage des Image et sur la récupération de donnée. Pour l'affichage de produit j'ai mock la base de donnée avec jest et remplacer le retour du axios get par mon mock (il est également possible de mock tout la fonction en enlèvent le axios et de juste donnée une promise en retour) une fois cela fait je récupère mes donnée et vérifie qu'elle sont bonne.<br>
Pour ce qui est des test profil toujours avec l'aide de jest j'ai tanté de construit un container avec mon code de retour dedans (mon html + js ) ici contrairement avant je crée un constante qui contiens le fake retour d'api attendus je le donne a jest et je récupère mes élément html pour voir si le js en bien inscrit dedans.<br>
(malheureusement aucun des tests ici ne fonctionne mais la compréhension est la)
[Lien vers le code de test produit par l'étudiant](https://github.com/Parfondry/NeoArt/blob/dev/Frontend/test)

## Nathan

j'ai réalisé mes tests sur le formulaire de la page upload_image. Ils permettent de tester la fonction qui vérifie si l'ensemble des champs sont correctement compléter lors de la publication d'une image par un utilisateur. Si ces champs sont correctement compléter, pas de problèmes mais lorsqu'un champ est erroné, l'utilisateur est averti par une alerte et le test correspondant ne passe pas.
[Lien vers le code de test produit par l'étudiant](https://github.com/Parfondry/NeoArt/blob/dev/Frontend/src/assets/Composants/upload_image.test.js)

## Mickael 

J'ai réalisé mes tests sur le formulaire de la page post_comment. Ils permettent de tester la fonction du textarea, la longeur minimale d'un commentaire, la longuer maximale si la zone de commentaires est bien remplie.
D'autres test sont à prévoir pour vérifier ce que rentre l'utilisateur mais par manque de temps cela n'a pas été implémenté.
[Lien vers le code de test produit par l'étudiant] (https://github.com/Parfondry/NeoArt/blob/dev/Frontend/src/assets/Composants/post_comment.test.js)