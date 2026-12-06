# ludotheque
ludotheque programme plus mise a jour
LUDOTHÈQUE — by n0rtic   (version 1.6.0)
==========================================

Répertorie les jeux de société de ton compte BoardGameGeek et les classe :
année de sortie, nombre de joueurs (et nombre IDÉAL selon les votes BGG), durée,
difficulté (poids BGG de 1 à 5), note BGG, classement BGG, ta note, parties jouées, âge…

LANCER : double-clic sur « Ludotheque by n0rtic.exe ».

Vous devez avoir le programme python pour le faire marcher : https://www.python.org/ftp/python/pymanager/python-manager-26.4.msix
1) RELIER TON COMPTE BOARDGAMEGEEK
----------------------------------
Depuis 2025, BoardGameGeek exige un « jeton d'application » pour qu'un programme puisse
lire une collection. C'est gratuit pour un usage personnel :

  1. Connecte-toi sur https://boardgamegeek.com avec ton compte.
  2. Va sur https://boardgamegeek.com/applications et enregistre une application
     (nom : Ludothèque — usage personnel, non commercial).
  3. Quand BGG l'a approuvée (ça peut prendre un peu de temps), crée un jeton (token).
  4. Dans la Ludothèque : Réglages → ton nom d'utilisateur BGG + colle le jeton
     → « Tester la connexion » → « Enregistrer ». La synchronisation démarre toute seule.

Le jeton est chiffré sur ce PC (Windows DPAPI) et n'est envoyé qu'à boardgamegeek.com.
Ton mot de passe BGG n'est jamais demandé.

En attendant le jeton : sur BGG, ouvre ta collection et exporte-la en fichier .csv,
puis Réglages → « Importer un fichier CSV… ». Tu as déjà les années, joueurs, durées,
difficultés et notes. Les images, catégories et descriptions viendront avec le jeton.


2) UTILISER
-----------
• Boîtes / Liste (en haut à droite des filtres) : grille de boîtes ou tableau.
• Trier par : nom, année de sortie, nombre de joueurs, idéal, durée, difficulté, note BGG,
  classement, ta note, parties jouées, âge, modifié récemment.  ▲/▼ = sens du tri.
  En mode Liste, clic sur un titre de colonne = trier (re-clic = sens inverse).
