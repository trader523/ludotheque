# 🎲 Ludothèque — by n0rtic

Ta collection de jeux de société BoardGameGeek sur ton ordinateur : boîtes illustrées, tris et filtres, ludothèques de tes amis, valeur de ta collection en dollars canadiens, export PDF… en 6 langues (français, anglais, espagnol, allemand, italien, portugais).

## Télécharger

| Ordinateur | Fichier | À savoir |
| --- | --- | --- |
| **Windows 10 ou 11** | [**Ludotheque-by-n0rtic.exe**](https://github.com/trader523/ludotheque/releases/latest/download/Ludotheque-by-n0rtic.exe) | Dernière version, environ 1 Mo. Rien à installer : pas besoin de Python. |
| **Mac** | [**Ludotheque-by-n0rtic-Mac.zip**](https://github.com/trader523/ludotheque/releases/download/v1.8.0/Ludotheque-by-n0rtic-Mac.zip) | Version 1.8.0, la dernière pour Mac. |

Sur Windows, double-clique le fichier téléchargé et la Ludothèque s'ouvre. Les nouveautés de chaque version sont dans les [publications](https://github.com/trader523/ludotheque/releases).

## Premier démarrage : l'activation

La Ludothèque fonctionne avec une clé, valable pour un seul ordinateur.

1. Au premier démarrage, la fenêtre **« Activation requise »** affiche le **code PC** de ton ordinateur.
2. Envoie ton adresse courriel et ce code PC à [steevenroy480@gmail.com](mailto:steevenroy480@gmail.com), qui te fait une clé.
3. Entre ton courriel, colle la clé, puis clique sur **Activer**.

C'est à faire une seule fois par ordinateur : la clé reste valable après les mises à jour.

## Relier ton compte BoardGameGeek

BoardGameGeek demande un « jeton d'application » pour qu'un programme puisse lire une collection. C'est gratuit pour un usage personnel.

1. Connecte-toi sur [boardgamegeek.com](https://boardgamegeek.com).
2. Va sur [boardgamegeek.com/applications](https://boardgamegeek.com/applications) et enregistre une application (nom : Ludothèque, usage personnel, non commercial).
3. Quand BoardGameGeek l'a approuvée (ça peut prendre un peu de temps), crée un jeton.
4. Dans la Ludothèque : **Réglages → Compte BGG**, entre ton nom d'utilisateur, colle le jeton, clique sur **Tester la connexion**, puis **Enregistrer**.

Le jeton est chiffré sur ton ordinateur et n'est envoyé qu'à boardgamegeek.com. Ton mot de passe n'est jamais demandé.

**Pas encore de jeton ?** Sur BoardGameGeek, exporte ta collection en fichier `.csv`, puis **Réglages → Importer un fichier CSV…**. Tu as tout de suite les années, joueurs, durées, difficultés et notes. Les images, catégories et descriptions viendront avec le jeton.

## Ce qu'elle fait

- **Boîtes ou liste** : ta collection en grille de boîtes ou en tableau.
- **Tris** : nom, année de sortie, nombre de joueurs (et nombre idéal), durée, difficulté, note et classement BGG, ta note, parties jouées, âge.
- **Filtres** : joueurs, durée, difficulté, année, extensions, les 84 catégories et les 191 mécanismes de BoardGameGeek.
- **Que jouer ce soir ?** : lance deux dés et tire un jeu parmi ceux affichés.
- **Amis** : ajoute leurs ludothèques et vois les jeux que tu n'as pas ou que vous avez tous les deux.
- **$$$** : cherche le prix de chaque jeu en dollars canadiens et fait le total. Les prix viennent de [BoardGamePrices](https://boardgameprices.co.uk), sans la livraison.
- **PDF** : un catalogue illustré de tes jeux, en 3 mises en page. Export `.csv` aussi, pour Excel.
- **12 décors** : Vintage, Néon Cyber, Synthwave 84, Terminal, Galaxie, Arctique, Ardoise, Océan profond, Volcan, Noir et or, Bonbon, Forêt enchantée.
- **Statistiques** et **sauvegarde** de toute ta ludothèque dans un seul fichier `.zip`.

Raccourcis : `Ctrl+F` chercher · `F5` synchroniser · `Ctrl+D` lancer les dés · flèches = jeu suivant.

## Mises à jour

Sur Windows, la Ludothèque vérifie toute seule s'il existe une nouvelle version et propose de l'installer. Ta collection, tes réglages et ta licence sont gardés.

Chaque mise à jour est signée numériquement (Ed25519) : le programme refuse toute version qui ne vient pas de son auteur.

## Sur Mac

Décompresse le fichier `.zip`, puis double-clique **« INSTALLER sur Mac.command »**. Tout est expliqué dans « LISEZMOI Mac.txt », dans le même fichier. Il faut [Python](https://www.python.org/downloads/) sur le Mac : l'installateur ouvre la page s'il manque.

La 1.8.0 est la dernière version pour Mac : les suivantes ne fonctionnent que sur Windows. Une Ludothèque déjà installée sur un Mac continue de marcher.

## Où sont tes données

Tout reste sur ton ordinateur. Sur Windows :

- `%APPDATA%\LudothequeN0rtic` : collection, amis, prix, réglages et jeton chiffré ;
- `%LOCALAPPDATA%\LudothequeN0rtic\images` : images des boîtes ;
- `%APPDATA%\LicencesApps` : licence.
