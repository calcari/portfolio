![](/images/realisations/vignette-side-projects.png)

# Planifier un séjour et organiser une équipe d’échecs

## Contexte du projet

Parmi mes projets personnels, deux dépassent le simple exercice technique : un **gestionnaire de compositions d’équipes d’échecs** et un **outil de planification de vacances en groupe**. Ils n’ont pas le même niveau de maturité. L’outil de planification de vacances, développé en **2023**, est utilisé chaque année par un groupe d’une dizaine d’amis. Pour Compo Assistant, le projet d’échecs, j’estime l’avancement à **environ 50 %** : une partie du fonctionnement est en place, mais l’application n’est pas encore prête pour un usage en club.

## Objectifs, enjeux et risques

Le gestionnaire de vacances devait aider un groupe à choisir des dates communes et un logement. Compo Assistant doit permettre à des clubs de préparer leurs feuilles de match en tenant compte des règles de compétition.

Dans les deux cas, je ne voulais pas seulement valider une idée technique. Cette contrainte impose de traiter des sujets souvent absents d’un prototype : parcours secondaires, erreurs compréhensibles, installation, retours utilisateurs, notifications, tests ou support.

## Planifier des vacances en groupe

Le gestionnaire de vacances répond à deux problèmes concrets. Le premier est de trouver des dates communes pour un groupe. Chaque membre peut renseigner des plages de dates avec trois niveaux de disponibilité. Une vue synthétique permet ensuite de comparer les disponibilités et de prendre une décision sans refaire les calculs dans une conversation de groupe.

Le deuxième problème concerne le choix de la destination et du logement. Chaque utilisateur peut publier des liens vers des sites externes, ajouter des commentaires dans un fil de discussion, puis voter pour la meilleure option. L’outil centralise donc les propositions et évite que les informations se dispersent.

J’ai développé ce projet avec React et TypeScript, avec une communication en temps réel via WebSockets. Pour le stockage, j’ai utilisé Airtable comme pseudo-backend. Ce choix n’est pas adapté à tous les projets, mais il était cohérent ici : le besoin était limité, les données peu sensibles, et il fallait livrer rapidement un outil utilisable. J’ai ainsi expérimenté des outils low-code que l’on retrouve souvent en entreprise, tout en constatant leurs limites dès que le modèle de données ou les règles métier se complexifient.

## Compo Assistant

Compo Assistant vise un niveau de finition plus élevé. Il doit aider des clubs à composer leurs équipes pour les championnats, en tenant compte des règles de la Fédération française des échecs. Le périmètre comprend les comptes, les joueurs, les équipes, les classements, les contraintes de composition et les règles propres aux compétitions.

J’ai travaillé le besoin avec un président de club, afin de transformer les règles métier en comportements exploitables par l’application. Le projet intègre déjà plusieurs briques importantes : création de comptes, saisie des équipes et récupération du classement Elo des joueurs auprès de la FFE. Le classement conditionne une partie des décisions de composition. Le backend repose sur **Supabase**, avec des règles de **row level security** pour les accès aux données. Une première interface est en place, mais elle reste assez basique.

Le projet n’est pas encore finalisé, mais il me sert à travailler une chaîne plus proche d’un produit complet. La liste des sujets à traiter dépasse largement le trio frontend / backend / base de données :

- expérience utilisateur soignée
- notifications
- paiement et gestion d’abonnements, avec verrouillage de certaines fonctionnalités premium via des solutions standard comme Stripe
- authentification OAuth2, notamment avec des fournisseurs comme Google ou Meta
- installation en PWA
- mises à jour
- tests
- monitoring
- support
- tutoriels interactifs

Dès qu’un outil vise à être utilisé par des tiers, ces sujets deviennent aussi importants que les fonctionnalités visibles.

## Les interactions qui ont compté

Sur Compo Assistant, l’échange avec le président du club a été déterminant. Je pouvais comprendre la logique générale du besoin, mais pas inventer les contraintes exactes d’un championnat d’échecs. Ces échanges ont permis de valider les règles à prendre en compte et d’éviter une application techniquement correcte mais déconnectée du terrain.

Pour le gestionnaire de vacances, les interactions ont été moins formalisées, mais l’usage réel a joué le même rôle. J’ai notamment débogué avec un ami un problème lié à son téléphone trop ancien pour exécuter certaines fonctionnalités JavaScript, ce qui m’a amené à vérifier plus systématiquement le support navigateur avec des outils comme [caniuse.com](http://caniuse.com).

## Résultats et perspectives

Le gestionnaire de vacances est utilisé chaque année depuis 2023. Il remplit son rôle principal : réduire les échanges dispersés et rendre les décisions de groupe plus lisibles.

Pour Compo Assistant, l’objectif est une **mise en service avant le début de la saison 2027-2028**. La suite consiste à finaliser les règles de composition, compléter l’interface, stabiliser les parcours, et faire des tests utilisateurs avant un usage en club. Cette échéance m’impose de prioriser les fonctionnalités essentielles de ce qui pourra venir ensuite.

## Ce que je retiens

Un projet personnel peut vite donner l’impression d’être terminé dès que le parcours principal fonctionne. En pratique, c’est souvent à ce moment que commencent les sujets qui rendent l’usage vraiment confortable : cas limites, erreurs, installation, retours utilisateurs ou maintenance.

L’excès inverse existe aussi. Viser un niveau d’exigence trop élevé peut transformer un projet personnel en chantier interminable, d’où l’importance de trouver des utilisateurs prêts à tester un outil partiellement fini et d’avoir une approche itérative.

## Compétences rattachées à cette réalisation

- [Développement web full-stack](/competences/developpement-web-full-stack)
- [Analyse](/competences/analyse-et-description-des-besoins)
- [Autonomie](/competences/autonomie-et-autoformation-structuree)
- [Qualité du code et architecture](/competences/qualite-code-architecture)
- [Fiabilité](/competences/fiabilite)
- [Organisation et priorisation](/competences/organisation-et-priorisation)
