# Mission Maison : guide d'installation

Temps total : environ 20 minutes. Aucun code à écrire. Tu fais deux choses :

1. Créer le **stockage** (un Google Sheet et son script). Il garde les données et permet le suivi depuis ton téléphone.
2. Publier l'**application** sur GitHub Pages. C'est gratuit. Tu obtiens une adresse web à ouvrir sur la tablette.

---

## Étape 1 : le Google Sheet (10 min)

1. Va sur [sheets.google.com](https://sheets.google.com) et crée un tableau vide. Nomme-le `Mission Maison`.
2. Ouvre le menu **Extensions > Apps Script**.
3. Efface le contenu affiché. Colle à la place tout le contenu du fichier `apps-script/Code.gs`. Enregistre (icône disquette).
4. Clique sur **Déployer > Nouveau déploiement**.
   - Roue dentée à côté de « Sélectionner le type » : choisis **Application Web**.
   - **Exécuter en tant que** : Moi.
   - **Qui a accès** : **Tout le monde**. Ce réglage est obligatoire, sinon la tablette ne pourra pas se connecter.
   - Clique sur **Déployer**.
5. Google demande une autorisation. Clique sur **Autoriser l'accès** et choisis ton compte. Un écran « Google n'a pas validé cette application » s'affiche. C'est normal, car c'est ton propre script. Clique sur **Paramètres avancés**, puis sur **Accéder à Mission Maison (non sécurisé)**, puis sur **Autoriser**.
6. Copie l'**URL de l'application Web**. Elle finit par `/exec`. Garde-la de côté.

> Si tu modifies le script plus tard, passe par **Déployer > Gérer les déploiements > Modifier (crayon) > Version : Nouvelle version**. L'adresse reste la même.

## Étape 2 : l'application sur GitHub (10 min)

1. Crée un compte gratuit sur [github.com](https://github.com) si tu n'en as pas.
2. En haut à droite, clique sur **+ > New repository**.
   - Nom : `mission-maison`.
   - Choisis **Public**. GitHub Pages est gratuit uniquement pour les dépôts publics. Seul le code est public. Les données de ta famille restent dans ton Google Sheet.
   - Clique sur **Create repository**.
3. Clique sur le lien **uploading an existing file**. Glisse les fichiers suivants :
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
   Le dossier `apps-script` et ce guide sont facultatifs. Clique sur **Commit changes**.
4. Va dans **Settings > Pages**. Dans « Branch », choisis `main` et `/ (root)`, puis clique sur **Save**.
5. Attends 1 à 2 minutes. L'adresse s'affiche en haut de la page, sous la forme `https://ton-pseudo.github.io/mission-maison/`.

## Étape 3 : la tablette

1. Ouvre l'adresse GitHub Pages dans le navigateur de la tablette (Safari ou Chrome).
2. Colle l'adresse `/exec` du script, puis clique sur **Connecter**.
3. Saisis les prénoms et un code parent à 4 chiffres. L'application crée des tâches d'exemple.
4. Installe l'application sur l'écran d'accueil :
   - **iPad (Safari)** : bouton Partager, puis **Sur l'écran d'accueil**.
   - **Android (Chrome)** : menu ⋮, puis **Ajouter à l'écran d'accueil** ou **Installer l'application**.

## Étape 4 : ton téléphone

1. Sur la tablette : cadenas, code parent, onglet **Réglages**, puis **Copier le lien**.
2. Envoie-toi ce lien (SMS, mail, note) et ouvre-le sur ton téléphone. Clique sur **Connecter**.
3. Installe-le aussi sur l'écran d'accueil. Le cadenas et ton code donnent accès à l'espace parent.

Tu peux aussi consulter l'onglet **Journal** du Google Sheet. Chaque tâche cochée y apparaît avec son statut. Évite de modifier l'onglet **Config** à la main.

---

## Fonctionnement

**Pour les enfants**
- L'accueil montre les deux cartes personnages, avec le rang et les points du mois sur deux lignes.
- Chaque enfant touche sa carte et arrive sur **son espace** :
  - en haut, une phrase d'action (« Encore 2 missions pour finir ton matin ! », ou les points qui manquent pour le prochain palier) ;
  - à gauche, son avatar en grand, son rang et la prochaine récompense de son univers (points cumulés) ;
  - à droite, uniquement le mois : points, barre des 4 paliers avec les cadeaux, tuiles Grade, Trophées, Série (flamme) et Pouvoir (bouton « Essayer »), objectif famille ;
  - deux grands boutons : **Cocher ce que j'ai fait** (il indique le moment en cours, par exemple « Cocher mon matin · 2/5 ») et **Mon univers** (décor, grade, série, trophées).
- L'écran de cochage est organisé par moments : matin, après l'école, soir, **Défi** et **Initiatives**. Une mini barre des paliers se remplit dans l'en-tête. Quand un moment est terminé, l'enfant revient seul à son espace, avec une animation des points.
- Les tâches sont rangées par pièce. Chaque tâche cochée rapporte des points : des proies pour le Clan, des engrenages pour le Labo d'inventions.
- Un moment complet donne un bonus. Sept jours parfaits d'affilée donnent un bonus de série.
- Le défi de la semaine rapporte plus de points.
- **Initiatives** : un bouton dédié regroupe les coups de main spontanés (plier le linge des autres, débarrasser, passer le balai…).
  - Chaque initiative a un maximum par jour, réglable.
  - L'enfant peut aussi écrire une « autre initiative ». Tu la valides ou tu la refuses.
- **15 rangs par univers**, prévus pour environ un an (sur une base d'une dizaine de tâches par jour, soit environ 400 points par mois) :
  - Clan : de Chaton à Gardienne des étoiles.
  - Labo d'inventions : de Bricoleur à Légende de l'invention.
- Chaque rang débloque deux choses :
  - un accessoire d'avatar, que l'enfant peut porter ou ranger ;
  - un élément du décor : tanières, Grand Rocher, ruisseau, compagnons de clan, aurore… ou fioles, bobine Tesla, télescope, fusée, portail galactique…
- **Machines** : 8 machines à construire pièce par pièce. Chacune coûte plus cher que la précédente. Ensuite viennent des versions dorées.
- **Chemin des récompenses** : 72 récompenses par univers (rangs, accessoires, décors, pouvoirs, animations, cadres), puis des distinctions sans fin tous les 400 points (environ une par mois). Le rythme est rapide au début (18 récompenses le premier mois), puis une nouveauté tous les 10 à 12 jours environ à partir du 4e mois.
- **Cérémonie** : chaque déblocage lance un écran de célébration animé sur la tablette.
- **Pouvoirs animés**, que l'enfant équipe dans « Ma collection » (bouton sous son avatar ou « Prochaine récompense ») :
  - un effet quand il coche une mission (feuilles, griffures, lucioles… ou étincelles, laser, éclair…) ;
  - un effet quand il termine un moment (rugissement, tornade, esprit du clan… ou turbo, robot, fusée, portail…) ;
  - une animation de l'avatar et un cadre.
  - Essayer un pouvoir (bouton « Essayer », toucher son avatar, ou l'équiper dans la collection) le déclenche sur **tout l'écran**.
  - Dans la collection et l'éditeur d'avatar, le personnage reste visible pendant le défilement, et l'écran ne remonte plus après un changement.
- **Barre « Prochaine récompense »** sous le prénom : elle montre toujours le prochain objectif proche.
- **15 trophées**, de faciles à très longs (série de 100 jours, mille missions…).
- **4 paliers par mois** : Bronze (4), Argent (3), Or (2), Platine (1). Toi seul fixes les seuils et les cadeaux. Tu peux les garder secrets (« Surprise ! »).
- Une barre **Objectif famille** additionne les points du mois de tous les enfants. Elle repart à zéro le 1er de chaque mois. Tu fixes le nom, la récompense et le seuil mensuel.
- **Compagnons** (onglet Famille, section Compagnons) :
  - un enfant gagne un compagnon quand il atteint le palier choisi du mois (Or par défaut) et, si tu le demandes, l'objectif famille du mois ;
  - il le choisit dans « Ma collection » parmi 4 (Clan : chaton apprenti, corbeau messager, hérisson, écureuil roux ; Labo : perroquet, souris à lunettes, chat de labo, chouette savante) et peut en changer ;
  - le compagnon apparaît à côté de son avatar, partout dans l'application ;
  - à partir du 15 du mois, si le palier de départ n'est pas atteint, son espace l'avertit ;
  - si un mois terminé n'atteint pas le palier de départ (Bronze par défaut, réglable, ou « Jamais »), le compagnon part pour de bon. Il faut le regagner avec la même règle.

- **Personnalisation libre** (dans « Couleurs et accessoires ») : en plus des couleurs, le chat peut changer d'oreilles, de longueur de poil, de marque blanche, de couleur de rayures, d'yeux vairons, de nez et d'expression ; l'inventeur, de coiffure, de couleur d'yeux, de taches de rousseur, de lunettes de vue, de couleur de tenue, de motif de t-shirt, d'expression et de pansement. Chaque option a une position par défaut.

**Pour toi (espace parent, protégé par un code)**
- **Aujourd'hui** : valider, refuser ou cocher une tâche à la place d'un enfant. Donner un bonus ponctuel.
  - Une tâche refusée apparaît en pointillé rouge « À refaire » chez l'enfant et ne compte plus.
  - **Malus** : retire des points du mois (paliers et cadeau), avec une raison obligatoire que l'enfant voit pendant 3 jours. Le grade, la collection et l'objectif famille ne bougent pas.
  - **Vacances ou maladie** : une pause par enfant, sur une période ou en un clic pour aujourd'hui. Les missions deviennent facultatives, la série n'est pas cassée, et les jours de pause sont exclus des taux de suivi.
- **Suivi** : tableau de bord sur 7 jours, 30 jours ou le mois. Points, taux de missions faites, jours parfaits, série, missions à valider et non réalisées, graphique jour par jour, taux par moment et par pièce, missions qui coincent. Les jours avant la date de début du jeu (réglable en haut de l'onglet) sont ignorés.
- **Historique** : les points jour par jour, les paliers atteints, la meilleure série.
- **Tâches** : ajouter, modifier, mettre en pause ou supprimer des tâches. Régler les jours. Gérer les pièces et la liste des initiatives (points, maximum par jour, enfants concernés).
  - Par défaut, les initiatives ne s'ouvrent que si toutes les missions de la veille sont faites (les jours de pause ne bloquent pas). Une case à cocher dans le bloc Initiatives désactive cette règle.
- **Récompenses** : seuils et cadeaux par mois. Le bouton « Proposer des seuils » les calcule à partir du maximum possible du mois.
- **Famille** : objectif commun et valeur des bonus automatiques.
- **Réglages** : prénoms, univers, code, sons, lien pour ton téléphone, sauvegarde et restauration.

**Sécurité**
- L'espace enfant revient à l'accueil après 3 minutes sans activité. L'espace parent se ferme après 5 minutes.
- L'adresse du script n'est inscrite nulle part dans le code publié. Quiconque connaît cette adresse peut toutefois lire et modifier les données. Ne la partage pas.
- Le code parent est une barrière pour des enfants, pas une protection forte.

**Hors connexion**
- Les coches sont gardées sur la tablette et envoyées dès que le réseau revient. La mention « en attente d'envoi » s'affiche en bas de l'accueil.

## Problèmes fréquents

| Symptôme | Solution |
|---|---|
| « Connexion impossible » | Vérifie que l'adresse finit par `/exec` et que l'accès est réglé sur **Tout le monde**. |
| Le téléphone ne voit pas les nouvelles coches | La synchronisation a lieu toutes les 20 secondes et à chaque ouverture. Tu peux forcer avec **Réglages > Synchroniser maintenant**. |
| Je veux recommencer sur un appareil | **Réglages > Déconnecter cet appareil**. Le Google Sheet n'est pas touché. |
