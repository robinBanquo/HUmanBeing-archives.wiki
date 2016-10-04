# II.4 Fonctionnalités de modération horizontale

		## II.4.a Idée générale

L’idée est de pouvoir reproduire à grande échelle les principes de démocratie horizontale de Nuit-debout, à travers une modération horizontale des contenus de la plate-forme. Cette modération prendra trois formes :

1 – Procédure visant à imposer à un projet la prise en compte de telle ou telle problématique.

2 – Procédure visant à clore une page projet.

3 – Procédure de « sanctions » vis-à-vis d’utilisateurs ayant des comportements désapprouvés par la communauté.


### 1 – Procédure visant à imposer à un projet la prise en compte de telle ou telle problématique.

Tous les projets en cours seront listés et classés, afin que chaque utilisateur puisse les voir dans leur ensemble. Seront notamment mis en avant ceux sur lesquels porte l’intérêt personnel de l’utilisateur (via des options de recherche et un recoupement de leur profil : compétences, ressources, zone géographique).
Chaque utilisateur pourra alors interpeller les acteurs du projet qui le questionne et leur demander de le faire évoluer pour prendre en compte ses préoccupations par l’intermédiaire du forum ouvert qui sert à l’organisation de chacun des projets.

Si celles-ci ne sont pas prises en compte, le lanceur d’alerte pourra alors soumettre le projet en question à un débat/vote public ouvert à tous les utilisateurs. Le lanceur d’alerte fait une proposition « prise en compte de la problématique X dans le projet ». Se tiendra alors un délai de contre-argumentation « raisonnable » au cours duquel les participants au projet pourront présenter leurs arguments. Au terme de ce délai, un vote aura lieu durant un temps de vote « raisonnable » Au terme du vote :

* soit la proposition du lanceur d’alerte est acceptée par la communauté et les porteurs de projet auront le choix entre abandonner leur projet ou se mettre en conformité avec la proposition durant le délai indiqué.
* soit la proposition du lanceur d’alerte est rejetée par la communauté et les acteurs du projet pourront continuer.

Chaque utilisateur pourra paramétrer les votes sur lesquels il souhaite être alerté et auquel il souhaite participer, mais à défaut de paramétrage personnalisé chaque utilisateur est libre de voter sur tous les sujets à échelle mondiale.



### 2 – Procédure visant à clore une page projet.

En cas de projet venant en contradiction avec les valeurs ou le bien être de la communauté, ou en cas de non-respect de la proposition votée au terme du délai de mise en conformité, des lanceurs d’alertes pourront demander un vote de clôture de la page projet. Se tiendra alors un délai de contre-argumentation « raisonnable » au cours duquel les participants au projet pourront eux aussi présenter leurs arguments avant le vote. Au terme de ce délai, le vote aurait lieu durant un temps de vote « raisonnable » Au terme du vote :
* soit le projet est clôturé et le logiciel bloque la page.
* soit l’avis de la communauté ne juge pas nécessaire de clôturer le projet et dans ce cas le projet continue, rien n’empêche alors les utilisateurs de lancer à nouveau l’alerte sur le sujet les préoccupant afin de relancer une nouvelle procédure de modération horizontale.

_> Exemple : 2 mois se passent et je suis en mesure de constater que le problème persiste et qu’ils n’ont toujours pas installé de filtre. Je lance alors un vote de clôture de la page projet et s’il est favorable, ils ne pourront plus utiliser le logiciel pour réaliser cette activité._


### 3 – Procédure de « sanctions » vis-à-vis d’utilisateurs ayant des comportements désapprouvés par la communauté.

Comme chaque plate-forme web, on doit se préparer à trouver des systèmes permettant de réguler les comportements d’utilisateurs allant à l’encontre des intérêts de la communauté.

Pour cela, HUmanBeing se dotera d’un système de régulation horizontale du même type que celui des 2 autres systèmes de modérations :

Chaque utilisateur pourra « lancer l’alerte sur les comportements d’un des membres de la communauté en ouvrant une fenêtre dédiée sur la page utilisateur de celui-ci, puis il indiquera le motif de son alerte. S’ensuivra alors un « délai de contre-argumentation » au cours duquel l’utilisateur visé par l’alerte pourra formuler une contre argumentation.

S’ensuivra un vote ou les choix proposés seront graduellement « procédures injustifiée », « procédure justifiée, pardon de la communauté », « procédure justifiée, 3 jours de bannissement », « procédure justifiée, 1 mois de bannissement », « procédure justifiée, bannissement définitif ». Le logiciel calculera les votes et appliquera la réponse « médiane ».

> _Exemple : tel utilisateur à mis une croix gammée comme image de profil, et à même créé un page projet : « solution finale ». Un utilisateur ayant remarqué cela pourrait « lancer l’alerte » et l’utilisateur pourrait être banni du site, à moins que ça contre argumentation ne réussisse à convaincre l’ensemble qu’il ne mérite pas cette sanction (bon courage)._

