Cet outil de l’[[espace membre|Espace-membre]] recherche des groupes par mot-clé, les note et les répartit sur les sept jours de la semaine. Il utilise l’extension Jade Studio pour Chrome.

| Composant | Version |
| --- | --- |
| Extension Jade Studio | [0.0.14](https://dev.jade-studio.ca/Jade-Studio-0.0.14.zip) |
| Module Groupes Facebook | 0.0.10 |
| Module Liaison Facebook | 0.0.6 |

> [!IMPORTANT]
> Le scan a été vérifié avec des simulations. Un essai réel complet sur Facebook reste à faire. Vérifiez les groupes importés avant de les utiliser.

## Installer l’extension

Il faut Chrome 106 ou plus récent, sur ordinateur.

1. Téléchargez [Jade-Studio-0.0.14.zip](https://dev.jade-studio.ca/Jade-Studio-0.0.14.zip) et décompressez-le dans un dossier que vous conserverez.
2. Ouvrez `chrome://extensions` et activez le **Mode développeur**.
3. Cliquez sur **Charger l’extension non empaquetée** et choisissez le dossier.
4. Rechargez l’espace membre. L’indicateur en haut à droite doit afficher « Facebook détecté » lorsque vous êtes connecté à Facebook.

Pour une mise à jour, remplacez le contenu du dossier, actualisez l’extension dans `chrome://extensions`, puis rechargez l’espace membre.

## Vérifier la liaison et changer de profil

Le bouton **Facebook** en haut de l’espace membre ouvre **Liaison Facebook**. Vous y voyez l’état de la session, vos profils et vos Pages, ainsi que les derniers événements de la session Chrome.

1. Attendez la fin de la lecture des profils et des Pages.
2. Cliquez sur le nom à utiliser. Le profil déjà actif n’est pas cliquable.
3. Laissez ouverte la fenêtre Facebook temporaire. Elle sélectionne le profil, puis se ferme.
4. Attendez la relecture. Le repère **Actif** indique le profil confirmé par Facebook.

![Schéma de la fenêtre Liaison Facebook avec un profil actif, deux Pages fictives et les quatre étapes du changement](https://raw.githubusercontent.com/Nexgen99/jade-studio/dev/docs/faq-liaison.svg)

Le changement est bloqué pendant un scan, si deux profils portent le même nom ou si le profil actif n’est pas reconnu. Si « Changement non confirmé » s’affiche, cliquez sur **Actualiser** et vérifiez le profil actif.

> [!IMPORTANT]
> Le changement s’applique à votre session Facebook dans ce navigateur. Il a été testé par simulation. En conditions réelles, seul l’affichage des boutons a été vérifié, sans changer de profil.

## Lancer une recherche

1. Saisissez un mot-clé, par exemple `photo débutant`.
2. Ajoutez au besoin des exclusions séparées par des virgules, par exemple `à vendre, emploi`.
3. Choisissez la limite du scan, de 1 à 1 000 groupes. Elle est de 500 au départ.
4. Cliquez sur **Rechercher** et gardez la fenêtre de scan au premier plan jusqu’à la fin.

![Schéma de la fenêtre de scan avec les groupes examinés, exclus, déjà enregistrés et retenus](https://raw.githubusercontent.com/Nexgen99/jade-studio/dev/docs/faq-scan.svg)

> [!WARNING]
> Une recherche terminée remplace le tableau précédent, avec ses notes et ses états. En cas d’erreur, le tableau précédent est conservé.

**Arrêter et importer** termine la recherche et garde les groupes déjà retenus.

La limite est un maximum. La recherche peut s’arrêter plus tôt si les résultats sont épuisés, si la liste n’avance plus depuis 75 secondes, si Facebook attend une réponse depuis 2 minutes ou après 30 minutes.

Le scan s’arrête aussi s’il détecte un autre profil Facebook. Si la session n’est plus lisible, il se met en pause pendant 2 minutes au plus et reprend seulement si le même profil est reconnu.

## Lire le tableau

![Schéma du tableau avec les notes, les paliers et les états de trois jours](https://raw.githubusercontent.com/Nexgen99/jade-studio/dev/docs/faq-groupes.svg)

- Le tableau contient 273 places, soit 39 par jour. Les meilleurs groupes au moment du scan sont placés en premier.
- Les groupes suivants vont dans la **réserve**. Cliquez sur **En réserve** pour la consulter.
- L’icône à droite d’un groupe permet de choisir **Non traité**, **Publication acceptée**, **1**, **2** ou **En attente**.

### Paliers

Chaque jour compte quatre paliers de 9, 10, 10 et 10 groupes. Un palier s’ouvre quand au moins la moitié des groupes du palier précédent, le même jour, portent l’état **Publication acceptée**. Pour un premier palier de 9 groupes, il en faut 5.

Repasser sous la moitié verrouille de nouveau les paliers suivants, sans effacer leurs états.

### Supprimer un groupe

Le groupe de la réserve qui a la meilleure note prend sa place, dans la même case. Si la réserve est vide, la case reste vide. Les autres groupes ne bougent pas.

**Réinitialiser** supprime tous les groupes, réserve comprise, après une confirmation. Rien n’est supprimé sur Facebook.

## Comprendre la note

La case affiche une note sur 100, sans le « /100 ». Passez la souris sur la note pour voir le détail. Sur un écran tactile, ouvrez la fiche du groupe.

![Schéma de l’infobulle d’une note de 56 sur 100 et de la répartition entre potentiel et résultats](https://raw.githubusercontent.com/Nexgen99/jade-studio/dev/docs/faq-note-groupe.svg)

| Étape atteinte | Potentiel | Résultats |
| --- | ---: | ---: |
| Aucune, par exemple après le scan | 100 points | 0 point |
| Publication acceptée | 80 | 20 |
| Au moins un clic sur un lien dédié | 60 | 40 |
| Au moins une vente ou une commission | 40 | 60 |
| Cinq ventes ou plus | 20 | 80 |

La note peut baisser après une première acceptation, car les clics et les ventes commencent à compter alors qu’ils sont encore à zéro. Une donnée absente, affichée « — », vaut zéro. La visibilité est une estimation basée sur la fréquence des publications.

Pour compléter les données, ouvrez le groupe et cliquez sur le crayon. Inscrivez les codes de vos [[liens courts|Marketing]] pour compter les clics. Un code ne sert qu’à un seul groupe. Les ventes, les commissions et la facilité de publication sont saisies à la main.

## Limites

- L’extension lit les résultats visibles dans votre session Facebook. Elle n’envoie pas de demande d’adhésion et ne publie rien.
- Le tableau n’a pas de bouton pour ajouter un groupe à la main.
- Les notes aident à classer les groupes. Elles ne garantissent ni ventes ni acceptation.
