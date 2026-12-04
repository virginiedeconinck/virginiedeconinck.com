# LOOP-STATE, monitoring site public virginiedeconinck.com

## LA PILOTE SITE (décision de Virginie, 20/10/2026 au soir)

Conversation « Pilote site internet », sur le modèle de « Pilote Instagram ». Ses mots : « une
conversation qui puisse piloter tout ce qui concerne mon site internet » (SEO, GEO, Search Console,
articles, optimisation) et qui dialogue avec Pilote Instagram « pour amener du trafic sur mes pages »,
pour que le site ne soit plus une vitrine « mais un site qui permet de vendre ».
- **Elle décide et elle publie** : arbitre ce qu'on change, présente la version exacte à Virginie,
  publie sur son « publie » (verrou `cycleEnCours` et dernier déploiement lus avant, règle 9 du
  playbook sites-web). Une seule session publie à la fois.
- **Les routines préparent, elles ne publient pas** : `monitoring-site-public-vdck` (filet quotidien,
  audit du lundi), `choix-sujet-article-mensuel` (24 et 8), `cycle-editorial-mensuel` (1er et 15)
  préparent sur branche et rendent compte. La pilote relit leur travail avant de le montrer.
- **Réseaux** : la pilote site choisit l'article à pousser, l'angle et la page d'arrivée, et le
  transmet à Pilote Instagram, qui écrit, programme dans Metricool et publie. La pilote site ne
  programme rien elle-même (doublons du 19/10).
- **Verdict du canal** : candidatures Tally étiquetées `utm_source=site`, par page. Pas les positions seules.
- Ce fichier reste le SEUL fichier d'état du site. On n'en crée pas d'autre.
- **Visibilité hors site (autorité)** : les opportunités vérifiées et leur suivi sont dans `~/Downloads/RCF-visibilite/OPPORTUNITES-VISIBILITE.md` (recherche du 20/10). On le met à jour, on ne le recrée pas.
- **Accord de Pilote Instagram (20/10, réponse par message)** : sa routine du samedi me demandera chaque
  semaine l'article, l'angle et la page du post Facebook du mercredi 12 h, à partir du post du 18/11.
  **Premier choix à lui donner au plus tard le samedi 14/11.** Les 4 posts déjà programmés testent
  l'emplacement du lien : histamine 21/10 (texte), glp1 28/10 (commentaire), estrobolome 04/11 (texte),
  sommeil 11/11 (commentaire). Elle peut aussi mettre un lien d'article en sticker de story quand le
  sujet colle au reel du jour : lui signaler les articles qui s'y prêtent.
- **Rythme avec Pilote Instagram (accord du 20/10, voulu par Virginie « sans usine à gaz ») : DEUX
  échanges par semaine, pas un de plus.** Samedi : sa routine me demande l'article, l'angle et la page ;
  j'y glisse aussi les articles à mettre en sticker de story. Jeudi : son contrôle m'envoie les chiffres
  du post Facebook. La rubrique « À pousser » du veilleur du lundi arrive chez moi. Le reste, chacune chez soi.
- **Trou de mesure ouvert le 20/10** : aucun clic venu des réseaux n'est mesurable. Le site n'a aucun
  outil de mesure (retiré le 26/08, voulu) et ses boutons imposent `utm_source=site`, donc une lectrice
  arrivée de Facebook qui candidate est comptée « site ». Piste proposée à Virginie, pas encore validée.

> ✅ **CYCLE DU 2026-09-01 PUBLIÉ.** Article « Mélasma et traitement hormonal : ce qu'on ne vous
> dit pas » en ligne, vérifié à 21h46 (HTTP 200, sitemap à 21 URLs, `index, follow`, 0 lien cassé).
> Virginie a demandé son indexation dans Search Console le soir même. **N'écris plus le SHA de `main` ici : c'est un piège structurel.** Ce fichier est versionné, donc tout SHA qu'il note désigne forcément le commit d'AVANT celui qui l'enregistre, et le run suivant croit trouver une divergence. Corrigé deux fois pour rien (02/09 puis 03/09, `27e7a72` → `04ab13c` → `bcd9a63`). La seule mesure valable est `git rev-parse origin/main`, à faire sur place.
> - **PÉRIMÉ, corrigé par Virginie le 01/09/2026 au soir : la cadence N'A JAMAIS été suspendue.**
>   Ce fichier portait « cadence suspendue depuis le 17/08 » : c'était MA suspension en attendant
>   SON arbitrage, jamais sa décision, et je l'ai lue comme un acquis. Ses mots : « C'est un article
>   par mois, tous les premiers du mois. » Le sujet se décide désormais AVEC elle le 24 du mois
>   précédent (tâche `choix-sujet-article-mensuel`, prochain passage le 24/09). La 21e page EXISTE.
> - Le travail de fond va là où une demande RÉELLE monte : la peau.
>   « régénération cellulaire peau et collagène » passe de 26 à 51 impressions en un mois, et les
>   3 questions GEO relevées par Search Console portent toutes les trois sur la peau.
> - **Correction de fond la plus importante : `/glp1` faisait dire à sa source le contraire de ce
>   qu'elle dit.** La page écrivait « de la masse maigre, c'est-à-dire principalement du muscle »
>   en l'attribuant à Neeland 2024. Résumé ouvert à la source (PMID 38937282), verbatim : *changes
>   in lean mass may not always reflect changes in muscle mass as the former measure includes not
>   only muscle but also organs, bone, fluids, and water in fat tissue*. Corrigé aux 3 endroits.
>   Le message de fond ne bouge pas, l'attribution devient exacte.
> - **Les 44 nœuds `Person` du site n'avaient AUCUN `@id`.** Pour un moteur de réponse, ce n'est
>   pas une personne décrite 44 fois, ce sont 44 homonymes possibles. Identifiant canonique
>   `#virginie` ajouté sur les 44, en purement additif.
> - **13 pages avaient un bloc `Article` sans `datePublished` ni `image`.** Complétées, dates
>   prises dans l'historique git de chaque fichier, jamais inventées.
> - **`/histamine` : titre et structure NON touchés.** 3 clics sur 14 impressions, c'est le
>   meilleur taux de clic du site. On n'y touche pas. Seulement un garde-fou ajouté sur le dosage
>   DAO, la case vide de la grille comblée, et le CTA changé (il promettait un résultat esthétique
>   à une lectrice venue faire un diagnostic différentiel, et il était identique MOT POUR MOT à
>   celui de `/glp1`).
> - **Moteur corrigé, pas seulement le rapport.** `automation/maillage.py` reproposait le 31/08,
>   mot pour mot, les 2 propositions écartées à la main le 02/08. La correction n'avait jamais été
>   faite dans le code, donc elle revenait chaque mois. `corps_liable()` retire désormais les
>   citations et le bloc de voix, et `CONTEXTES_TROMPEURS` écarte le contresens « entraînement en
>   résistance » vers `/resistance-insuline`. **Leçon générale : une correction faite dans un
>   rapport et pas dans le moteur n'est pas une correction, c'est un report.**
> - ⚠️ **Six affirmations d'agents étaient fausses et ont été rattrapées par mesure** : la page
>   collagène ne parle nulle part de collagène oral (0 occurrence) ; le mot mastocyte EST dans
>   `/histamine` ligne 301 ; le « TEWL augmenté » n'est pas dans le résumé de l'étude ; les deux
>   propositions de méta parlaient de « froid » et de « déficit calorique », absents de la page ;
>   4 blocs `Article` incomplets annoncés contre 13 mesurés ; « doubler la dose » généralisait un
>   rapport de 2,4 en rapport de 2. **Un rapport d'agent est un indice, jamais une preuve.**
> - **Reste à décider par Virginie** : le domaine ci-dessus ; les 17 pages sur 20 encore sans bloc
>   de sources ; et si elle veut la date de septembre sur tout le site plutôt que sur les 6 pages
>   réellement modifiées. **RETIRÉ le 14/09 : « un rond gris à la place de son portrait ».** Ce
>   disque (64 px, accent à 30 %) est dans le code depuis le premier commit du 14/05, sans jamais
>   aucune image à cet endroit : c'est un ornement de la maquette. Virginie ne l'a jamais vu comme
>   un manque. C'était une supposition, jamais mesurée, portée ici pendant deux semaines.

> ✅ **CYCLE ÉDITORIAL DU 2026-08-01 PUBLIÉ EN PROD** (sur « publie » de Virginie). `main` = **`b2a4976`**. Dernière surveillance du site en ligne, 20h49 : **0 erreur, 0 point à optimiser**, 20 pages, 24 liens et 5 images testés un par un, 8 crawlers IA en 200.
> - **Article Estrobolome EN LIGNE** (200, sitemap 20 URLs, photo `estrobolome-hero.jpg` présente, og dédiée). Sa date visible est passée en **Août 2026** et `datePublished` au 2026-08-01 : il n'avait jamais été réellement accessible avant.
> - **5 corrections de fond.** La plus importante : l'essai cité dans l'Estrobolome était mal restitué. Article original ouvert (DOI 10.1089/jmf.2023.k.0320) : **111 femmes de 45-55 ans** (pas « un effectif limité »), **formule de 3 souches** en ratio 2:1:1 (pas « une souche précise »), et les auteurs écrivent **n'avoir trouvé aucune corrélation entre les taux d'œstrogènes et les symptômes**, les deux groupes s'améliorant pareillement. Ce résultat manquait. Ajouté. Les 4 autres : rapamycine reclassée **sénomorphique** (elle était étiquetée « Sénolytique 02 » alors que la page définit le mot juste avant) ; perfusions NAD+ sorties de l'encadré « ce que la science soutient réellement » ; contradiction peptides « ne pénètre pas dans une veine » / « entre directement dans la circulation » levée aux 3 occurrences dont le JSON-LD ; SHBG « le libre qui agit » corrigé en « la fraction biodisponible ».
> - **Maillage.** `/regeneration-cellulaire` avait 26 liens entrants, **tous** menu, encart ou liste, et **zéro depuis une phrase**. Elle en a maintenant **5 en corps de texte** (accueil, biohacking, peptides, nad, cellules-sénescentes) et sort vers `/collagene-peau`. L'article Estrobolome passe de 3 à 5 liens sortants en prose (il nommait SHBG et inflammaging sans les lier) et reçoit 2 entrants contextuels.
> - **Fraîcheur, premier lot :** seules les 4 pages réellement modifiées étaient passées en août. **DÉCISION DE VIRGINIE le 01/08 : tout le site passe en août** (voir lot du soir ci-dessous). J'avais recommandé de ne dater que les pages touchées, pour ne pas envoyer un faux signal de fraîcheur à Google. Elle a tranché autrement, c'est son appel et c'est appliqué. Argument à ne pas re-servir chaque mois.
> - **Correctif post-publication** (`445df6e`) : la surveillance a détecté que le retitrage SHBG du matin avait changé le `<title>` sans les titres de partage. og:title et twitter:title réalignés.
>
> ✅ **LOT DU SOIR (commits `1b2e164` et `b2a4976`), publié et vérifié en ligne à 20h49 : surveillance 0 erreur / 0 point à optimiser.**
> - **Août 2026 sur TOUT le site**, sur demande de Virginie : 19 pages sur 20 affichent « août 2026 », les 20 ont `dateModified 2026-08-01` et `lastmod 2026-08-01`. La 20e est `/blog/`, qui **n'a jamais eu** de ligne de fraîcheur visible (vérifié par recherche dans tout l'historique git) : c'est une page de listing, sa fraîcheur est portée par les articles. Ne pas lui en ajouter une par réflexe d'uniformité.
> - **Les dates d'études citées ne sont PAS des marqueurs de fraîcheur.** « Menopause, juillet 2026 » et « Maturitas, juillet 2026 » sur `/shbg` sont des dates de publication scientifique. Ne jamais les passer en août.
> - **og:image de `/regeneration-cellulaire` : FAIT.** C'était la seule page sur 20 sans visuel social alors qu'elle déclare `summary_large_image`. Carte générée avec `hero.jpg`. Cette photo n'est QUE sur la vignette de partage, pas sur l'article de blog.
> - **Cadrage de cette carte, leçon à garder.** Les 20 cartes partagent la même géométrie (photo à 44 %, x=672) : quand un sujet « prend trop de place », le problème n'est jamais la largeur, c'est l'échelle du sujet dans la photo source. Deux méthodes écartées après contrôle à l'écran : le miroir des bords duplique un bras et la tête ; un fond étendu à bord net laisse une couture rectangulaire. **Méthode qui marche : marbre du haut de la photo étiré et flouté en arrière-plan, fondu large de 110 px.** Le fichier `hero.jpg` n'est pas modifié, le recul est fabriqué à la volée.
> - **Title de `/blog` :** 61 car. et « Biohacking Féminin » en doublon direct avec `/biohacking-feminin` qui, elle, a du trafic. Remplacé par « Blog : biologie féminine et longévité après 35 ans » (50 car.).
> - **Contrôle qualité complet des 21 pages**, fait par moi et non délégué : title ≤ 60, description ≤ 155, 1 H1, og 5/5, twitter 4/4, FAQPage, BreadcrumbList (sauf accueil, normal), disclaimer médical, **au moins un CTA vers une offre**, canonical. HTML sans balise non fermée, tous les blocs JSON-LD valides, sitemap valide, **zéro lien interne cassé**.
> - **Orthographe et typographie : mesurées sur le texte AFFICHÉ dans le navigateur**, pas sur le code source. Zéro double espace, zéro espace avant ponctuation, zéro mot répété, apostrophes homogènes. ⚠️ Piège à ne pas refaire : un contrôle sur le code HTML remonte des dizaines de faux « doubles espaces », car le navigateur fusionne les espaces. Toujours mesurer `innerText`.
>
> ✅ **LIENS EN CORPS DE TEXTE : 73 liens sortaient en BLEU NAVIGATEUR, corrigé le 02/08.**
> Défaut **antérieur** aux liens ajoutés le 01/08 : aucune page n'avait de règle CSS pour les liens
> contextuels. Mesuré à l'écran (couleur calculée `rgb(0,0,238)`), pas dans le code. Règle unique
> ajoutée aux 23 pages, reprenant la convention DÉJÀ en place (16 liens l'écrivaient à la main) :
> texte encre, fin soulignement `--accent-light`, survol qui passe le trait au doré. `--accent-light`
> ajoutée dans les 4 pages du blog, 404 et RGPD où elle n'était pas définie (les liens stylisés à la
> main y tombaient sur un soulignement noir). Vérifié en ligne sur les 21 pages : **0 lien bleu**.
> ⚠️ **Leçon de méthode.** Ma première version mettait les liens en doré : ça inventait une troisième
> convention. Toujours chercher comment le site fait DÉJÀ avant d'écrire une règle de style.
> Et toujours mesurer la couleur CALCULÉE dans le navigateur : le code ne dit pas ce qui s'affiche.
>
> ✅ **POIDS DES PHOTOS : rien à faire, vérifié le 02/08.** Livré en webp par le CDN Netlify :
> 183 Ko (article estrobolome), 144 Ko (shbg), 137 Ko (leviers), 49 Ko (glycémie). Correct pour des
> photos plein écran. **Hypothèse fausse à ne pas refaire :** j'ai cru que demander `w=1200` sur des
> sources de 1024 px les agrandissait inutilement. Mesuré : le CDN plafonne à la taille source,
> `w=1200` et `w=1024` livrent exactement le même poids. Aucun gain à changer quoi que ce soit.
>
> ✅ **COLLISION DE TÂCHES PLANIFIÉES : CORRIGÉE le 01/08.** Ce jour-là, `monitoring-site-public-vdck` (section 4, rattrapage) et `cycle-editorial-mensuel` ont exécuté le MÊME cycle en parallèle sur le même dépôt : condition de déclenchement identique, et aucune ne réservait le cycle avant de travailler (`lastCycleMonth` n'était écrit qu'à la fin). Effet mesuré : des audits ont lu des fichiers pendant leur réécriture et produit 2 fausses alertes, démenties 3 minutes plus tard.
> **Ce qui a été changé, dans les deux SKILL.md :** (1) le rattrapage exige une date **strictement** postérieure à `nextPlanned`, donc il ne peut plus se déclencher le jour J, qui appartient à la tâche mensuelle ; (2) les deux lisent et écrivent un verrou `cycleEnCours` (avec `expireISO` à +4 h) **avant** toute écriture, et l'effacent en posant `lastCycleMonth` ; (3) quand le rattrapage lance la tâche mensuelle, il lui dit explicitement de sauter garde-fou et verrou, sinon elle verrait la réservation du rattrapage et s'arrêterait aussitôt.
> Simulé sur l'état réel du journal : au 01/09 la mensuelle démarre et la quotidienne s'arrête ; au 02/09, si la mensuelle a échoué, le filet se déclenche.
>
> ⚠️ **FAUSSE ALERTE DU 01/08, à ne pas propager : « 9 requêtes SHBG sans page dédiée » était un BUG D'OUTIL.** `seo-geo.py` cherchait les mots de 5 lettres et plus (`[a-z]{5,}`), donc le mot « shbg » n'était **jamais** testé et les recherches « shbg prise de sang », « shbg élevée », « shbg comment augmenter », « shbg basse » étaient annoncées comme du terrain non couvert, alors que `/shbg-hormones-actives-femme` existe et venait justement d'être enrichie sur ces questions exactes. Corrigé le 02/08 (seuil à 4 caractères, mots outils exclus) et **vérifié par mesure comparative** : les 4 requêtes passent de « non couvert » à « couvert ». Même piège potentiel pour « nad » et « glp1 ». Leçon : avant de conclure à un trou de contenu, vérifier que l'outil sait lire le mot-clé.
>
> ✅ **Citation SHBG VÉRIFIÉE le 02/08 : elle est correcte, dossier clos.** L'étude WHI SHBG/sarcopénie est bien parue dans *Menopause*, volume 33 numéro 7, **juillet 2026**, pages 775-788 (epub 01/07/2026, PMID 41701631, Osmancevic, Daka, Larson, Allison, Burney, Shadyab, Cauley, Crandall). Une recherche web la datait à tort du 17/02/2026 : c'est le résultat de recherche qui était faux, pas la page. Ne pas rouvrir ce point.
>
> 🛑 **Préversion locale dans le panneau : SUJET CLOS le 02/08, ne plus le rouvrir, ne plus en parler à Virginie.**
> Elle ne fonctionne pas et ne fonctionnera pas : tout processus lancé par le panneau se voit refuser
> la lecture du dossier Téléchargements. Épuisé le 02/08 : l'accès « Fichiers et dossiers » était déjà
> donné, l'« Accès complet au disque » aussi, et l'app a été redémarrée. Toujours refusé. Ce n'est donc
> pas un réglage manquant côté Virginie, c'est la façon dont l'app lance ces serveurs.
> **Ne jamais lui redemander de cocher quoi que ce soit là-dessus.** Elle y a déjà passé du temps pour rien.
> **Méthode à utiliser directement, sans essayer le panneau :** servir le dossier depuis un shell, puis
> rendre avec Chrome headless. `--print-to-pdf` pour un article entier (rendu fidèle), `--screenshot`
> pour une vue. Attention, une capture pleine hauteur déforme la page : le bandeau est en `70vh` et
> enfle avec la fenêtre. Pour montrer une page à Virginie, passer par le PDF.


