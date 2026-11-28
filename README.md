# Déclic

Une photo toutes les heures, de 8h à 20h, partagée avec tes proches.
Chaque heure pile, un « déclic » s’ouvre : tu as 10 minutes pour envoyer ta photo à l’heure.
Les photos des autres restent floutées tant que tu n’as pas envoyé la tienne.
On gagne des points (à l’heure, combos, série de jours, tout le groupe ensemble…) et un classement départage le groupe.

C’est une vraie application web installable (PWA) avec son propre serveur :

- **Serveur Node.js** : base SQLite intégrée (`node:sqlite`), synchronisation en temps réel par WebSocket.
- **Règles d’accès côté serveur** : seuls les membres d’un groupe voient ses photos, chacun n’écrit que ses propres données, on ne peut ajouter ou retirer que soi-même d’un groupe.
- **Photos stockées sur disque** (`data/media`), mises en cache par le navigateur.
- **Rappels push** à chaque déclic (8h → 20h, dans le fuseau horaire de l’appareil).
- **Installable** sur l’écran d’accueil (Android, iPhone, ordinateur) et ouvrable hors ligne.
- **Comptes sans mot de passe** : chaque appareil reçoit un compte automatiquement. Un lien personnel (Profil › Réglages) permet d’utiliser le même compte sur un autre appareil.

## Version gratuite : GitHub Pages + Supabase

Le dossier `docs/` contient une version de Déclic qui n'a besoin d'aucun serveur :
l'interface est hébergée gratuitement par **GitHub Pages**, et les comptes, groupes et photos sont gardés par **Supabase** (offre gratuite).
Tout se configure depuis un navigateur, y compris sur iPad. Les rappels push ne sont pas disponibles dans cette version.

1. **Supabase** : crée un compte sur <https://supabase.com>, puis un projet (« New project »).
2. **Base de données** : dans *SQL Editor › New query*, colle tout le contenu de [`supabase/schema.sql`](supabase/schema.sql) et touche *Run*.
3. **Connexion sans mot de passe** : dans *Authentication › Sign In / Providers*, active *Allow anonymous sign-ins*.
4. **Réglages** : dans *Project Settings › API*, copie la *Project URL* et la clé *anon public*, et mets-les dans [`docs/config.js`](docs/config.js).
5. **GitHub Pages** : dans le dépôt GitHub, *Settings › Pages*, choisis *Deploy from a branch*, la branche de l'application et le dossier `/docs`, puis *Save*.
6. Après une minute, l'application est en ligne à l'adresse **https://zcabande-arch.github.io/D-clic-/**.

Pour inviter des proches : ouvre un groupe, touche *Inviter des proches* et envoie le lien. Ils l'ouvrent dans Safari (ou Chrome), l'ajoutent à l'écran d'accueil et rejoignent le groupe directement.

## Take Out : la liste de courses partagée

Le dossier `docs/courses/` contient une deuxième application, **Take Out** : la liste de courses partagée en direct
avec sa famille, sa coloc, sa moitié ou ses amis, et ce qu'il y a déjà dans la cuisine. Elle utilise le même projet Supabase
et le même hébergement que Déclic.

- **Accueil** : « C'est pour qui ? » (famille, coloc, couple, amis), puis le profil (prénom + emoji) et la création de la liste.
- **Listes partagées** : on envoie le lien d'invitation ou le code à 6 caractères, et les autres rejoignent la liste.
  On peut en avoir plusieurs (la famille, la coloc…).
