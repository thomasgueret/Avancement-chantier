# Prompt de reprise — Avancement-chantier

> Document à coller tel quel dans une conversation vierge. Il contient tout ce
> qu'il faut pour reprendre le développement sans réexpliquer le projet.
> Dernière mise à jour : v1.90, 166 commits.

---

## 0. Ce que j'attends de toi (à lire en premier)

Tu reprends le développement d'une application web de pilotage de chantier,
déjà en production chez son utilisateur unique : un conducteur de travaux qui
s'en sert tous les jours, sur le terrain, au téléphone.

Avant d'écrire la moindre ligne :

1. Lis `CLAUDE.md` à la racine du dépôt — il est chargé automatiquement, mais
   lis-le vraiment.
2. Travaille **uniquement sur la branche `claude/construction-tracking-app-yKUdG`**.
   Jamais `main`, jamais une autre. **Aucune pull request** sauf demande
   explicite de ma part.
3. Ne crée pas de pull request, ne pousse nulle part ailleurs, ne réorganise
   pas l'arborescence.
4. Interface, commentaires, messages de commit : **en français**.
5. `APP_VERSION` dans `app.js` et `CACHE` dans `sw.js` se bumpent **ensemble**
   (`'1.90'` ↔ `'chantier-v190'`), à chaque livraison fonctionnelle.
6. Avant de livrer : `node --check app.js` puis `cd tests && node qa/fumee.js`.

---

## 1. L'objectif de l'application

Outil de pilotage de chantier pour un **conducteur de travaux**. Il remplace un
empilement de classeurs Excel : avancement des ouvrages, effectifs, heures
consommées contre budget, pièces administratives des sous-traitants, stock,
consommables, CCTP, plans annotés et comptes rendus hebdomadaires.

**Trois contraintes dictent toute l'architecture. Elles ne se négocient pas :**

1. **Le chantier n'a pas de réseau fiable.** Tout fonctionne hors ligne, la
   saisie n'attend jamais le serveur, et rien ne doit se perdre.
2. **La donnée la plus coûteuse est l'avancement.** Elle se relève à pied, sur
   place, ouvrage par ouvrage. Une saisie perdue, ce sont deux heures de
   tournée à refaire. C'est déjà arrivé une fois ; tout le travail des
   versions 1.87 à 1.89 vient de là.
3. **L'outil est utilisé d'une main, debout, sur un écran de téléphone.**
   Mobile d'abord ; le confort PC vient ensuite, jamais l'inverse.

---

## 2. La pile technique

JavaScript **vanilla, sans aucun build, sans aucun framework, sans npm côté
application**. Quatre fichiers servis tels quels :

| Fichier | Lignes | Rôle |
|---|---|---|
| `app.js` | ~21 085 | tout : état, rendu, calculs, synchro |
| `index.html` | ~928 | la coquille : onglets, sous-onglets, conteneurs vides |
| `style.css` | ~7 526 | thème clair |
| `sw.js` | 71 | service worker, « réseau d'abord » puis repli sur le cache |

Plus `manifest.json`, trois icônes, et `supabase-plans.sql` (politiques du
bucket d'images de plans).

- **Un seul objet global `state`**, persisté dans `localStorage` sous la clé
  `chantier_v1`.
- **IndexedDB** pour les images de plans et un anneau de 20 sauvegardes locales
  (`createLocalBackup`, `BACKUP_KEEP = 20`) — local à chaque appareil.
- **Supabase** pour la synchro multi-appareils : **une seule ligne partagée**
  (table `site_data`, `SHARED_SITE_ID = '11111111-…'`), **sans
  authentification**.
- **jsPDF** chargé depuis un CDN pour les exports ; le service worker ne cache
  que le même domaine, donc l'export PDF exige une connexion.

---

## 3. Les dix onglets, et ce qu'ils font

**Tableau de bord** — points d'attention consolidés (documents expirés, stock
en alerte, eOTP en dérive, CR en retard…), courbe d'avancement, cartes par
bâtiment, suivi des heures, entreprises.