---

> ⚠️ **AVERTISSEMENT DE RECONSTRUCTION (02/08/2026, 08h25).** Tout ce qui suit cette ligne a été
> **effacé par erreur** puis **reconstruit de mémoire de lecture**. Cause : une réécriture en Python
> a pris « tout le texte à partir de la note d'outillage jusqu'à la fin » et l'a remplacé, emportant
> l'historique et la structure. Le fichier est passé de 16 204 à 8 858 octets. Il est gitignoré,
> aucune sauvegarde n'existait. La reconstruction s'appuie sur la lecture intégrale faite le même
> jour à 07h22, elle est fidèle sur le fond mais **pas garantie mot pour mot**. Les blocs d'historique
> antérieurs au 28/06 n'ont pas pu être restitués. En cas de doute sur un détail ancien, se fier au
> dépôt git et à `automation/cycle-log.json`, pas à ce fichier.

## Historique publié (reconstruit)

- **2026-06-28** : lot complet publié en prod (corrections scientifiques, vouvoiement, frontière
  gratuit/payant, SEO/GEO, maillage, cohérence navigation accueil=menu et SHBG, a-propos avec l'âge
  biologique 39,7 TruDiagnostic) + workflow de surveillance GitHub Actions. Déploiement Netlify depuis
  `main`. **Correction du 29/06** : l'article Estrobolome embarqué par erreur dans ce lot a été retiré
  de la prod (commit `c414519`). Il est désormais **EN LIGNE depuis le 01/08/2026**, voir en tête.
- **2026-07-29, lot SEO/GEO** : 18 titles ramenés sous 60 caractères, suffixe « | Virginie Deconinck »
  retiré sauf accueil et /a-propos ; 13 pages avaient 2 blocs JSON-LD `Article`, dont 5 aux `headline`
  contradictoires, fusionnés ; og:image dédiée par page (une seule servait 16 pages) ; BreadcrumbList
  sur les 18 pages internes ; FAQPage sur 19/19 ; /blog enrichi de 178 à 685 mots ;
  /blog/les-4-leviers-biologiques de 587 à 881 mots. Défauts trouvés en chemin et corrigés : l'article
  des 4 leviers TUTOYAIT (10 occurrences), 10 tirets cadratins, 3 pages sans aucun style de lien.
- **2026-07-31** : accès Search Console résolu (clé de compte de service
  `alien-bruin-504108-s7-93c4f22e43bb.json` dans `~/Downloads`, lue par `automation/seo-geo.py`).
  Titres de `/age-biologique-age-chronologique` et `/cellules-senescentes-vieillissement` retitrés sur
  mesure réelle. **Formulation corrigée le 03/08** après relecture des commits : cette note disait
  « ne pas revenir à un titre "la différence / vs" », ce qui se lit à l'envers de la réalité. Le titre
  ÉCARTÉ est **« Âge biologique et âge chronologique : la différence »** ; le titre RETENU, en ligne
  depuis le commit `dc2dee8` du 31/07, est **« Âge biologique vs chronologique : comment mesurer le
  vôtre »**. Le mot « vs » fait partie du titre gagnant, il ne fait pas partie de ce qu'on écarte.
  ⚠️ **Conséquence à ne pas rater : le CTR de 0,79 % de cette page mesure l'ANCIEN titre** (le nouveau
  n'était en ligne que le 31/07, dernier jour de la fenêtre). Ne pas rouvrir ce titre avant une
  fenêtre de 28 jours pleine sur le nouveau, soit **à partir du 31/08/2026**.
  3 sous-sections bouffées de chaleur ajoutées à `/perimenopause`. Page `/regeneration-cellulaire`
  créée. **http vers https vérifié : redirections 301 propres, ce n'est PAS un bug, ne pas rouvrir.**

## Charte (objectif & règles)

- **Objectif** : (1) veille constante sur le contenu du site public et mises à jour nécessaires ;
  (2) publier **1 article de blog tous les 30 jours**.
- **Méthode** : un seul élément à la fois, terminé complètement avant le suivant. Suivre les
  conventions des fichiers existants, ne pas inventer de patterns.
- **Garde-fou décisions** : si un élément exige une décision réservée à Virginie (dépenser, publier,
  contacter quelqu'un) → STOP sur cet élément, le mettre en « besoin de validation », passer au suivant.
- **Vérification** : après chaque élément, relire le livrable et confirmer l'objectif atteint. Échec →
  corriger et revérifier. Max 3 tentatives, sinon « bloqué » et on passe.
- **Arrêt** : quand tout est fait ou bloqué → rapport court (fait / bloqué / besoin de décision).

## Cadence & convention monitoring

- **Technique + SEO + GEO = GitHub Actions QUOTIDIEN** (cron `0 5 * * *`, soit 07h00 Luxembourg),
  workflow `surveillance-site-public.yml`, moteur `automation/monitoring.py`. Lançable à la main :
  `python3 automation/monitoring.py`. Couvre les 20 pages : disponibilité, TLS, gestionnaire 404,
  chaque lien et chaque image un par un, title/description/canonical/H1/viewport/lang, doublons,
  `noindex`, validité du JSON-LD et blocs `Article` contradictoires, intégrité de llms.txt, et accès
  réel des crawlers IA testé avec leur propre User-Agent. Deux niveaux : **ERREUR** ouvre une Issue,
  **À OPTIMISER** figure au rapport sans faire de bruit.
- Battement de cœur hebdomadaire conservé : GitHub désactive un workflow planifié après 60 jours sans
  commit sur le dépôt.
- **Fond = MENSUEL, le 1er du mois.** Voir le verrou anti-collision décrit en tête de ce fichier.
- **Convention fraîcheur** : harmoniser la date visible « Mis à jour en <mois> <année>», le
  `dateModified` du JSON-LD et le `lastmod` du sitemap. `datePublished` = première publication, à NE
  PAS changer. **Ne jamais toucher aux années dans les citations d'études.**
- Page RGPD (`politique-de-confidentialite`) : hors sitemap ET en `noindex, follow`, depuis le
  commit `b1e4658` du 31/07/2026, « Politique de confidentialite retiree de l'index ». **Cette ligne
  disait « reste indexable » : c'etait FAUX**, mesure sur la page en ligne le 07/09/2026. La page
  leviers `/blog/les-4-leviers-biologiques` est dans le meme cas (commit `4abaa18`, meme jour).
  Ce sont les deux seules pages en `noindex` du site avec la 404. C'est VOULU : quand Search Console
  signale « exclue par balise noindex », ne pas partir en chasse.

## Règle photos blog

**À chaque nouvel article de blog : DEMANDER une photo à Virginie** (numéro du fichier dans
`~/Downloads`), la convertir au format bandeau des autres articles, ne jamais publier avec un
placeholder. **Rappel à l'ordre du 01/08/2026 : la demander AVANT de déployer, pas après.**
Voir la mémoire `blog-article-photo-rule`.

## Contexte projet (faits stables)

- Dossier local : `~/Downloads/Pages SEO` (SITE PUBLIC, ne pas confondre avec les 2 espaces privés).
- Netlify siteId : `7acdb5d6-8bb1-49b6-9ed0-27ce566d4403` (projet `virginiedck`).
- **Déploiement = AUTOMATIQUE via Git. PLUS AUCUN jeton Netlify.** Netlify publie la prod depuis la
  branche `main` du dépôt `virginiedeconinck/virginiedeconinck.com`. Publier = pousser sur `main`.
  Le jeton intégré dans `.git/config` était MORT. `gh auth setup-git` est configuré, donc
  `git push origin HEAD:main` suffit. Repli :
  `git push "https://x-access-token:$(gh auth token)@github.com/virginiedeconinck/virginiedeconinck.com.git" main`.
- **`LOOP-STATE.md` et `automation/cycle-log.json` sont VERSIONNÉS sur `main` depuis le 01/09/2026**
  (commit `04ab13c`, mesuré par `git ls-files` le 12/09). Cette ligne disait encore « cinq fichiers
  gitignorés » : c'était vrai jusqu'au 01/09 et c'est ce qui a rendu irrécupérable l'écrasement du
  02/08 décrit plus haut. Restent ignorés, et c'est voulu : les quatre `rapport-*.md` (vestiges figés,
  la vraie sortie est l'artefact du run cloud).
- Réglage Netlify = « Deploy only the production branch » : SEULE `main` déclenche un déploiement.
  Pousser une autre branche ne publie rien, donc pas de préversion Netlify de branche : valider en
  local avant de fusionner.
- Convention couverture blog : image **portrait ~4:5** (ex. 1122×1402),
  `<a class="card"><img src="/xxx.png" loading="lazy">`. Le blog accepte des photos
  **lifestyle/street-style** (validé par Virginie le 26/06/2026) : ne PAS les juger « hors charte ».

## Mesures du 07/09/2026 (lundi)

- **INDEXATION : les 21 URLs du sitemap sont « Envoyee et indexee ».** Mesure API `urlInspection`
  du 07/09 a 07h, une par une, 21 sur 21, zero exception. Explorations les plus recentes :
  `/muscle-longevite-feminine` le 06/09, `/` le 04/09, l'article melasma le 01/09 (jour de sa
  publication). **Donc toute ligne « non indexee » de Search Console porte sur une URL HORS
  sitemap, et les quatre cas sont voulus** : `virginiedck.netlify.app` (301 vers le vrai site,
  verifie page par page le 07/09), la 404, `/politique-de-confidentialite` et
  `/blog/les-4-leviers-biologiques` (noindex assume). Ne plus traiter ces lignes comme un defaut.
- **`virginiedck.netlify.app` : rien a faire, c'est deja regle.** Il renvoie un 301 vers
  `virginiedeconinck.com` sur la racine ET sur une page interne. Il n'y a donc aucun contenu
  duplique servi a Google, seulement des redirections, ce qui est exactement la categorie
  « Page avec redirection » de son email. `virginiedeconinck.netlify.app` (l'autre orthographe)
  n'existe pas : 404.
- **`/shbg` A BOUGE depuis le 02/08, contrairement a ce que dit le SKILL.** 4 commits (26/08 et
  01/09). MAIS les 4 lignes de references sont **identiques a l'octet pres** entre `41af613`
  (02/08) et HEAD : memes 4 DOI, memes effectifs, memes revues. La verification du 02/08 tient
  donc toujours. **Le bon controle n'est pas « le fichier a-t-il bouge » mais « le bloc de
  references a-t-il bouge »** : diff cible sur les lignes DOI, pas `git log` du fichier.
- ⚠️ **CORRIGE le 07/09 a 07h30 : la note precedente sur le « nettoyage virgule avant et » etait
  FAUSSE sur le fond ET citait une phrase inexistante.** Elle affirmait que 73 retraits etaient
  fautifs « la ou les deux propositions ont des sujets differents ». Regle de Virginie relue a la
  source (`rcf-regles-redaction.md`, 01/09), verbatim : « **La regle est absolue, y compris quand
  la grammaire l'autoriserait (deux propositions a sujets differents)** ». Ces retraits sont donc
  CORRECTS, il n'y a rien a defaire. Mesure du 07/09 : le lot `e53c41d` a touche **164 phrases**
  sur 23 pages plus llms.txt (et non 195/230).
  **La phrase donnee en exemple, « C'est une conversation, pas une liste et elle se tient avec
  votre dermatologue », n'est PAS sur le site** : le mot « conversation » y apparait UNE fois, dans
  la politique de confidentialite, sur un sujet sans rapport. Cette phrase est citee dans la
  MEMOIRE comme un exemple que Virginie avait releve le 01/09, et elle a ete reecrite depuis. Le
  passage precedent l'a lue dans la memoire et l'a annoncee « lue sur la page en ligne ».
  **C'est la faute du substitut prise en flagrant delit : lire une note et l'annoncer comme une
  page chargee.**
- ✅ **Ce qui reste vrai, et c'est le seul reste :** la seconde branche de la regle (« quand la
  phrase devient longue, on coupe avec un point ») n'a pas ete appliquee. Mesure du 07/09 sur les
  pages actuelles, avec les signes que Virginie ecrit elle-meme (enumeration de plus de trois
  elements, deux « et » dans la meme phrase, chute en « pas ceci, pas cela ») : **8 phrases** de
  30 mots et plus portent au moins deux de ces signes. 3 sur `/perimenopause`, 2 sur `/peptides`,
  1 sur `/biohacking-feminin`, 1 sur l'article estrobolome, 1 sur la page RGPD (enumeration
  juridique, noindex, a laisser). **REJUGE le 14/09 : ce sont des ENUMERATIONS, lisibles telles
  quelles ; les couper au point les abimerait.** Le seul vrai defaut cree par le retrait des
  virgules, c'est le « X et Y et Z » ou le lecteur ne sait plus ce qui va avec quoi : 3 phrases
  (`/collagene-peau` microbiote, `/shbg` testosterone/oestradiol, `/inflammaging` CRP), reparees
  par une parenthese ou un point sur `optim-2026-09-14`. Chantier CLOS, ne plus le rouvrir.
- ⚠️ **`/peptides-longevite-feminine` dit DEUX FOIS la meme chose** (verifie sur la page en ligne
  le 07/09). « Le geste sous-cutane se ressemble, mais l'analogie ne va pas plus loin : l'insuline
  est un medicament approuve, dose et controle, tandis que les peptides... » et, plus loin, « Le
  geste sous-cutane ressemble a celui que les femmes diabetiques pratiquent pour l'insuline, mais
  l'analogie s'arrete la : une insuline est un medicament approuve, dose et controle, alors que
  les peptides... ». Meme comparaison, memes trois enjeux (purete, sterilite, dosage), deux fois.
  **REJUGE le 14/09 : ce n'est PAS un defaut.** La seconde occurrence est la REPONSE FAQ (ligne
  371, miroir JSON-LD ligne 73). Une reponse de FAQ se lit seule, par Google comme par une
  lectrice qui saute au bloc : elle doit redire le point. Fusionner casserait la FAQ. CLOS.

## Audit du lundi 07/09/2026 (run cloud 34109421105, 10h04 UTC)

- **Site : 0 erreur, 0 point a optimiser.** 21 pages, 29 liens, 6 images, 8 crawlers IA en 200.
- **Les 6 « formules de remplissage » sont 6 FAUX POSITIFS**, chaque phrase ouverte sur la page
  en ligne. « Le muscle squelettique est bien plus qu'un tissu contractile », « Le collagene :
  bien plus qu'une proteine de beaute » (c'est un H2), « bien plus qu'une liste appliquee telle
  quelle » (comparatif normal), « au coeur de tout ce que je fais » (bloc de voix). **Ce detecteur
  n'a jamais produit un seul vrai positif en 3 passages (17/08, 07/09).** A envisager de le
  retirer du moteur plutot que de le relire chaque semaine.
- **Les 3 DOI « non tranches (HTTP 429) » EXISTENT tous les trois**, reinterroges le 07/09 :
  10.1111/j.1471-0528.1987.tb02338.x (Brincat, BJOG 1987, collagene cutane et menopause),
  10.2337/dc23-1630 (Diabetes Care 2024), 10.3390/biom16081136 (Biomolecules 2026, DAO).
  Le 429 de Crossref est passager, il ne dit rien sur la reference. **Piege d'outil rencontre en
  chemin : le resume Crossref contient des caracteres de controle, `json.loads` echoue en mode
  strict et fait croire a un DOI mort. Toujours parser avec `strict=False`.**
  **Detecteur de « formules de remplissage » : corrige dans le moteur le 14/09 (`955815d`).**
  « au cœur de » et « bien plus qu'un » retires (4 passages, 0 vrai positif), et un bug trouve
  en chemin : la liste comparait des tics ACCENTUES a un texte DESACCENTUE, six formules ne
  pouvaient jamais sortir. Version corrigee mesuree sur les 21 pages : 0 alerte.
- **Les 4 references de l'article melasma (01/09) confrontees a leur resume Europe PMC : justes.**
  Les chiffres « 36,4 % a 75 % » et « jusqu'a 30 % persistent, parfois dix ans plus tard » sont
  VERBATIM dans le resume de CCID.S488663. Les deux travaux IJMS disent bien ce que la page leur
  fait dire, sur la bonne nature de preuve (revue, puis cellules et peau). **Une seule reserve :
  la page attribue aux auteurs de DSS.0000000000005032 « les donnees se composent essentiellement
  de cas rapportes » ; le resume public dit « poorly researched » et ne montre pas cette phrase.
  Le fond est juste, l'attribution precise n'est pas verifiee.**
- ⚠️ **HYPOTHESE FAUSSE, corrigee par la mesure : /histamine-perimenopause NE decroche PAS.**
  Le rapport montrait la requete « histamine perimenopause » passant de la position 7.4 a 10.6 et
  j'ai cru a une regression de la page. Mesure GSC semaine par semaine sur 8 semaines : la PAGE
  tient entre 6.1 et 7.3 sans tendance, et ses impressions montent de 34 a 70. **Une position de
  requete sur 11 impressions est du bruit ; seule la position de la PAGE se lit.**
- **Les -16 % de clics ne sont pas un probleme de contenu.** Ils viennent de la requete de marque
  « virginie deconinck », 94 -> 64 impressions. Les impressions de sujet, elles, montent de 19 %.
- **Maillage : 0 orpheline, 0 sous-maillee.** Sur les 25 « occasions manquees », 10 pointent vers
  le seul article melasma : appliquer ce lot ferait entrer 10 liens d'un coup vers un article a
  17 impressions, exactement le remaniement que Google lit comme du bruit. Ne pas le faire.
- **/shbg : 76 impressions, 0 clic, position 8.2.** Formellement au-dessus du seuil, mais a cette
  position 76 impressions donnent 1 a 2 clics attendus : **0 est dans le bruit, ce n'est pas la
  preuve d'un mauvais titre.** Le seul manque reel et verifiable : le titre ne contient pas le mot
  « femme », present dans 3 des 5 requetes qui l'amenent (« shbg elevee femme », « shbg femme »,
  « shbg eleve femme »). Rien d'autre a y toucher. **Depasse le 14/09 : 131 impressions, 0 clic,
  le titre est prepare (voir audit du 14/09).**