- **Quatre onglets** dans la barre du bas, avec un bouton « + » au centre : *Courses*, *Cuisine*, *Bilan* et *Nous* (membres, listes, compte).
- **Bilan** : un cercle montre la part de chaque type de nourriture dans ce que vous achetez (en nombre d'articles cochés),
  avec un petit mot sur vos habitudes. Plus bas, côté budget : si on note les prix en cochant, le total, qui a payé quoi,
  et qui doit combien à qui pour partager à parts égales. On peut aussi ajouter une dépense à la main (ticket de caisse, marché…).
- **Liste de courses** et **cuisine** :
  Un article coché sur la liste est rangé dans la cuisine ; dans la cuisine, « Presque fini » le signale aux autres
  (il est proposé en haut de la liste de courses) et « Fini » le remet sur la liste.
- **Synchronisation en direct**, avec qui a ajouté ou acheté quoi, et **marche sans réseau** (au fond du magasin) :
  les changements partent au retour de la connexion.
- **Saisie rapide** : « 2 paquets de pâtes » ou « lait x3 » remplissent la quantité, le rayon est deviné (et retenu quand on le corrige),
  les articles déjà achetés sont proposés en suggestion. Tri par rayon (illustré) et priorité, filtre par magasin, « Annuler », envoi de la liste par message.
- **Sauvegarde du compte sans e-mail** : dans *Nous › Sauvegarder mon compte*, on crée un code de sauvegarde
  (`XXXX-XXXX-XXXX-XXXX`) et un lien personnel à s'envoyer. Sur un autre téléphone, on ouvre le lien ou on tape le code
  dans « J'ai déjà un compte ». Le compte et le code sont les mêmes que ceux de Déclic.

Les illustrations au trait de Take Out sont décrites dans `docs/courses/illus/LICENCE.txt`.

### Mise en route (une seule fois)

1. **Base** : dans Supabase › *SQL Editor › New query*, colle tout le contenu de [`supabase/courses.sql`](supabase/courses.sql) et touche *Run*.
   (Après une mise à jour de l'application, relance-le : il ne fait qu'ajouter ce qui manque.)
2. Une fois GitHub Pages actif (voir plus haut), l'application est en ligne à l'adresse **https://zcabande-arch.github.io/D-clic-/courses/**.
   Ouvre-la dans Safari (ou Chrome) et ajoute-la à l'écran d'accueil.

Pour l'essayer sans toucher à la base : **…/courses/?demo** (données gardées dans le navigateur, un membre fictif, code de sauvegarde `DEMO-2345-6789-ABCD`).

## Popote : les repas de la semaine au budget

Le dossier `docs/popote/` contient une troisième application, **Popote** : on fixe un budget, la période,
le nombre de personnes et ses goûts, et l'app compose les repas (midi et/ou soir) qui tiennent dans le budget, avec la liste de courses.

- **Semaine** : réglages (budget, période sur le calendrier, personnes, régime, temps en cuisine, équipement, ce qu'on n'aime pas, magasin),
  puis « Composer ma semaine » (bouton « + »). On peut garder un plat, en tirer un autre ou le choisir soi-même.
- **Recettes** : toutes les recettes avec leur coût par portion.
- **Courses** : la liste par rayon, arrondie aux conditionnements, à cocher dans le magasin ; comparaison du total entre enseignes ; envoi de la liste par message.
- **Aliments** : les prix et conditionnements, modifiables pour coller à son magasin.
- **À plusieurs** (bouton 👥 en haut) : chacun a son profil (prénom + emoji), on crée « notre Popote » et on invite les autres
  par lien ou par code à 6 caractères. Tout le monde voit et modifie le même semainier en direct : réglages, repas, cases cochées, prix.
  Les foyers sont ceux de Take Out (même code, mêmes personnes, la liste de courses Take Out va avec). Le code de sauvegarde du compte est commun aux trois applications.
- **Ajouter une recette** (onglet Recettes) : on prend en photo une recette imprimée (livre, fiche, capture d'écran, jusqu'à 4 photos)
  ou on colle son texte. Le texte est lu **sur le téléphone, gratuitement** (Tesseract, sans compte ni clé), puis Popote repère le nom,
  le nombre de personnes, le temps, les ingrédients (reliés aux aliments connus, ou ajoutés avec un prix estimé) et les étapes.
  On vérifie, on corrige si besoin, et elle rejoint les recettes du foyer. Le texte manuscrit se lit mal : sur iPhone, copier le texte
  de la photo (appui long dans Photos) puis « Coller le texte » donne souvent un meilleur résultat.

Seul (sans foyer), tout reste sur le téléphone et l'app marche sans réseau. À plusieurs, les changements faits sans réseau partent au retour de la connexion.
Elle est en ligne à l'adresse **https://zcabande-arch.github.io/D-clic-/popote/** : ouvre-la dans Safari (ou Chrome) et ajoute-la à l'écran d'accueil.

### Mise en route du partage (une seule fois)

Take Out doit être installé (`supabase/courses.sql`). Puis dans Supabase › *SQL Editor › New query*, colle tout le contenu de
[`supabase/popote.sql`](supabase/popote.sql) et touche *Run*. C'est tout : le partage tient dans l'offre gratuite de Supabase,
et la lecture des recettes ne coûte rien.

## Phase Gym : la muscu qui suit le cycle

Le dossier `docs/phase/` contient une quatrième application, **Phase Gym** : des séances de salle construites chaque jour
selon le cycle, l'énergie et la forme du jour.

- **À la première ouverture**, une série de questions crée le profil : prénom, objectif, niveau, caractère à la salle,
  séances par semaine, durée, zones à travailler, salle et équipement, mode de contraception (aucune, préservatif,
  méthode naturelle, stérilet au cuivre ou hormonal, pilule combinée ou progestative, anneau, patch, implant, injection),
  cycle, poids, ambiance (thème). Avec une méthode qui bloque l'ovulation, l'app se base sur le ressenti du jour plutôt que sur les phases,
  et l'onglet Cycle explique ce que change la méthode choisie (modifiable dans Profil).
  « Voir un exemple d'abord » ouvre un profil fictif (aussi via **…/phase/?demo**).
- **Séance** : 10 petites questions (heure, temps dispo, humeur, énergie, sommeil, corps, stress, envie, affluence, repas),
  puis la séance avec les charges, le minuteur de repos et la progression automatique. Une carte explique pourquoi on
  ressent cette humeur, selon la phase du jour.
- **Bibliothèque d'exercices** (environ 110 versions, chacune dessinée) : tout ce qu'on trouve dans une salle comme Basic-Fit
  (machines Matrix et Technogym) : presse, hack squat, Smith machine, leg extension, leg curl allongé et assis, adducteurs,
  abducteurs, mollets, pec deck, développé couché et incliné (haltères, Smith, machine), tirage vertical, tractions et dips
  assistés, rowing (poulie, machine, haltères, barre, sangles), oiseau à la machine, élévations, curls (haltères, poulie, machine,
  barre EZ), triceps, crunch machine et poulie, rotation du buste, banc à lombaires, kettlebells, box, médecine-ball…
  On coche dans *Profil* ce que sa salle a vraiment (chaque club est différent) ; les séances n'utilisent que ça.
- **Construire sa séance soi-même** (accueil Séance, « Ou fais-la à ta façon ») :
  - *Étape par étape* : zones (ou raccourcis Bas / Haut / Full body, cardio en plus), durée, genre de séance
    (Force, Muscle, Tonus & endurance, Circuit), puis le choix des exercices dans l'ordre voulu (avec « Compléter au hasard »),
    et un récap pour monter, changer au hasard ou retirer un exercice.
  - *Aléatoire* : zones (ou « Peu importe ») et durée, puis une séance tirée au sort parmi l'équipement de la salle,
    sans les exercices exclus. « Tout relancer » ou 🎲 sur un seul exercice.
  Dans les deux cas, la séance a ses charges conseillées, le minuteur et la progression, et peut être modifiée ou relancée ensuite.
- **Noter sa propre séance** (« Tu as fait ta propre séance ? » sur l'accueil, « J'ai fait autrement » pendant une séance
  proposée, ou « + Noter une séance » dans *Bilan*) : on choisit ses exercices dans la liste (recherche, filtres par zone,
  « Mes exos »), on en crée avec son propre nom, on ajoute du cardio en minutes, puis on note les séries (kg × reps).
  Le jour peut être changé pour une séance oubliée. Le brouillon est gardé si on quitte l'app. À l'enregistrement, la séance
  rejoint l'historique et le bilan, et les charges servent de point de départ aux prochaines séances.
- **Exercices et machines qu'on n'aime pas** : bouton « Je n'aime pas cet exercice » pendant la séance (il est remplacé
  tout de suite par une autre version, les séries déjà notées restent), ou liste à cocher dans *Profil*. Ils ne sont plus jamais proposés.
