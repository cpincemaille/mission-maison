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
  - il le choisit dans « Ma collection » parmi 4 (Clan : chaton apprenti, corbeau messager, loutre de rivière, écureuil roux ; Labo : perroquet, souris à lunettes, chat de labo, chouette savante) et peut en changer ;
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
- **Tâches** : les deux enfants sont sur la même page, en deux colonnes, rangées par moment.
  - Chaque ligne montre la pièce, l'intitulé, les jours dus (en bleu) et les points.
  - Petits boutons : ▲▼ pour changer l'ordre dans le moment, ✎ pour modifier, 🗑 pour supprimer (deux appuis), + pour ajouter dans un moment.
  - Dans la fiche d'une tâche, des raccourcis règlent les jours : Semaine, Week-end ou Tous.
  - Gérer aussi les pièces et la liste des initiatives (points, maximum par jour, enfants concernés).
- **Moments de la journée** (en haut de l'onglet Tâches) : un réglage pour la semaine (lun → ven) et un pour le week-end (sam → dim).
  - Pour chacun des 3 moments : le nom, l'heure de fin (sauf le dernier, qui dure jusqu'au coucher), et une case pour l'activer ou non.
  - Par défaut : Matin (11 h), Après l'école (17 h), Soir en semaine ; Matin (12 h), Après-midi (18 h), Soir le week-end.
  - Les tâches d'un moment désactivé ne sont pas demandées ces jours-là. L'enfant ne voit que les moments actifs.
  - « Revenir aux moments par défaut » remet ces réglages.
  - Le filtre « Tous les jours / Semaine / Week-end » montre les tâches dues ces jours-là. En vue Semaine ou Week-end, « + » crée une tâche réglée sur ces jours.