## Audit du lundi 14/09/2026 (run cloud 34809323010, lance a la main a 05h21 UTC)

- **Pourquoi un run a la main** : a 07h20 Luxembourg le passage planifie n'etait pas parti (il
  part entre 09h et 10h30 UTC, mesure sur 6 jours). `workflow_dispatch` calcule les 4 rapports sur
  les memes 28 jours GSC et le meme site, sans email. L'email planifie du lundi arrive ensuite
  avec les memes chiffres. Aucun recalcul local.
- **Site : 0 erreur, 0 point a optimiser.** 21 pages, 29 liens, 6 images, 8 crawlers IA en 200.
  Rendu regarde a 375 px et desktop (accueil, histamine, article melasma) : aucun debordement,
  images chargees. Les 9 a 11 px mesures sont les surtitres capitales espacees, voulus.
- **AUCUNE page HTML n'a bouge depuis le 07/09** (`git diff --stat 7d21408..HEAD` vide).
- **LES 19 DOI DU SITE SONT MAINTENANT TOUS VERIFIES A LA SOURCE, resume contre affirmation :**
  4 `/shbg` (02/08, bloc DOI identique a l'octet), 4 melasma (07/09), 1 `/glp1` (01/09), et les
  **10 restants ouverts le 14/09 sur Europe PMC** : Kendall 2022 (7+11+10 femmes, keratinocytes),
  Pordab 2026 (38 femmes 40-61, 28 tirees au sort 12 semaines, 5 en echographie 8 semaines, plus
  de rougeurs a 0,247 %), He & Zhuo 2026 (revue, « shortage of rigorous human studies »),
  Brincat 1987 (69 non traitees + 37 sous hormones, collagene de la cuisse), Wang 2026 (in vitro
  et sous-cutane, topique a demontrer), Janus 2026 (revue, modeles in vivo), Hwang 2026
  (pharmacologie de reseau + toxicite dose unique rat), Lei 2026 (heterogeneite, petits
  effectifs), Zybul 2026 (DAO muqueuse contre circulante, limites du dosage serique), Valerieva
  2026 (mastocytes, permeabilite vasculaire, recommandations peri/post-menopause absentes).
  **Chaque description de source sur les pages dit ce que le resume dit.** Une seule nuance non
  tranchable sans le texte integral : sur `/regeneration-cellulaire`, « exploratoire » est
  attribue au volet echographique de Pordab ; dans le resume, le mot suit les resultats du volet
  tape-stripping (IL-1). Les deux volets font 5 femmes. Ne rien changer sur la foi d'un resume.
- **`/shbg` : 131 impressions, 0 clic, position 7,6.** La semaine derniere 76/0/8,2, « dans le
  bruit ». A 131 impressions en position 7,6, 3 a 4 clics etaient attendus : 0 ne l'est plus.
  Requetes reelles : « shbg elevee femme » 15, « shbg femme » 6, « shbg eleve femme » 6, et le
  titre ne contenait pas « femme ». **Prepare sur `optim-2026-09-14` (`9df4767`)** : « SHBG
  elevee chez la femme : ce que dit votre prise de sang » (58 car.), title + og + twitter +
  headline ensemble, dateModified/lastmod/date visible passes au 14/09. « ou basse » sort du
  titre (2 impressions sur « shbg faible femme »), reste dans la description. ATTEND « publie ».
- **Estrobolome : 103 impr., 1 clic, pos 9,1, « estrobolome definition » 48 impr.** Le titre est
  deja une definition ; a cette position 1 a 2 clics sont attendus. Rien a toucher.
- **Maillage : memes 25 occasions que le 07/09, 10 vers melasma.** Meme decision : non.
- **GEO : « est-ce que les soins dits regenerant cellulaire ont des preuves scientifiques ? »
  5 impr. en position 8,8**, c'est la seule question GEO deja a portee. `/regeneration-cellulaire`
  y repond en corps de texte ; un H2 mot pour mot est le geste GEO classique. Pas fait ce jour :
  un H2 de plus sur une page qui va bien est un remaniement, a decider avec Virginie.
- **Instagram dans Search Console : aucun CSV dans `~/Downloads` le 14/09.** A lui demander.
- **Piege local repare : `main` local avait diverge** (commit `35e6605`, doublon de `61f9f08`
  avec d'autres mots dans les commentaires, jamais pousse). Remis sur `origin/main`, le doublon
  garde sous la branche `stale-main-35e6605`. Toujours `git fetch` puis comparer avant d'ecrire.

## AUDIT RÉEL DES 21 PAGES, soir du 14/09/2026 (demandé par Virginie : « pas un audit par sondage »)

**Méthode, à reproduire chaque lundi (elle est dans le SKILL depuis ce soir) :** Chrome headless piloté
par DevTools (`scratchpad/capture.mjs`, à recréer au besoin : `Emulation.setDeviceMetricsOverride`
375x812 DPR 2 puis 1280x800, `.reveal` forcé visible, transitions coupées, `captureScreenshot` par
tranches de 1568 px). 280 captures relues, `innerText` des 21 pages lu de la première à la dernière
lettre. Plus un détecteur de conflits CSS (`cssclash.mjs` : classe déclarant un font-size dont
le calculé diffère). **Ce que le rapport du matin appelait « rendu regardé » (3 pages) n'avait rien
vu de ce qui suit.** **PUBLIÉ le 14/09 à 21h07 sur « correction alors. Fais-le. » de Virginie**, après lui avoir montré
4 panneaux avant/après (`~/Downloads/audit-site-14-09/`). Fusion `ea04dcf`, déploiement Netlify
`ready`, relu EN LIGNE : bloc de voix pleine largeur à 375 px, scores DunedinPACE à 36 px, titre
SHBG servi, 0 conflit CSS sur les 21 pages, 0 « transition hormonales ». Run cloud post-déploiement
34885410265 : 0 erreur, 0 point à optimiser, audit 0 point à corriger (le détecteur de tics ne crie
plus). **Réserve dite à Virginie** : l'espace ajouté sous le bandeau noir est un jugement de mise en
page, pas une casse ; si elle le préfère collé, on le retire.

- **Le bloc de voix (bandeau noir, disque, citation) était illisible sur iPhone sur les 16 pages
  piliers.** Section inline `padding:48px 80px` + grille `80px 1fr` gap 40 : colonne de texte de
  95 px, la citation en 20 lignes de trois mots, depuis le 15/06. Personne ne l'a vu en trois mois
  parce que personne n'a ouvert une page pilier à 375 px jusqu'en bas du bandeau.
- **`.content` avait `padding-top:0` depuis le premier commit** : le H2 collait au bandeau noir,
  desktop et mobile. Le bandeau a été ajouté après, personne n'a réajusté.
- **`.article p` écrasait 14 classes** (spécificité 0,1,1 contre 0,1,0) : scores DunedinPACE
  dessinés à 36 px rendus à 15 px, noms d'horloges à 13 px (plus petits que le texte courant),
  étiquettes à 13-15 px au lieu de 9. Sur toutes les pages à cartes.
- **Accueil, témoignages : carrousel de 215 px sur 375** (section inline `padding:120px 80px`).
- **Texte, 16 corrections**, les plus lourdes : `/perimenopause` portait trois vestiges d'un
  remplacement automatique périménopause → transition hormonale (« La transition hormonale est la
  période de transition hormonale », « symptômes de transition hormonales » x2, FAQ + JSON-LD) ;
  `/shbg` et `/nad` répétaient mot pour mot leur phrase d'intro dans le bloc de voix juste dessous ;
  `/shbg` disait « 1 à 3 % » puis « 1 à 2 % » dans le même paragraphe et sa référence Hammond
  n'avait ni revue ni DOI (J Endocrinol 2016, 10.1530/JOE-16-0070) ; `/glp1` prêtait à Neeland
  « non toxique » là où le résumé dit « adaptive » ; la FAQ de `/cellules-senescentes` parlait
  « d'essais cliniques publiés » pour un essai exploratoire de 13 participants ; l'accueil disait
  « 1 à 2 % par an dès 25 ans » contre « environ 1 % dès la vingtaine » sur `/collagene-peau` ;
  temps de lecture mélasma 8 min sur la carte, 7 sur l'article ; l'article glycémie affichait
  Août 2026 alors que la carte et `datePublished` disent juin.
- **Vérifié en local avant de proposer** : 0 conflit CSS restant, 104/104 réponses FAQ identiques
  à leur miroir JSON-LD, JSON-LD valides, captures mobile et desktop relues sur 4 pages corrigées.
- **Pas touché, à décider par Virginie** : les 4 pages sans bloc de sources qui citent quand même des études
  (`/peptides` Leyden 2002 = résumé de congrès, `/nad`, `/cellules-senescentes`, `/muscle`,
  `/age-biologique`) ; les pieds de page différents entre l'accueil et le reste ; l'ordre des cartes
  du blog (sept, août, juin, juillet). « 20K+ » sur l'accueil : 25 982 abonnés mesurés à l'API
  Instagram le 14/09, le chiffre reste vrai.
- **Ce qui n'est PAS un défaut, pour ne pas le rouvrir** : les gros espaces après les points dans
  les paragraphes (c'est la fonte Didact Gothic, espace de 6,8 px à 16 px, source à un seul
  espace) ; les 9-11 px mesurés sur les surtitres capitales ; la réponse FAQ de `/peptides` qui
  redit le corps (une FAQ se lit seule) ; l'image `leviers-hero` « cassée » en headless mobile
  (charge en 1 s dans le vrai navigateur, lazy-loading).
- **Externe revérifié le 14/09** : rétatrutide TRIUMPH-1 (2 339 participants, 28,3 % à 80 semaines,
  21/05/2026) et orforglipron (FDA, 01/04/2026), tels que `/glp1` les cite.

## Publication du 20/09/2026 (hors cycle, demande de Virginie, « publie » à 07h46)

- **Perte musculaire par décennie : « 3 à 5 % » → « 3 à 8 % »**, aligné sur la formation RCF
  (`piliers-rcf/espace-prive/protocole-1.html` et son miroir autoguidé, lus à la source : « À partir
  de 35 ans, une femme perd en moyenne 3 à 8 % de sa masse musculaire par décennie »). 4 occurrences,
  les seules du site (grep des 21 pages) : `/glp1` x3 (JSON-LD FAQPage, corps, FAQ visible, changées
  ENSEMBLE) et `/muscle-longevite-feminine` x1. `dateModified` + `lastmod` au 2026-09-20 sur les deux.
- **NON touché, sur consigne de Virginie : « jusqu'à 1 à 2 % par an après la ménopause » sur `/glp1`.**
  Pas vérifié dans cette recherche, à contrôler séparément si besoin. Compté intact : 3 avant, 3 après.
- **Limite dite** : la source classique du chiffre (Volpi 2004, PMID 15192443) n'a pas pu être ouverte
  en texte intégral, son résumé Europe PMC ne porte pas le chiffre. Correction fondée sur la cohérence
  avec la formation, pas sur une lecture de l'article.
- Fusion `d6a8e73`, Netlify `ready`, les deux pages relues EN LIGNE (0 « 3 à 5 », FAQ 4/4 et 5/5
  concordantes avec le JSON-LD, sitemap au 20/09). Run cloud post-déploiement 35492553743 : 0 erreur,
  0 point à optimiser. Aucune capture d'écran : changement d'un chiffre dans une phrase, pas de mise en page.

## Pour le prochain run (cycle de septembre 2026)

- **Sujet recommandé : une page SOMMEIL.** C'est le seul thème des domaines d'expertise RCF sans
  aucune page, et celui où le rapport preuve / concurrence éditoriale francophone est le plus
  favorable (méta-analyse de 11 ECR sur 973 femmes ménopausées, essai randomisé 2026 pile dans la
  cible d'âge avec 53,6 ans de moyenne, deux molécules non hormonales homologuées avec bénéfice
  sommeil documenté). Revérifier la science le jour même avant d'écrire.
- **Mises à jour scientifiques identifiées le 01/08, par valeur décroissante** : `peptides` (vote du
  comité FDA du 24/07/2026, non contraignant, contre l'avis des scientifiques de l'agence, et 6 des 8
  membres récemment nommés exploitent des cliniques de peptides ; plus le conflit d'intérêts sur le
  chiffre GHK-Cu) ; `inflammaging` (non-universalité, *Nature Aging* juillet 2025) ; `glp1` (chiffres
  de l'essai BELIEVE, *Nature Medicine* 2026) ; `perimenopause` (le paysage thérapeutique a bougé
  quatre fois en neuf mois et la page n'en dit rien) ; `collagene-peau` (le collagène oral en
  complément n'est traité nulle part, alors que c'est la question numéro un des lectrices).
- **Frontière gratuit/payant, point à trancher** : l'ordre des leviers est reconstituable en agrégeant
  quatre endroits (accueil, article des 4 leviers, PDF). Le point de coupe le moins coûteux est
  l'article des 4 leviers, qui est en `noindex` donc sans enjeu SEO.
- **Maillage restant** : `peptides` (0 entrant, 0 sortant en prose), `biohacking-feminin` (0 sortant
  alors qu'elle est parente de 5 fils d'Ariane), `graisse-abdominale`, `cellules-senescentes` et
  `glp1` (0 sortant chacune).
- **GEO** : aucune citation vers une source primaire sur tout le site (0 occurrence de pubmed, doi.org,
  ncbi, nih.gov). Poser 2 à 3 liens sources sur les pages aux affirmations les plus fortes, pas partout.
  Et deux nœuds `Person` concurrents dans `a-propos.html`, sans `@id`, à fusionner.

## SOIRÉE DU 01/09/2026 : ce qui a été tranché, et ce qui reste

**Qui fait quoi (décision de Virginie).** La mise à jour du site est au VEILLEUR
`monitoring-site-public-vdck`, à lui seul. `cycle-editorial-mensuel` ne fait plus que l'article du
mois et son raccordement. Ses mots : « C'est uniquement toi qui es responsable de la mise à jour de
mon site. L'autre session est juste responsable de créer un article de blog par mois, rien d'autre. »
Les deux SKILL.md ont été corrigés en conséquence le soir même.

**Le nom de domaine : SUJET CLOS, ne plus jamais le remonter.** Il est en renouvellement automatique
chez OVH. Le moteur criait dès 45 jours avant l'échéance, six semaines par an. `monitoring.py`
corrigé sur `main` (`61f9f08`) : palier d'alerte supprimé, filet abaissé de 14 à 3 jours.
**Note du 20/09/2026 (filet quotidien) :** le run du 19/09 mesure « valide encore 4 jours, expire le
24/09 ». Le moteur ouvre une Issue à `jours < 3`, donc le 22/09 et le 23/09 SI OVH n'a pas encore
repoussé la date (OVH renouvelle dans la semaine qui précède). Conduite à tenir ce jour-là, sans
rouvrir le sujet : interroger RDAP (`curl -s https://rdap.org/domain/virginiedeconinck.com`) ; si
l'expiration est passée à 2027, l'Issue est périmée, proposer sa fermeture en une ligne ; si la date
n'a pas bougé le 23/09 au soir, c'est le SEUL cas où l'on alerte Virginie. Tout ça est dans le
rapport de surveillance d'hier, rien n'a été recalculé ici.
**21/09/2026, 19h41 :** l'Issue #9 s'est ouverte au run de 10h34 UTC (2,86 jours arrondis à 2). RDAP registre
(Verisign) ET registrar (OVH) interrogés à 17h41 UTC : expiration toujours au 24/09/2026 09h21, pas encore
renouvelé, statuts normaux (delete/transfer prohibited), DNS OVH intacts. Remonté à Virginie avec la seule
preuve qui compte : l'état du renouvellement automatique dans son espace OVH. Le moteur rouvrira une Issue
le 22 et le 23/09 tant que la date n'a pas bougé : c'est le filet voulu, pas une panne.
**21/09, 19h55 : RENOUVELÉ CÔTÉ OVH.** Capture de l'espace client envoyée par Virginie : « Date d'expiration
24 sept. 2027 », fréquence « tous les ans », statut Enregistré / Actif. Le registre Verisign, réinterrogé à
17h55 UTC, affiche ENCORE 2026 : OVH pousse la commande au registre à l'échéance, pas avant. Donc les
Issues des 22-23/09 seront des faux positifs à fermer sans un mot ; ne rouvrir que si le registre
affiche toujours 2026 le 25/09.
**23/09/2026 : LE MOTEUR EST CORRIGE, sujet clos pour de bon (commit `5215059`, fusionne sur `main`
sur « publie » de Virginie).** Les Issues #9, #10 et #11 (21, 22, 23/09) etaient TROIS fausses alertes
d'affilee pour la meme cause, et les runs passaient en rouge avec elles : trois emails par jour pour
un domaine qui va bien. Cause de fond : le moteur lit le REGISTRE (RDAP Verisign), or OVH ne lui pousse
le renouvellement qu'a l'echeance. Avant l'echeance, le moteur ne peut donc PAS distinguer un domaine
renouvele d'un domaine abandonne, et tout seuil positif fabrique du bruit garanti, plusieurs jours de
suite, une fois par an. Seuil passe de `jours < 3` a `jours < 0` (expiration reellement depassee et non
repoussee), message reecrit (il affirmait « le renouvellement automatique n'a pas eu lieu », ce qu'il ne
mesurait pas). Simule sur les vraies dates : rien les 21 au 24/09, alerte le 25/09 seulement si OVH n'a
pas paye, rien une fois la date a 2027. Run de controle 35847610678 : 0 erreur, 0 point a optimiser.
Les 3 Issues fermees avec l'explication. **Ne jamais remettre de seuil positif sur ce controle.**

**Les deux titres à réécrire : ABANDONNÉ APRÈS MESURE, et c'est le bon geste.** Le rapport désignait
`/biohacking-feminin` (51 impr, 1 clic) et `/resistance-insuline` (31 impr, 0 clic) comme des pages à
retitrer. Une mesure ajoutée au moteur ce soir (`27e7a72`, bloc « SUR QUOI CES PAGES SORTENT ») montre
que la demande derrière n'existe pas : 6 des 51 impressions de biohacking sont sur le nom de Virginie,
3 sur une requête de veille, et `/resistance-insuline` n'a AUCUNE requête isolée. Les retitrer, c'était
inventer à quoi elles répondent. **Ne pas rouvrir ce chantier sans une demande mesurée.**

**Ce que Virginie a dit sur le niveau de détail.** Les micro-corrections (un effectif de 5 au lieu de
38, une décimale, une virgule) se vérifient AVANT d'écrire, en silence. Elles ne font jamais l'objet
d'un rapport : « c'est des petits détails qui ne vont pas enlever de la crédibilité à ce que je
raconte ». Ce jour-là, 50 % des lignes du lot n'étaient qu'une virgule devant « et » retirée, et deux
« faits faux corrigés » portaient sur du texte qui n'avait JAMAIS été publié.

**LA PISTE, et elle est unique.** `/histamine-perimenopause`, position 10.3 sur « histamine
périménopause », meilleur taux de clic du site. C'est la seule veine où gagner des places rapporte.
Et les 4 questions GEO réellement tapées, dont « pourquoi ma peau est plus sensible aux soins depuis
que j'ai passé 40 ans ? » : la réponse EXISTE déjà sur `/collagene-peau` et sort quand même en
position 87. Comprendre pourquoi est le prochain vrai sujet.

**Chantier proposé, non tranché : l'incarnation des pages.** Mesuré page par page le 01/09 : le « je »
des pages piliers est interchangeable (« À un moment donné, ma peau a changé »), sans date ni chiffre.
`/graisse-abdominale` n'a aucun vécu, seulement des CTA. `/perimenopause` est la seule avec un fait daté
(« les premières fluctuations à 38 ans »). Le 39,7 de TruDiagnostic n'est sur AUCUNE page pilier.
Commencer par 3 pages (histamine, périménopause, collagène), jamais par les 20 : modifier tout un site
qui va bien produit du bruit que Google traite comme tel.

## Filet quotidien du 24/09/2026 (05h20 UTC) : le jour J de l'echeance du domaine

Les trois controles du filet sont normaux : dernier run termine **success** (35847610678, run de
controle du 23/09 a 10h14 UTC, il y a 19 h), **0 Issue ouverte**, accueil charge en 200 avec son
contenu reel (title servi, 1 seul H1 « Virginie Deconinck », canonical, `index, follow`,
« Mis a jour en septembre 2026 »). Pas de rattrapage editorial : `nextPlanned` = 2026-10-01.
`choix-sujet-article-mensuel` est armee et part aujourd'hui a 06h39 UTC : le sujet d'octobre se
decide avec Virginie ce matin, ce n'est pas mon travail. Rien remonte a Virginie, comme prevu.

⚠️ **Prevision a verifier demain, PAS une alerte : aujourd'hui est le jour exact de l'echeance.**
RDAP interroge a 05h21 UTC, registre Verisign ET registrar OVH : expiration **2026-09-24T07:21:11Z**,
soit 09h21 Luxembourg, toujours en 2026, statuts normaux. Or le run planifie part entre 09h et
10h30 UTC, donc **apres** l'heure d'expiration. Avec le seuil corrige hier (`jours < 0`), si OVH n'a
pas encore pousse le renouvellement au registre a cette minute-la, le moteur mesurera une expiration
depassee et ouvrira une Issue : ce serait la **4e fausse alerte** du meme mecanisme, le domaine etant
renouve chez OVH (capture de son espace client du 21/09 : « Date d'expiration 24 sept. 2027 »,
statut Enregistre / Actif).
**Conduite a tenir demain, sans rouvrir le sujet avec Virginie :** reinterroger RDAP. Si le registre
affiche 2027, l'Issue eventuelle est perime, on la ferme sans un mot. Si le registre affiche ENCORE
2026 le 25/09, c'est le seul cas ou on alerte.
**Correctif du moteur volontairement NON fait aujourd'hui.** La grace a ajouter serait d'attendre
24 h apres l'expiration avant d'alerter (le temps que le registrar pousse au registre), jamais un
seuil positif. Mais je ne corrige pas sur une hypothese : si l'Issue s'ouvre ce matin, la mesure
existe et on propose la grace demain ; si elle ne s'ouvre pas, le moteur est bon et il n'y a rien
a faire. Fabriquer l'optimisation avant la mesure, c'est exactement ce que la section 4 interdit.

## Filet quotidien du 25/09/2026 (11h42 UTC) : la prevision d'hier s'est realisee

- **Issue #12 (24/09, run 35983537418) = 4e fausse alerte domaine, PERIMEE.** RDAP Verisign
  interroge a 11h42 UTC : expiration **2027-09-24**, « last changed » **2026-09-25T08:06:40Z**.
  Le registre a donc ete mis a jour **25 h apres** l'echeance (24/09 07h21 UTC). Run du jour
  36122054899 : success, 0 erreur, 0 point a optimiser, « valide encore 363 jours ». Accueil charge
  a 11h42 UTC : title, H1 « Virginie Deconinck », « Mis a jour en septembre 2026 ».
- **Correctif PUBLIE sur `main` (`d76387c`) sur « publie » de Virginie le 25/09**, run cloud de controle 36132629884 sur ce commit : success, 0 erreur, domaine a 363 jours. Issue #12 FERMEE sur sa demande. Detail du correctif : alerte seulement
  48 h apres l'echeance REELLE (heure comprise ; la date etait tronquee au jour, donc le moteur criait
  des minuit le jour J). Simule sur les vraies dates : rien le 24/09 ni le 25/09 matin, alerte le 26/09
  si le registre n'a pas bouge.
- ~~cycle-log.json modifie non commite~~ PERIME, releve le 27/09 : la modification (sujet d'octobre
  « Sommeil ») est commitee sur la branche `cycle-2026-10` (`fcf30c1` article, `5720adf` GO de
  Virginie pour publication le 01/10 au matin). `main` ne la porte pas encore, c'est normal.

## Filet quotidien du 27/09/2026 (05h16 UTC, dimanche)

Normal, rien remonte : run planifie 36233773657 du 26/09 09h46 UTC en success (19 h), 0 Issue
ouverte, accueil charge (title, 1 H1 « Virginie Deconinck », `index, follow`, « Mis a jour en
septembre 2026 »). Pas de rattrapage : `nextPlanned` 2026-10-01, `cycleEnCours` vide.
- **25/09, alerte Search Console « Page de profil » (email du 24/09) : CORRIGEE ET PUBLIEE** (`c15d2ca`,
  sur « publie » de Virginie). `/a-propos` : `dateModified` du ProfilePage passe de `2026-09-14` a
  `2026-09-14T21:19:42+02:00` (heure reelle du dernier commit de la page ; doc Google ProfilePage =
  DateTime). Date du jour ECARTEE, question de Virginie : rien du contenu ne change, et le `lastmod`
  du sitemap reste au 14/09. Controle ajoute a `monitoring.py` (ALERTE si ProfilePage sans heure).
  Relu en ligne a 12h37 UTC ; run cloud 36136386604 sur ce commit : 0 erreur, 0 point a optimiser.
  Validation lancee par Virginie dans Search Console le 25/09 (non lisible par l API) : guetter son email de resultat.

## Audit du lundi 28/09/2026 (run cloud 36381213410 lance a la main a 05h16 UTC, 4 rapports sur 4)

- **Site : 0 erreur, 0 point a optimiser.** Les 20 DOI « a relire » sont ceux verifies a la source
  le 14/09 : diff cible sur les lignes de reference depuis `ea04dcf`, **aucune** n'a bouge. Clos.
- **GSC page par page, 8 semaines (API, 28/09) :** `/histamine` MONTE (pos 6,0 -> 4,9 puis 5,4,
  91 impr et 5 clics la derniere semaine) ; le « 14 -> 3 impr » du rapport est une requete isolee,
  du bruit. `/shbg` : nouveau titre du 14/09 = 0 clic sur 104 impr avant, 3 sur 91 apres. Il marche.
  Estrobolome : « estrobolome definition » 89 impr, 0 clic, pos 8,3, page en progression (10 -> 7).
  Titre deja une definition : **on attend une semaine** ; si > 150 impr et toujours 0 clic, proposer
  « definition » dans le titre (meme logique que SHBG le 14/09).
- **La question GEO « soins regenerant cellulaire preuves » a DEJA son H2 mot pour mot** sur
  `/regeneration-cellulaire` (et sa FAQ). La ligne du 14/09 « pas fait » est perimee.
- **Maillage : memes 25 occasions, 10 vers melasma. Meme decision : non.**
- **Lecture integrale des 21 textes + rendu 375/1280 des 21 pages (433 tranches, regardees en
  planches de 6) : prepare sur `optim-2026-09-28` (`18e0739`), ATTEND « publie » :**
  1. `/peptides` : « certains ont ete retires de listes restrictives, signalant une evolution du
     regard reglementaire » etait FAUX sur le fond. Orrick 16/04/2026 : les 12 peptides sont sortis
     de la Categorie 2 parce que les demandeurs ont RETIRE leur dossier, pas apres reevaluation ;
     Mintz 29/07/2026 : comite consultatif pour 6 sur 7 contre l'avis des scientifiques de la FDA,
     vote non contraignant. Reecrit.
  2. `/cellules-senescentes` x3 (corps, FAQ, JSON-LD) : « rapamycine inaccessible meme sur
     prescription » etait faux : Hyftor (sirolimus gel) autorise dans l'UE le 15/05/2023 (EMA),
     pour l'angiofibrome de la sclerose tubereuse. Reformule : aucune autorisation cosmetique.
  3. `/graisse-abdominale` : les 4 intitules de « la boucle auto-entretenue » etaient NOIR SUR NOIR
     (contraste 1,00) depuis le 15/05 : `.article p strong` ecrasait `.loop-box strong`.
  4. `/glp1` : « 15-60% » dessine en 48-77 px dore, rendu en 15 px gris (`.article p` ecrasait
     `.stat-number`). Accueil : numeros I a VI dessines dores, rendus gris (`.science-item p`).
  5. 495 espaces ordinaires avant : ; ? ! » remplaces par des insecables sur les 21 pages : le « : »
     tombait seul a la ligne dans 6 titres sur iPhone (muscle, regeneration, graisse, glp1, shbg...).
  Dates : `dateModified`/`lastmod` au 28/09 sur peptides et cellules-senescentes seulement (contenu).
  Captures avant/apres dans `~/Downloads/audit-site-28-09/`, scripts dans `.../outils/`.
  Fusion testee avec `cycle-2026-10` (Sommeil) : aucun conflit. **L'article Sommeil n'a pas les
  insecables** : a reprendre apres sa publication, pas avant (sa branche appartient au cycle).
- **Lecons d'outil, pour le prochain lundi.** (a) Le detecteur de conflits CSS du 14/09 ne testait
  que les tailles en px : il ratait `clamp()` et toutes les COULEURS. Version corrigee = `clash2.mjs`
  (classe seule, taille ET couleur, valeur declaree calculee par une sonde). (b) Un detecteur de
  CONTRASTE (texte < 2:1 sur son fond) a trouve la boucle noire que 280 captures du 14/09 n'avaient
  pas vue : a garder. (c) Le detecteur de « ponctuation seule a la ligne » donne de faux positifs
  apres correction : la capture fait foi, pas lui. (d) Capturer SANS couper les animations `fadeUp`
  des titres les laisse a opacite 0 en haut de page : forcer `animation-duration` court, pas `none`.
- **DECISIONS DE VIRGINIE LE 30/09, a ne pas rouvrir :**
  - **Rapamycine `/cellules-senescentes` : ON LAISSE « inaccessible meme sur prescription ».** Son
    raisonnement : la seule autorisation europeenne vise une maladie si rare qu'aucun medecin ne la
    prescrira pour un usage anti-age, donc c'est inaccessible EN PRATIQUE. Retire de la branche.
  - **Peptides : pas convaincue par ma reecriture.** Phrase remise telle qu'en ligne. Ne pas la
    reproposer sans element nouveau.
  - Boucle graisse abdominale, 15-60 % glp1, numeros I-VI : GO de correction.
  - SHBG : GO pour aligner. Fait sur la branche (`carte + FAQ + JSON-LD`, 8/8 FAQ = miroir,
    `dateModified`/`lastmod` au 30/09).
  - Tout attend encore son « publie » sur la version exacte.
- **Ses emails d'echec GitHub quotidiens (verifie le 30/09) :** site public = 4 echecs du 21 au
  24/09, tous la fausse alerte domaine, 0 depuis le 25/09. Le reste vient de `vdck-automations`,
  workflow « Monitoring pipeline RCF » : 22 echecs sur 22 depuis le 16/09, VOLONTAIRES (2 FAIL
  Brevo non traites), hors perimetre du site, remonte a Virginie avec proposition.
- **Non touche, a proposer seulement :** `/shbg` dit elle-meme que « l'insuline freine la SHBG »
  est imprecis (c'est la lipogenese hepatique), mais sa carte et sa FAQ (lue par les IA) le disent
  encore tel quel. `seo-geo.py` classe « qu'est ce que s.h.b.g dans une prise de sang » en terrain
  non couvert (les points cassent le mot) alors que la FAQ exacte existe : correctif moteur a faire.
- **Instagram dans Search Console : aucun CSV neuf dans `~/Downloads`** (dernier : 2026-08-30.csv).
- **30/09, 07h50 : emails d'echec RCF traites sur ordre de Virginie.** (1) Les 5 contacts orphelins
  SUPPRIMES de Brevo (4 adresses mal tapees de juillet + son test `+testvp30`), relecture API = 404.
  (2) `vdck-automations/monitoring_pipeline.py` (`1b705a5`) : liste 16 comptee comme protection,
  Melodie reste hors de toute sequence pendant le test Ventre Plat. Run manuel 36674341908 :
  C-ACHAT-NU et C-ORPHELINE ne sortent plus ; seul F-SILENCE, parce que je l'ai lance a 07h39,
  avant le 1er passage de Candidatures (GitHub le retarde de plusieurs heures). 14 controles
  planifies precedents : jamais de F-SILENCE. **A verifier au filet du 01/10 : le verdict du
  controle RCF planifie du 30/09 au soir doit etre 0 FAIL** (`gh run list -R
  virginiedeconinck/vdck-automations --workflow monitoring.yml`). Sinon, le dire a Virginie.
- **PUBLIE le 30/09 a 08h08 sur « publie » de Virginie** (fusion `90467d7`). En ligne a 08h09.
  Verifie EN LIGNE : 0 conflit de style et 0 texte illisible sur les 21 pages (375 et 1280),
  boucle graisse blanc sur noir, 15-60 % en 48 px dore, numeros I-VI dores, SHBG carte+FAQ alignees
  (0 ancienne formule, FAQ = miroir 8/8, dateModified 30/09), peptides et rapamycine inchanges,
  sitemap 21 URLs. Capture `~/Downloads/audit-site-28-09/6-EN-LIGNE-30-09-iphone.png`.
  Run cloud 36676802471 : 0 erreur ; les 2 « a corriger » = DOI melasma en HTTP 429 Crossref,
  reinterroges a la main : les deux EXISTENT. Bruit passager, rien a faire.

## Filet quotidien du 01/10/2026 (05h16 UTC, jour du cycle d'octobre)

Site normal, rien a dire sur lui : run planifie 36706031696 du 30/09 11h02 UTC en success (18 h),
0 Issue ouverte, accueil charge a 05h17 UTC (title, 1 H1 « Virginie Deconinck », `index, follow`,
« Mis a jour en septembre 2026 »). Pas de rattrapage : aujourd'hui EST `nextPlanned`, le cycle
appartient a `cycle-editorial-mensuel` (article Sommeil, branche `cycle-2026-10`).
- **Controle RCF du 30/09 au soir : ENCORE 1 FAIL, la suppression du 30/09 ne tient pas.**
  Runs 36717767961 (12h53 UTC) et 36776101571 (20h56 UTC) : C-ORPHELINE, 4 adresses mal tapees
  (sonia.hous@gmail.c, armonie76@outlook.comnatfb20, ilnolo@hotmail, jesscot@hot). API Brevo lue a
  05h20 UTC : contacts 3342-3344 etc. RECREES le 30/09 a 11h17 UTC, retouches le 01/10 a 05h06 UTC,
  `listIds` vide. Les deux heures tombent dans le job « Emails quotidiens RCF » (runs 36707528557 et
  36818134534). **Mecanisme lu dans `drip_engine.py`** : le drip relit les soumissions du quiz sur
  Netlify (l.194), voit ces 4 adresses absentes de Brevo donc « nouvelles », les cree avec la liste 3
  (l.223), l'envoi J0 prend un 400 « not valid », `echec_envoi()` les retire de la liste 3, elles
  redeviennent orphelines. Boucle a chaque run (« 4 nouveaux », « J 0 : 4 » chaque matin).
  Supprimer dans Brevo est donc inutile tant que la source Netlify les porte. Correctif a faire dans
  `vdck-automations` (hors perimetre du veilleur, non touche) : le drip doit ecarter AVANT creation
  une adresse syntaxiquement invalide, ou le monitoring ne doit pas compter un contact dont l'adresse
  est refusee par Brevo. Remonte a Virginie le 01/10.

## 02/10/2026, 07h05 : l'article Sommeil est EN 404 depuis sa publication, par ma faute

- **Issue #13 (run 36855614790 du 01/10 11h28 UTC)** : `/blog/sommeil-menopause-reveils-nocturnes`
  existe sur `main` (742e374, 01/10 07h52m14) mais renvoie 404. Recharge le 02/10 a 05h03 UTC : TOUJOURS
  404, absent du sitemap en ligne. API Netlify : dernier deploiement = 90467d7 du 30/09, AUCUN depuis.
- **Cause, MESUREE le 02/10 (remplace ma premiere version, fausse)** : la liaison GitHub vers Netlify
  FONCTIONNE. Chaque push sur `main` depuis le 30/09 a ete croise avec la liste des deploiements Netlify
  (API) : TOUS les pushes non deployes avaient `[skip netlify]` dans le message du commit de tete
  (0ee7ba2, 1c47e56, e29c15c, bcdcd51, 0d34a61, f26d7d7) ET ma relance `f989be4` aussi : son message
  CITAIT le texte « [skip netlify] » pour decrire la panne, Netlify l'a lu comme une consigne. Aucun
  push sans ce texte n'a ete ignore. Le webhook n'est pas en cause.
- **Deux regles qui en sortent** : (1) un commit qui suit une publication dans le MEME push ne porte
  jamais `[skip netlify]` : soit on pousse la publication seule et on attend le `ready`, soit on retire
  le skip ; (2) ne JAMAIS ecrire la chaine `[skip netlify]` (ni `[skip ci]`, `[netlify skip]`) dans un
  message de commit qui doit deployer, meme pour en parler. Controle avant push :
  `git log -1 --format=%B | grep -i 'skip'` doit etre vide pour un commit de publication.
- **Deploiement en DOUBLE le 02/10** : deux sessions ont chacune lance un build API (05h04 et 05h09 UTC,
  meme commit 989bb78). Un credit perdu. Une seule session publie : celle du cycle si un cycle est en cours.
- **Contenu a deployer verifie** : article, vignette, photo, llms.txt IDENTIQUES a l'octet a `bc40a96`
  (version du GO de Virginie du 25/09) ; lien `/perimenopause` issu de la meme branche ; le reste est
  deja en ligne depuis le 30/09. Build relance par l'API Netlify le 02/10 a 05h09 UTC sur autorisation explicite de
  Virginie en chat : deploiement `ready` sur 989bb78. Verifie EN LIGNE : article 200, title et H1 servis,
  `index, follow`, canonical, sitemap 22 URLs, carte du blog, lien /perimenopause, photo et vignette 200 ;
  rendu 1280 et 375 (emulation iPhone : largeur 375, 0 element qui deborde).
  ⚠️ Capture `--window-size=375` de Chrome headless = FAUX debordement (Chrome impose une fenetre plus
  large) : meme coupure sur melasma, valide. Toujours emuler (setDeviceMetricsOverride ou panneau). `cycleEnCours` reste pose (expire le 01/10 11h34)
  et `lastCycleMonth` a 2026-09 : a solder par la tache du cycle une fois l'article en ligne.
- **vdck-automations `54a49a1`, sur « corrige » de Virginie** : le drip ignore les adresses impossibles
  (plus de recreation), C-ORPHELINE ne les compte plus. Run simulation 36967057440 : « 0 nouveaux »,
  4 ignorees ; monitoring 36967054993 : C-ORPHELINE ne sort plus. Son seul FAIL = F-RUN, la panne
  ci-dessus. Les 4 contacts restent dans Brevo, sans liste, inoffensifs.
- **RESOLU le 02/10 a 07h04** : sur « deploie » de Virginie, build lance par l'API Netlify (deploiement
  `6abf3b5918ac7c4f9f353f1f`, commit `989bb78`, ready). Relu EN LIGNE : article 200, HTML identique a
  `bc40a96`, photo webp 121 Ko, vignette 99 Ko, sitemap, /blog/, llms.txt, /perimenopause OK, captures 390
  et 1280 px. Cycle d'octobre solde : `lastCycleMonth` 2026-10, `nextPlanned` 2026-11-01, verrou leve.

## Audit du lundi 05/10/2026 (run cloud 37267046956 lance a la main a 05h16 UTC, 4 rapports sur 4)

- **Site : 0 erreur.** 3 « a optimiser » = 3 DOI de l'article sommeil en HTTP 403 via doi.org
  (JAMA, Menopause/LWW bloquent les robots). Les 7 references de l'article ouvertes sur Europe PMC
  et PubMed le 05/10 : **toutes disent ce que l'article leur fait dire** (SWAN 2017 : 37,9 / 28,4 /
  18,4 / 15,3 % ; SWAN 2026 : 2 066 femmes, odds doubles, anxiete parmi les plus forts predicteurs ;
  NHANES : 36 % contre 53 %, 29,76 % via la graisse viscerale ; TCC-I SMD -1,01 sur 11 ECR ;
  THM SMD -0,13, transdermique et oestrogene + progesterone meilleurs ; progesterone au coucher
  sommeil percu P=0,005 ; elinzanetant OASIS). Clos, ne pas refaire.