- **Cycle** : cadran du cycle, courbe des hormones (œstrogènes, progestérone), « pourquoi tu ressens ça » phase par phase
  (sérotonine, dopamine, alloprégnanolone, prostaglandines, température…), tes humeurs selon tes phases, et les sources.
- **Bilan** : séances, effort, kilos gagnés, progression par exercice, énergie selon la phase, historique.
- **Réglages** (bouton en haut à gauche) : thème Auto / Sombre / Clair, couleur d'accent, refaire les questions de profil,
  sauvegarde dans un fichier et restauration, tout effacer.

Tout reste sur le téléphone (aucun compte, aucune base à installer) et l'app marche sans réseau.
Elle est en ligne à l'adresse **https://zcabande-arch.github.io/D-clic-/phase/** : ouvre-la dans Safari (ou Chrome) et ajoute-la à l'écran d'accueil.

**Vente sur Etsy :** l'app complète demande un code d'accès (fourni dans le PDF vendu) ; la démo **…/phase/?demo** reste libre.
Fiche Etsy, images, PDF et outils : voir [`vente/LISEZMOI.md`](vente/LISEZMOI.md). Le PDF contenant le code n'est jamais dans le dépôt.

### Vendre Take Out : les codes d'accès

Créer une liste demande un **code d'accès** (`ABCD-1234`). Rejoindre une liste reste gratuit :
l'acheteur invite sa famille, sa coloc ou ses amis sans qu'ils aient à payer. Les comptes qui avaient déjà créé une liste gardent leur accès.

