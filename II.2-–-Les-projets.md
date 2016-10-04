# II.2 – Les projets

## II.2.a Description générale

Les projets pourront être initiés par tous. Devront être spécifiés : la nature du projet (ils pourront être structurés en projets et sous-projets, à la façon des commissions et sous commissions sur les places), un planning indicatif, ainsi que la liste des compétences et ressources nécessaires. Le logiciel devra être en mesure de pouvoir évoluer pour permettre la coordination de projets toujours plus grands et complexes.

Le logiciel proposera une mise en forme ergonomique aux fiches projets (titres, propositions à cocher, informations minimum à renseigner…) pour aider les porteurs de projet à définir précisément ce qu’ils entreprennent et pour aider le logiciel à mettre en relation tous les contributeurs potentiels.

Le projet n’est pas assigné à la personne qui l’a créé. Il est porté par tous les membres qui l’ont rejoint.
Les projets auront une ampleur définie conjointement par le nombre de personnes participantes et par la zone géographique sur laquelle les compétences et les ressources sont recherchées.

Le logiciel pourra également remplir la fonction de support à la conduite de projet, avec des agendas partagés, un système de « Cloud », des listes de discussion, des plannings des différentes tâches à réaliser dans l’ordre (tableau de Gantt / rétro-planning), et toute autre fonctionnalité nécessaire.

L’idée étant que les projets commenceront par des initiatives réduites du genre « cantine gratuite », mais que le logiciel permette de coordonner des projets d’envergure majeure comme « projet de fermeture de la centrale nucléaire de … », demandant des compétences multiples, un haut niveau de coopération et donc un logiciel capable de coordonner des projets énormes fait de nombreux sous projets/sous commissions.

En y réfléchissant bien, un projet se résume dans ses fonctionnalités à un Forum, avec un portail comprenant un Planning, une description, une liste de membres tous Administrateurs, et une liste de compétences recherchées.

Peut-être sera-t-il nécessaire de prévoir un statut de « nouveau membre » sans la totalité des droits d’administration du projet afin d’éviter le trollage du projet. Par exemple, un nouveau membre ne pourra ajouter d’autre utilisateur comme membres du projet avant d’avoir été membre du projet durant une certaine période.

Il pourra aussi être nécessaire de rendre possible l’exclusion d’un membre du projet si par exemple 80 % des membres du projet trouvent cela souhaitable. Ou faire passer un « nouveau membre a la catégorie « membre à part entière » plus rapidement que le délai prévu si 80² des autres utilisateurs sont OK avec ça.


## II.2.b Fonctionnalités à mettre en place dans le programme de base

**Système de création de projet caractérisé par :**
* Titre de projet
* Description textuelle du projet
* Catégorie de projet sous forme de case à cocher (logistique, bouffe, actions, nature, construction…).
* accès à un outil permettant de proposer une nouvelle catégorie de projet à ajouter à la commission en charge de l’administration du logiciel (commission intégrée au fonctionnement de du logiciel comme n’importe quel projet et soumise a la modération horizontale comme les autres).
* Situation géographique du projet
* Définition d’une zone géographique pour rechercher chacune des compétences, (ville, département, région, pays, monde…)
* Besoin en compétences (réutilisant la même liste de compétence que celle des profils utilisateurs)
* Possibilité d’ajouter un membre.

**Système de messagerie des projets**
* Un fonctionnement type forum de discussion ouvert, ou tous les utilisateurs du logiciel peuvent poster et ou les membres du projet sont repérés mais sans fonction « administrateur » (pour garder la transparence des projets qui existent sur les places).
**Système de mise en lien des projets et des compétences.**
* Lorsque les compétences recherchées sont disponibles dans la zone définie, une notification est envoyée aux membres du projet pour les inviter à prendre contact.

## II. 2.c Fonctionnalités pouvant être implémentés par la suite

* Systèmes permettant un support à la conduite de projet : Agenda, tableau de gant, espace de stockage des données…
* Systèmes permettant de mettre en lien l’agenda du projet avec l’agenda personnel des utilisateurs
* Procédure d’exclusion d’un des membres du projet (à l’unanimité ou au 80 % des autres membres)
* Plein d’autres idées qui surgiront…


## II.2.d Proposition d’interface projet

![](http://img4.hostingpics.net/pics/753060Diapositive3.gif)

## II.2. e User-Stories liées au Profil Utilisateur

Reference----------User-Stories


2-a----------l’utilisateur se connecte et crée un projet comprenant l’intitulé du projet, un texte de présentation, une catégorie de projet, une localisation

2-b----------l’utilisateur peut déclarer la situation géographique du projet en sélectionnant la ville ou ce projet va se situer.

2-c----------l’utilisateur peut accéder à ces données (1-a et 1-b) et les modifier

2-d----------l’utilisateur peut inviter un autre utilisateur à devenir membre du projet.

2-e----------l’utilisateur peut visualiser l’équipe qui compose le projet.

2-f----------l’utilisateur envoie et reçoit des messages depuis la boite de messagerie du projet.

2-g----------l’utilisateur recherche des projets existants en fonction de leurs noms, catégories, situations géographique.

2-i----------l’utilisateur peut créer une annonce concernant une compétence nécessaire au projet et reçoit une liste d’utilisateurs potentiellement capable de répondre au besoin du projet, et peut voir si elles sont attirées a-priori par la catégorie du projet. Puis il peut les contacter.

2-j----------l’utilisateur peut indiquer à l’équipe de maintenance du site qu’une catégorie de projet est manquante dans la liste où il est censé les choisir.

2-k----------l’utilisateur qui rejoint le projet a un statut de nouveau membre et ne peut accéder a la fonctionnalité d’ajouter un membre avant une période donnée.

2-l----------l’utilisateur peut ajouter un nouveau sujet de discussion au forum du projet, et inscrire un message sur ce forum. (la création de toutes les fonctionnalités forum-projet méritera plusieurs User-Stories particulières)

2-m----------l’utilisateur peut rajouter un post-it a la liste des actions « à faire », le supprimer, le déplacer dans la colonne « en cours », ou le mettre dans la colonne « fait »

2-n----------l’utilisateur peut s’assigner une action présente sur un post-it, le post-it indique que l’action est assignée, et l’utilisateur peut visualiser sur son portail le post-it en question

2-o----------l’utilisateur peut rajouter un évènement ou un temps de travail au calendrier projet.

2-p----------l’utilisateur peut s’inscrire comme participant au temps de travail ou a l’évènement et son calendrier perso est modifié en conséquence

2-q----------l’utilisateur peut se désinscrire du projet

2-r----------l’utilisateur peut demander un vote ouvert aux membres du projet pour en exclure un membre

2-s----------l’utilisateur peut demander un vote pour faire passer un utilisateur du statut e nouveau membre a celui de membre à part entière.

