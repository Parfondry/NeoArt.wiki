# Liste des utilisateurs

* Le visiteur : C'est un utilisateur non-connecté, il peut simplement voir ce qu'y se trouve sur le site mais ne peut interagir avec rien.
* L'utilisateur connecté : Il peut ajouter des réactions, commentaires et discuter avec les autres utilisateurs connectés.
* Le Staff : Ils vérifient si les images et commentaires postés sont acceptables et garde le site accessibles au plus grand nombre d'utilisateurs. 

# User Stories

# User Story Personnel

# Description des User Story Personnel

# Louis
## User Story n°5: Texte descriptif
### Description:
En tant qu'utilisateur inscrit, 
je veux pouvoir disposer d’un texte descriptif pour chaque création que je met en ligne 
afin de d'apporter des informations supplémentaires.
### Description détaillée:
Lorsque l'utilisateur connecté poste une image, le site lui propose d'introduire une description qui sera visible par les autres utilisateurs. Cette description n'est pas obligatoire si l'utilisateur n'en a pas besoin.

![](https://i.goopics.net/2yv8c7.png)

### Critères de validation
Le texte descriptif doit être introduit par l’utilisateur qui a posté l’image et doit être visible pour tous les utilisateurs qui voient cette image.
Si l’utilisateur n’introduit pas de texte, un message d’alerte apparaît à l’écran.
Si l’utilisateur introduit un texte trop long, un message d’alerte apparaît à l’écran.
Si l’utilisateur ne souhaite pas ajouter de texte descriptif, il peut cliquer sur un bouton ‘pas de description’. l’image ne sera donc pas accompagnée d’une description.
Lorsque l’utilisateur clique sur un bouton ‘ajouter la description’, la texte descriptif s’envoie en même temps que l’image et sera visible par les autres utilisateurs.

### Prérequis
- Base de donnée
- API
### Estimation de la durée
2h30
### Valeur
2/5
### Complexité
2/5
### Technical Tasks
- Créer le pop-up qui demande le texte descriptif (30 min).
- Afficher le texte descriptif en dessous de chaque photo (1h).
- Ajouter le texte dans la db (1h).

# Nathan
## User Story n°2: Intégration image
### Description:
En tant qu'utilisateur, je souhaites pouvoir avoir accès à une page d'accueil afin  avoir un aperçu des fonctionnalités du site

## US: Intégrer une image
### En tant qu’utilisateur connecté, je veux pouvoir ajouter une image sur le site afin de la partager aux autres utilisateurs.

### Importance élevée.

### Description : Lorsqu’un utilisateur est connecté sur le site, il doit pouvoir ajouter une image via un bouton sur le site pour partager l’image avec les autres utilisateurs du site.

![](https://i.goopics.net/3klol4.png)

### Critère d’acceptation : La fonctionnalité est validée lorsque l’utilisateur, lorsqu’il est connecté au site, peut ajouter une image qu’il possède sur le site et que cette image est enregistrée.
### Tâches qui la composent :
* Créé un bouton « ajouter » sur une page du site (30m)
* Ajouter en DB l’utilisateur qui a ajouté l’image ainsi que l’image elle-même(2h)
* A chaque ouverture du site, récupérer les images en DB et les affiches (1h)


# Mickael
## US07 : Filtre
En tant qu’utilisateur, je souhaite pouvoir sélectionner des dessins/peintures d'autres utilisateurs en fonction de critères spécifiques afin de m'y retrouver plus facilement dans mes recherches.

### Description :
Cette fonctionnalité permettra aux utilisateurs de filtrer les images en fonction de différents critères.
La fonctionnalités sera ajouté sur la page d'accueil du site en haut, elle sera représentée sous forme d'un logo loupe qui fera apparaitre une zone de texte quand appuyé.

https://cdn.discordapp.com/attachments/953651929718853672/953651971368316978/Illustration_sans_titre.png

### Prérequis :
*	Base de données.
*	API
*	Serveur backend opérationnel.


### Critères d'acceptation :  
*	L'utilisateur doit pouvoir choisir des mots-clés.
*	L'utilisateur doit pouvoir sélectionner une date particulière.
*	L'utilisateur doit avoir un auto-complétions.

### Priorité & complexité:
3/5, priorité moyenne , 3/5 pour la difficulté
La valeur pour le client sera de plus en plus importante avec le temps car augmentation des données présentes. 

### Etapes :

* US07.1 : 01 Création d'une barre de recherche (2h30)
* Création d'un logo loupe sur le page d'accueil(1H)
* Zone de texte déroulante quand logo appuyé(1h30)
* US07.2 : 02 Création des filtres(4h)

Filtres :  
*	Catégories
*	Dates 
*	Localisation
*	Nombres Likes et commentaires
*	Dessins ou peintures

# Raphael
## User Story n°6: aimer un post

En tant qu’utilisateur connecté, j’aimerais pouvoir aimer un post afin de pouvoir donner du soutien aux postes que j’apprécie. 

### Description:

Un bouton avec une icône de cœur qui quand activée va aller incrémenter un compteur du nombre total de like. Avec un nombre de 1 like par personne maximum. 

### Prérequis :
*	Base de données.
*	API

![](https://i.goopics.net/qb56tu.png)

### Priorité & complexité:
4/5, haute priorité , 2/5 pour la difficulté

### Critère d’acceptation :

-Quand un post est ajouter si un utilisateur appuie sur le bouton like le compteur de like doit être incrémenté de 1 et l’affichage mis à jour avec le nombre de like et la couleur du cœur. 
-Quand l’utilisateur réappuie sur le bouton pour la 2eme fois le like s’enlève et le compteur décrémentes.

### Etapes:

- Crée un bouton like
- Crée un service qui récupère le nombre de like
- Afficher le nombre de like
- Crée un service qui ajoute/retire les likes

### Temps estimé

2H30

<br><br><br>

# User Story

# Description des User Story

# US1
## US1: accueil
### Description:
En tant qu'utilisateur, je souhaites pouvoir avoir accès à une page d'accueil afin avoir un aperçu des fonctionnalités du site
### Description détaillée:
Lorsque l'utilisateur entre dans le site, celui-ci arrive sur une page d'accueil 
### Valeur:
Valeur: 5/5
Complexité: 3/5

https://cdn.discordapp.com/attachments/953651929718853672/953651971368316978/Illustration_sans_titre.png

### Prérequis
- Base de donnée
- Api
- Serveur backend opérationnel
### Critère d'acceptation:
- L'utilisateur veut pouvoir voir le logo et le nom du site
- La page doit être clair et compréhensible facilement 
- L'utilisateur veut voir un bouton connexion/inscription
- L'utilisateur veut pouvoir retrouver les informations utiles en bas de page

# US3
## US3: inscription
### Description:
En tant qu'utilisateur, je  souhaite pouvoir créer un compte sur base d'un formulaire (nom d'utilisateur, mot de passe) afin de pouvoir poster une photo, réagir, mettre un commentaire, ... 
### Description détaillée:
En cliquant sur un bouton 'inscription', l'utilisateur arrive sur une nouvelle page contenant un formulaire lui proposant de s'inscrire sur base d'un nom d'utilisateur et d'un mot de passe. Il possèdera après cela un compte.
### Valeur:
Valeur: 3/5
Complexité: 3/5 

https://cdn.discordapp.com/attachments/953651929718853672/953651999415599184/Illustration_sans_titre.png

### Prérequis
- Base de donnée
- Api
- Serveur backend opérationnel
### Critère d'acceptation:
- Formulaire opérationnel
- L'utilisateur doit pouvoir remplir le formulaire et le soumettre
- Le serveur doit recevoir ce formulaire soumit

# US4
## US4: connexion/ déconnexion
### Description:
En tant qu'utilisateur possédant un compte, je souhaite pouvoir me connecter à celui-ci afin de pouvoir poster, liker, ... et me déconnecter afin d'arrêter la connexion avec le site.
### Description détaillée:
En cliquant sur un bouton 'connexion', l'utilisateur arrive sur une nouvelle page contenant un formulaire lui proposant de se connecter sur base de son nom d'utilisateur et de son mot de passe. Lorsqu'il est connecter, l'utilisateur peut se déconnecter de son compte en cliquant sur un bouton 'déconnexion'.
### Valeur:
Valeur: 3/5
Complexité: 3/5

https://cdn.discordapp.com/attachments/953651929718853672/953652025206394880/Illustration_sans_titre.png

### Prérequis
- Base de données
- API
- Serveur backend 
### Critère d'acceptation
- En entrant son nom de compte ainsi que son mot de passe ce connecte
- en cliquant sur le bouton déconnexion ferme la connexion du compte sur le site
- Récupération de mot de passe avec l'option mot de passe oublie ( par mail)
- connexion avec l'email possible également

## US6.1: Intégration commentaire
### Description:
En tant qu'utilisateur connecter, je souhaites pouvoir ajouter des commentaires a une image afin de pouvoir exprimer mon avis a propos d'une image.
### Description détaillée:
En tant qu'utilisateur connecter, je souhaites pouvoir ajouter des commentaires a une image afin de pouvoir exprimer mon avis a propos d'une image.
### Valeur:
Valeur: 3/5
Complexité: 2/5

https://cdn.discordapp.com/attachments/953651929718853672/953652025206394880/Illustration_sans_titre.png

### Prérequis
- Base de données
- API
- Serveur backend 
### Critère d'acceptation
- Quand un post est ajouter si un utilisateur appuie sur le bouton like le compteur de like doit être incrémenté de 1 et l’affichage mis à jour avec le nombre de like et la couleur du cœur.
- Quand l’utilisateur réappuie sur la section, il doit pouvoir modifier son commentaire.

## US7.1: Barre de recherche
### Description:
En tant que visiteur, je souhaites pouvoir rechercher des mots clé dans un barre de recherche afin de trouver des post relier a ma recherche
### Description détaillée:
En tant qu’utilisateur, je souhaite pouvoir sélectionner des dessins/peintures d'autres utilisateurs en fonction de critères spécifiques afin de m'y retrouver plus facilement dans mes recherches.
### Valeur:
Valeur: 2/5
Complexité: 3/5

https://cdn.discordapp.com/attachments/953651929718853672/953652025206394880/Illustration_sans_titre.png

### Prérequis
- Base de données
- API
- Serveur backend 
### Critère d'acceptation
- En entrant des tags/mots clef effectue une sélection d'image approprier 
- Peux entrée plusieurs tags
- Auto complétion

# US8
## US8: Ajout/modification de tag
### Description:
En tant qu'utilisateur connecté, je souhaites pouvoir ajouter ou retiré un tag pour une image déjà poster ou non
### Description détaillée:
Le site propose à l'utilisateur d'ajouter un tag lorsqu'il poste une image. Il peut également rajouter un tag sur une de ses images déjà posté si il le souhaite en cliquant sur celle-ci.
### Valeur:
Valeur: 2/5
Complexité: 3/5
### Prérequis:
- Base de donnée
- API
### Critère d'acceptation
- Lors de l'ajout d'une image, on propose à l'utilisateur d'ajouter un tag
- L'utilisateur peut rajouter un tag en cliquant sur une image qu'il a déjà posté


# US9
## US9: Suppression d'une image
### Description:
En tant qu'utilisateur connecter, je souhaites pouvoir supprimer un post que j'ai fait précédemment
### Description détaillée:
En faisant un click droit sur un de ses post, puis en cliquant sur 'supprimer le post', l'utilisateur peut supprimer une des images qu'il a posté.
### Valeur:
Valeur: 2/5
Complexité: 2/5
### Prérequis
- API
- Base de donnée
### Critère d'acceptation 
- L'utilisateur peut cliquer sur un bouton 'supprimer le post' lorsqu'il fait un clic droit sur une image qu'il a posté
- Après cela, le post est supprimer de la base de donnée

# US10
## US10:Suppression d'un commentaire
### Description:
En tant qu'utilisateur connecter, je souhaites pouvoir supprimer un commentaire que j'ai poster
### Description détaillée:
En faisant un click droit sur un de ses commentaire, puis en cliquant sur 'supprimer le commentaire', l'utilisateur peut supprimer un des commentaires qu'il a posté.
### Valeur:
Valeur: 1/5
Complexité: 2/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- Lorsqu'il fait un clic droit sur un de ses commentaires, l'utilisateur peut cliquer sur 'supprimer le commentaire'
- Celui-ci sera supprimé de la base de donnée

# US11
## US11: Suppression de compte
### Description:
En tant qu'utilisateur connecté, je souhaites pouvoir supprimer mon compte personnel
### Valeur:
Valeur: 1/5
Complexité: 3/5
### Prérequis
- API
- Base de donnée
### Critères d'acceptation 
- En cliquant sur le logo profil, l'utilisateur accède à celui-ci, il peut cliquer sur un bouton 'supprimer mon profil'
- lors de la suppression du profil, celui-ci est retiré de la base de donnée, l'utilisateur pourra en recréer un autre si il le souhaite

## US12: Signalement d'un post
### Description:
En tant qu'utilisateur connecté, je souhaites pouvoir signaler un post ne respectant pas les conditions d'utilisations
### Description détaillée:
Pouvoir signal tout commentaire, pour aider a signaler les mauvais comportement
### Valeur:
Valeur: 2/5
Complexité: 2/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- En cliquant sur report un pop up apparait me demandent la raison du signalement
- quand fini un pop up de confirmation du signalement apparait

## US13: Image de profil
### Description:
En tant qu'utilisateur connecté, je souhaites pouvoir changer ma photo de profil
### Description détaillée:
photo de profile personnel a l'utilisateur
### Valeur:
Valeur: 2/5
Complexité: 1/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- Je peux changer de photo de profil


## US14: Information de profil
### Description:
En tant qu'utilisateur connecté, souhaites pouvoir changer les informations sur mon profil
### Description détaillée:
A travers le panel du profile pouvoir changer tout information désirer.
### Valeur:
Valeur: 3/5
Complexité: 2/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- Quand je clique sur mon profile me redirige vers le panel de modification
- Pouvoir modifier les informations

## US15: Bannissement
### Description:
En tant que staff, je souhaites pouvoir bannir les comptes ne respectant pas le conditions d'utilisations 
### Valeur:
Valeur: 3/5
Complexité: 3/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- Pouvoir bannir tout utilisateur en allant sur leur page de profile.

## US16: Suppression d'un commentaire Staff
### Description:
En tant que staff, je souhaites pouvoir supprimer un commentaire ne respectant pas les conditions d'utilisations
### Valeur:
Valeur: 3/5
Complexité: 2/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- En survolant un commentaire avoir la possibilité de le supprimer.

## US17: Suppression d'image Staff
### Description:
En tant que staff, je souhaites pouvoir supprimer une image qui ne respecte pas les conditions d'utilisations
### Valeur:
Valeur: 3/5
Complexité: 2/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- En survolant tout images avoir la possibilité de les supprimer.

## US18: Chat en direct
### Description:
En tant qu'utilisateur connecté, je souhaites pouvoir participer a un chat défilant en direct
### Valeur:
Valeur: 2/5
Complexité: 2/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- Pouvoir envoyer un message 
- Pouvoir lire un message

## US19: Message priver
### Description:
En tant qu'utilisateur connecté, je souhaites pouvoir envoie des message priver a un autre utilisateur
### Valeur:
Valeur: 2/5
Complexité: 2/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- Je veux pouvoir envoyer des messages priver
- Je veux pouvoir recevoir des messages priver

## US20: Mode nuit (bonus)
### Description:
En tant que visiteur, je souhaites pouvoir passer en mode nuit afin d'avoir une visite plus confortable
### Valeur:
Valeur: 1/5
Complexité: 1/5

### Prérequis
- API
- Base de donnée
### Critères d'acceptation
- Pouvoir passer en mode nuit (noir)