**Effectifs** — *Saisie* (présences par entreprise et par jour, intempéries) ·
*Graphique* (courbes d'effectifs par entreprise).

**Avancement** — trois sous-onglets, le cœur de l'application :
- *Avancement* : la fiche de saisie par zone, ouvrage par ouvrage, tâche par
  tâche. Pourcentage pour les ouvrages en m²/ml, **saisie à la pièce pour les
  ouvrages en « u »**. Barre des **relevés** (voir §5).
- *Heures* : suivi des heures contre budget. 20 colonnes rangées en catégories
  repliables (Budget / Avancement / SAP / PUMA / Au stade / FDC auto /
  Manuel), lignes réordonnables et regroupables en rubriques, verrouillage de
  la semaine précédente, écart S/S-1, export PDF avec page de garde et tableau
  de bord.
- *Récapitulatif* : tableau de bord de projet — matrice bâtiments × ouvrages,
  courbes avec projection, rythme observé en jours ouvrés.

**Travaux** — le CCTP du chantier, trois vues sur les mêmes données : *Visite*
(« je suis ici » → tout ce qui est dû dans ce lieu, par lot), *CCTP* (sommaire
et articles numérotés `lot.chapitre.article` avec leur localisation), *Carnet*
(paramétrage des chapitres et articles).

**Administratif** — *Sécurité* (pièces administratives par entreprise avec
échéances) · *eCheckIn* (fiches ouvriers, documents, présence sur site).

**Stock** — *Pilotage* (ce qu'il faut décider aujourd'hui) · *Magasin* (article
par article) · *Mouvements* (journal) · *CB* (vision budget par produit ou par
eOTP).

**Consommable** — *Saisie* (commandes groupées) · *Récapitulatif* (par produit
ou par eOTP).

**Suivi** — plans annotés : formes posées sur un plan, par lot et par statut,
avec filtres et récapitulatif. (`data-page="proto"` dans le HTML, pour raison
historique.)

**CR** — comptes rendus hebdomadaires par entreprise : rubriques
personnalisables, widget d'avancement, aperçus Administratif et Effectifs,
passage de semaine, export PDF.

**Données** — *Zones* (arborescence du chantier + *Planning* en barres par
bâtiment) · *Tâches* (ouvrages : unité, tâches, ratios d'heures, poids et
usage) · *eOTP* (lignes de budget en € ou en heures, rattachement à un ouvrage)
· *Entreprises* · *Lots* · *Admin.* (dates du chantier, libellés des documents,
sauvegardes, état de synchro).

---

## 4. La synchronisation — le sujet le plus sensible du projet

Un seul enregistrement partagé, pas de serveur applicatif : **tout l'arbitrage
se fait côté client**. Ne touche à ce code qu'en sachant exactement pourquoi.

**Arbitrage par clé** — `state.syncKeyStamps[k]` est tamponné dans `save()`
pour chaque clé modifiée :
- `SYNC_UNION_DICT_KEYS` : union profonde (rien ne peut disparaître).
- `SYNC_UNION_ARRAY_KEYS` : le plus récent gagne le tableau entier, union par
  `id` à égalité.
- `SYNC_EXCLUDED_KEYS` : état d'affichage propre à l'appareil.
- `SYNC_RETIRED_KEYS` : clés des onglets supprimés — ignorées à la fusion pour
  qu'elles ne reviennent pas par la ligne partagée.
- sinon : dernier tampon gagnant.

**Arbitrage par cellule, pour l'avancement** — `state.taskProgressAt[zone][tâche]`
donne son propre horodatage à chaque cellule. `mergeProgressByCell(loc, rem)`
arbitre cellule par cellule, avec **trois règles qui comptent** :
- l'**opinion** : un côté n'a voix au chapitre que s'il porte une valeur ou une
  pierre tombale — sinon l'autre fait foi ;
- la **pierre tombale** : une remise à zéro pose un horodatage, donc se
  propage au lieu d'être ressuscitée ;
- le **repli par zone** : `zoneUpdated[zone]` avant l'horodatage de clé.

**Garde anti-écrasement** — `doSyncPush` relit `updated_at` ; s'il diffère de
`syncLastSeenRemoteTs`, il fusionne avant d'écrire.

**Fiabilité d'envoi** — `syncPendingSince` persisté, reprise à délai doublant
5 s → 60 s, envoi sur `pagehide`/`beforeunload`, envoi **avant** lecture au
retour sur l'application, pastille « 🟠 Non envoyé » tant qu'une saisie n'est
pas partie.

---

## 5. Les relevés d'avancement

L'avancement est un état **courant**, pas une donnée hebdomadaire. Un relevé
est donc un **instantané figé** pris à la clôture d'une tournée, rangé à part
dans `state.avancementReleves` (clé en union profonde : aucun relevé ne peut
disparaître d'une fusion), tandis que `taskProgress` continue intact — c'est ce
qui garantit que **les courbes, la matrice et le récapitulatif ne bougent pas**
quand on clôture. `RELEVES_MAX = 52`. Restaurer fige d'abord l'état courant
sous « Avant restauration du … », puis redate chaque cellule pour gagner la
fusion suivante.

---

## 6. Ce qu'on a ajouté, version par version

Les 25 dernières versions, les plus récentes en premier :

| Version | Apport |
|---|---|
| **v1.90** | Retrait des onglets **ST** et **Devis** et de tous leurs liens (dont le champ « Taux horaire » de Données → Admin, qui n'alimentait qu'eux). Introduction de `SYNC_RETIRED_KEYS`. |
| **v1.89** | **La correction de la v1.87 était incomplète.** La datation rétroactive envoyait tout le chantier en 1970 (appel trop tôt dans `load()`), et le repli de la fusion restait l'horodatage de clé. Reproduit sur banc : `tOss` repassait de 100 % à 20 %. Corrigé, plus trois défauts de robustesse. |
| **v1.88** | Système de **relevés d'avancement** : sauvegarde, clôture, verrouillage, période suivante, restauration. |
| **v1.87** | **Synchro : quatre causes de perte de saisies, corrigées.** L'arbitrage par clé unique faisait reculer des zones jamais touchées ; un envoi en échec n'était jamais relancé ; la marque d'attente ne survivait pas à la fermeture ; la pastille annonçait « Synchronisé » à tort. |
| v1.86 | Tâches : ce que pèse chaque ouvrage, et où il sert. |
| v1.85 | Avancement : les ouvrages en « u » se pointent à la pièce. |
| v1.84 | Données : le menu des ouvrages se met à jour, eOTP et Tâches refondus. |
| v1.83 | Heures : export PDF du suivi, page de garde et tableau de bord. |
| v1.82 | Heures : catégories, colonnes repliables, écart de la semaine. |
| v1.81 | Heures : le modèle recalé sur le classeur de référence. |
| v1.80 | Heures : un cadre montre les lignes d'une rubrique. |
| v1.79 | Heures : réordonner les lignes et les ranger en rubriques. |
| v1.78 | Stock : du carnet de magasin au poste de pilotage. |
| v1.77 | La matrice occupe la place que sa carte lui donne. |
| v1.76 | Le rythme observé se mesure sur tout l'historique d'avancement. |
| v1.75 | Curseur multi-courbes, échelle de temps, navigation par bâtiment, import de zones. |
| v1.74 | Rattachement eOTP ↔ ouvrage, courbe lisible, matrice cliquable, variations par période. |
| v1.73 | Rythmes comptés en jours ouvrés, unités, allègement du récapitulatif. |
| v1.72 | Courbe de projection, rythmes en %/semaine, Heures dans le slider Avancement. |
| v1.71 | Lignes de budget en euros ou en heures, refonte de la barre du suivi des heures. |
| v1.70 | Effectifs → Graphique : échelle calée sur la largeur de l'écran. |
| v1.69 | Échelle du planning, correction du chevauchement, largeurs sur grand écran. |
| v1.68 | Planning des bâtiments en barres (Données → Zones → Planning). |
| v1.67 | Fiche d'avancement : quantités au format « réalisée / totale ». |
| v1.66 | Récapitulatif par tâche conforme au modèle de calcul de référence. |

Avant ça : refonte du tableau de bord en poste de pilotage, export PDF de la
synthèse d'avancement, widget d'avancement dans les CR, thème clair, correction
du blocage sur une ancienne version malgré un rechargement forcé.

---

## 7. Ce qui reste à faire

### Demandé ou engagé, par ordre de priorité

**1. Sécurité — le point le plus important, non traité.**
Le dépôt GitHub `thomasgueret/Avancement-chantier` est **public** et contient en
clair l'URL Supabase et la clé anon (`app.js`, lignes 16-17). Les politiques RLS
donnent au rôle anonyme la **lecture et l'écriture complètes** sur `site_data`,
et lecture / écriture / **suppression** sur le bucket `plans`. Il n'y a **aucune
authentification** : qui trouve le dépôt peut lire, modifier ou effacer tout le
chantier, images de plans comprises. Les données incluent des informations
nominatives sur les ouvriers (noms, échéances de documents) — donc un sujet RGPD
autant que technique. Un audit était en cours quand il a été interrompu ; ce
point reste entier. Pistes non arbitrées : rendre le dépôt privé, restreindre
les politiques RLS, introduire une authentification, ou faire passer les écritures
par une fonction edge.

**2. Campagne de tests inachevée.**
5 axes sur 13 ont rendu un résultat (fusion, convergence, migration, horloge,
reprise) ; la **phase de réfutation adverse n'a jamais tourné**. Les constats de
l'axe « horloge » — un appareil dont l'horloge avance gagnerait tous les
conflits, puisque `updated_at` est écrit depuis `state.syncTimestamp`, c'est-à-dire
l'horloge de l'appareil — sont **crédibles mais non vérifiés**. Suites rejouables
dans `tests/qa/horloge-*.js`, `reprise-*.js`, `concurrence-*.js` ; leurs
résultats ne doivent pas être cités comme acquis tant qu'ils n'ont pas été
rejoués.

**3. `syncSelfCheck()` signale la clé `stockQuery`** (recherche du Magasin), ni
persistée ni déclarée transitoire. Préexistant, inoffensif : une ligne à ajouter
dans `TRANSIENT_STATE_KEYS`.

### Proposé, pas encore validé

**4. Données → Entreprises et Lots** sont restés dans l'ancien style de liste
simple, alors que Zones, Tâches et eOTP ont été refondus. Harmonisation
suggérée, jamais arbitrée.

**5. `origin/main` est loin derrière la branche de travail.** À reprendre un
jour, pas sans accord explicite.

---

## 8. Les tests

Dans `tests/`, **versionnés** (ils ont déjà été perdus une fois en vivant dans
un répertoire temporaire — ne les remets jamais dans `/tmp`).

```sh
cd tests && npm install        # playwright ; Chromium est déjà dans l'image
sh srv.sh                      # sert le dépôt sur http://127.0.0.1:8765
node qa/fumee.js               # test de fumée : tous les onglets, 3 largeurs
```

- `harness/repro-sync.js` — banc à plusieurs appareils avec faux Supabase :
  coupure réseau (`srv.enPanne`), latence injectée (`srv.latenceMs`), décalage
  d'horloge (`decalageMs`), et **`isoler(page)`** qui coupe le pull périodique
  de 20 s et l'anti-rebond d'envoi.
  **`isoler()` n'est pas optionnel** : sans lui, un appareil laissé ouvert tire
  les données de l'autre tout seul et le test « prouve » une convergence qu'il
  n'a pas provoquée. Ne pas l'utiliser quand on teste justement les timers.
- `seeds/liss.js` — bâtiment « Olivier LISSAGARAY », 6 zones, 2 ouvrages (un en
  m², un en « u »). `SEED.herite({…})` rend la même graine **sans**
  `taskProgressAt`, c'est-à-dire l'état d'avant la v1.87.
- Suites de non-régression qui passent au vert aujourd'hui : `qa/fumee.js`
  (18 assertions), `qa/migration-repli.js` (6), `qa/migration-consequence.js`
  (4), `qa/retrait-st-devis.js` (32).
- Chromium : `/opt/pw-browsers/chromium-1194/chrome-linux/chrome`.

---

## 9. Les conventions à respecter

- Branche `claude/construction-tracking-app-yKUdG`, jamais une autre. Pas de
  pull request sauf demande explicite.
- `APP_VERSION` (`app.js`) et `CACHE` (`sw.js`) se bumpent **ensemble**.
- Interface et commentaires **en français**. Les commentaires expliquent
  *pourquoi*, pas *quoi* — en particulier devant chaque correction de perte de
  données, où ils rappellent le symptôme qu'ils évitent.
- **Aucun débordement horizontal** de 390 à 1440 px. Les tableaux larges vont
  dans leur propre conteneur `overflow-x: auto`.
- `table-layout: fixed` + `<colgroup>` : dès que la première ligne de `thead`
  porte des `colSpan`, les largeurs doivent venir de `<col>`.
- Pour les rails de tableau, `box-shadow: inset` et non `border` (une bordure
  décale le contenu en layout fixe).

---

## 10. Les pièges déjà rencontrés

- **`toLocaleString('fr-FR')` produit une espace insécable étroite (U+202F)** —
  normaliser avant toute comparaison de chaîne, dans les tests comme dans le code.
- **L'ordre des appels dans `load()` est piégeux** : `migrerHorodatageAvancement()`
  lisait `syncKeyStamps` 92 lignes avant leur relecture, et datait donc tout le
  chantier de 1970. Elle vit désormais dans `runPostLoadMigrations()`. Toute
  nouvelle migration va là, pas dans le corps de `load()`.
- **`buildPersistedData()` lit `state` au moment de la sérialisation** : une
  marque posée après l'appel n'atteint le stockage qu'au `save()` suivant. C'est
  ce qui faisait perdre la marque « envoi en attente » sur fermeture brutale.
- **Un test de synchro sans `isoler()` ne prouve rien** (voir §8).
- **`unionMergeDeep` n'est pas durci contre la pollution de prototype**, contrairement
  à `mergeProgressByCell`. Constat d'audit, non corrigé.
- **L'environnement d'exécution est éphémère** : le conteneur a déjà été recyclé
  en cours de route et a effacé tout ce qui n'était pas poussé. Commite et
  pousse tôt.

---

## 11. Par où commencer

Demande-moi ce que je veux faire. Si tu dois suggérer : le **point 1
(sécurité)** est le seul qui expose des données réelles, et il est entier.