## II.4.b Fonctionnalités à mettre en place dans le programme de base.

### Système permettant à chacun d’appeler la communauté à se positionner quant à une proposition concernant tel ou tel projet
* Menu « lanceur d’alerte »
* insérer dans le modèle de la page projet et dans le menu permettant de voir le profil d’un utilisateur un bouton renvoyant à un menu « lanceur d’alerte »
* configurer le menu « lanceur d’alerte », il devra comprendre le pseudo du lanceur d’alerte, et, suivant les cas 1, 2 ou 3 :
**1 – Procédure visant à imposer à un projet la prise en compte de telle ou telle problématique.**
* la description de la problématique engendrée par le projet, la description de la contre-proposition soumise au vote, et un délai pour se mettre en conformité avec les résultats du vote.
* une fenêtre « contre-argumentation » à remplir qui s’ouvre dans la fenêtre « projet » des utilisateurs qui participent à un projet qui a été soumis à une alerte d’un autre utilisateur.

**2 – Procédure visant à clore une page projet.**

* la description du problème majeur que pose le projet et les raisons nécessitant sa clôture.
* une fenêtre « contre-argumentation » à remplir qui s’ouvre dans la fenêtre « projet » des utilisateurs qui participent à un projet qui a été soumis à une alerte d’un autre utilisateur
* une automatisation de la clôture de la page projet à l’issu du vote.

**3 – Procédure de « sanctions » vis-à-vis d’utilisateurs ayant des comportements désapprouvés par la communauté.**
* la description du problème majeur que pose le comportement de l’utilisateur ciblé.
* une fenêtre « contre-argumentation » à remplir qui s’ouvre dans la fenêtre de l’utilisateur ciblé par l’alerte.
* un vote à choix multiple comprenant graduellement : « procédure injustifiée », « procédure justifiée, pardon de la communauté », « procédure justifiée, 3 jours de bannissement », « procédure justifiée, 1 mois de bannissement », Procédure justifiée, bannissement définitif ».
* une automatisation de l’application de la sanction médiane.

**Inclure un menu modération horizontale dans la page d’accueil :**
* Il devra comprendre un moyen de recherche thématique et géographique des votes en cours.
* Lorsqu’on cliquera sur tel ou tel vote en cours, on pourra faire le choix d’accepter ou de refuser la proposition du lanceur d’alerte, ou de ne pas voter.
* Un timer sur le temps restant pour voter pour chacune des propositions (le temps sera à réfléchir et à paramétrer en fonction de l’ampleur des projets questionnés).
* Un menu permettant de visualiser les résultats des différents votes.

## II. 4.c Fonctionnalités pouvant être implémentées par la suite

* Inclure un système permettant aux lanceurs d’alerte d’attester si les propositions votées ont été mises en place, et de proposer un vote de « clôture de projet » le cas échéant.
* Un système permettant à chacun de déléguer (de manière révocable) son vote à un autre Utilisateur qu’il jugera qualifié pour réfléchir à tel ou tel questionnement suivant la catégorie de projet mis en question, ou suivant la catégorie de la remise en question. (à la façon de la démocratie liquide).

## II.4. d User-Stories liées a la modération horizontale.

Référence----------User-Stories

4-a----------lorsqu’il consulte une page projet, l’utilisateur peut entrer dans le menu lancer l’alerte. Il peut ensuite indiquer la problématique vis-à-vis du projet, le délai de mise en conformité laissé aux acteurs du projet.

4-b----------Les utilisateurs membres d’un projet visé par une alerte voient lorsque une alerte a été déposée, et peuvent formuler une contre argumentation.

4-c----------l’utilisateur peut ouvrir un menu lui donnant accès a toutes les procédures de modération en cours, et les trier par catégorie de projet et par situation géographique

4-d----------l’utilisateur peut ouvrir une procédure de modération et visualiser les arguments des 2 parties puis voter pour ou contre la proposition du lanceur d’alerte.

4-e----------l’utilisateur peut visualiser à l’issue du vote les résultats des votes via le panneau de recherche des procédures de modération

4-f----------l’utilisateur peut sélectionner des critères de situation géographiques, de catégories de projet qui l’invite à voter dans les procédures de modérations remplissant ces critères.

4-g----------Le moteur du site web prend en compte le résultat du vote et fait ce qu’il faut en conséquence (notifie la décision, ferme le projet

4-h----------l’utilisateur peut lancer une procédure de modération visant un autre utilisateur

4-i----------l’utilisateur peut visualiser depuis sa page d’accueil toutes les infos de modération horizontale (votations correspondant a ses critères, suivi des modérations qu’il a lancées)