- **Code commun** (celui qu'on imprime dans le PDF livré par Etsy) : le même pour tous les acheteurs, utilisable autant de fois qu'il le faut.
  Pour l'installer ou le changer s'il circule trop : `select courses_set_shared_code('ABCD-1234');`
  L'ancien cesse de marcher ; ceux qui l'ont déjà utilisé gardent leur accès. Pensez alors à mettre à jour le PDF.
- **Codes individuels** (à usage unique, par exemple pour offrir l'app) : `select courses_next_code('cadeau pour Léa');`
- **Suivi** : `select code, shared, active, uses, note, used_at from courses_access_codes order by created_at desc;`

Tout se fait dans Supabase › *SQL Editor*. Les codes ne sont visibles par personne depuis l'application.
En démonstration (`?demo`), le code est `DEMO-2026`.

## Mons en fête : l'app du comité des fêtes

Le dossier `docs/mons/` contient une cinquième application, **Mons en fête**, pour le comité des fêtes de Mons.
Elle utilise le même projet Supabase et le même hébergement que Déclic.

- **Connexion par code** : chaque personne a un profil et un code à 6 caractères, qu'elle entre une fois sur son téléphone.
  Sans code, on ne voit rien.
- **Admins** (par exemple Zoé et Maxime) : six onglets. *Calendrier* (événements, posts, échéances, filtres), *Planning* (créneaux
  par événement, nombre de places, qui est inscrit, qui est là ou pas), *Publications* (posts Insta par format : Post, Reel, Story, Carrousel),
  *À faire* (en retard, 2 semaines, 45 jours), *Événements* (date, heure, lieu, prix, statut, autre date possible, affiche reçue,
  avancement) et *Profils* (créer un bénévole, voir son code, le rendre admin, le supprimer).
- **Bénévoles** : *Calendrier*, *Planning* et *Événements*. Ils s'inscrivent aux créneaux (« Je m'inscris », dans la limite des places)
  et disent s'ils sont là ou pas ; seuls les admins voient les réponses. Ils ne voient ni les échéances, ni les posts, ni les codes.
- **En direct** : ce qu'un admin ou un bénévole change apparaît tout de suite sur les autres téléphones.
- **Rappels par notification** : chacun touche 🔔 en haut de l'app (sur iPhone, l'app doit être ajoutée à l'écran d'accueil, iOS 16.4+).
  À J-14, J-7 et J-2 de chaque événement, vers 18h, ceux qui n'ont pas dit s'ils sont là reçoivent « Tu seras là ? », et ceux qui viennent
  sans être inscrits nulle part « Il reste des postes à pourvoir ». Un admin peut aussi envoyer un rappel tout de suite (*Planning* › *🔔 Rappel*),
  aux retardataires ou à tout le monde ; l'onglet *Profils* montre qui a activé les rappels. Toucher la notification ouvre le planning de l'événement.
