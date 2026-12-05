# Nouveautés

## 1.6.3
- **Glisser un fichier du bureau vers Nemo ou une clé USB le copie enfin.** Jusqu'ici, Nemo prenait le fichier glissé depuis Archiviste pour un lien web : au lieu de le copier, il fabriquait un lanceur (`.desktop`) — et sur une clé USB, dont le format refuse le nom de ce lanceur, rien n'apparaissait du tout. Archiviste ne présente plus que la liste des fichiers : Nemo fait comme pour un glisser entre deux de ses fenêtres (copie vers une clé ou un autre disque, déplacement sur le même disque).
- **Plusieurs fichiers glissés d'un coup vers une autre appli arrivent tous**, et non plus un seul (ou aucun) : le moteur d'affichage collait leurs adresses en une seule, illisible.
- Rien ne change pour les glisser à l'intérieur d'Archiviste (bureau, fenêtre principale, de l'un vers l'autre).

## 1.6.2
- **La colonne des raccourcis au bord de l'écran ne disparaît plus d'un coup.** Avant, le moindre mouvement de souris qui ne tombait pas pile sur la colonne la faisait partir en 0,15 s — y compris juste après son apparition, puisque la souris est alors contre le bord, à côté de la colonne. Maintenant elle reste tant que la souris est dans sa bande : contre le bord, sur la colonne ou un peu à côté, en montant ou en descendant. Elle s'efface quand tu t'éloignes franchement (après une demi-seconde, le temps de revenir si c'était un écart), quand tu cliques dans ton appli, ou quand tu choisis un raccourci.
- **Elle apparaît un peu moins vite** (0,4 s contre le bord au lieu de 0,25 s) : passer par le bord de l'écran ne la fait plus surgir par accident.
- **Les clics à côté de la colonne vont à ton appli.** La fenêtre du dock est large et transparente (pour ses menus) : jusqu'ici, elle avalait les clics sur cette partie invisible. Seule la colonne les prend désormais.
- **Barre de défilement contre le bord** : un clic dessus fait partir la colonne, et elle ne revient pas tant que la souris reste contre le bord ; écarte-la puis reviens pour la rappeler.
- Un clic droit sur un raccourci du dock ouvre son menu sans que la colonne file pendant qu'on s'en sert ; un clic dans l'appli referme les deux.

## 1.6.1
- **Les raccourcis par-dessus les applis** : une appli en plein écran (Claude, Firefox…) ? Pousse la souris contre le bord droit de l'écran (celui du volet) : la colonne des raccourcis apparaît par-dessus, sans rien réduire. Un clic ramène l'appli choisie devant (ou propose de choisir sa fenêtre s'il y en a plusieurs), et la colonne s'efface dès que la souris s'en éloigne. Elle ne prend pas le clavier, ne gêne pas les barres de défilement (il faut laisser la souris un instant contre le bord, sans bouton enfoncé) ni le bouton « fermer » dans le coin. Réglages → Bureau → « Raccourcis par-dessus les applis » pour la désactiver.
- **Super + Espace** montre aussi les raccourcis, en ligne sous la saisie : un clic ramène l'appli devant et referme la petite fenêtre.

## 1.6.0
- **Archives** : double-clic sur un zip, un rar, un 7z, un tar.gz… pour voir ce qu'il contient, puis « Extraire ici » ou « Extraire vers… » (aussi au clic droit, sur le bureau et dans la fenêtre principale). Comme dans Nemo, une archive qui ne contient qu'un dossier le dépose tel quel ; sinon ses fichiers sont rangés dans un dossier à son nom. Les noms de fichiers des zips faits sous Windows (« Été », « Facture n° ») sont bien lus, une archive protégée demande son mot de passe, et rien ne peut s'écrire en dehors du dossier choisi. Les .rar et .7z passent par 7-Zip (`sudo apt install 7zip` s'il manque).
- **« Compresser… »** un ou plusieurs éléments en .zip (s'ouvre partout) ou en .tar.gz.
- **Tâches en arrière-plan** : une extraction, une compression ou une grosse copie (un zip de 4 Go, un dossier vers une clé USB) se suit en bas à droite — progression, vitesse, temps restant, bouton Annuler. Archiviste vérifie d'abord qu'il y a la place ; annulée, une opération ne laisse rien à moitié fait. Copier sur une clé en FAT32 un fichier de plus de 4 Go est expliqué au lieu d'échouer sans raison.
- **Clés USB et disques branchés** : on peut maintenant les parcourir, y copier, y extraire, depuis la fenêtre principale (menu des dossiers en haut à gauche).
- **« Ouvrir avec… »** dans la fenêtre principale, et « Toujours ouvrir ce type avec… » pour changer l'application par défaut d'un type de fichier.
- **Propriétés** (clic droit, ou <kbd>Alt</kbd>+<kbd>Entrée</kbd>) : taille d'un dossier et nombre de fichiers, dates, propriétaire, droits, et la case « Autoriser l'exécution du fichier comme un programme ».
- **« Ouvrir un terminal ici »** (clic droit dans un dossier ou sur le bureau, bouton de la barre d'outils, <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd>).
- **Navigation comme dans Nemo** : boutons précédent / suivant (et ceux de la souris), <kbd>Alt</kbd>+<kbd>←</kbd> <kbd>→</kbd> <kbd>↑</kbd>, <kbd>Ctrl</kbd>+<kbd>L</kbd> pour taper un chemin (`~/Documents`, ou celui d'un fichier), <kbd>F5</kbd>, <kbd>Ctrl</kbd>+<kbd>H</kbd> (fichiers cachés), <kbd>Ctrl</kbd>+<kbd>Maj</kbd>+<kbd>N</kbd> (nouveau dossier), <kbd>Ctrl</kbd>+<kbd>F</kbd> (rechercher). Remonter au dossier parent garde choisi le dossier d'où l'on vient.
- **Archiviste comme gestionnaire de fichiers** (Réglages → Gestionnaire de fichiers) : les dossiers ouverts depuis les autres applis — « Afficher dans le dossier » de Firefox, menu de Mint, clé USB branchée — s'ouvrent dans Archiviste au lieu de Nemo. Un clic sur « Revenir à Nemo » rend le réglage d'avant.

## 1.5.0
- **Glisser un fichier dans un dossier le déplace, toujours** (<kbd>Ctrl</kbd> enfoncé : il est copié). Un défaut faisait qu'après avoir utilisé une fois la touche Ctrl, tous les glisser suivants copiaient au lieu de déplacer ; et dans la fenêtre principale, glisser un fichier sur un dossier ne faisait souvent rien. Cela marche maintenant partout : sur le bureau, dans la fenêtre principale, de l'un vers l'autre, et depuis Nemo.
- **Couper / copier / coller** : <kbd>Ctrl</kbd>+<kbd>X</kbd>, <kbd>Ctrl</kbd>+<kbd>C</kbd>, <kbd>Ctrl</kbd>+<kbd>V</kbd> sur le bureau et dans la fenêtre principale (aussi au clic droit : « Couper », « Copier », « Coller ici », « Coller dans ce dossier »). Ce qui est coupé s'affiche en clair jusqu'au collage ; ce qui est coupé d'un côté se colle de l'autre, et un fichier coupé ou copié dans Nemo se colle dans Archiviste.
- **Recherche instantanée** : Archiviste retient la liste de tes fichiers et la tient à jour en arrière-plan. La recherche répond tout de suite, sur tout le dossier, pendant que tu tapes, sans accents ni majuscules à respecter — et elle cherche aussi **dans le texte des documents** (PDF, Word, Excel, notes) quand tu coches « contenu ». Tout reste sur ton PC ; l'état de l'index et le bouton « Reconstruire » sont dans Réglages → Recherche instantanée.
- **Versions précédentes** : clic droit sur un fichier → « Versions précédentes… » (ou le bouton « Versions » de l'éditeur). Archiviste garde une copie d'un fichier chaque fois qu'il le modifie (éditeur, agents, import qui remplace) : tu peux les relire et en remettre une. Remettre une version ne fait rien perdre, l'état remplacé devient lui-même une version.
- **Le volet fait tout ce que fait la fenêtre principale** : régénérer une réponse, voir la réflexion du modèle, enregistrer un tableau en classeur Excel. Les deux affichent maintenant les discussions avec le même code : une correction faite d'un côté vaut de l'autre.
- **Le bureau réagit tout de suite** : un fichier qui arrive sur le bureau, dans les téléchargements ou dans la corbeille, une clé USB branchée, un raccourci épinglé depuis la fenêtre principale apparaissent en un quart de seconde, au lieu d'attendre le prochain contrôle. Archiviste ne guette plus le disque toutes les 2,5 secondes : il est prévenu.
- **Dock** : glisse un fichier sur le raccourci d'une appli pour l'ouvrir avec elle, sur un raccourci de dossier pour l'y ranger. Quand une appli a plusieurs fenêtres, le clic propose de choisir laquelle ramener. Le volet peut se mettre **à gauche** (clic droit sur le bureau, ou Réglages → Bureau), et avec deux écrans tu choisis celui qui porte le bureau Archiviste.
- **Revenir à la version précédente** : si une mise à jour se passe mal, Réglages → À propos → « Revenir à la version précédente… » réinstalle celle d'avant (tes données ne sont pas touchées). La version quittée n'est plus proposée d'office ; « Vérifier maintenant » permet d'y retourner.
- Corrections : un fichier texte en Latin-1 (vieux exports, CSV de banque) reste en Latin-1 quand tu l'enregistres, au lieu d'être converti sans le dire ; restaurer plusieurs éléments de la corbeille ne s'arrête plus au premier qui échoue ; l'affichage des icônes ne sert plus d'image en dehors des dossiers autorisés.

## 1.4.6
- **Le volet sert de dock** : un repère apparaît sur le raccourci quand l'appli est ouverte (trait long si elle est devant, petit rond si elle est réduite, et le nombre de fenêtres s'il y en a plusieurs). Un clic ramène sa fenêtre au lieu d'en lancer une autre ; si elle est déjà devant, il la réduit. Les applis ouvertes sans raccourci (ton navigateur, par exemple) s'ajoutent à la colonne tant qu'elles sont ouvertes : une fenêtre réduite ne « disparaît » plus. Clic droit : Réduire, Nouvelle fenêtre, Fermer, Épingler. « ouvre Firefox » ramène aussi Firefox s'il est déjà ouvert.
- **Liens symboliques** : mettre à la corbeille, renommer, déplacer ou copier un lien agit maintenant sur le lien, plus sur le dossier ou le fichier qu'il vise. Avant, « Suppr » sur un lien du bureau envoyait le vrai dossier à la corbeille.
- **Corbeille depuis le bureau** : une confirmation est demandée pour un dossier ou pour plusieurs éléments, comme dans la fenêtre principale.
- **Les erreurs de l'IA restent affichées** (volet, « Demander », fenêtre principale) : si Ollama est arrêté ou si le modèle manque, le message ne disparaît plus au bout d'une seconde. Un bouton **Réessayer** relance la même demande, et la pastille de statut passe au rouge tout de suite.
- **Volet à largeur réglable** : glisse son bord gauche pour l'élargir ou le rétrécir (double-clic : largeur d'origine). La largeur est mémorisée.
- **Les icônes du bureau ne passent plus sous le volet** : la grille s'arrête à son bord. S'il y en a trop, une flèche apparaît et la molette les fait défiler.
- **Nouvelle discussion après une longue pause** : quand tu te remets à écrire dans le volet après plus de 4 heures, il repart sur une discussion neuve, pour qu'un vieux sujet ne pollue pas la question suivante. « Reprendre la discussion précédente » la rouvre en un clic ; le délai se règle dans Réglages → Bureau (ou « jamais »).
- **Recherche incomplète signalée** : quand une recherche s'arrête avant d'avoir tout parcouru (dossier très volumineux), Archiviste le dit au lieu d'afficher « aucun résultat ». La recherche parcourt aussi les dossiers une seule fois au lieu de deux.
- **Plus de réglages perdus** : épingler un raccourci pendant qu'un autre réglage s'enregistre ne l'efface plus, et une seule réponse à la fois s'écrit dans une discussion (changer d'agent pendant une réponse n'efface plus l'affichage).
- Le volet suit la discussion quand tu poses une question par Super + Espace, et l'icône de l'onglet Prompts est revenue.
- Sous le capot : des tests pilotent désormais le volet et la fenêtre principale dans un vrai navigateur avant chaque publication.

## 1.4.5
- **Raccourcis en colonne à droite du volet** : la discussion prend maintenant toute la hauteur du volet. Les raccourcis s'empilent sur le bord droit et la colonne défile quand il y en a beaucoup (un fondu en haut ou en bas indique qu'il en reste).
- En bas de la colonne : « + » pour ajouter une appli, un dossier ou un fichier, et le crayon pour en retirer plusieurs. Clic droit sur un raccourci : « Monter » / « Descendre ».

## 1.4.4
- **Les dossiers avant les applis** : « ouvre téléchargements », « ouvre mes documents », « ouvre le dossier images » ouvrent le dossier, et non plus Transmission ou le Numériseur de documents. Même règle pour l'IA.
- **Glisser sur les raccourcis** : glisser une icône du bureau (un lanceur comme Claude, un dossier, un fichier) sur les raccourcis du volet l'épingle enfin ; glisser sur la discussion la joint au message.
- **Icônes des applis** : Archiviste cherche les icônes exactement comme Cinnamon (thème, héritages, liens), donc celles de Firefox, de Claude, etc. s'affichent.

## 1.4.3
- **Le Terminal est trouvé** : les applis marquées pour GNOME (dont le Terminal de Mint) sont maintenant reconnues, comme dans le menu de Cinnamon. Elles réapparaissent aussi dans « + Ajouter ».
- **Orthographe approchée** : « terminale », « grimio », « firefoks », « libre office », « ouvrr le terminal »… trouvent quand même la bonne appli, dans la discussion comme pour l'IA.

## 1.4.2
- **Mises à jour plus fiables** : Archiviste installe lui-même la nouvelle version (ton mot de passe est demandé par la fenêtre de Mint) au lieu de passer par l'installateur de paquets, qui pouvait échouer avec « erreur logicielle dans aptkit ». Si une autre installation est en cours, il attend qu'elle se termine ; en cas d'échec, il affiche la vraie raison et propose de réessayer.

## 1.4.1
- **Une seule saisie sur le bureau** : la barre du haut disparaît, tout passe par la discussion du volet. Pendant que tu tapes, elle propose tes applis, tes fichiers et tes dossiers ; taper n'importe où sur le bureau y écrit directement.
- **« ouvre Grimoire », « lance Firefox », « ouvre mes téléchargements »** : ouvert tout de suite, sans attendre l'IA.
- L'IA sait maintenant **ouvrir une application, un fichier ou un dossier** (nouveaux outils, aussi dans la fenêtre principale et pour les agents), et n'a plus le droit de prétendre avoir lancé quelque chose sans l'avoir fait.
- Les applis s'ouvrent sans terminal : si un ancien lanceur (script lancé dans un terminal) masque l'appli installée par son paquet, Archiviste lance l'appli du paquet.

## 1.4.0
- **Bureau Archiviste** (Réglages → Bureau → « Activer ») : il remplace les icônes du bureau de Nemo. Tes fichiers du dossier Bureau, avec double-clic, clic droit (ouvrir avec…, Grimoire, résumer, en discuter, renommer, corbeille), sélection au lasso, glisser-déposer, clés USB et corbeille.
- En haut, la barre **« Demande à l'Archiviste… »** : elle trouve aussi tes applis et tes fichiers pendant que tu tapes, et Entrée pose la question à l'IA. Taper n'importe où sur le bureau y écrit directement.
- À droite, un **volet** repliable : tes raccourcis, les fichiers en vrac à ranger, et une discussion qui reste ouverte (agents et validations compris).
- **Épingler aux raccourcis** : clic droit sur une appli, un dossier ou un fichier — sur le bureau, dans les résultats de recherche, dans Fichiers — ou bouton « + » qui liste toutes tes applis (favoris du menu en premier). Les raccourcis se réordonnent en les glissant.
- **Super + Espace** ouvre « Demander à l'Archiviste » par-dessus n'importe quelle fenêtre.
- Un clic pour revenir au bureau de Mint (Réglages → Bureau), ou `archiviste --sans-bureau` dans un terminal.

## 1.3.0
- **Mises à jour automatiques** : Archiviste vérifie les nouvelles versions sur GitHub (au démarrage puis toutes les 6 heures), télécharge le paquet, vérifie son empreinte et ouvre l'installateur de paquets de Mint. Une fois installée, il propose de redémarrer.
- Réglages → À propos : « Vérifier maintenant » et choix de la vérification automatique.

## 1.2.0
- **Lien avec Grimoire** : les documents Word et Excel s'ouvrent dans Grimoire d'un double-clic ; « Fichier ▾ » crée un document ou un classeur qui s'y ouvre.
- Les réponses de l'IA partent dans Grimoire en document mis en forme (titres, listes, tableaux) ou, si elles contiennent des tableaux, en classeur.
- Nouvel outil d'agent « Créer un document Word/Excel ».

## 1.1.0
- **Vraie fenêtre d'application** (GTK + WebKit), installée par un paquet .deb : plus de navigateur.
- « Ouvrir » lance l'application par défaut de Mint ; « Afficher dans Nemo » ; aperçu des PDF (première page).
- Zoom, plein écran, taille de fenêtre mémorisée.

## 1.0.0
- Première version : fichiers, tri intelligent, discussion, agents avec validation, prompts, corbeille.