- **Angle mort du moteur trouve en chemin** : `audit-hebdo.py` ne lisait les DOI que dans le texte
  visible ; l'article sommeil les range dans des liens, donc 0 reference controlee. Corrige (DOI lus
  aussi dans les `href` doi.org, mesure 0 -> 7 sans doublon sur /shbg). Et le correctif « s.h.b.g »
  de `seo-geo.py` promis le 28/09 est fait. Les deux sur `optim-2026-10-05` (`9c013e4`).
- **Article sommeil : « Google ne reconnait pas cette URL », JAMAIS EXPLOREE** au 05/10 (publie le
  02/10). Rien a retoucher : le seul levier est la demande d'indexation manuelle dans Search Console,
  a demander a Virginie (comme pour melasma le 01/09).
- **Lecture integrale des 22 textes + rendu 375/1280 des 22 pages (452 tranches, 48 planches)** :
  0 debordement, 0 image cassee, 0 conflit CSS. Contraste < 2 sur `.pillar-num` (01-04 de l'accueil) :
  numeros decoratifs voulus, PAS un defaut, ne pas rouvrir.
- **Prepare sur `optim-2026-10-05` (`528e664`), ATTEND « publie »** :
  1. `/resistance-insuline` disait encore « l'insuline fait chuter la SHBG », le raccourci que `/shbg`
     qualifie elle-meme d'imprecis (meme logique que le GO du 30/09 sur la carte SHBG). Seule
     occurrence du site (grep). dateModified/lastmod/date visible au 05/10, octobre 2026.
  2. `/glp1` : depuis le correctif du 30/09 le « 15-60% » est rendu a sa vraie taille (77 px) et se
     coupe en « 15- / 60% » en desktop (colonne 1fr trop etroite). `white-space:nowrap` + colonne
     `auto` au-dessus de 900 px seulement : mesure 1 ligne a 1280 et 901, mobile IDENTIQUE.
     Piege evite : sans la media query, le mobile passait en 2 colonnes. Preuve :
     `~/Downloads/audit-site-05-10/glp1-15-60-avant-apres-desktop.png`.
  3. Estrobolome : la regle du 28/09 (« > 150 impr. et 0 clic -> definition dans le titre ») est
     atteinte : famille de requetes estrobolome 186 impr. sur 5 semaines (7, 23, 25, 22, 43, 73),
     0 clic, position 7 a 8. Titre « Estrobolome : definition et role sur vos oestrogenes » (51 car.),
     title + og + twitter + headline + headline du JSON-LD de /blog/, dateModified/lastmod 05/10.
- **A dire, pas prepare** : TRIUMPH-1 publie dans le NEJM le 29/09/2026 (DOI 10.1056/NEJMoa2604169,
  PMID 42814954) : -25,0 % a 12 mg en intention de traiter (le 28,3 % de la page est l'estimand
  d'efficacite du communique de mai). `/glp1` cite encore le communique et dit « composition
  corporelle non publiee » : le resume NEJM n'en parle pas, texte integral non lu. Decision a Virginie.
- Ordre des cartes du blog (oct, sept, aout, JUIN, JUILLET) : toujours la, toujours a sa decision
  (note du 14/09).
- Instagram dans Search Console : aucun CSV neuf dans `~/Downloads` au 05/10.

## Audit du lundi 12/10/2026 (run cloud 38207204502 lance a la main a 05h16 UTC, 4 rapports sur 4)

- **Filet : normal.** 7 runs planifies du 05 au 11/10 en success, 0 Issue ouverte, accueil charge
  a 05h16 UTC (title, H1, `index, follow`). Aucune page HTML n'a bouge sur `main` depuis le 05/10.
- **Site : 0 erreur.** Les 3 « a optimiser » = DOI de l'article sommeil en 403 via doi.org (deja
  verifies le 05/10). Les 5 DOI « non tranches (429) » sont les memes qu'avant, tous existants.
  Les 15 « a relire » : blocs de references inchanges depuis le 14/09 (aucun commit de page). Clos.
- **Rendu 375/1280 des 22 pages (452 tranches, 48 planches regardees) + lecture integrale des 22
  textes** : 0 debordement, 0 image cassee, 0 conflit CSS, contraste < 2 seulement sur `.pillar-num`
  (voulu). Rien de nouveau, hors le reliquat ci-dessous. Le « 15- / 60% » coupe en desktop sur /glp1
  est toujours en ligne : sa correction attend sur `optim-2026-10-05`.
- **Article sommeil : toujours « Detectee, actuellement non indexee », sans `lastCrawlTime`** (API
  interrogee a 05h20 UTC), 10 jours apres publication. Le seul levier : demande d'indexation
  manuelle dans Search Console, par Virginie. Lui demander si elle l'a faite.
- **Bug du moteur trouve en chemin, corrige sur `optim-2026-10-12` (`1638c6e`, pousse depuis sur
  origin, verifie le 19/10 par `git branch -a`)** : quand l'API d'inspection renvoie une erreur (500
  ce matin), `seo-geo.py` ecrivait « [JAMAIS EXPLOREE] » et comptait la page comme jamais exploree.
  Ce matin c'etait vrai par hasard. Desormais : 3 essais sur erreur 5xx, puis « ETAT INCONNU » et
  une ligne « non mesuree, rien a conclure ». Logique testee sur les 4 cas.
- **Reliquat du 28/09 fait sur la meme branche** : 22 espaces ordinaires avant : ; ? ! dans l'article
  sommeil + 1 sur sa carte du blog, passes en `&nbsp;` (convention de `18e0739`, texte visible
  seulement, JSON-LD et meta intacts, pas de changement de date). Rendu local 375 : meme hauteur,
  memes mots, 0 espace ordinaire restant. Aucun orphelin n'etait visible dans les captures en ligne :
  c'est un alignement, pas une casse. Fusion testee avec `optim-2026-10-05` : aucun conflit.
- **GSC page par page, 8 semaines** : /histamine stable (pos 5,4-5,5, 3 a 5 clics/sem) ; estrobolome
  monte (120 impr. la semaine du 02/10, pos 6,8-7,5, 0 a 2 clics) : renforce le titre prepare le
  05/10 ; /regeneration-cellulaire 0 clic sur ~430 impr. mais en position 11-19 : probleme de rang,
  pas de titre, rien a faire ; /resistance-insuline 11-25 impr./sem, bruit.
- **Attend toujours Virginie** : « publie » sur `optim-2026-10-05` (une semaine) et sur
  `optim-2026-10-12` ; TRIUMPH-1 dans le NEJM (`/glp1` cite encore le communique de mai) ; ordre des
  cartes du blog. Instagram dans Search Console : aucun CSV neuf au 12/10 (dernier : 30/08).
- **12/10 au soir : indexation de l'article sommeil DEMANDEE par Virginie dans Search Console.**
  Juste avant (18h40), l'API repondait « Google ne reconnait pas cette URL », sans `lastCrawlTime`.
  A controler au prochain lundi : `lastCrawlTime` doit apparaitre.

## Audit du lundi 19/10/2026 (run cloud 39203729932 lance a la main a 05h16 UTC, 4 rapports sur 4)

- **Filet : normal.** 7 runs planifies du 12 au 18/10 en success, 0 Issue ouverte, accueil charge a
  05h16 UTC (title, H1, `index, follow`). Aucune page HTML n'a bouge sur `main` depuis le 05/10.
- **Site : 0 erreur.** Les 3 « a optimiser » = DOI sommeil en 403 (deja verifies le 05/10). Les 20
  « a relire » : blocs de references inchanges depuis le 14/09. Clos.
- **Article sommeil : INDEXE.** API urlInspection a 05h30 UTC : « Envoyee et indexee »,
  `lastCrawlTime` 2026-10-12T17:01:21Z, soit juste apres la demande manuelle de Virginie. Clos.
- **Rendu 375/1280 des 22 pages (452 tranches, 44 planches regardees) + lecture integrale des 22
  textes (innerText, 36 257 mots)** : 0 debordement, 0 image cassee, 0 conflit CSS, contraste < 2
  seulement sur `.pillar-num` (voulu). Le « 15- / 60% » de /glp1 est toujours en ligne (correctif sur
  `optim-2026-10-05`).
- **Trouve a la lecture, prepare sur `optim-2026-10-19` (`71d0efd`, LOCAL, push refuse sans
  approbation dans la session planifiee)** : 4 virgules devant « et » encore en ligne, regle absolue
  de Virginie (FAQ SHBG visible + JSON-LD, coupee en deux phrases ; intro NAD+ ; H1 de l'article
  glycemie, desormais identique a sa carte et a son headline ; llms.txt). Plus un accord faux sur
  /regeneration-cellulaire (« la traduction ... et la facon ... , depend » -> « dependent », virgule
  sujet-verbe retiree) et une parenthese manquante sur /age-biologique. JSON-LD valides, FAQ = miroir,
  rendu local 375/1280 identique en hauteur. Pas de changement de date (micro-corrections). Fusion
  testee avec `optim-2026-10-05` et `optim-2026-10-12` : aucun conflit.
- **GSC 28 j** : 52 clics (-5 %), 1 898 impr. Estrobolome monte encore (« estrobolome » 11 -> 70 impr.,
  pos 7,8 ; « definition » 86 impr., 0 clic) : le titre prepare le 05/10 attend toujours son « publie ».
  /regeneration-cellulaire 290 impr. 0 clic en position 14,7 : rang, pas titre, rien a faire. Le reste
  sous le seuil.
- **Attend toujours Virginie** : « publie » sur `optim-2026-10-05` (2 semaines), `optim-2026-10-12`,
  `optim-2026-10-19` ; TRIUMPH-1 NEJM sur /glp1 ; ordre des cartes du blog. La branche du 19/10 doit etre
  poussee depuis une session ouverte (celle du 12/10 est sur origin). Instagram dans Search Console : aucun CSV neuf
  au 19/10 (dernier : 30/08).

## 19/10/2026 au soir : PUBLIE sur « publie » de Virginie (fusion `dfb7104`)

- Branches `optim-2026-10-05`, `-10-12`, `-10-19` fusionnees, Netlify `ready` sur dfb7104. Relu EN LIGNE :
  4 redirections 301 (/contact /bio -> /a-propos, /services /landing-page -> /), boutons etiquetes
  (`utm_source=site&utm_medium=organique&utm_content=<page>`, 79 liens), titre estrobolome « definition »,
  15-60 % sur une ligne a 1280 (capture), /resistance-insuline en octobre, 0 virgule devant « et », sitemap
  22. Run cloud 39312273359 : 0 erreur.
- **Tally « Candidature » : 3 champs caches `utm_source`, `utm_medium`, `utm_content` ajoutes par l'API**
  (accord explicite de Virginie). Teste d'abord sur la copie brouillon OQ1vX7 : PATCH avec la liste complete
  des blocs = les 51 blocs d'origine conserves a l'identique, uuid et logique compris. Les scripts de
  `vdck-automations` lisent les reponses par identifiant de question : non affectes.
- **Virginie veut faire du site un CANAL D'ACQUISITION (19/10).** Plan SEO/GEO pose ce jour, causes
  mesurees : domaine de 2016 a passe coaching sportif puis WooCommerce (requetes « coach sportif
  luxembourg » encore la) ; pages generiques (/perimenopause, /graisse-abdominale) a 0 requete en 90 j ;
  ce qui marche = mecanisme x transition hormonale (histamine, glp1, estrobolome) ; aucune mesure de
  conversion avant ce jour ; aucun travail hors site. Corrigé le 20/10 au soir : elle n'ira PAS elle-même chercher la presse, mais elle est ouverte aux interviews qui viennent à elle, sans démarchage ridicule (précisé par Virginie le 20/10 au soir).
- **PUBLIE le 19/10 a 22h (autorisation de Virginie)** : nom du pied de page de page197 lie a /a-propos
  (deploiement digest, 1 fichier sur 14, brouillon relu a 375/1280 puis mis en ligne, sha relu). Les 4 posts
  Facebook sont tenus par le pilote Instagram (2 doublons crees par moi passes en brouillon). Ancien texte :
  lien du pied de page de
  page197 vers /a-propos (fichier pret, sauvegarde `~/Downloads/page197-sauvegarde-19-10/`, deploiement
  digest d'un seul fichier) ; 4 posts Facebook hebdomadaires via Metricool (mercredi 12h). Les pages
  27 EUR et accompagnement sont en `noindex, nofollow` voulu : un lien y est inutile, ne pas y toucher.

## 20/10/2026, 22h30 : inventaire de ce que Google connait du domaine (demande de Virginie)

- **Fait, ne pas refaire** : API Search Console interrogee sur 16 mois (donnees disponibles a partir du
  12/05/2026 seulement, rien avant) + urlInspection sur 26 adresses. Google n'a montre que **26 adresses** :
  les 22 du sitemap + 4 anciennes (`http://` accueil, `/product/women-at-gym/`, `/boutique/`,
  `/politique-de-confidentialite-2/`). Les 4 renvoient une 301 testee en direct le 20/10 (en place depuis le 03/08).
  `/politique-de-confidentialite` est en `noindex` VOULU.
- **22 pages sur 22 « Envoyee et indexee »**, canonique Google = canonique declare sur les 22. L'indexation
  n'est PAS ce qui penalise le site.
- **Requetes coaching/fitness de l'ancien site : en extinction**, 107 impr. sur 193 en mai (55 %) contre 17 sur
  195 en octobre (9 %, mois partiel). Elles tombent sur l'accueil. Rien a faire, ne pas rouvrir.
- robots.txt ouvert, llms.txt 200, GPTBot / ClaudeBot / PerplexityBot / Google-Extended en 200.
- **Ce qui penalise reellement = rang, pas technique** : /regeneration-cellulaire 501 impr. 0 clic pos 15 ;
  /collagene-peau pos 43 ; « regeneration cellulaire peau et collagene » pos 73. Probleme d'autorite.
- **Non mesurable par l'API** : rapport « Pages » (liste complete des 404 connues de Google) et rapport
  « Liens » (sites qui pointent vers elle). Demande a Virginie de les exporter.
- **Export « Liens plus récents » de Virginie (20/10, 9 liens), chaque page ouverte** : 3 pages de spam
  `marketing-updatee.store` (le site ne repond plus, SSL refuse) ; 1 flux plumebulle en 404 ; 1 fiche plumebulle
  « Virginie Coaching & Fitness, Differdange, 22 avis 5/5 » recopiee de sa fiche Google Business ; Paperjam (x2,
  « Veni VD Vici ») et un post LinkedIn de 2018 pointant vers l'ancienne adresse www ; son propre Podia.
  **Aucun site tiers ne parle de son activite actuelle : c'est la vraie cause du rang.** Desaveu inutile (doc
  Google ouverte le 20/10 : seulement si liens massifs ET risque d'action manuelle). Question posee a Virginie :
  la fiche Google Business « Virginie Coaching & Fitness » existe-t-elle encore ?
- **Export « Introuvable (404) » (20/10)** : 2 adresses seulement, stable a 2 depuis le 24/07.
  `/product/women-at-gym/` redirige deja (301 depuis le 03/08). **`/home/` etait encore en 404** : redirection
  `/home/` et `/home` vers l'accueil preparee sur `optim-2026-10-20` (`290528b`, poussee sur origin). Netlify ne
  fait PAS d'apercu de branche sur ce site : non testable avant publication, attend « publie ».
- **Fiche Google Business ouverte sur Maps le 20/10** : deja renommee « Virginie Deconinck » par Virginie,
  categorie « Centre de coaching », 4,8 (22 avis), lien vers le site. La fiche plumebulle « Virginie Coaching &
  Fitness » est une copie perimee de l'ancienne version. Virginie refuse horaires et photo de vitrine (pas de
  lieu d'accueil) : ne plus le proposer. Les avis restent ceux du coaching sportif, rien a y faire.
- **PUBLIE le 20/10 vers 23h sur « publie » de Virginie** : fusion `27807f4`, Netlify `ready`. Teste en ligne :
  `/home/` et `/home` en 301 vers l'accueil, accueil et /histamine en 200, page inconnue en 404.
  Run cloud 39495112402 : 0 erreur. **Ancien site entierement solde** (2 adresses sur 2 de l'export 404).
- **Pages a portee (90 j, pos 4-20)** : estrobolome (titre change le 19/10) et SHBG (titre change le 14/09)
  viennent d'etre retravaillees. Soupape : on attend leur effet, on ne les retouche pas.
- **Recommandation faite a Virginie** : passer a 2 articles par mois sur des mecanismes precis, choisis sur
  une demande mesuree. Seul levier qui a marche (estrobolome : 0 a 480 impr. en 2 mois). En attente de sa decision.
- **CADENCE PASSEE A 2 ARTICLES PAR MOIS, le 1er et le 15 (« oui » de Virginie, 20/10/2026).** Taches mises a
  jour : `cycle-editorial-mensuel` cron 1 et 15, `choix-sujet-article-mensuel` cron 24 et 8. Garde-fou par
  edition : champ `lastEdition` (= `nextPlanned` traite), `lastCycleMonth` n'est plus lu. Prochaines editions :
  01/11 (sujet le 24/10), 15/11 (sujet le 08/11). L'article « Peau et os : collagene » est ECARTE par Virginie
  (« je ne le trouvais pas genial », 20/10) : ne plus le reproposer. Les sujets partent d'une DEMANDE MESUREE
  (vrai SEO), jamais de la matiere deja sous la main.
- **Livraison par email (demande de Virginie, 20/10)** : les taches du 24/8 et du 1er/15 envoient leur dossier par
  Gmail `send_message` (meme systeme que le pilote Instagram). Filet si le Mac est eteint : workflow cloud
  `rappel-veille-sujets.yml` (Brevo, le 23 et le 7 vers 14h UTC). Essai recu dans sa boite le 20/10 a 21h12 UTC.

## 20/10/2026, 23h40 : relais d'origine PUBLIE (« publie pour tout ce que tu dois publier », Virginie)

- Fusion `ea0a365` (branche `optim-2026-10-20-origine`), Netlify `ready`. 23 pages portent un script
  sans cookie ni stockage : `utm_medium` des boutons Tally et 27 EUR passe de « organique » a l'origine
  reelle (etiquette `utm_source` du lien d'arrivee, sinon le referrer : facebook, instagram, google,
  moteur, ia, youtube). `utm_campaign` s'ajoute s'il existe (`facebook-fb-2026-10-21`). `utm_source=site`
  et `utm_content=<page>` inchanges, donc les 3 champs caches Tally suffisent.
- **Verifie EN LIGNE** : histamine sans etiquette = 4 « organique » ; `?utm_source=facebook` = 4
  « facebook » ; sommeil `?utm_source=instagram` = « instagram » ; accueil avec campagne = ok.
  6 pages en 200 avec le script. Mobile reel 375 px dans le panneau navigateur : largeur de defilement
  375, aucun debordement. Piege : Chrome headless `--window-size=390` rend une mise en page plus large
  et coupe le texte a droite, ce n'est PAS le site.
- **Limites** : l'origine se perd si la lectrice change de page avant de cliquer ; la page 27 EUR et
  Podia ne la lisent pas forcement (non verifie) ; les visites sans candidature restent invisibles.
- Format transmis a Pilote Instagram : `?utm_source=facebook&utm_campaign=fb-AAAA-MM-JJ` et
  `?utm_source=instagram&utm_campaign=story-AAAA-MM-JJ`.
- Run cloud de surveillance 39502615985 : success, 0 erreur ; 3 « a optimiser » = les 3 DOI sommeil en 403, deja verifies le 05/10.

## 22/10/2026 : premier relevé du circuit réseaux vers site

- Post Facebook du 21/10 (article histamine, lien `?utm_source=facebook&utm_campaign=fb-2026-10-21`), chiffres
  lus par le contrôle Pilote Instagram dans l'API Graph à J+20 h : 797 personnes touchées, 1 225 vues,
  12 réactions, 0 commentaire, 0 partage, 29 clics dont **2 clics sur le lien**. Metricool ne renvoie
  aucune ligne pour octobre (resynchronisation après reconnexion Facebook, non vérifié).
- Tally (API, lu le 22/10) : 2 candidatures depuis le 19/10, aucune depuis la mise en ligne du relais.
  Celle du 20/10 porte `utm_source=ig, utm_medium=social, utm_content=link_in_bio` : les champs cachés
  fonctionnent. Aucune candidature `utm_medium=facebook` à ce jour.


## 23/10/2026, publication 8638be9 (sur « agis » de Virginie après la version test vue)
- Test gratuit rendu visible : pop-up `quiz-popup.js` sur 22 pages (pas sur les-4-leviers ni la confidentialité), carte terracotta #b4583c qui glisse sur le texte sans bloquer la page (règle Google sur les fenêtres intrusives, page ouverte le 23/10), photo `popup-virginie.jpg` (cour ensoleillée, carrousel anniversaire). Après 12 s ou 25 % de lecture ; fermé = 7 jours, cliqué = 60 jours. Lien étiqueté `utm_content=<page>-popup`.
- Bandeau d'accueil et 18 encarts passés en terracotta (le noir et le beige étaient « fades » pour Virginie).
- Frontière gratuit/payant allégée (audit `~/Downloads/RCF-visibilite/AUDIT-FRONTIERE-GRATUIT-PAYANT-2026-10-23.md`). Virginie a gardé « progestérone au coucher » et le geste du poignet.
- Redirections .html et anciennes adresses WordPress en ligne.
- Vérifié en ligne : pages 200, redirections 301 en un saut, pop-up mobile 202 px sur 812 et desktop, origine instagram transmise au lien, surveillance-site-public run 39960413236 succès sans alerte.
- À lire le 30/10 : nombre d'arrivées sur le quiz par `utm_content` (popup, encart, bandeau).
- 23/10, publication aadf3b0 (sur « publie ») : sommaire « Explorer les sujets » déplacé de juste après le test à juste avant la FAQ, en grille de cases (2 colonnes mobile, 4 desktop), les 15 liens gardés. Communauté « 25K+ » (26 070 abonnés lus par l'API Instagram le 23/10). « Mis à jour en octobre 2026 » sur 16 pages, dateModified 2026-10-23 (27 balises), sitemap lastmod 22 URL. Vérifié en ligne mobile 390 et desktop 1280, surveillance run 39963717927 succès sans alerte.

## Audit du lundi 26/10/2026 (run cloud 40278886993 lance a la main a 06h16 UTC, 4 rapports sur 4)

- **Filet : normal.** Runs planifies jusqu'au 25/10 en success (dernier 25/10 09h40 UTC), 0 Issue ouverte, accueil charge a 06h16 UTC (title, H1, `index, follow`).
- **Site : 0 erreur.** 1 « a optimiser » = DOI JAMA sommeil en 403 (deja verifie le 05/10). Les 12 DOI « non tranches (429) » ouverts un par un sur l'API Crossref le 26/10 : **12 sur 12 existent**, blocs de references inchanges (diff depuis dfb7104 : 0 ligne DOI). Clos.
- **Lecture integrale des 22 textes + rendu 375/1280 des 22 pages (454 tranches, 94 planches)** : 0 debordement, 0 image cassee, 0 conflit CSS, 0 virgule devant « et », 0 tiret.
- **Defaut trouve : l'article sommeil a ete oublie par la porte d'entree gratuite du 23/10.** 0 lien vers le test (les 20 autres pages en ont 2 ou 3) et son seul bouton d'offre pointait vers page197 SANS etiquette : seul lien d'offre non etiquete du site (grep). Il sera pousse sur Facebook le 11/11.
- **Prepare sur `optim-2026-10-26` (`4b81baf`, LOCAL, push refuse dans la session planifiee), ATTEND « publie »** : (1) sommeil : encart test apres la 1re partie + bloc final aligne sur melasma (perimenopause, 27 EUR, test, candidature, tous etiquetes) ; le lien direct page197 est RETIRE, a confirmer par Virginie ; (2) /glp1 : TRIUMPH-1 publie NEJM 29/09 (resume PubMed 42814954 ouvert le 26/10 : -25,0 % a 12 mg contre -3,9 % placebo, composition corporelle absente du resume ; texte integral NON lu) ; (3) /blog FAQ : « Deux articles de fond par mois » (visible + JSON-LD) ; (4) /perimenopause « des 35 ans (parfois plus tot) et durer ». Rendu local 375/1280 regarde, JSON-LD valides. Pas de changement de date.
- **Pas prepare, a dire** : /peptides garde un H2 au pluriel « Les peptides qui meritent attention » et « la plupart des peptides evoques ici » alors que l'allegement du 23/10 n'en laisse qu'un (GHK-Cu). FAQ /histamine plus affirmative (« explique », « destabilise ») que le corps de page (« pas une chaine causale demontree »).
- **GSC par page, 4 semaines (26/09-23/10)** : estrobolome DESCEND (120, 65, 39, 36 impr./sem, pos 6,8 -> 8,7), baisse commencee avant le titre du 19/10 : soupape, on attend. /glp1 monte (41, 29, 84, 68 ; « wegovy et menopause »). Accueil 65 impr. 6 clics. /age-biologique 88 impr. 0 clic pos 8,4 : requetes anonymisees a 95 %, rien de lisible pour reecrire.
- **Acquisition** : 0 candidature Tally depuis le 20/10 (derniere 20/10 18h23, `utm_source=ig`) ; 0 `utm_source=site` depuis l'etiquetage du 19/10 (7 jours, pas encore l'alerte du mois). Quiz (Netlify Forms quizzvdck) : 20 soumissions depuis le 23/10 dont **1 venue du site** (`histamine-perimenopause-encart`, origine google), 17 le 25/10 venues de Facebook/Instagram (fbclid). Le formulaire Tally « Quizz 1 final » (J9RV67) n'a plus rien recu depuis le 23/10 11h49 (environ 4/jour avant) : hors site, cause non verifiee.
- Instagram dans Search Console : aucun CSV neuf au 26/10 (dernier : 30/08).

## 30/10/2026 : bilan du test gratuit, page suppression des données, alertes réduites
- Bilan du test (formulaire quiz-vdck, champ referrer) : 9 inscriptions venues du site depuis le 23/10 (encarts 6, pop-up 2, bandeau 1 ; dont 2 du post Facebook GLP-1 du 28/10), 9 sur 9 retrouvées dans Brevo. Candidatures Tally depuis le 22/10 : 3, toutes sans utm. Quiz SIGNAL (formulaire quiz-signal, en ligne le 28/10) : 0 au 30/10. Aucun compteur de visites sur le site.
- /suppression-donnees publiée (04d53e4, sur « publie ») pour l'application Meta RCF Connect : noindex, hors menu, vouvoiement, adresse Gmail (celle de la confidentialité, la boîte que Virginie lit). Liée depuis /politique-de-confidentialite (95dbd87) après l'alerte « page orpheline ».
- Surveillance : une anomalie envoyait 3 emails (Issue assignée, « Run failed » GitHub, email Brevo). Depuis 95dbd87 : le contrôle ne fait plus échouer le job, l'Issue du job alerte est retirée, il reste UN email Brevo. Si la clé Brevo manque, le job échoue pour que GitHub prévienne quand même. IndexNow ne part que si le contrôle est vert. Run 41051795830 : 0 erreur, aucune alerte. Chaîne d'alerte à un seul email NON exercée (pas de test volontaire, pour ne pas envoyer d'email à Virginie). Issues #14 et #15 fermées. Le job alerte_seo (rapport hebdomadaire) crée encore une Issue en cas d'échec.

## 30/10/2026 : âge 50 ans corrigé partout (GO Virginie « publie »)
- 72 fichiers en ligne chargés sur 6 sites. 16 cas corrigés sur 7 pages : accueil 2, À propos 9, les-4-leviers 1 (commit 4a9141a), page 27 € 1 (deploy 6ae49ac964934adb291795fd), quiz principal 3 (deploy 6ae49a6631f09f2def0fbe60, CLI avec ses 2 fonctions).
- Recontrôle en ligne : 0 ancienne formulation. Gardé : « entre 44 et 49 ans » (période, À propos).
- Le quiz principal servait publiquement ses scripts .py et le code de ses fonctions. Aucune clé trouvée dedans. Le code des fonctions n'est plus servi, les .py restent, à trancher avec Virginie.

## 30/10/2026 (soir) : surveillance étendue à tout le tunnel de vente
- Ordre de Virginie : « fais ce qui doit être fait, une fois pour toutes ». `controle_tunnel()` ajouté à monitoring.py (5987adf), réglages `automation/tunnel.json` (faits interdits, fichiers exposés, liens de paiement). Le SKILL du veilleur dit désormais : une alerte = un brouillon de correction prêt + « publie ? », jamais « j'ai repéré ».
- Premier passage (test du seul contrôle, 30/10) : CGV page197 « 197 € TTC, 2 × 102 € » ; scripts .py/.sh/.md servis par le quiz ; code des fonctions servi par Ventre Plat ; LOOP-STATE.md, automation/ et scripts/ servis par le site public.
- **PUBLIÉS le 31/10 au soir** (site : 3af62fb, Netlify `ready` 20h01 UTC). Run cloud 41237190679 (31/10 20h06 UTC) : 0 erreur, tunnel 38 pages, 16 fichiers techniques sur 6 sites, 27 liens de paiement. Revérifié le 01/11 à 06h17 UTC : LOOP-STATE.md, automation/monitoring.py et cycle-log.json en 404 sur le site ; page197 affiche « 247 € ou en 3 fois 89 € ». Quiz et Ventre Plat : vérifiés par le seul run cloud, pas rechargés à la main.
- Écarté après lecture : réécrire les titres SHBG / âge biologique / estrobolome. Déjà retravaillés (14/09 et 19/10), soupape.

## Filet quotidien du 31/10/2026 (12h37 UTC, samedi)
- Run planifié 41194240175 (10h48 UTC) : success, 2 rapports sur 2 (pas de lundi), 0 Issue ouverte. Accueil chargé : title et H1 présents, `index, follow`.
- Le contrôle remonte 10 erreurs, toutes déjà connues du 30/10, et l'email unique est parti (Brevo 201). Cause : les 4 brouillons du 30/10 ne sont toujours pas publiés (API Netlify : `deploy-preview`, non publiés ; production inchangée depuis leur création, donc les publier ne reverse rien).
- Rechargé en ligne à 12h40 UTC, production contre brouillon : les 13 fichiers exposés répondent 200 en production et 404 sur leur brouillon ; CGV page197 « 197 € / 2 × 102 € » en production, « 247 € / 3 × 89 € » sur le brouillon ; accueils des 4 brouillons en 200.
- **Trou du moteur** : `LOOP-STATE.md` et `automation/monitoring.py` répondaient 200 sur virginiedeconinck.com sans être sondés (seul `automation/cycle-log.json` l'était). Ajoutés à `fichiers_exposes` de `tunnel.json`, avec `automation/tunnel.json`. Poussé sur `main` (2e40057).
- Cycle éditorial : `nextPlanned` 2026-11-01, pas de rattrapage.

## Filet quotidien du 01/11/2026 (06h16 UTC, dimanche, jour du cycle de novembre)
- Dernier run 41237190679 (31/10 20h04 UTC, lancé à la main) : success, 0 erreur, 1 « à optimiser » (DOI JAMA sommeil en 403, connu). Run planifié 41194240175 du 31/10 10h48 UTC : success. 0 Issue ouverte. Accueil chargé à 06h17 UTC : title, H1 « Virginie Deconinck », `index, follow`.
- La ligne « trou du moteur, à pousser » du 31/10 est réglée : 2e40057 est sur `main`.
- Cycle : aujourd'hui EST `nextPlanned` (2026-11-01), il appartient à `cycle-editorial-mensuel`. Pas de rattrapage. `cycleEnCours` vide à 06h17 UTC.

## Édition du 01/11/2026 : article ventre gonflé, PUBLIÉ (en ligne, 200 et H1 relus le 06/11)
- Article `blog/ventre-gonfle-menopause.html` raccordé (carte du blog, sitemap 23 URL, llms.txt, lien entrant depuis /graisse-abdominale). Premier lien du site vers Ventre Plat en 30 jours.
- Sources ouvertes le 01/11 sur Europe PMC (PubMed en erreur 500) et NICE NG12 en ligne. Trois contrôleurs passés, corrections appliquées. Aperçu : `~/Downloads/RCF-blog-2026-11-01/apercu-ventre-gonfle-menopause.pdf` (COMPLET).
- `automation/apercu-article.py` corrigé : références repliées ouvertes dans l'aperçu, photo d'en-tête rognée à l'impression.
- 3 DOI (Wiley, Sage) répondent 403 aux robots : la surveillance les classera « à optimiser », comme le DOI JAMA.
- Prochaine édition : 15/11 (douleurs articulaires, sujet déjà décidé).

- 01/11 : à la mise en ligne de blog/ventre-gonfle-menopause (200 vérifié), prévenir DEUX sessions : « Pilote Instagram » et « Pilotage emails Brevo » (email relais au noyau le 15/11, en ligne avant le 14/11).

## Audit du lundi 02/11/2026 (run cloud 41398904505 lancé à la main à 06h16 UTC, 4 rapports sur 4)
- **Filet : normal.** Dernier run planifié 01/11 11h45 UTC success, 0 Issue ouverte, accueil chargé (title, H1, `index, follow`). Rapports : 0 erreur, 7 « à optimiser » = DOI 403 aux robots (3 sommeil, 3 ventre gonflé, NICE NG12), tous attendus. 32 DOI existent (Crossref).
- **Lecture intégrale des 23 textes + rendu mobile 375 des 23 pages regardé + desktop 1280 regardé sur les 3 pages modifiées (accueil, À propos, ventre gonflé), mesuré sur les 23** : 0 débordement, 0 conflit CSS, 0 lien bleu. Piège de capture : passer la fenêtre à la hauteur de la page fait gonfler les bandeaux en vh ; figer leur hauteur en px AVANT d'agrandir (fait dans `capture.mjs`).
- **Défaut trouvé : /a-propos dit encore « mon âge chronologique approche les 50 »** (à côté de « À 50 ans » et « aujourd'hui 50 »). Passé à travers le 30/10 parce que `faits_interdits` ne connaissait pas cette tournure. Seule occurrence sur le site et les 5 sites du tunnel (recherche du 02/11).
- **Préparé, PAS sur branche** (création de branche refusée sans approbation dans la session planifiée) : correctif `optim-2026-11-02.patch` dans le scratchpad de la session = « alors que j'avais 49 ans au moment du test » ; /peptides au singulier (« Le peptide qui mérite attention », « peptides dont on parle aujourd'hui », visible + JSON-LD) ; motif `approche les 50` ajouté à `tunnel.json`. À refaire sur branche dans une session ouverte.
- `optim-2026-10-26` (4b81baf) non publiée au 02/11, publiée le 04/11 au soir (dans `origin/main`, vérifié le 05/11).
- **Acquisition : PREMIÈRE candidature Tally étiquetée site** le 02/11 00h48 UTC (`utm_source=site`, `utm_medium=ig`, `utm_content=accueil`), précédée à 00h19 d'un test gratuit `accueil-popup` ig. Les 3 candidatures du 26 au 28/10 : sans utm. Test gratuit (quiz-vdck) depuis le 26/10 : 14 dont 12 venues du site (accueil 5, glp1 4 dont 2 Facebook du 28/10 et 2 story, graisse abdominale 1, muscle 1, âge biologique 1 google). Quiz SIGNAL : 0.
- **GSC par semaine (relevé à la main via les fonctions de seo-geo.py, mesure absente du moteur)** : estrobolome 65, 39, 36, 58 impr. (remonte, pos 7,8) ; glp1 29, 84, 68, 53 (2 clics, pos 7,2) ; âge biologique 24 impr. 1er clic pos 6,7 ; ventre gonflé JAMAIS EXPLORÉ (publié le 01/11, normal). 28 jours : 42 clics (-29 %), 1 590 impr. (-27 %).
- Instagram dans Search Console : aucun export Performances neuf (dernier : 30/08 ; le `2026-10-30.csv` ne contient que 2 identifiants Instagram).

## Passage du mercredi 04/11/2026 (07h16)
- Filet normal : run cloud du 03/11 12h41 UTC success (0 erreur, 7 « à optimiser » = DOI et NICE 403 aux robots, déjà connus), 0 Issue, accueil chargé (title, H1). Cycle : rien à rattraper, prochaine édition 15/11.
- **Correctif du 02/11 repris sur la branche LOCALE `optim-2026-11-04`** (créer une branche passe, pousser sur `main` demande une approbation en session planifiée) : /a-propos « j'avais 49 ans au moment du test », /peptides au singulier, motif `approche les 50` dans `tunnel.json`. Rendu local regardé en 375 et 1280, 0 débordement. Publié le soir même (05/11 : 0 « approche les 50 » sur /a-propos en ligne, « Le peptide qui mérite attention » en ligne).
- `optim-2026-10-26` : publiée le soir du 04/11 (`4b81baf` est dans `origin/main`, vérifié le 05/11).
- Journal du 02/11 et du 04/11 : poussé depuis (`main` = `origin/main` mesuré le 05/11 avant ce passage).

## 04/11/2026 (soir) : parcours de lecture et page d'offres PUBLIÉS (« quand tu as tout fait, tu publies », Virginie)
- Publications `91bd076` et `bdc5fb3`, Netlify `ready`. Surveillance cloud relancée, voir son dernier rapport.
- Partout : menu téléphone, bouton de test en haut de page, cases « Cela pourrait aussi vous parler », barre téléphone « Explorer le site / Test gratuit » (`parcours.js`, `parcours.css`, feuille unique du site), offres lisibles en fin de page, « novembre 2026 ».
- Nouvelle page `/travailler-avec-moi` dans le menu : accompagnement (dit payant, sans prix), méthode complète 247 €, Ventre Plat, Système 27 €, test. Le 247 € n'est lié QUE depuis cette page (décision de Virginie, sa règle « email uniquement » assouplie).
- Palette : blanc, noir, accent unique terracotta, beige retiré. Bleu marine essayé puis écarté. Les 4 leviers gardent marine et doré.
- `/glp1` corrigée : « aucune étude dédiée » était faux (PMID 38446869, 42664617, congrès TMS octobre 2026). Étude tirzépatide Mayo lue dans le communiqué seulement.
- Publiés avec : sommeil (lien direct page197 retiré), À propos 49 ans, peptides au singulier, FAQ RCF, llms.txt, 26K+.
- Tally XxeEzV, question 6 réécrite (payant, investir financièrement), sauvegarde avant modification faite. Option « Pas encore » et identifiants inchangés : les scripts qualifient dessus.
- **Reste à faire** : quiz (texte « mesurer cette campagne », liens de fin non étiquetés, Ventre Plat absent) ; indexation manuelle de l'article ventre gonflé par Virginie ; témoignages à attribuer pour la page d'offres ; page dédiée `/accompagnement-perimenopause` non créée (titre de la page d'offres à la place) ; SERP Google non ouverte le 04/11.
- 04/11 (nuit) : témoignages sur /travailler-avec-moi (`7685cf1`, tous viennent de clientes de l'accompagnement, dit par Virginie). Quiz publié (deploy 6aeb99f1864ac547e2c6715b, retour possible : 6ae49e93700b3447deca3c39) : traceur Meta et barre de consentement retirés, sorties étiquetées, Ventre Plat si le ventre ressort, candidature en premier si intention forte, liens vers le site. Fin Tally « autonomie » : lien Podia remplacé par page197 étiquetée.
- 04/11 : indexation demandée par Virginie dans Search Console pour /blog/ventre-gonfle-menopause et /travailler-avec-moi. Lire leur état dans l'audit du lundi 09/11.
- **Test réel du quiz du 04/11 (21h00 UTC, virginiedeconinck+testquiz0411@gmail.com)** : contrôlé le 05/11 à 06h20 UTC par l'API Brevo, contact 3416 bien dans la liste 3, créé le 04/11 à 21h48 UTC (48 min après l'envoi). Chaîne quiz vers Brevo prouvée. **Reste à le sortir de la liste 3 (sans supprimer le contact) : pas fait par le veilleur, sa tâche planifiée ne couvre aucune écriture Brevo.**

## Passage du jeudi 05/11/2026 (07h16)
- Filet normal : run cloud 41910539670 (04/11 20h51 UTC, après le dernier déploiement `7685cf1` `ready` à 20h50) success, 0 erreur, 7 « à optimiser » = DOI et NICE 403 aux robots, connus. 24 pages du sitemap, tunnel 40 pages, 29 liens de paiement. 0 Issue. Accueil chargé (title, H1). Cycle : rien à rattraper, prochaine édition 15/11.
- /peptides répond 404 : normal, la vraie adresse est /peptides-longevite-feminine (200). Ne pas le remonter.
- Lignes périmées du 02/11 et du 04/11 corrigées (branches publiées, journal poussé).
- Commit de ce passage resté LOCAL si `main` est en avance : le push demande une approbation en session planifiée.

- **Test quiz → Brevo, relu à l'API le 05/11 : RÉUSSI.** Soumission du 04/11 21h00 UTC, contact créé en liste 3 à 21h48 UTC par le passage emails-quotidiens 41919457557 (cron retardé), J0 « Ce que ton test ne t'a pas dit » délivré à 21h48. Correction : l'entrée Brevo se fait au prochain passage du moteur, à n'importe quelle heure, pas seulement le matin.
- **Ne PAS retirer le contact test de la liste 3 sans plus** : `drip_engine.py` le reprendrait comme nouveau (dédoublonnage sur liste 3 + exclusions) et renverrait un J0. Il reste en séquence en attendant la décision de Virginie.
- Post Facebook estrobolome du 04/11 (`fb-2026-11-04`), Metricool à J+1 : portée 466, 4 clics lien. Quiz : 0 inscription venue de ce post à ce relevé. Tally : dernière candidature 02/11. Aucun compteur de visites sur le site.

## Passage du vendredi 06/11/2026 (07h16)
- Filet normal : run planifié 42031895078 (05/11 13h00 UTC, `a7b0779`) success, rapport lu : 0 erreur, 7 « à optimiser » = DOI et NICE 403 aux robots, connus. Tunnel 40 pages, 29 liens de paiement. 0 Issue. Accueil chargé à 06h16 UTC (title, H1, `index, follow`). Dernier déploiement `7685cf1` `ready`, verrou vide. Cycle : rien à rattraper, prochaine édition 15/11.
- Rappel : un run `success` ne dit plus rien seul depuis 95dbd87 (le contrôle ne fait plus échouer le job). Lire le rapport à chaque passage.
- `lastCycleStatus` de `cycle-log.json` dit encore « attend publie » : périmé, l'article est en ligne. Laissé en l'état, le cycle le réécrit le 15/11.
- **« Pilotage emails Brevo » prévenue le 06/11 à 17h35 de la mise en ligne de ventre gonflé** (sur le oui de Virginie, message délivré). Pilote Instagram : pas prévenue par ce message.
- ⚠️ Piège : `lastActivityAt` renvoyé par `search_session_transcripts` date de l'index, pas de la session (il donnait 01/11, `get_session` donnait 06/11 15h43). Lire l'activité d'une session avec `get_session`.
- Journal resté non poussé si `main` est en retard sur le local : le push demande une approbation en session planifiée.

## Passage du dimanche 08/11/2026 (07h16)
- Filet normal : run planifié 42368908649 (07/11 11h36 UTC) success, rapport lu dans le log du run : 0 erreur, 5 « à optimiser » = DOI et NICE 403 aux robots (1 sommeil, 3 ventre gonflé, NICE NG12), connus. Tunnel 40 pages, 29 liens de paiement. 0 Issue. Accueil chargé à 06h16 UTC (200, title, H1, `index, follow`). Dernier déploiement `7685cf1` `ready`, verrou vide. Cycle : rien à rattraper, prochaine édition 15/11.
- **À surveiller : certificat TLS à 32 jours (expire le 10/12/2026).** Netlify le renouvelle seul en principe (non vérifié ce matin). Si l'audit du lundi 16/11 lit encore une expiration au 10/12, c'est une alerte.
- `gh run download` refusé sans personne en session planifiée : le rapport se lit avec `gh run view <id> --log`.
- `main` local en avance de 2 commits de journal (06/11) sur `origin/main`, plus celui-ci : push non fait (approbation requise).
## Audit du lundi 09/11/2026 (run cloud 42571997662 lancé à la main à 06h16 UTC, 4 rapports sur 4)
- **Filet normal** : runs planifiés success jusqu'au 08/11 11h48 UTC, 0 Issue, accueil chargé (title, H1, `index, follow`). 0 erreur, 5 « à optimiser » = DOI et NICE 403 aux robots, connus. 17 DOI 429 ouverts un par un sur Crossref : 17 existent. 0 ligne DOI modifiée depuis le 02/11 ; Hurtado 2024 (glp1, ajouté le 04/11) relu sur Europe PMC : 16 contre 90, 16 % contre 12 %, exact.
- **Rendu 27 pages × 375/1280 (362 tranches, 62 planches) + texte affiché lu en entier.** Piège de capture : couper les animations (`animation:none`) laisse le titre de l'accueil à opacité 0, mettre `animation-duration:0s` à la place. Les vignettes vides du blog = chargement différé, pas un défaut.
- **Défaut trouvé : bandeau des articles coupé en 1366×768** (estrobolome, mélasma, glycémie : libellé 41 px hors du bandeau, titre sous le menu), causé par le bouton du 04/11 dans un bandeau à hauteur fixe 70vh. Correctif CSS dans parcours.css, mesuré sur 6 articles × 5 tailles.
- **Préparé, PAS sur branche** (création de branche refusée en session planifiée) : `~/Downloads/RCF-site-correctifs/optim-2026-11-09.patch` = bandeau, « GLP-1 » insécable dans les cases (coupé en desktop sur graisse, muscle, peptides), FAQ cellules sénescentes « en laboratoire et chez l'animal », FAQ périménopause « peuvent rester normaux », virgule devant « et » sur l'article 4 leviers, carte du blog 4 leviers « Juin 2026 » (publié le 01/06, la carte disait juillet, l'article dit août). JSON-LD valides. **PUBLIÉ le 09/11 (`d27b2c2`), relu sur main le 15/11.** Dossier : `~/Downloads/RCF-site-correctifs/audit-2026-11-09.md`.
- **Pas préparé, à elle** : politique de confidentialité périmée (annonce GA, pixel et API de conversions Meta, consentement, pubs ; 0 traceur mesuré sur le site et le quiz le 09/11) ; pied de page /a-propos desktop tassé ; menu des articles différent du menu des pages.
- **Gardé tel quel** : article 4 leviers « J'ai 50 ans et … 39,7 ans », même cadrage que la FAQ À propos (« une femme qui en a aujourd'hui 50 »), pas de correction non demandée.
- **Acquisition** : 0 candidature Tally depuis le 02/11. Test gratuit : 25 inscriptions `utm_source=site` du 02 au 08/11 (muscle 9 via `utm_medium=instagram`, estrobolome 4 via story du 04/11, accueil 5, glycémie 3). Le `utm_medium` porte l'origine (relais du 20/10), donc le trou de mesure réseaux est en partie comblé pour le test.
- **Certificat** : 30 jours (10/12), Netlify `issued` le 11/09. Toujours à relire le 16/11.
- Instagram dans Search Console : aucun export neuf (dernier 30/08), redemandé.
- Commits de journal locaux du 05 au 09/11 non poussés (`main` en avance sur `origin/main`) : le push demande une approbation en session planifiée.

- 09/11 : Virginie demande que l article du 15/11 (douleurs articulaires) soit pousse sur Instagram ET sur le post Facebook du mercredi. Demande transmise a Pilote Instagram : FB du 18/11 = cet article, graisse abdominale decalee au 25/11 sauf si deja validee ou programmee. **A la mise en ligne du 15/11 (200 verifie) : envoyer l URL exacte a Pilote Instagram, avec 2 ou 3 phrases recopiees de la page publiee et leur source (sa demande du 09/11). Elle a deja cale : FB 18/11 12h + story lien 18/11, graisse abdominale au 25/11.** Briefing cloud corrige le 09/11 (plus de Slack, agenda saute en silence) : relire son passage du 10/11.

## Passage du mercredi 11/11/2026 (07h16)
- Filet normal : run planifié 42823824642 (10/11 13h21 UTC) success, rapport lu dans le log : 0 erreur, 7 « à optimiser » = DOI et NICE 403 aux robots (3 sommeil, 3 ventre gonflé, NICE NG12), connus. Tunnel 40 pages, 29 liens de paiement. 0 Issue. Accueil chargé à 06h16 UTC (200, title, H1, `index, follow`). Cycle : rien à rattraper, `cycleEnCours` vide, prochaine édition 15/11.
- **Certificat TLS RENOUVELÉ** : le rapport du 10/11 lit 89 jours (expire le 08/02/2027). Le point « à relire le 16/11 » est clos.

## 12/11 : article sommeil, ce qu'ont produit le post Facebook et la story du 11/11
- Facebook 11/11 12h (Metricool, controle Instagram du 12/11 8h) : portee 4 623, 187 clics tous types, lien en 1er commentaire non mesure par Metricool.
- Cote site (Netlify Forms quiz-vdck, lu le 12/11) : 6 inscriptions au test venues de fb-2026-11-11 (6 adresses distinctes, boutons hero 4, barre 2) et 5 de story-2026-11-11. Aucun compteur de visites sur le site : on mesure les inscriptions, pas les visites.

- 13/11 : le message du 15/11 (URL verifiee, angle, 2-3 phrases de la page) part AUSSI a la session « Chaque samedi : planning Instagram de la semaine suivante », qui l attend pour la story et le post FB du 18/11.

## 15/11/2026 : filet normal, puis « corrige ce qui doit être corrigé » (Virginie)
- Filet 06h16 UTC : run 43592591930 (14/11) success, 0 erreur, 5 « à optimiser » (4 DOI 403 + NICE 403), 0 Issue, accueil 200 avec title, H1 et `index, follow`. Pas de rattrapage (15/11 = jour J du cycle).
- **Les 4 DOI en 403 existent tous** : Crossref les sert en 200 le 15/11 (jama.2024.14618, ueg2.70098, nmo.14466, 15409996261455326). Ce n'était pas le site mais le moteur qu'il fallait corriger : branche `optim-2026-11-15` (fca17c5), un DOI en 403/404 est vérifié sur Crossref ; présent = ignoré ; introuvable sur doi.org ET Crossref = ERREUR. Testé sur les 4 réels et un DOI inventé. NICE NG12 reste signalé (seul bruit restant). ATTEND « publie » pour aller sur `main`.
- La ligne périmée `lastCycleStatus` (« 01/11 attend publie ») est déjà remplacée sur `cycle-2026-11-15` par la session du cycle ; elle arrivera sur `main` avec l'article du 15/11. Rien à faire de plus, sinon conflit sur `cycle-log.json`.
- Section du 09/11 corrigée sur place : son correctif est publié depuis `d27b2c2`.

## Cycle du dimanche 15/11/2026 (07h34 à 07h55) : édition du 15/11 prête, attend « publie »
- Article « Douleurs articulaires à la ménopause : pourquoi on a mal partout », branche `cycle-2026-11-15`, rien sur `main`. Raccordé : carte du blog, sitemap, llms.txt, lien entrant depuis /muscle-longevite-feminine.
- 12 sources relues sur Europe PMC ; 3 contrôles passés et corrigés ; aperçu PDF COMPLET ; captures 390/1280 sans débordement (`~/Downloads/article-douleurs-articulaires-novembre/`).
- **Le post Facebook et la story du 18/11 attendent l'URL en ligne** : Pilote Instagram ne peut rien écrire avant la publication. À la mise en ligne (200 vérifié), lui envoyer l'URL et 2 ou 3 phrases recopiées de la page publiée.
- Manque : une phrase de vécu de Virginie sur ses articulations (incarnation), et sa confirmation de la description du pilier 1.

## 16/11/2026 : article douleurs articulaires EN LIGNE (10h35)
- La tâche de 8 h s'est arrêtée à la fusion : conflit dans LOOP-STATE.md seulement (sections du 15/11 écrites par deux sessions). Résolu en gardant les deux. Article identique à 9173fbb hors dates.
- Commit fcb91ea, déploiement Netlify ready. En ligne : 200, `index, follow`, photo CDN 200 (webp), og 200, sitemap, /blog/, /llms.txt. « de façon modeste » absent. Captures 500 et 1280 px regardées, photo visible.

## Passage du jeudi 19/11/2026 (06h16 UTC) : filet normal
- Run planifié 44316811503 (18/11 13h44 UTC) success, rapport lu dans le log : 0 erreur, 2 « à optimiser ». Tunnel 41 pages, 31 liens de paiement. Certificat 81 jours (08/02/2027). 0 Issue ouverte. Accueil chargé à 06h16 UTC : 200, title, H1, `index, follow`. Cycle : rien à rattraper (prochaine édition 01/12), `cycleEnCours` vide. Dernier déploiement `fcb91ea` `ready`.
- **Nouveau « à optimiser » depuis la mise en ligne du 16/11** : `<title>` de /blog/douleurs-articulaires-menopause à 64 caractères (> 60, tronqué dans Google). Titre validé par Virginie, article de 3 jours : on ne le touche pas en filet. À trancher à l'audit du lundi 23/11 avec ses premières impressions Search Console. NICE NG12 en 403 : bruit connu.
- **Trou dans MA chaîne, pas dans le cloud** : la tâche locale n'a pas tourné le 17/11 ni le 18/11 (Runs pane : 16/11 puis 19/11, 6 derniers runs lus). Le cloud a tourné chaque jour. **L'audit du lundi 16/11 A ÉTÉ FAIT** (transcript de la session relu le 19/11) : dossier `~/Downloads/RCF-site-correctifs/audit-2026-11-16.md`, branche locale `optim-2026-11-16` NON poussée (`9a70f9c` bouton LEVIER illisible + 3 FAQ, `40d9f50` son journal). Elle attend toujours « publie ». Ma première version de cette ligne le disait non fait, sur la seule absence de trace ici : faux.
- Section écrite en local, NON commitée ni poussée : le commit a été refusé faute d'approbation dans cette session planifiée. Toujours non commitée le 20/11 (même refus). À commiter dans une session ouverte avec `[skip netlify]`.

## Passage du vendredi 20/11/2026 (06h16 UTC) : filet normal
- Run planifié 44541444922 (19/11 14h13 UTC) success : 0 erreur, mêmes 2 « à optimiser » (title 64 car. de l'article douleurs, NICE 403). Tunnel 41 pages, 31 liens de paiement. 0 Issue. Accueil 200, title, H1, `index, follow`. Dernier déploiement `fcb91ea` `ready`, `cycleEnCours` vide, prochaine édition 01/12. `optim-2026-11-16` attend toujours « publie ».

## Passage du samedi 21/11/2026 (06h16 UTC) : filet normal
- Run planifié 44748487440 (20/11 13h54 UTC) success : 0 erreur, 1 seul « à optimiser » (title 64 car. de l'article douleurs, pour l'audit du 23/11). NICE NG12 n'est plus signalé. Tunnel 41 pages, 31 liens de paiement, certificat 79 jours. 0 Issue. Accueil 200, title, H1, `index, follow`. `cycleEnCours` vide, prochaine édition 01/12. `optim-2026-11-16` attend toujours « publie ». Sections 19 à 21/11 toujours non commitées (commit non tenté : refusé deux fois en session planifiée).

## Passage du dimanche 22/11/2026 (06h16 UTC) : filet normal
- Run planifié 44908182207 (21/11 13h18 UTC) success : 0 erreur, 2 « à optimiser » connus (title 64 car. de l'article douleurs, pour l'audit du 23/11 ; NICE NG12 de nouveau en 403, bruit intermittent). Tunnel 41 pages, 31 liens de paiement, certificat 78 jours. 0 Issue. Accueil 200 (61 Ko), title, H1, `index, follow`. `cycleEnCours` vide, prochaine édition 01/12. `optim-2026-11-16` attend toujours « publie ». Sections 19 à 22/11 non commitées (commit non tenté en session planifiée).

## Audit du lundi 23/11/2026 (run cloud 45123049680 lancé à la main à 06h16 UTC, 4 rapports sur 4)
- Filet normal (runs planifiés success jusqu'au 22/11 13h10 UTC, 0 Issue, accueil 200 avec title, H1 et `index, follow`). Rapports : 0 erreur, 2 « à optimiser » connus (title 64 car. de l'article douleurs, NICE 403). 51 DOI existent. Cycle : rien à rattraper.
- **Article douleurs JAMAIS EXPLORÉ par Google** (urlInspection, 7 jours après publication). Title 64 car. laissé tel quel : sans impression, rien à mesurer. Demande d'indexation manuelle demandée à Virginie. Seuls liens entrants en prose : /muscle et /blog (aucune autre page ne parle d'articulations, pas de lien artificiel). Piste non préparée : une case « J'ai mal partout » dans « Qu'est-ce qui vous amène ? » de l'accueil (grille de 6, en ajouter une casse la grille).
- 5 sources de l'article relues sur Europe PMC (JBJS OA 40/57/59 %, WHI 76,3/79,2 % + gonflements, revue 57 études RR 1,00, IDEA, Smith 2007 3 nuits) : exact.
- **Lecture intégrale : seules 3 pages ont changé depuis la lecture du 16/11** (`git diff add7246 origin/main`, douleurs, blog, 1 phrase /muscle) : relues en entier. Les 26 autres, identiques, n'ont PAS été relues de A à Z aujourd'hui (le texte dédoublonné fait ~50 k tokens, au-delà de ce que la session pouvait lire). Mesures sur les 29 en 375/1280 : 0 débordement, 0 image cassée, 0 tiret long, 0 « , et ».
- Pièges d'outil : (1) une capture `captureBeyondViewport` au-delà de 16 384 px d'appareil se répète (mobile DPR 2 > 8 192 px CSS) : capturer par tranches. (2) `getComputedStyle(a).color` = bleu sur les cases et offres alors que le texte visible (spans) est noir ou terracotta : faux positif. (3) Le circonflexe flottant de « n'êtes » en Cormorant est le dessin de la police, pas un défaut.
- Bouton LEVIER toujours à 1,14 de contraste en ligne : `optim-2026-11-16` attend toujours « publie ».
- **Acquisition** : 0 candidature Tally depuis le 11/11. Test gratuit S47 : 13 venues du site (muscle 5 instagram, accueil 4 ig, douleurs 2 story 18/11, ventre 1, résistance 1) contre 30 en S46. **0 inscription `facebook-fb-2026-11-18`** : post FB du 18/11 absent, non étiqueté ou sans effet, à vérifier avec Pilote Instagram. Les utm du test se lisent dans le champ `referrer` des soumissions Netlify, pas dans des champs utm.
- GSC 28 j : 46 clics (−6 %), 1 347 impr. (−21 %), pos 9,0. Monte : « coach sportif luxembourg » 5,2 ; « age biologique vs chronologique » 5,4.
- Dossier : `~/Downloads/RCF-site-correctifs/audit-2026-11-23.md`.

## 27/11/2026 : un article par mois, sujet du 01/12 = cheveux (Pilote site)
- **Cadence ramenée à 1 article par mois, le 1er** (Virginie, 27/11 : « je pense pas que je vais faire plus qu'un article par mois maintenant parce que je vais réduire mon activité »). Tâches réglées : `cycle-editorial-mensuel` le 1er seulement, `choix-sujet-article-mensuel` le 24 seulement ; leurs consignes, `cycle-log.json` (cadence, cadenceArticles) réécrits. Plus d'édition du 15.
- **Sujet du 01/12 validé : cheveux** (« Faisons l'article sur les cheveux, oui »), écrit dans `sujetArticleValide`. Photo et vécu NON FOURNIS au 27/11, demandés. Condition du 24/11 maintenue : lire en entier la revue JAAD 2026 (PMID 42036029) avant rédaction, sinon le sujet tombe.
- Post Facebook graisse abdominale publié le 27/11 à 7 h 50 par Pilote Instagram (ordre de Virginie), lien fb-2026-11-27. Post du 02/12 = article mélasma (texte et image validés par Virginie le 27/11), programmé dans Metricool (vérifié).

## 27/11/2026 : article du 01/12 préparé en avance (cheveux), NON publié

Branche `cycle-2026-12-01`, fichier `blog/cheveux-fins-menopause.html`, raccordé (carte du blog, JSON-LD du blog, sitemap, llms.txt). Rien sur `main`, aucun build.
- Revue JAAD 2026 (PMID 42036029) lue en texte intégral sur jaad.org : condition du 24/11 remplie.
- Photo `cheveux-hero.jpg` (096D53A3) PROVISOIRE : Virginie n'a pas confirmé que c'est une vraie photo d'elle.
- En attente de Virginie : la photo, les phrases de son vécu, puis son « publie ».
- Vu sans y toucher : `/resistance-insuline` (ligne 341) affirme que l'hyperinsulinémie fait chuter la SHBG et aggrave la chute de cheveux, sans source ; la page n'a aucune référence.

## Passage du samedi 28/11/2026 (06h16 UTC) : une erreur dans le run d'hier, déjà disparue ce matin
- Run planifié 46019582105 (27/11 14h50 UTC) success, **1 erreur** : `pack-glycemie-sangle-dck.netlify.app/netlify/functions/stripe-webhook.js` servi en 200 (code de la fonction Stripe de Ventre Plat). Email d'alerte parti (Brevo 201, 14h53 UTC). Le même soir, `15560d9` a ajouté les autres fichiers de Ventre Plat à `fichiers_exposes`.
- **Ce matin 06h16 UTC ce fichier répond 404.** Les 21 fichiers techniques de `tunnel.json` sondés sur les 6 sites (126 URL) : aucun servi. L'alerte d'hier est périmée : **confirmé** par le run 46152318912 du 28/11 (0 erreur), et le fichier répond toujours 404 le 29/11 à 06h16 UTC.
- 1 « à optimiser » connu (title 64 car. de l'article douleurs). Certificat 72 jours. 0 Issue (canal Issue retiré le 30/10, l'email le remplace). Accueil 200 (61 Ko), title, H1, `index, follow`. Dernier déploiement `fcb91ea` `ready`. `cycleEnCours` vide, prochaine édition 01/12, pas de rattrapage. `optim-2026-11-16` attend toujours « publie ». Section non commitée (commit refusé en session planifiée).

## Passage du dimanche 29/11/2026 (06h16 UTC) : filet normal
- Run planifié 46152318912 (28/11 13h59 UTC) success, rapport lu dans le log : 0 erreur, 2 « à optimiser » connus (title 64 car. de l'article douleurs ; NICE NG12 en 403, bruit intermittent). Tunnel 41 pages, 31 liens de paiement, 21 fichiers techniques sur 6 sites : aucun servi. Certificat 71 jours. 0 Issue. Accueil chargé à 06h16 UTC : 200 (61 Ko), title, H1 « Virginie Deconinck », `index, follow`. `cycleEnCours` vide, `lastEdition` 15/11, prochaine édition 01/12 (jour J de la tâche mensuelle, pas de rattrapage). `optim-2026-11-16` attend toujours « publie ». Section non commitée (commit non tenté en session planifiée).

## Audit du lundi 30/11/2026 (run cloud 46365161561 lancé à la main à 06h16 UTC, 4 rapports sur 4)
- Filet normal (runs planifiés success jusqu'au 29/11 14h01 UTC, 0 Issue, accueil 200 avec title, H1, `index, follow`). Rapports : 0 erreur, 2 « à optimiser » connus. Aucune page modifiée depuis le 23/11. Pas de rattrapage (prochaine édition 01/12 = jour J de la tâche mensuelle).
- **Texte affiché des 29 pages lu EN ENTIER cette fois** (dédoublonné des lignes communes : ~262 k caractères). Rendu des 29 pages regardé en planches 375/1280 : 0 débordement, 0 image cassée.
- **Défaut trouvé : /blog FAQ « Deux articles de fond par mois environ »** (visible + JSON-LD), périmé depuis le 27/11. Patch prêt `~/Downloads/RCF-site-correctifs/optim-2026-11-30.patch` (« Un article de fond par mois, le 1er. »), JSON-LD validé, `git apply --check` OK. Branche non créée (actions refusées en session planifiée). À intégrer de préférence à la publication cheveux du 01/12 (même fichier).
- Nuances de fond proposées, NON préparées : mitochondries affirmées sur accueil et /perimenopause mais prudentes sur /biohacking ; FAQ histamine « explique » contre corps « pas une chaîne causale démontrée » ; accueil « 30% de densité dermique » contre /collagene « 30 % du collagène cutané ».
- Bouton LEVIER vu à l'écran : toujours sans texte lisible, `optim-2026-11-16` attend « publie ». Article douleurs toujours JAMAIS EXPLORÉ (14 jours).
- Acquisition : 0 candidature depuis le 11/11 (2 étiquetées site en novembre). Test S48 : 10 venues du site (graisse 6 via story 25/11, accueil 2, ventre 1 brevo, muscle 1). **Post FB 27/11 : 0 inscription, 2e post FB de suite à zéro**, à voir avec Pilote Instagram. GSC 28 j : 42 clics (=), 1 004 impr. (−37 %, estrobolome 55→14). « lessencedulogis.fr renouvellement cellulaire » = marque d'un autre site, bruit.
- Dossier : `~/Downloads/RCF-site-correctifs/audit-2026-11-30.md`. Section non commitée (commit non tenté en session planifiée).

## Passage du mardi 01/12/2026 (06h15 UTC) : filet normal, jour J du cycle mensuel
- Run planifié 46465098812 (30/11 16h43 UTC) success, log relu en entier (800 lignes) : 0 erreur, 2 « à optimiser » : title 64 car. de l'article douleurs (connu) et DOI 10.1186/s12902-025-01850-2 en 502 sur l'article sommeil (NOUVEAU, mais il répond 200 chez Springer le 01/12 à 06h20 UTC et Crossref le connaît : bruit passager, rien à corriger), tunnel 41 pages / 31 liens de paiement / 21 fichiers techniques sur 6 sites, aucun servi. Certificat 69 jours. 0 Issue. Accueil chargé à 06h15 UTC : 200 (61 Ko), title, H1 « Virginie Deconinck », `index, follow`. `cycleEnCours` vide, `nextPlanned` = aujourd'hui : le cycle cheveux appartient à `cycle-editorial-mensuel`, pas de rattrapage. `main` local en retard d'1 commit (battement de cœur du 30/11). Section non commitée (session planifiée).

## 01/12/2026 : article cheveux PUBLIÉ
La routine de 7 h 33 avait tout contrôlé mais la fusion et le push lui ont été refusés (approbation humaine). Fusion et push faits dans la session « Pilote site internet » sur le GO du 27/11 (« publue », version 1a552cf), Virginie présente.

## Passage du mercredi 02/12/2026 (06h16 UTC) : filet normal
- Run planifié 46771615943 (01/12 23h38 UTC) success, log relu : 0 erreur, 4 « à optimiser » : title 64 car. de l'article cheveux (NOUVEAU, publié hier, même cas que douleurs : sans impression, rien à mesurer, laissé tel quel) ; title 64 car. de douleurs (connu) ; NICE NG12 en 403 (bruit connu) ; **/blog 932 Ko (> 900 Ko, NOUVEAU)**. Certificat 68 jours, domaine 296 jours. Tunnel 42 pages, 33 liens de paiement, 21 fichiers techniques sur 6 sites : aucun servi. 0 Issue. Accueil chargé à 06h16 UTC : 200 (61 Ko), title, H1 « Virginie Deconinck », `index, follow`.
- **/blog 932 Ko mesuré** : les 8 vignettes sont servies en `w=1200` (913 Ko au total), toutes en `loading="lazy"`, donc une lectrice ne les charge pas toutes d'un coup. En `w=600` le total tombe à 427 Ko. Le seuil est franchi mécaniquement par la 8e carte, il le sera davantage chaque mois. Piste non préparée (à trancher avec la largeur réelle d'affichage des cartes) : `w=600` ou `srcset` sur les vignettes du blog. Pas une alerte.
- `cycleEnCours` vide, `lastEdition` 01/12, `nextPlanned` 02/01/2027 (décision de Virginie du 01/12, lendemain du réveillon) : pas de rattrapage. Dernier déploiement `55d2595` `ready`. Section non commitée (commit refusé en session planifiée).

## Passage du jeudi 03/12/2026 (06h16 UTC) : filet normal
- Run planifié 47037616881 (03/12 04h45 UTC) success, rapport lu dans le log : 0 erreur, 5 « à optimiser » : titles 64 car. de cheveux et douleurs (connus), NICE NG12 en 403 (bruit connu), /blog 936 Ko (connu, piste vignettes `w=600` du 02/12 toujours non tranchée), **DOI 10.3390/jcm12031115 en 502 sur l'article cheveux (NOUVEAU)** : il répond 200 via doi.org (MDPI) et Crossref le connaît le 03/12 à 06h16 UTC, bruit passager. Certificat 67 jours, domaine 295 jours. Tunnel 42 pages, 33 liens de paiement, 21 fichiers techniques sur 6 sites : aucun servi. 0 Issue. Accueil chargé à 06h16 UTC : 200 (61 Ko), title, H1 « Virginie Deconinck », `index, follow`.
- Aucun run le 02/12 : 01/12 23h38 puis 03/12 04h45 UTC (29 h d'écart, cron GitHub décalé). Dernier run à moins de 2 h au moment du contrôle, donc pas d'anomalie ; à surveiller si l'écart se répète.
- `cycleEnCours` vide, `lastEdition` 01/12, `nextPlanned` 02/01/2027 : pas de rattrapage. Section non commitée (session planifiée).

## Passage du vendredi 04/12/2026 (06h16 UTC) : filet normal
- Run planifié 47276667796 (04/12 05h49 UTC) success, rapport lu dans le log, 0 `##[error]` : 0 erreur, 4 « à optimiser » tous connus (titles 64 car. de cheveux et douleurs, NICE NG12 en 403, /blog 932 Ko). Les deux DOI en 502 des 01/12 et 03/12 ne ressortent plus : bruit passager confirmé. Certificat 65 jours (08/02/2027), domaine 294 jours. Tunnel 42 pages, 33 liens de paiement, 21 fichiers techniques sur 6 sites : aucun servi. 0 Issue. Accueil chargé à 06h16 UTC : 200 (61 Ko), title, H1 « Virginie Deconinck », `index, follow`. Run quotidien revenu à l'heure (03/12 04h45 puis 04/12 05h49 UTC).
- `cycleEnCours` vide, `lastEdition` 01/12, `nextPlanned` 02/01/2027 : pas de rattrapage. Section non commitée (session planifiée).

## 04/12/2026 : bascule Podia vers Stripe le 14/12 (confirmée par Virginie dans « Pilote site internet »)
- Site public : 44 fichiers lus, Podia n'apparaît que dans les `sameAs` JSON-LD de `index.html` et `a-propos.html` (4 lignes). Aucun bouton d'achat du site ne pointe vers Podia : ils vont vers le-systeme-dck et page197 (étape 6 du plan de migration, pas ce dépôt).
- Retrait prêt sur la branche locale `podia-bascule-14-12` (commit 5aa1ee3, JSON-LD revalidé). **Le 14/12 : fusionner dans main et pousser, Virginie présente.**
- Le même jour : ajouter `podia\.com` aux `faits_interdits` de `automation/tunnel.json`. Le contrôle quotidien signalera alors tout lien Podia oublié sur les pages de vente. Pas avant : elles portent encore les boutons Podia légitimes.
- Si l'adresse définitive du nouvel espace existe à cette date, l'ajouter aux `sameAs` à la place.