- **Dispenser une tâche** (onglet Aujourd'hui) : le bouton ⊘ sur une tâche non faite indique qu'elle ne compte pas ce jour-là. Elle sort du calcul de la journée complète et de la série. L'enfant la voit grisée « Pas aujourd'hui, pas grave ! ». On peut avancer de 30 jours avec les flèches de date pour dispenser à l'avance. Un nouvel appui annule la dispense.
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

## Version et synchronisation des réglages
- Le numéro de version de l'application s'affiche dans Espace parent > Réglages > À propos. Il doit être le même sur tous les appareils.
- Quand un appareil enregistre un réglage, il n'envoie que ce qu'il a changé : une tâche, une récompense, l'avatar d'un enfant, etc. Juste avant l'envoi, il relit les réglages du Google Sheet et y applique ses changements. Deux appareils qui modifient des choses différentes ne s'écrasent donc plus. Si les deux modifient exactement la même chose, le dernier enregistrement gagne.
- Aucun changement n'est nécessaire dans Apps Script.

## Compagnon vivant
- Le compagnon respire doucement en permanence.
- Il saute de joie, avec des cœurs, quand l'enfant coche une mission. Il fait un double saut quand un moment ou le défi est terminé, et quand l'enfant le choisit.
- À partir du 15 du mois, si le palier de départ n'est pas atteint, il se balance d'un air inquiet avec une goutte de sueur.
- Les animations sont coupées si l'appareil demande moins d'animations (réglage d'accessibilité).


## Bilan de fin de mois
- À partir du 1er du mois, chaque enfant voit le bilan du mois écoulé dès qu'il ouvre son espace. Il y a un bilan par enfant.
- Le bilan reste affiché à chaque ouverture tant que l'enfant n'a pas touché « [Mois suivant], c'est parti ! ». Le bouton « Accueil » permet de sortir sans le valider.
- Contenu : points et palier du mois (avec l'écart par rapport au mois d'avant), cadeau gagné, journées parfaites, meilleure série du mois et record, défis relevés, objectif famille, missions cochées, initiatives, et ce qu'est devenu le compagnon.
- Le choix est enregistré dans le Google Sheet : un bilan validé sur la tablette ne réapparaît pas sur un autre appareil.
- Aucun bilan pour un mois antérieur à la date de début du jeu. Le premier bilan sera celui de décembre 2026, le 1er janvier 2027.

## Personnages en entier (version 2026.12.09.2)
- Dans l'espace de l'enfant, le personnage s'affiche en entier : Constance assise en chat guerrier, Gauthier debout avec sa ceinture à outils. La tête reste celle de l'avatar, avec toutes ses personnalisations ; le corps suit les couleurs choisies (pelage, motif, peau, tenue). Les colliers débloqués se portent sur le poitrail.
- Animations : il salue à l'arrivée dans l'espace, il respire et cligne des yeux au repos, il saute de joie quand on le touche (avec le pouvoir) et au retour après un moment terminé, il prend un air inquiet (visage, goutte de sueur) quand le mois est mal parti, à partir du 15.
- Le compagnon s'affiche en grand à côté, avec ses propres mouvements (clignement, tête, queue, ailes, oreille).
- Le hérisson est remplacé par la loutre de rivière. Un enfant qui avait choisi le hérisson reçoit automatiquement la loutre.
- Ailleurs (accueil, en-têtes, collection), l'avatar reste en buste.


## Version 2026.12.13.1
- Compagnons inquiets : paupières tombantes, sourcils relevés, bouche en vague et goutte de sueur (les 8 compagnons).
- Chat, « Oreilles aux aguets » : ce sont les oreilles qui pivotent, le personnage ne se balance plus.
- Chat, « Poils hérissés » : une collerette de poils se dresse autour de la tête, les oreilles se couchent.
- Chat, « Bond de guerrière » : ramassé, frétillement, saut avec rotation, réception avec poussière.
- « Tornade de feuilles » : un vrai entonnoir de vent traverse l'écran en aspirant les feuilles.

## Version 2026.12.19.1
- Initiatives : une initiative cochée par l'enfant est marquée « ⏳ en attente » (cadre en pointillés). Elle ne rapporte aucun point tant que le parent ne l'a pas validée.
- Après validation par le parent : marquage définitif « ✓ validée » (carte verte) et points comptés.
- Une initiative en attente compte quand même dans le maximum par jour.

## Version 2026.12.20.1
- Évolution des compagnons : 16 étapes, une tous les 60 points gagnés depuis son arrivée (hors malus, initiatives validées seulement), soit environ 2 par semaine.
- Chaque étape apporte une nouveauté : taille (étapes 1, 7, 11, 16), talent animé (2, 5, 10, 13), accessoire (3, 6, 9, 12, 15), aura (4, 8, 11, 14, 16).
- Cérémonie « Ton compagnon évolue » à chaque nouvelle étape, avec « Voir son talent ».
- Page collection : étape en cours, barre de progression et prochaine nouveauté.
- Changer de compagnon, ou le perdre puis le regagner, le fait repartir de l'étape 1.

## Version 2026.12.20.2
- Tâches : deux onglets, « Période scolaire » et « Période vacances ». Chaque période a ses propres tâches par enfant, rangées comme avant.
- Dates des vacances communes aux deux enfants (onglet Période vacances). Sur ces dates, l'app propose les tâches vacances à la place des tâches scolaires, défis compris.
- Moments des jours de vacances : uniques, les mêmes tous les jours (nom, heure de fin, actif ou non).
- Pauses : « Malade » et « Absent ». Les anciennes pauses « Vacances » et « Pause » sont affichées comme « Absent ».
- Les tâches existantes restent en période scolaire.

## Version 2026.12.20.3
- Casquette à hélice de l'inventeur : l'hélice tourne sur place au-dessus de la casquette, et n'est plus coupée en haut.
- Souris à lunettes (compagnon) : tête redessinée de face, nez et bouche centrés.

## Version 2026.12.20.4
- Écureuil roux (compagnon) : tête redessinée de face, nez, bouche et dents centrés, contour clair des yeux, joues en touffes, plumets d'oreilles.

## Version 2026.12.20.5
- Malus rapide « Insolence ou mal parler » : un bouton par enfant dans la carte « Donner un malus ». Deux touches pour confirmer.
- Nombre de points fixe, réglable (3 par défaut, de 1 à 20). Il pèse sur les points du mois, comme les autres malus. L'enfant voit la raison pendant 3 jours.

## Version 2.0
Nouvelle numérotation : 2.0, puis 2.1, 2.2… Le numéro s'affiche en bas de chaque écran de l'espace parent.
- Nouvelle interface parent pensée pour le téléphone : barre en bas (Aujourd'hui, +, Suivi, Gérer).
- Aujourd'hui : bloc « À valider » (initiatives en attente, ✓ / ✕), une carte repliable par enfant, badge rouge du nombre en attente.
- Bouton + : actions rapides depuis tous les écrans (insolence, bonus, malus avec raisons toutes prêtes, malade, absent).
- Suivi : Semaine, Mois (paliers) et Journal. Statistiques détaillées et historique complet restent accessibles.
- Gérer : Tâches, Récompenses, Famille, Réglages, Historique, Statistiques.
- Réglages > Interface parent : « Nouvelle » ou « Classique », par appareil. Les données sont les mêmes dans les deux.

## Version 2.1
Chat :
- « Fleur de bruyère » remplacée par « Tresse de bruyère » (tresse à perles et brin de bruyère, bien visible).
- Cicatrice d'oreille : vraie encoche avec points de suture. Cicatrice d'honneur : trois griffures sur l'œil.
- Voile de brume : nappes de brume qui glissent autour des épaules.
- « Aura de lune » remplacée par « Rayon de lune » : un rayon qui descend du ciel, avec un croissant et des poussières de lumière.
- Coup de griffe : trois entailles lumineuses, étincelles, la mission tremble.
- Rugissement : le chat ouvre grand la gueule (crocs visibles), oreilles couchées, l'écran tremble fort.
Inventeur :
- Les 6 coiffures redessinées. Yeux plus grands et plus colorés. Taches de rousseur bien visibles. Pansement bleu à pois.
- « Lunettes de vue » remplacées par « Vêtement » : t-shirt, pull, chemise, sweat à capuche, salopette (portrait et personnage entier, manches longues comprises). Le motif s'affiche aussi sur le personnage entier.
- Crayon d'architecte glissé derrière l'oreille. Tache de cambouis en traces de doigts. Clé plate dans une poche de poitrine.
- Drone compagnon : vol stationnaire à côté du personnage, monte et descend.
- Réacteur dorsal : deux réservoirs avec flammes et fumée, sangles sur la poitrine, visible aussi sur le personnage entier.

## Version 3.1

Sons et compagnon.
- Sons beaucoup plus riches, créés par le navigateur (aucun fichier audio) : 4 miaulements différents, ronron, eau, hibou, fougères, pas de souris, oiseaux, grillons ; électricité, chimie, robots, outils au labo.
- Ambiance de fond douce, selon l'univers et le moment de la journée. Interrupteur à part dans Réglages > Univers vivants. Elle démarre au premier toucher de l'écran.
- Le compagnon a ses propres actions (3 par compagnon), à son rythme. Il soutient le personnage pendant ses actions et réagit quand on le touche.
- Dans le décor, le compagnon est affiché plus grand.

## Version 3.0

Univers vivants.
- Le décor suit l'heure réelle : matin, journée, soir, nuit (ciel, lumière, fenêtre du labo, lucioles, hibou).
- Le personnage agit seul de temps en temps : chasse, pêche, chimie, télescope, fusée, etc.
- Certaines actions se débloquent avec les rangs (ex. pêche au rang 5, fusée au rang 11).
- Le compagnon participe aux actions.
- Les éléments du décor réagissent au toucher (lune, tanières, ruisseau, horloge, robot, fiole...).
- 12 trouvailles cachées (6 par univers). La liste et les solutions sont dans Réglages > Univers vivants.
- Sons doux du décor, coupés par défaut. Activation dans Réglages > Univers vivants.
- Sons et trouvailles sont enregistrés sur l'appareil (pas dans le Google Sheet).
- Pouvoirs de mission, de victoire et animations d'attente refaits.

## Version 2.9

- Nouveau rayon laser (pouvoir de l'inventeur quand il coche une mission) : un émetteur apparaît et se charge, le rayon part avec un point d'impact qui crépite, balaie la mission en laissant une grille holographique, puis trace une coche verte dans le rond de la mission avec un éclair vert et des étincelles. Environ 1,6 s.

## Version 2.8

- Dans le décor de l'univers, le personnage principal est maintenant le vrai personnage en entier, identique à l'avatar : pelage ou vêtements, accessoires gagnés, humeur, compagnon et animations. Halo de lumière doux (lune pour le chat, lampe pour l'inventeur). Placé au-dessus du bandeau du titre.

## Version 2.7

- Transition vers l'univers ralentie : environ 2,5 s au lieu de 1,5 s. Un toucher la passe toujours.

## Version 2.6

- Transition immersive quand l'enfant touche son personnage sur l'accueil. Clan : la nuit s'ouvre depuis le personnage, la lune se lève, des feuilles tourbillonnent, puis le camp apparaît dans un cercle de lumière. Labo : grille de plan, diaphragme d'engrenages qui tournent, étincelles, puis ouverture sur le labo. Durée environ 1,5 s, un toucher la passe. Désactivée si l'appareil demande moins d'animations.

## Version 2.5

- Personnages entiers : lumière de contour (bleu lune pour le chat, chaude pour l'inventeur), ombres de contact, plis et coutures des vêtements, lacets et semelles.
- Vrai visage de joie pour les deux personnages, avec étoiles qui éclatent.
- Animations : oreilles du chat qui frémissent au repos, inventeur qui regarde autour de lui, goutte de sueur qui glisse quand il est inquiet.
- Portraits : second reflet dans les yeux, clignement, oreilles du chat qui bougent, reflet qui passe sur les lunettes de l'inventeur.
- Compagnons : iris plus travaillés, rebond plus souple, yeux humides quand ils sont inquiets.

## Version 2.4

- Queue du chat entier redessinée : une seule courbe continue qui s'affine, puis un bout en plumeau touffu avec mèches de poils. Elle reste attachée pendant toutes les animations. Rayures pour le pelage tigré, bout blanc pour le bicolore.

## Version 2.3

- Décor du camp redessiné (5 passes par élément) : ciel étoilé qui scintille, lune avec cratères, forêts en étages et brume, tanières en dôme de feuilles avec des yeux qui brillent, tas de proies (souris, oiseau, poisson), barrière de ronces avec mûres, ruisseau qui coule, pouponnière avec deux chatons, tanière de la guérisseuse avec herbes séchées et champignons lumineux, lucioles qui volent, chats du clan plus détaillés, Grand Rocher, tanière de la cheffe avec rideau de lichen, aurore animée, constellation en forme de chat.
- Décor du labo redessiné (5 passes par élément) : mur plan bleu avec tuyau de cuivre, fenêtre sur la ville la nuit, panneau à outils (marteau, clé, scie, niveau, mètre), lampe articulée avec faisceau, étagère de fioles qui bouillonnent, horloge à engrenages qui tournent avec balancier, tapis roulant animé, bras robotique, bobine Tesla avec arcs électriques, télescope en laiton, robot assistant qui cligne des yeux, tableau de formules, fusée avec réacteur, vitrine des trophées, hologramme du globe, portail galactique qui tourne. L'inventeur du labo reprend ses couleurs et salue.

## Version 2.2
Inventeur, 10 accessoires redessinés :
- Nœud papillon rouge à pois, avec plis et nœud central.
- Boussole de poche : en plus du motif du vêtement (qui reste visible), suspendue à une chaîne sur la gauche, aiguille qui oscille.
- Badge d'ingénieur : carte avec photo, nom, code-barres et étoile, pincée sur la poitrine.
- Lentilles bioniques : verres turquoise lumineux, viseur qui tourne et ligne de scan.
- Loupe de précision : monture dorée moletée, l'œil apparaît grossi dans la loupe, chaînette.
- Cape d'inventeur : grand col montant, doublure dorée, agrafes en engrenage. Visible aussi derrière le personnage entier.
- Casque à antenne : arceau métallique, écouteurs à grille, antenne à ressort qui oscille avec boule clignotante.
- Casquette à hélice : quartiers de couleurs, bandeau, bouton et hélice.
- Ampoule de génie : verre lumineux, filament, culot vissé, rayons qui pulsent.
- Couronne d'engrenages : trois engrenages dorés qui tournent, bandeau riveté, pierres.