- **Dans mon calendrier** (onglet *Événements* › *📅 Dans mon calendrier*) : un abonnement personnel pour le Calendrier d'Apple ou Google Agenda,
  qui se met à jour tout seul : tous les événements, ses postes à leur heure (alerte 2 h avant) et, pour les admins, les échéances et les posts à publier.
  Chaque événement a aussi un bouton *📅 Ajouter à mon agenda*.
- **Export Excel** (admins, onglet *Planning* › *Exporter Excel*) : un fichier `.xlsx` avec trois onglets, *Planning* (chaque poste de chaque événement, qui le tient, places restantes),
  *Par bénévole* (qui fait quoi, quand) et *Présences* (qui est là ou pas). Sur iPhone et iPad, il s'ouvre dans la feuille de partage (Enregistrer dans Fichiers, Excel, Mail…).

### Mise en route (une seule fois)

1. **Base** : dans Supabase › *SQL Editor › New query*, colle tout le contenu de [`supabase/mons.sql`](supabase/mons.sql) et touche *Run*
   (il peut être relancé sans risque).
2. L'application est en ligne à l'adresse **https://zcabande-arch.github.io/D-clic-/mons/**. À la première ouverture, elle propose
   de créer le premier profil admin et affiche son code (à noter). Ensuite, onglet *Profils* › *+ Profil* pour les autres admins et les bénévoles :
   on leur envoie leur code et l'adresse, ils l'ouvrent dans Safari (ou Chrome) et l'ajoutent à l'écran d'accueil.

**Rappels (une seule fois)** : dans Supabase › *Edge Functions* › *Deploy a new function* › *Via Editor*, nomme la fonction `mons-rappels`,
colle le contenu de [`supabase/functions/mons-rappels/index.ts`](supabase/functions/mons-rappels/index.ts), déploie-la, puis dans ses réglages
désactive *Verify JWT*. Ensuite, dans *SQL Editor*, lance [`supabase/mons-rappels.sql`](supabase/mons-rappels.sql). Les clés d'envoi sont celles de Déclic.

**Calendrier (une seule fois)** : même chose avec une fonction `mons-calendrier` (code : [`supabase/functions/mons-calendrier/index.ts`](supabase/functions/mons-calendrier/index.ts),
*Verify JWT* désactivé), puis lancer [`supabase/mons-calendrier.sql`](supabase/mons-calendrier.sql).

Pour l'essayer sans toucher à la base : **…/mons/?demo** (données gardées dans le navigateur ; codes `DEMO26` pour un admin, `BENE26` pour une bénévole).

## Budget du foyer : le solde prévu jusqu'à la fin du mois

Le dossier `docs/budget/` contient une septième application, **Budget du foyer** : un questionnaire de départ
(prénom, salaire, prélèvements, épargne, solde du compte), puis le solde prévu en fin de mois.

- **Accueil** : solde prévu, revenus et prélèvements fixes, sorties du mois, épargne et dépenses par catégorie.
- **Calendrier** : chaque jour du mois avec ses opérations et le solde du soir.
- **Ajouter** : une dépense datée, ou un revenu ou un prélèvement qui revient chaque mois.
- **Camembert** : la répartition par catégorie, puis par sous-catégorie.
- **Budgets** : un budget par jour ou par mois pour une catégorie (ce qu'il reste à dépenser aujourd'hui), et des envies (Noël, voyage, cadeaux…) avec leur budget et leurs dépenses.
- **Épargne** : Livret A, LDDS, LEP, PEL, assurance-vie, PEA… avec taux, plafonds, virements automatiques et projection à 12 mois.

Elle est en ligne à l'adresse **https://zcabande-arch.github.io/D-clic-/budget/** : ouvre-la dans Safari et ajoute-la à l'écran d'accueil.
Elle n'a besoin d'aucun serveur : les données restent sur le téléphone, dans le navigateur.

## Mes Exos : des exercices à partir d'une photo du cours