• Filtres : collection (possédés, liste de souhaits, envie d'y jouer, jamais joués…),
  joueurs (case « idéal » = seulement si ce nombre est le meilleur selon BGG),
  durée max, difficulté, sortie (chaque année depuis 2020 — la nouvelle année s'ajoute seule le 1er janvier —, puis par décennie), catégorie, mécanisme, extensions
  (la case « Extensions » est cochée au démarrage, sauf si tu changes ce réglage).
• Catégorie / Mécanisme : clic → la liste COMPLÈTE de BoardGameGeek (84 catégories,
  191 mécanismes) en français, avec recherche, familles (« Par famille » ou « De A à Z »),
  le nombre de tes jeux pour chacun et une explication (souris sur un nom).
  Choisir une famille = tous les jeux qui ont au moins un de ses éléments.
  « Seulement ceux de ma collection » cache ce que tu n'as pas.
• « Que jouer ce soir ? » : lance deux dés et tire un jeu parmi ceux affichés
  (les jeux peu joués sortent un peu plus souvent).
• Statistiques : difficulté, joueurs, décennies, jeux les plus joués.
• DÉCOR (bouton à droite des onglets) : 12 décors avec un aperçu de chacun — Vintage (d'origine),
  Néon Cyber, Synthwave 84, Terminal, Galaxie, Arctique, Ardoise, Océan profond, Volcan, Noir et or,
  Bonbon, Forêt enchantée. Le décor change tout de suite et reste choisi au prochain démarrage.
• AMIS (onglets sous les filtres) : « + Ajouter un ami » → son prénom, puis
    - avec ton jeton BGG : son nom d'utilisateur BGG → « Synchroniser avec BGG » (tout arrive) ;
    - sans jeton : « Ouvrir sa collection sur BGG », exporte-la en .csv, puis « Importer son fichier CSV… ».
  Dans sa ludothèque : « Ceux que je n'ai pas », « Ceux qu'on a tous les deux », badge ✓ JE L'AI
  sur les boîtes que tu as aussi. Clic sur l'onglet de l'ami affiché (ou clic droit) = menu :
  synchroniser, importer son CSV, modifier, retirer. Les tris, filtres, dés, statistiques et
  l'export marchent aussi sur sa ludothèque.
• EXPORTER EN PDF (à droite des onglets) : un PDF A4 illustré des jeux affichés (filtres et tri
  actuels) : page de couverture (chiffres clés, graphiques, palmarès), puis chaque jeu avec la
  photo de sa boîte, ses infos (joueurs, durée, âge, difficulté, note) et une petite description,
  et un index alphabétique avec les numéros de page. 3 mises en page : Fiches détaillées
  (4 par page), Catalogue (8 par page), Galerie de boîtes (12 par page). Couleurs du décor choisi.
  Sans jeton BGG, il n'y a pas encore de photos ni de descriptions BGG : une boîte de couleur
  avec le nom du jeu et un petit résumé en français les remplacent.
  La même fenêtre exporte aussi en .csv (s'ouvre dans Excel).
• RÉGLAGES (4 onglets) :
    - Compte BGG : nom d'utilisateur, jeton, import CSV ;
    - Affichage : taille du texte (petit, normal, grand) des boîtes, de la liste et de la fiche,
      et taille des boîtes (petites, normales, grandes) ; aperçu et « ≈ N boîtes par rangée » ;
    - Démarrage : vue (comme la dernière fois, boîtes ou liste), ludothèque ouverte (la mienne ou
      le dernier onglet utilisé), case « Extensions » cochée ou non, synchro et mises à jour ;
    - Sauvegarde : « Sauvegarder ma ludothèque… » (un fichier .zip avec ta collection, tes amis,
      tes réglages et ton décor, SANS le jeton) et « Restaurer une sauvegarde… » (pour passer sur
      le Mac ou un autre PC ; la ludothèque d'avant est mise de côté dans le dossier
      « avant_restauration »), ouvrir le dossier des données, vider le cache des images.
• Clic sur l'image de la fiche = agrandir.  Double-clic sur une boîte = page BGG.
• Raccourcis : Ctrl+F chercher · F5 synchroniser · Ctrl+D dés · flèches = jeu suivant.

La première synchro prend environ 2 secondes par lot de 20 jeux (BGG demande d'y aller
doucement). Les suivantes ne redemandent que les nouveautés : quelques secondes.


3) MISES À JOUR
---------------
La Ludothèque vérifie au démarrage (puis toutes les 6 heures si elle reste ouverte) s'il existe
une nouvelle version. Si oui, un message s'affiche : « Une nouvelle version est disponible ! »
avec les nouveautés → « Installer maintenant » (ou « Plus tard » : le bouton vert « Nouvelle
version … ! » en haut à droite reste là). Elle télécharge, vérifie la signature et l'empreinte,
teste la nouvelle version, se ferme et redémarre toute seule. Ta collection et tes réglages ne
sont jamais touchés. Sur Mac, c'est pareil : une fenêtre Terminal réinstalle l'appli (≈ 2 min).
Publier une nouvelle version (après une modification) : demande à Claude « publie la mise à
jour de la Ludothèque », ou « Publier une mise a jour.bat ».
Pour activer l'envoi des nouvelles versions par internet : voir
« GUIDE - Activer les mises a jour (GitHub).txt » (une seule fois).
Sans internet : « Installer depuis un fichier… ».


VERSION MAC (ordinateurs Apple)
-------------------------------
  « Version Mac\Ludotheque by n0rtic - Mac.zip » : à copier sur le Mac (clé USB, AirDrop,
  courriel…), décompresser, puis double-clic sur « INSTALLER sur Mac.command ».
  Tout est expliqué dans « LISEZMOI Mac.txt » (dans le zip). Il faut Python de python.org
  sur le Mac (l'installateur ouvre la page s'il manque). Sur Mac : jeton dans le trousseau,
  raccourcis ⌘, mises à jour par internet comme sur Windows (le paquet Mac est publié avec
  chaque version). Chaque publication remet aussi le dernier zip dans « Version Mac ».
  Refaire le zip à la main : python faire_paquet_mac.py


4) OÙ SONT LES DONNÉES
----------------------
  %APPDATA%\LudothequeN0rtic\           réglages, jeton chiffré, collection
  %APPDATA%\LudothequeN0rtic\amis\      les ludothèques de tes amis (copies)
  %LOCALAPPDATA%\LudothequeN0rtic\images  vignettes des boîtes


5) POUR LE DÉVELOPPEUR
----------------------
  Source : ludotheque.py (interface), moteur_bgg.py (API BGG, tri, filtres, amis),
           themes.py (les 12 décors : couleurs, textures, polices, aperçus),
           export_pdf.py (PDF illustré, avec reportlab),
           dessin_des.py + faire_logo.py (logo des 2 dés), lanceur.py (point d'entrée du .exe)
  Mises à jour : maj_boffi.py (signature Ed25519, téléchargement vérifié, remplacement du .exe),
           protection_exe.py, publication\publier_mise_a_jour.py (« Publier une mise a jour.bat »)
  Recréer le .exe : « CREER le .exe.bat » (= python construire.py)
  ANTIVIRUS : construire.py compile avec venv_construction\ (PyInstaller dont le CHARGEUR a été
           recompilé sur ce PC avec Visual Studio, via installer_pyinstaller_maison.bat). Le chargeur
           standard de PyInstaller sert aussi à de vrais virus : Windows Defender a mis la v1.2.0
           en quarantaine (« Trojan:Win32/Bearfoos.B!ml », fausse alerte de son IA). Ne pas
           supprimer venv_construction ; si besoin, le recréer avec ce .bat.
  Windows / Mac : plateforme.py (dossiers, jeton DPAPI ou trousseau, molette, touche ⌘…),
           construire_mac.py + dossier mac\ (installateur Mac), faire_paquet_mac.py (le zip)
  Tests : python tests\test_moteur.py
          python tests\test_pdf.py              (PDF illustré + contrastes des décors)
          python tests\test_survol.py           (gel au survol des boutons, bug 1.0.0)
          python tests\lancer_autotest.py <sortie> ["Ludotheque by n0rtic.exe"]
          python tests\test_maj_bout_en_bout.py (vraie mise à jour avec une clé de TEST)
          python tests\test_publication.py      (outil de publication contre un faux GitHub)
          python tests\test_mac.py              (version Mac, testée sous Windows)
          python tests\test_maj_mac.py          (mise à jour Mac simulée, clé de TEST)
          python tests\lancer_autotest.py <sortie> -- python tests\simuler_mac.py
  (faux serveur BGG local : tests\faux_bgg.py — aucun accès Internet pendant les tests)
  Diagnostic réseau : "Ludotheque by n0rtic.exe" --diagnostic resultat.txt
