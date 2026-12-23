# Attrape-Minou

Jeu 2D pour enfants de 5 à 10 ans : des chats sortent de leurs cachettes dans un jardin, on les touche pour leur lancer une balle et les ajouter à sa collection.

## Technologie

- HTML, CSS et JavaScript, sans framework
- Dessin 2D avec Canvas, sons générés avec Web Audio
- Tout le jeu tient dans `catchACat.html`

## Jouer

Ouvrir `catchACat.html` dans un navigateur, ou l'héberger (Netlify, GitHub Pages) et l'ajouter à l'écran d'accueil de l'iPhone depuis Safari.

## Feuille de route

1. Prototype jouable (fait)
2. Enrichir le jeu pour l'enfant : 38 races de chats du monde avec leur pays et leur drapeau (Siamois, Persan, Maine Coon, Chartreux, Sphynx…), 6 niveaux (minus joueur 2-4 ans, petit joueur 5-7 ans, grand joueur 8-10 ans, ultra rapide 11-14 ans, méga rapide 15-17 ans, méga super rapide 18-21 ans), un minuteur au choix (sans, 1, 2 ou 3 minutes) avec record par niveau, une page Réglages (volume des bruitages et de la musique, qualité de l'image de 250 à 2500, choses à enlever, événements boules de feu, fête, glaçons, cœurs et étoiles, bulles de texte pour comprendre ce que disent les chats (et un message à écrire soi-même), météo au choix (pluie, neige, orage, vent, brouillard, arc-en-ciel) et moment de la journée (matin, coucher de soleil, nuit)) et la couleur du pelage de chaque chat au choix (🎨), 9 décors (jardin, maison, chambre, forêt, usine à jouets, toit la nuit, nuages, backrooms, manoir hanté), chats avec du caractère (malin, timide, chaton), 24 chats et 45 amis animaux (chien, cheval, hibou, renard, lapin, taupe, suricate, écureuil, hamster, chacun en version normale et en 4 versions rares), dont le caracal, le tuxedo, le chat Fraise (chapeau lapin-fraise, collier ruban, yeux rouges), le chat Backroom (seulement dans les backrooms) et 7 chats rares (Étoile, Poisson, Soleil, Multicolore, Extraterrestre, Géographie, Maths), 5 chats mystérieux encore plus rares (Aigle, Ange, Glace, Saturne, Mystérieux), 1 chat légendaire (Légende : couleurs rares, effets et yeux rares qui changent chaque seconde), 10 chapeaux, accessoires et costumes à gagner (nœud, cache-oreilles, couronne, collier de perles, chapeau à écailles, chapeau de fête, pyjama, chapeau de magicien, costume de roi, costume lunaire), des yeux de 16 couleurs au hasard et 6 yeux rares à collectionner (vairons, galaxie, arc-en-ciel, cœur, étoile, feu), 5 effets magiques à gagner (fleurs 5, flamme 12, backrooms 20, lunaire 30, aurore boréale 45) et une musique de fond différente pour chaque décor (fait)
3. Emballer le jeu avec Capacitor pour l'App Store et Google Play

## Appli Android (étape 3)

Le jeu est emballé en appli avec [Capacitor](https://capacitorjs.com/). Le fichier du jeu reste `catchACat.html` : la commande `npm run build` le copie dans `www/index.html` en remplaçant les polices Google par des polices locales, pour que l'appli marche sans internet.

- `assets/` : icône et écran de démarrage (régénérés avec `node tools/make-icons.cjs` puis `npx capacitor-assets generate --android`)
- `android/` : le projet Android généré par Capacitor
- `.github/workflows/android.yml` : à chaque envoi sur GitHub, un APK de test est construit automatiquement

### Installer l'APK de test sur un téléphone Android

1. Sur GitHub, onglet **Actions**, ouvrir la dernière exécution réussie de « Appli Android ».
2. En bas de la page, télécharger **attrape-minou-apk** (un fichier .zip contenant `attrape-minou.apk`).
3. Copier `attrape-minou.apk` sur le téléphone (ou télécharger le zip directement depuis le téléphone), puis l'ouvrir.
4. Le téléphone demande d'autoriser l'installation d'applications inconnues : accepter pour cette fois.

### Construire sur son ordinateur

Avec Node 22, Java 21 et Android Studio installés : `npm ci` puis `npm run apk`. L'APK se trouve dans `android/app/build/outputs/apk/debug/`.