Le dossier `docs/exos/` contient une sixième application, **Mes Exos** : on prend en photo les pages d'un cours
(jusqu'à 5), et l'IA Gemini de Google rédige une fiche d'exercices sur ce chapitre, avec un indice et un corrigé détaillé pour chacun.

- **Ton niveau** : à la première ouverture, quelques questions (collège, lycée et spécialités, études supérieures) pour adapter
  les exercices au programme. Modifiable à tout moment.
- **Réglages de la fiche** : 3 à 10 exercices, niveau facile / mixte / difficile, et une consigne libre (« type bac », « plutôt des QCM »…).
- **Sur la fiche** : brouillon de réponse, indice, corrigé, « Autres exercices sur ce cours » (sans reprendre les mêmes),
  export PDF à imprimer (lignes pour répondre, corrigés à part) et les 8 dernières fiches gardées sur le téléphone.

Elle est en ligne à l'adresse **https://zcabande-arch.github.io/D-clic-/exos/** : ouvre-la dans Safari (ou Chrome) et ajoute-la à l'écran d'accueil.

### Mise en route (une seule fois)

La génération passe par une fonction Edge de Supabase, qui garde la clé Gemini secrète et limite chaque appareil à 20 fiches par jour.
La clé Gemini est gratuite (sans carte bancaire), avec un nombre de demandes limité par jour.

1. **Clé Gemini** : sur <https://aistudio.google.com/apikey>, connecte-toi avec un compte Google et touche *Create API key*.
   Dans Supabase › *Edge Functions › Secrets*, ajoute un secret `GEMINI_API_KEY` avec cette clé.
2. **Base** : dans *SQL Editor › New query*, colle tout le contenu de [`supabase/exos.sql`](supabase/exos.sql) et touche *Run*.
3. **Fonction** : dans *Edge Functions › Deploy a new function › Via Editor*, nomme la fonction `exos`, colle le contenu de
   [`supabase/functions/exos/index.ts`](supabase/functions/exos/index.ts), déploie-la, puis dans ses réglages désactive *Verify JWT*
   (la fonction vérifie elle-même le compte de l'app).

Le modèle utilisé est le dernier Gemini Flash (`gemini-flash-latest`) ; pour en choisir un autre, ajoute un secret `GEMINI_MODEL`.
La limite par appareil se règle avec `PER_DAY` en haut de la fonction.

## Version avec serveur (auto-hébergée)

Le dossier `server/` et `public/` forment une version avec son propre serveur Node.js, qui ajoute les rappels push à chaque déclic.

## Lancer en local

Il faut Node.js 22.5 ou plus récent.

```bash
npm install
npm start
```

Puis ouvre <http://localhost:3000>. Pour tester à plusieurs, ouvre une deuxième fenêtre en navigation privée.

```bash
npm test   # tests d’intégration du serveur
```

## Mettre en ligne

Les notifications push, l’appareil photo et l’installation exigent **HTTPS**. N’importe quel hébergeur Node ou Docker avec un disque persistant convient (Fly.io, Render, Railway, un VPS…).

```bash
docker build -t declic .
docker run -d -p 3000:3000 -v declic-data:/data --name declic declic
```

Place un reverse proxy HTTPS devant (Caddy, Nginx, Traefik) qui transmet aussi les WebSockets (`/ws`).

### Variables d’environnement

| Variable | Rôle | Défaut |
| --- | --- | --- |
| `PORT` | Port HTTP | `3000` |
| `DATA_DIR` | Dossier de la base SQLite, des photos et des clés push | `./data` |
| `VAPID_SUBJECT` | Contact pour les services push (`mailto:…` ou `https://…`) | `mailto:declic@example.com` |
| `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` | Clés push. Si elles sont absentes, elles sont générées une fois et gardées dans `DATA_DIR/vapid.json`. | générées |

Sauvegarder l’application revient à sauvegarder le dossier `DATA_DIR`.

## Structure

```
server/
  index.js   serveur HTTP, API de session et push, WebSocket temps réel
  docs.js    lecture/écriture des documents et règles de sécurité
  store.js   persistance SQLite
  push.js    envoi des rappels à chaque déclic
public/
  index.html, styles.css, app.js   l’interface Déclic
  db.js      client de synchronisation (API proche de Firestore)
  sw.js      service worker : hors ligne, cache des photos, notifications
  manifest.webmanifest, icons/
test/        tests d’intégration
```
