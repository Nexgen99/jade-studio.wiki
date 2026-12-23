**Mes tâches** réunit ce que vous avez à faire, le temps consacré et vos objectifs. L’outil est offert sur [dev.jade-studio.ca](https://dev.jade-studio.ca/dashboard.html#tasks), après connexion.

![Schéma de la vue Kanban avec les compteurs, l’objectif quotidien et quatre colonnes de tâches fictives](https://raw.githubusercontent.com/Nexgen99/jade-studio/dev/docs/faq-taches.svg)

## Créer une tâche

1. Cliquez sur « Nouvelle tâche » et indiquez un titre.
2. Ajoutez au besoin un statut, une priorité, une échéance, une catégorie, une couleur, un outil associé, une description, des sous-tâches ou des notes.
3. Cliquez sur « Enregistrer ».

Cliquez sur le titre pour modifier la tâche et sur la case pour la terminer ou la rouvrir.

## Choisir une vue

| Vue | Utilité |
| --- | --- |
| Liste | Tâches en retard d’abord, puis par priorité et par échéance |
| Kanban | Cartes à glisser entre À faire, En cours, En attente et Terminées |
| Calendrier | Tâches datées non terminées, activités de l’Horaire et publications, par semaine |

Sur un écran tactile ou au clavier, changez le statut avec le menu de la carte. La recherche et les filtres par statut, priorité et catégorie s’appliquent à la liste et au Kanban.

## Répéter une tâche

Choisissez une échéance et une récurrence quotidienne, hebdomadaire ou mensuelle. La tâche suivante est créée quand vous terminez la tâche actuelle, avec une échéance après aujourd’hui, des sous-tâches décochées et un temps à zéro.

## Suivre son temps et ses objectifs

- L’horloge de la carte démarre ou arrête le chronomètre. Un seul fonctionne à la fois.
- Les minutes se corrigent dans la fiche.
- L’objectif est de 3 tâches terminées par jour au départ. Il se règle de 1 à 100 dans **Profil → Paramètres**.
- La série compte les jours consécutifs où l’objectif est atteint.

## Afficher un rappel

Activez « Rappels dans le tableau de bord » dans **Profil → Paramètres**, puis choisissez une échéance et un rappel dans la tâche.

> [!NOTE]
> Le rappel s’affiche quelques secondes dans Jade Studio, seulement si l’espace membre est ouvert. Aucun courriel et aucune notification du téléphone ou du navigateur ne sont envoyés.

## Activer des automatisations

Elles sont toutes **désactivées par défaut** et se règlent dans **Profil → Paramètres** :

- le résumé quotidien à l’ouverture
- le report des tâches des jours passés
- le signalement des tâches ouvertes depuis 7 jours
- la planification des tâches sans échéance, par créneaux de 30 minutes selon vos disponibilités
- les suggestions pour les groupes qui ont au moins 20 clics et aucune vente enregistrée

Dix outils peuvent aussi créer une tâche de suivi :

| Outil | La tâche est créée quand il y a… |
| --- | --- |
| Groupes Facebook | un groupe à l’état « En attente » |
| Gestionnaire de publications multiréseaux | une publication « Brouillon » ou « Planifiée » pour demain |
| Créateur de publicités | une publicité enregistrée |
| Messages | un message enregistré depuis 48 h |
| Invitations | une invitation « Envoyée » dont la date est absente, passée ou aujourd’hui |
| Commentaires | un commentaire enregistré |
| Entraide | une demande enregistrée |
| Ventes | une vente avec un code affilié |
| Liens UTM et QR | un lien court actif sans clic depuis 48 h |
| Mes produits | un webinaire enregistré |

Chaque règle crée une seule tâche à la fois, au plus une fois par jour. Le serveur applique les règles à chaque enregistrement et toutes les 5 minutes, même si l’espace membre est fermé. Elles utilisent uniquement les données enregistrées dans votre compte. Elles n’envoient et ne publient rien.

Consultez aussi la [FAQ détaillée](https://github.com/Nexgen99/jade-studio/blob/dev/FAQ.md#mes-tâches) et le [suivi de l’outil](https://github.com/Nexgen99/jade-studio/issues/38).
