# MyRecipes — carnet de recettes (gratuit, local, sans compte)

Application web installable (PWA) pour Android, prête pour Capacitor. Données dans IndexedDB sur le téléphone, fonctionnement hors connexion via service worker. Aucune API payante, aucune clé, aucune publicité.

## Ce qui est réellement implémenté
Accueil, bibliothèque (recherche, filtre catégorie, tri), favoris, ajout manuel, modification avec sauvegarde automatique, suppression, photo, calcul automatique des quantités selon le nombre de personnes, partage texte (partage système Android), export/restauration JSON, import par lien avec cible de partage Android.

## Limites honnêtes de l'analyse
- Aucune IA n'« écoute » ni ne « regarde » la vidéo. Instagram et YouTube bloquent l'accès aux flux depuis une application gratuite.
- Le lien donne au mieux le titre et la miniature (YouTube). Les ingrédients viennent de la **description ou de la transcription que vous collez** (ou d'un .txt/.srt/.vtt) : un analyseur local en extrait ingrédients, quantités, étapes, personnes, température.
- Les quantités absentes restent « quantité ? » (jamais inventées). Les valeurs déduites (personnes par défaut, cuisson) sont marquées « à vérifier ».
- Non implémenté : import d'une vidéo du téléphone (transcription/OCR embarqués = modèles lourds). Utilisez la transcription ou la saisie manuelle.

## Mettre l'application en ligne (URL gratuite, depuis un PC)
Le dossier `docs/` est une copie de `www/` prête pour GitHub Pages.
1. Sur github.com : New repository, nom `myrecipes`, Public, Create.
2. « uploading an existing file » : glissez TOUT le contenu du dossier MyRecipes (dont `docs`, `www`, `.github`), puis Commit changes.
3. Settings > Pages > Branch `main` et dossier `/docs` > Save.
4. Après 1 à 2 minutes, l'URL apparaît : `https://VOTREPSEUDO.github.io/myrecipes/`. Ouvrez-la dans un navigateur pour tester.
5. Sur le Galaxy S23, ouvrez cette URL dans Chrome, menu ⋮ > « Installer l'application ». MyRecipes apparaît ensuite dans Partager d'Instagram et de YouTube.

## Tester sur PC sans internet
Windows avec Python : double-clic sur `LANCER-SUR-PC.bat`, puis http://localhost:8000.

## Obtenir un APK (gratuit)
- Via GitHub : onglet Actions > « Build APK » > Run workflow ; téléchargez `MyRecipes-apk`.
- En local : Node 20, JDK 17, Android SDK, puis `npm install && npx cap add android && npx cap sync android && cd android && ./gradlew assembleDebug`. L'APK est dans `android/app/build/outputs/apk/debug/`.
- Attention : l'APK Capacitor ne reçoit pas le partage système sans plugin supplémentaire. Pour le partage, utilisez la PWA installée.

## Test local (autre méthode)
`cd www && python3 -m http.server 8000` puis ouvrez http://localhost:8000.
