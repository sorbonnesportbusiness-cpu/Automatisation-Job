# Journal des portails carrières — Veille SSB

Ce fichier est la mémoire collective de la veille : chaque semaine, la personne qui lance
le skill met à jour cette liste (portails qui ont donné des offres, portails devenus
stériles, nouveaux portails découverts). Le skill `veille-ssb` lit ce fichier comme
référence avant de choisir où chercher.

Dernière mise à jour : 2026-10-15 au soir (moissonneur d'API et offres à l'étranger, voir plus bas).

## Portails employeurs validés (accès libre, fiables)

| Portail | Employeur | Dernière offre trouvée | Notes |
|---|---|---|---|
| jobs.fft.fr | FFT / Roland-Garros | 2026-10-07 | Très fourni, plafonner à 2 offres. Seules les 20 dernières offres s'affichent sans JS |
| carrieres.lfp.fr | LFP / LFP Media | 2026-10-07 | Teamtailor, uniquement des stages en ce moment |
| carrieres.alpes2030.org | COJOP Alpes 2030 | 2026-10-07 | Teamtailor, plus de 60 offres dont une vingtaine de stages début 2027. Flux `/jobs.rss` |
| parissaintgermain.wd3.myworkdayjobs.com/fr-FR/rejoigneznous | PSG | 2026-10-07 | Pages en JS mais fiches lisibles via l'API publique Workday (`/wday/cxs/parissaintgermain/rejoigneznous/jobs`) |
| jobs.world.luccasoftware.com/rejoignez-le-paris-basketball-et-participez-a-son-developpement-ambitieux | Paris Basketball | 2026-10-07 | La racine du domaine redirige vers lucca.fr : utiliser cette URL |
| federation-francaise-de-cyclisme.welcomekit.co | FFC | 2026-10-07 | |
| join.com/companies/parisladefense-arena | Paris La Défense Arena (Plenitude Arena) | 2026-10-07 | Dates et début visibles sur chaque fiche |
| careers.ol.fr/search | Olympique Lyonnais / Eagle Football Group | 2026-10-07 | SuccessFactors, date affichée par offre |
| careers.flatchr.io/fr/company/ffr | FFR | 2026-10-07 | Le site ffr.fr est 100 % JS, passer par Flatchr. 404 passagers possibles |
| cnosf.taleez.com | CNOSF | 2026-10-07 | API `https://<slug>.taleez.com/api/careez` (publishDate) |
| olympique-de-marseille.taleez.com | OM | 2026-10-07 | Fiches taleez.com/apply/... lisibles, indiquent si le recrutement est fermé |
| recrutement.lemans.org/search | ACO (24 Heures du Mans) | 2026-10-07 | « Publiée le » sur chaque fiche |
| carrieres.aso.fr | A.S.O. (Tour de France, Marathon de Paris) | 2026-10-07 | Flux `/jobs.rss`, souvent de la finance/comptabilité |
| carrieres.amaury.com | L'Équipe (groupe Amaury) | 2026-10-07 | Flux `/jobs.rss` |
| careers.wbd.com | Eurosport | 2026-10-07 | Chercher « France » |
| betclic-group.breezy.hr | Betclic | 2026-10-07 | `/json` liste tout |
| careers.fdjunited.com | FDJ United | 2026-10-07 | datePosted en JSON-LD |
| api.lever.co/v0/postings/winamax?mode=json | Winamax | 2026-10-07 | Surtout poker et tech, filtrer |
| api.smartrecruiters.com/v1/companies/<société>/postings?country=fr | Red Bull, Ubisoft, Salomon, Continental, Courir, JDE Peet's | 2026-10-07 | API publique, releasedDate |
| careers.essilorluxottica.com | EssilorLuxottica (partenariat LFP) | 2026-10-07 | |
| jobs.adidas-group.com | adidas France | 2026-10-07 | Trier par date, beaucoup de retail à filtrer |
| careers.lacoste.com/sitemap.xml, joinus.decathlon.fr/sitemap.xml | Lacoste, Decathlon | 2026-10-07 | Listes en JS ; API DigitalRecruiters `api.digitalrecruiters.com/public/v1/careers-site/job-ads` |
| inrecruitingfr.intervieweb.it/glevents | GL events (Stade de France, LOU Rugby) | 2026-10-07 | Flux JSON gl-events.com/fr/webgl_gl/get_hr_data |
| carrieres.lefebvre-dalloz.fr | Lefebvre Dalloz | 2026-10-07 | Stages PPI droit du sport |
| emplois.parisentertainmentcompany.com | Accor Arena / adidas arena | 2026-09-28 | Stérile le 2026-10-07 (postes techniques uniquement) |

## Agrégateurs et plateformes qui fonctionnent

- **HelloWork** : `hellowork.com/fr-fr/emploi/recherche.html?k=<mots>&st=date`. Chaque fiche
  `/fr-fr/emplois/<id>.html` contient un JSON-LD avec datePosted et validThrough. Meilleur
  agrégateur de la veille. Chercher par nom d'employeur seul, pas « employeur + mot-clé ».
- **La Bonne Alternance** : fiches `/emploi/<sub_type>/<id>/<slug>` avec « Publiée depuis X jours ».
  Garder seulement offres_emploi_lba et offres_emploi_partenaires.
- **Meent** (cabinet sport et entertainment) : wearemeent.com/nos-offres.
- **Sport Stratégies** : `sportstrategies.com/wp-json/wp/v2/offre-emploi?per_page=100&after=<date>`
  donne la liste datée ; le statut « Recrutement en cours » est sur la fiche.
- **GlobalSportsJobs** : API `hub.globalsportsjobs.com/api/vacancy` filtrable sur la France.
  Utile pour Sportfive, dont le site carrières bloque l'accès.
- **choisirleservicepublic.gouv.fr** : `/nos-offres/filtres/domaine/3507/date-de-publication/14_derniers_jours/`
  (jeunesse et sports). Ajouter `/experience/1835/` pour les débutants.
- **emploi-territorial.fr** : `/emploi-mobilite/?search-fam-metier=C5` (famille Sport des collectivités).
  User-Agent de navigateur obligatoire.
- **travaillerpourparis.offres.paris.fr** : offres de la Ville de Paris.
- **Village de la Justice** : `browse.php?cat=174` (stages), `cat=175` (alternance). Chercher
  « sport » dans les extraits. **Law Profiler** : `?page=offres&keyword=sport`.
- **Ecofoot** (ecofoot.fr/offres-emploi-sport) : relaie les posts LinkedIn des clubs.
- **LinkedIn sans connexion** : les fiches `/jobs/view/<id>` se lisent sans compte. Recherche :
  `linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=<mots>&location=France&f_TPR=r1209600`.
  Espacer les appels de 5 secondes ou plus (429 sinon). Ne livrer le lien LinkedIn que si
  l'employeur n'a pas de fiche ailleurs. Les petits clubs ne publient souvent que là.

## Ajouts du 2026-10-08 (veille élargie, 212 offres)

- **Sitemaps des sites carrières Teamtailor** (jobs.fft.fr, carrieres.lfp.fr, carrieres.alpes2030.org) :
  ils listent toutes les offres, la page d'accueil n'en montre que 9. Flux `/jobs.rss` aussi.
- **API publiques à interroger à chaque veille** : Workday PSG et Havas (`/wday/cxs/.../jobs`),
  DigitalRecruiters (Decathlon, Lacoste), Breezy Betclic (`/json`), Ashby EGYM et ScorePlay,
  Lever Trainsweateat et Winamax, SmartRecruiters (Salomon, Courir, Red Bull, Continental),
  Flatchr FFR, Welcome Kit (`<slug>.welcomekit.co` : Nutripure, Team Vitality, EBRA).
- **GlobalSportsJobs** (`hub.globalsportsjobs.com/api/vacancy`, filtre France) : seule porte
  d'entrée lisible vers Sportfive (Groupama Stadium, clubs commercialisés par Sportfive).
- **Crédit Agricole** : `groupecreditagricole.jobs/fr/nos-offres/mot-cles/<mot>/` (couvre LCL,
  CA Assurances, Amundi, caisses régionales). Seul grand annonceur avec un stage sponsoring sport ouvert.
- **LinkedIn sans connexion** : 10 cartes par page (paginer start=0, 10, 20). Requêtes les plus
  productives : partenariats, marketing sportif, événementiel sportif, communication club, club
  football, juriste sport. Bruit : billetterie, hospitalités, paris sportifs, golf, cyclisme.
- **Fédérations** : l'API WordPress media (`/wp-json/wp/v2/media?search=offre`) repère les fiches
  de poste PDF datées (FFHG, CPSF). careers.fia.com/rss.php pour la FIA.
- **Stériles ce jour** : Taleez (CNOSF, FFF, OM) refuse les connexions ; Jooble, TeamWork Online,
  Work In Sports (403) ; Hitmarker, Jobijoba, Meteojob (JS) ; ligues régionales *.fff.fr (403) ;
  sites carrières de SG, BPCE, EDF, Orange, TotalEnergies, SNCF (aucun poste sponsoring).

## Ajouts du 2026-10-09

- **Nouveaux portails productifs** : campsider.welcomekit.co (marketplace sport d'occasion, 4 stages) ;
  lawprofiler.com (et non .fr) `?page=offres&keyword=sport`, offres droit du sport datées (LFP, FFF) ;
  recrutement.angers.fr `/wp-json/wp/v2/job?per_page=100` ; fftri.com/nosoffres/bourse-a-lemploi (PDF datés) ;
  ffvolley.org/la-ffvb/emploi (PDF, dater par Last-Modified) ; ffs.fr/carrieres ; urbansoccer.softy.pro/offres.
- **group.bnpparibas** : 403 pour curl et WebFetch, mais les fiches se lisent dans le navigateur intégré
  (stage sponsoring tennis trouvé ainsi). L'API Workday BNP répond 422.
- **Accès précisés** :
  - GlobalSportsJobs : `api/vacancy?search=*&filter={"country":"France"}` (URL-encodé), ou la page
    `hub.globalsportsjobs.com/company/sportfive` pour Sportfive.
  - La Bonne Alternance : API publique `/api/v1/search?q=<mots>&hitsPerPage=100`.
  - emploi-territorial : `&page=N` renvoie N×20 offres d'un coup (familles C5, A6).
  - choisirleservicepublic : le filtre débutant ne marche que dans l'ordre
    `/domaine/3507/experience/1835/date-de-publication/14_derniers_jours/`.
  - CANAL+ : jobs.canalplus.com en 403, les stages se lisent sur HelloWork (« Canal Plus »).
  - Eurosport : POST `careers.wbd.com/widgets` avec le pays France.
  - FDJ United : `careers.fdjunited.com/fr/search-jobs/results?RecordsPerPage=300` (en-tête X-Requested-With).
  - fff.taleez.com/api/careez répond de nouveau.
- **ATS testés sans offre utile** : Infront (Teamtailor), Wasserman et Dentsu/MKTG (Workday), Fever et
  Genius Sports (Greenhouse), DAZN (RSS, rien en France), UTMB (Flatchr), Lagardère (RSS), France
  Télévisions, Basic-Fit (Workday, postes en club), Petzl (Flatchr), alltricks et webedia (Welcome Kit).
- **Bloqués ce jour** : sofoot.com, seetickets.com, jobs.layan.eu (Rossignol), ekoi.fr, unibet.fr, AXA,
  Allianz, RATP, Back Market (403) ; welcomekit.co en 429 après quelques appels ; HelloWork en 403
  au-delà de 8 requêtes parallèles (0,7 s entre fiches passe).
- **Stériles** : Village de la Justice (466 fiches, rien en sport), cabinets avec pratique sport, PMU
  (0 offre, passe par JobTeaser), ligues LNR/LNB/LNH/LNV, FFBB, Agence nationale du Sport, CDOS, INSEP,
  Ville de Paris (576 offres lues), annonceurs hors Crédit Agricole et BNP Paribas.

## Ajouts du 2026-10-12

- **HelloWork** : le JSON-LD est écrit `type="application/ld&#x2B;json"` (adapter les regex). `datePosted` est
  rafraîchi à chaque republication : l'identifiant donne l'ancienneté réelle (~84,3 M au 12/10, ~82,2 M vers le 12/08).
- **Accès corrigés** :
  - Havas : `wd3.myworkdaysite.com/wday/cxs/havas/GroupExternalCareerSite/jobs` (l'ancienne adresse répond 404).
  - DigitalRecruiters (Decathlon, Lacoste) : POST `api.digitalrecruiters.com/public/v1/careers-site/job-ads?domainName=<domaine>&limit=100&page=N&locale=fr_FR`
    corps `{"filters":{}}` ; fiche datée par GET `/job-ads/<id>?...&withJsonld=1`.
  - FDJ United : `/search-jobs/results` vide ; utiliser `careers.fdjunited.com/en/sitemap.xml` (fiche FR en remplaçant
    `/en/job/` par `/fr/emploi/`) ou paginer `/fr/search-jobs?p=N`.
  - ACO (recrutement.lemans.org) : rendu JS, lire au navigateur intégré.
  - GlobalSportsJobs : date et lien d'origine seulement sur `/vacancy/<slug>` (l'id UUIDv7 encode aussi la date).
  - La Bonne Alternance : ajouter `type_filter_label=Offres d'emploi partenaires` (sinon candidatures spontanées).
  - Meent : offres et publishDate embarquées dans le HTML de `/nos-offres`.
  - choisirleservicepublic : recherche `/nos-offres/filtres/mot-cles/<mot>/date-de-publication/14_derniers_jours/page/N/`.
  - emploi-territorial : `?search-type-contrat=06` (stages), `05` (apprentissage), combinable avec `&page=N`.
  - Village de la Justice : `browse.php?cat=20&offset=N` liste toutes les annonces.
- **Nouveaux portails** : compagniedesalpes.softy.pro/offers?page=N (domaines skiables, JSON dans `data-page`) ;
  SmartRecruiters `Ubisoft2` (et non `Ubisoft`) ; fftir.org `/wp-json/wp/v2/posts?search=offre` (PDF image) ;
  ffhandball.fr `/wp-json/wp/v2/internal-ad` et `external-ad` ; Fever Greenhouse `feverup` ; Workable
  (`apply.workable.com/api/v3/accounts/<slug>/jobs`, Two Circles) ; FFA Recruitee ; PMU `pmu-recrute.talent-soft.com`
  (0 offre) ; ANJ `choisirleservicepublic.gouv.fr/employeurs/330_autorite-nationale-des-jeux-anj_1/` ; TotalEnergies
  RSS `jobs.totalenergies.com/fr_FR/careers/SearchJobs/<mot>/feed/` ; Allianz, Orange et Société Générale lisibles au navigateur intégré.
- **LinkedIn** : « stage agence événementielle sport » fait remonter les petites agences (Eventeam, Ball'N Connect) ;
  les employeurs relayés par Profession Sport & Loisirs (ex. OSARC) ne publient que là.
- **Stériles ou bloqués ce jour** : Taleez CNOSF/OM/Mouratoglou (connexion refusée ; fff.taleez.com répond), Welcome
  to the Jungle (403), recrutement.fff.fr et ligues *.fff.fr (403), recrutement.ffe.com (Cloudflare), Macif (403),
  21 pages Welcome Kit de startups vides (Karmine Corp, Gymlib, Kiplin, Weezevent, Onefootball...), Eurosport via WBD,
  Sodexo Live!, Golazo (rien en France), Compagnie des Alpes sur JobTeaser (403, mais softy.pro marche), sites emploi
  des grandes villes (404 ou sans liste), Village de la Justice et Law Profiler (rien de nouveau en sport).
- **FFBB** : descriptions en image de PDF, missions et expérience invérifiables : offres écartées.

## Ajouts du 2026-10-15

- **GlobalSportsJobs a migré** : `hub.globalsportsjobs.com/vacancy/...` et `/api/vacancy` sont morts (redirection 200
  vers la liste `www.globalsportsjobs.com/jobs`, que la revérification de `publish.sh` prend pour une page vivante).
  Nouvelle API : `api.globalsportsjobs.com/api/jobs?location=France&limit=50` (max 50, paginer avec `nextCursor`),
  détail `api.globalsportsjobs.com/api/jobs/<id>` (status, isExpired, postedAt, applicationUrl). Les fiches
  `www.globalsportsjobs.com/jobs/<id>` sont en JS et `isGated` : livrer l'`applicationUrl` de l'employeur.
  Les 6 offres Sportfive encore ouvertes du tableau ont été repointées vers jobs.sportfive.com (403 en curl, lisible
  au navigateur intégré) ; le stage ADV Billetterie CSE, absent de l'API, a été retiré.
- **Nouveaux portails productifs** : hopscotch-recrute.talent-soft.com (Hopscotch Sport, Sport & Co, Le Public Système) ;
  careers.aroma-zone.com (Teamtailor, `/jobs.rss`, stage événementiel sportif) ; careers.danone.com (sitemap, équipe
  Sponsorship) ; FFBaD `frontwebservice.ffbad.org/api/career` (API datée) ; FFVoile `ffvoile_recrute.asp` (offres du
  siège, certains PDF morts) ; jobs.fft.fr héberge aussi les ligues et comités de tennis ; Accor Arena sur Teamtailor
  (`/jobs.rss`).
- **Accès précisés** :
  - softy.pro : offres dans `<script data-page="app">`, lien public par `softy_id` (pas `id`).
  - Workable : `GET apply.workable.com/api/v1/widget/accounts/<slug>` donne tout sans 429 (Two Circles = `twocircles`).
  - Welcome Kit : `datePosted` dans le code de la fiche ; le slug d'URL peut mentir sur l'intitulé (Campsider).
  - DigitalRecruiters : la fiche détaillée se lit avec `job_ad_id` seul.
  - emploi-territorial : `?adv-search=<mot>&page=N` trouve des postes sport hors famille C5 ; la référence
    `O<dép><AAMMJJ>` donne la date de première publication (repère les republications).
  - choisirleservicepublic : filtre ministère des Sports `/nos-offres/filtres/organisme/44/`.
  - LinkedIn : l'ID d'un post donne sa date (`id >> 22` = millisecondes). 105 requêtes à 5-9 s passent sans 429 bloquant.
  - Ecofoot : les boutons « Voir l'offre » mènent directement chez l'employeur (Workday PSG, careers.ol.fr, jobs.fft.fr).
  - orange.jobs : POST `/widgets` ; API Workday publiques de Coca-Cola, Renault et Pernod Ricard ; SmartRecruiters Accor.
- **Employeurs qui ne publient que sur LinkedIn** : GiG (stages paris sportifs à Labège), KENEO/Eventeam, Spartner,
  STRADA Marketing (commerciaux teamwear adidas), Aono (présentation sportive), Potel et Chabot (Roland-Garros, Hosco refuse).
- **Slugs ATS valides mais sans offre utile** : Ashby fnatic ; Lever teamsnap ; Greenhouse catapultsports, riotgames,
  kambi, betsson ; Teamtailor shotgun, teamliquid, endeavor ; Breezy img ; Recruitee ticketswap.
- **Stériles ou bloqués ce jour** : Village de la Justice (fiches « rubrique Emploi désactivée » après une attaque,
  retour annoncé le 16/10) ; Law Profiler (31 mots-clés, rien) ; Meent, La Bonne Alternance (bruit) ; Ville de Paris
  (584 offres) ; Agence nationale du Sport (page emploi 404) ; France Télévisions, JobTeaser, Ironman, Le Public
  Système, Auditoire, Uniteam (403 ou connexion refusée) ; lesportrecrute.fr, recrutement.ffe.com, *.fff.fr ; Taleez
  Mouratoglou ; Société Générale (JS) ; BNP Paribas (403) ; CANAL+ (aucun stage sport).

## Ajouts du 2026-10-15 (soir) : moissonneur d'API et étranger

- **Moissonneur** : `scripts/harvest.py` lit toutes les sources de `references/sources.json` (55 au 15/10) en une
  minute et écrit les candidates dans `out/candidats/<date>-api.json`. Types gérés : workday, smartrecruiters, lever,
  greenhouse, ashby, teamtailor, workable, breezy, recruitee, personio, pinpoint, jobylon, schema_feed (softgarden),
  rss / successfactors_rss, globalsportsjobs. Ne plus interroger ces sources à la main : chercher ailleurs et ajouter
  toute nouvelle source à API dans `sources.json`.
- **GlobalSportsJobs** : branché dans le moissonneur, 12 pays européens, `careerStage=0` (stages et jobs étudiants) ;
  `q=intern` filtre par mot-clé. Le lien livré est l'`applicationUrl` de l'employeur (fiche GSJ réservée aux membres).
- **Étranger, sources validées (API)** : UEFA et EFC (Jobylon 2972 et 3210), FIFA (`jobs.fifa.com/jobs.rss`), CIO
  (RSS SuccessFactors `ioc.jobs.hr.cloud.sap`), OBS, Formula E, Premier League et Manchester United (Pinpoint, sans date :
  la relever sur la fiche), Borussia Dortmund (`karriere.bvb.de/jobs.feed.json`), PSV (Recruitee `psv`), Arsenal et
  Juventus (Teamtailor), City Football Group (RSS), DFB (Personio), Infront (Teamtailor), Red Bull (SmartRecruiters
  mondial, très bruyant : regex `exclure`), Sportradar, Entain, PUMA, Nike, The North Face, CAA, IMG, Wasserman,
  Two Circles, Riot, ESL FACEIT, Genius Sports, On, Strava, WHOOP, Amer Sports, DAZN.
- **Étranger, HTML ou navigateur seulement** : Eintracht Frankfurt `klub.eintracht.de/jobs/ag/` (dates de clôture,
  pas de publication) ; Atlético de Madrid `/ofertas` (date en clair) ; Club Brugge `jobs.clubbrugge.be/en` ; Everton
  (sitemap + JSON-LD) ; Ajax (AFAS, JS) ; Tottenham (iTrent) ; West Ham (inRecruiting, jeton CSRF) ; Chelsea (API UKG
  Ready sans date) ; World Rugby / RWC 2027 (XML SuccessFactors sans date) ; WADA (BambooHR `wada.bamboohr.com/careers/list`) ;
  World Aquatics (Lucca) ; UK Sport `uksport.gov.uk/jobs-in-sport/search-all-vacancies?pg=N` (34 pages, agrégateur
  britannique lisible) ; adidas `jobs.adidas-group.com/search/?q=intern&locationsearch=Herzogenaurach&sortColumn=referencedate&sortDirection=desc`.
- **LinkedIn à l'étranger** : même recherche sans connexion avec `location=<pays en anglais>&f_E=1` (stages). La date
  exacte est dans `<time datetime>` des cartes de recherche ; `id >> 22` ne marche pas sur les ID `/jobs/view`.
  Employeurs trouvés ainsi : FC Bayern, Werder Brême, 1. FC Köln, Lidl-Trek, Würth, HYROX, Wimbledon, NAC Breda,
  Albert Heijn (stage sponsoring), Sportium.
- **Règle de langue (2026-10-16)** : intitulé et contenu en français ou en anglais, sinon l'offre est écartée.
  Conséquence : la plupart des clubs et fédérations allemands, néerlandais et espagnols (DFB, DFL, Bayern, BVB,
  PSV, LaLiga, Infront Allemagne) ne donnent rien ; les sources utiles à l'étranger sont celles qui recrutent en
  anglais (UEFA, FIFA, CIO, Premier League, clubs anglais, Red Bull graduate programmes, adidas, PUMA, agences).
- **Règle étranger** : Europe seulement (France, Royaume-Uni, Espagne, Italie, Allemagne, Suisse, Benelux, Portugal,
  Monaco, Irlande, Autriche, pays nordiques, Pologne), postes juniors explicites. Les stages américains (PGA Tour, MLB,
  ESPN, Nike Beaverton, LA28) exigent le droit de travailler aux États-Unis : écartés.
- **France, nouveaux** : BOOST (cabinet de recrutement 100 % sport, Teamtailor, mandats AJ Auxerre, ESTAC, Winamax,
  Asics), TOCA Social (Workable), Sorare (Ashby, tech seulement).
- **Bloqués ou stériles** : jobsinfootball, sportbusiness.com, teamworkonline, workinsports (403) ; Formula 1 (Workday 422) ;
  ATP, DP World Tour, America's Cup (403) ; Bayern et Feyenoord (timeout) ; Real Madrid et AC Milan (pas de portail) ;
  LaLiga, WADA, World Athletics (aucune offre ouverte hors candidature spontanée) ; clubs de Ligue 1 et Top 14 toujours
  sans ATS (LinkedIn seulement) ; stades français sans site carrières.

## Ajouts du 2026-10-16 : France

- **Moissonneur** : 84 sources. Nouveaux lecteurs : DigitalRecruiters (Decathlon, Lacoste), Taleez (FFF, OM, CNOSF ;
  refuse parfois les connexions), Flatchr (FFR), WordPress (Intersport, VMATCH, CVsportsjob). Mémoire des refus :
  `references/ecartees.txt` (le moissonneur ne repropose pas une offre déjà refusée à la relecture).
- **Nouvelles sources France** : Intersport France (WordPress, 885 offres, regex `exclure` pour le magasin) ; Eventeam
  Group / KENEO (Teamtailor `recrutement.eventeam-group.com`) ; JD Sports France (Greenhouse `jdsportsfr`) ; Basic-Fit
  (Workday, surtout clubs) ; annonceurs en filtre « sport » : Pernod Ricard, Mondelez, Coca-Cola (Workday), ENGIE,
  TotalEnergies (flux « sponsoring »), MAIF, Groupama Gan, Matmut, Air France (RSS Talentsoft, 20 dernières offres) ;
  conseil : Roland Berger (SmartRecruiters), PwC (Workday), BearingPoint, Comexposium, RELX/LexisNexis.
- **Agrégateurs** : Wizbii (page entreprise + offre en JSON sans compte), Talentview (groupe SSM : Spartner, RnK,
  Novabox ; JSON avec en-tête Origin), talent.com (date sur la fiche, lien employeur derrière un anti-robot : retrouver
  l'offre par son intitulé), lesportrecrute.fr de nouveau lisible en curl, France Travail (liste en curl, détail au
  navigateur), fac de sport de Strasbourg (RSS F3S).
- **Clubs pros (sondage de 78 entités le 16/10)** : aucun ATS public avec des offres. Ils publient sur HelloWork par lots
  (multidiffuseur) : chercher le NOM DU CLUB seul sur HelloWork (Stade Rennais, FC Lorient, FC Metz, Stade Toulousain,
  Stade Rochelais...) et sur LinkedIn. Taleez coupe l'IP une quinzaine de minutes après une dizaine de requêtes.
  Bourse de l'emploi FFGolf : HTML, 77 offres, filtres marketing et stage. Racing 92 : join.com vide.
- **Bloqués ou stériles** : optioncarriere, jobted (anti-robot JS) ; cadremploi, keljob, emploi.lefigaro, monster, AXA,
  intersport.fr, Fidal, Fieldfisher, Kearney (403) ; iquesta (connexion) ; Village de la Justice encore en 403 le 16/10 ;
  Workday 422 pour Live Nation/Ticketmaster, Renault, L'Oréal ; écoles (AMOS, ISC, ESSCA, ESSEC) via JobTeaser seulement.

## Portails stériles ou bloqués (à retester occasionnellement)

- **Bloqués** : welcometothejungle.com (403, ce qui cache l'esport, la sportstech et les petites
  agences), jobteaser.com (403), jobs.sportfive.com (403), group.bnpparibas (403), apec.fr et
  indeed.fr (403), lesportrecrute.fr (Cloudflare).
- **Payant** : app.lecafedusportbiz.fr (employeurs réservés aux membres Premium).
- **Jamais fiable** : sportjobshunter.com (affiche des offres closes comme ouvertes).
- **Sans offre utile au 2026-10-07** : Team Vitality, FFVoile, Agence nationale du Sport, AFLD, ANJ,
  ligues LNR/LNB/LNH/LNV (LinkedIn seulement), clubs sans portail (OGC Nice, Strasbourg, Brest,
  TFC, Auxerre, Angers, ASSE, Metz, Racing 92, Stade Français, ASM, UBB, Castres, Bayonne, USAP,
  Stade Toulousain, ASVEL, LOSC, RC Lens, FC Nantes), équipes cyclistes, Big Four (aucun poste
  sport), cabinets d'avocats (Racine, De Gaulle Fleurance, Joffe, Delsol), Riot, DAZN, Octagon,
  Two Circles, Puma, Nike France (retail seulement), PASS (stages de la fonction publique).

## Mise à jour du 2026-10-17

- **Nouveaux portails** : Wellhub (Greenhouse gympass, ajouté à sources.json) ; Paris La Défense Arena (join.com, createdAt dans
  __NEXT_DATA__) ; careers.lagardere.com/jobs.rss (Teamtailor) ; jobs.makesense.org (JSON-LD, relaye KCO et agences événementielles) ;
  Hopscotch (talent-soft, flux offerRss.ashx?LCID=1036) ; FFC et FF Cyclisme Welcome Kit (datePosted en JSON-LD) ;
  FFBaD frontwebservice.ffbad.org/api/career (JSON daté, pas de type harvest.py) ; GL events get_hr_data (JSON, peu de sport) ;
  careers.ol.fr (/search/?q=&sortColumn=referencedate&sortDirection=desc) ; Ville de Paris : travaillerpourparis.rec.paris.fr/search.
- **Stériles ou bloqués ce jour** : ecofoot.fr (connexion en échec), talent.com (anti-robot), lesportrecrute.fr (SPA illisible en curl),
  Village de la Justice (404), ffgolf.org (404), fftri, ffvoile, ffbb, ffjudo, ffhandball, cnosf, cros-idf, ffs.fr (JS), Club Brugge,
  Atlético (espagnol), Everton, UK Sport, adidas Herzogenaurach, Paris Entertainment Company, Lefebvre Dalloz, recrutement.lemans.org (JS),
  Paris Basketball (Lucca, JS), Octagon (postes Asie-Pacifique), Law Profiler (rien de nouveau), emploi-territorial et choisirleservicepublic
  (encadrement seulement).
- **Clubs anglais sans ATS public** (Leeds, Newcastle, Tottenham, Norwich) : LinkedIn sans connexion avec « partnerships assistant »,
  « fan engagement intern ».

## À tester

Mouratoglou Academy (Taleez refuse encore les connexions le 2026-10-15), Village de la Justice (retour annoncé le 16/10),
Alltricks (republications en masse : 3 stages retenus le 2026-10-15 avec début au 01/11).
Testés le 2026-10-12 : Sodexo Live! et Golazo (rien en France), Compagnie des Alpes (validé via softy.pro).
Testés le 2026-10-09 sans portail lisible : FFBB, Karmine Corp, Solary, Weezevent.

## Mise à jour du 2026-10-17 (relecture)

- **Nouveaux portails** : Ecofoot de nouveau lisible (59 offres, liens employeurs) ; HelloWork par nom de club (Eagle Football Group/OL
  publie par lots) ; HelloWork k=fédération française&st=date (158 offres, relais FFVolley, FFR, FFHG, FFT) ; LinkedIn
  jobs-guest/jobs/api/seeMoreJobPostings/search (HTML) et jobPosting/<id> via WebFetch, sans connexion (429 si requêtes enchaînées).
- **Stériles ou bloqués ce jour** : carrieres.amaury.com, sportstrategies.com, joinus.canalplus.com (WebFetch refusé) ; indeed (403) ;
  wearemeent.com ; careers.accorarena.com/jobs.rss ; fff.taleez.com (vide) ; ffvolley.org/la-ffvb/emploi ; LinkedIn Suisse (429) ;
  FFBaD career API (encadrement seulement) ; Lawprofiler et Lefebvre Dalloz (seniors ou hors sport) ; Greenhouse gymshark, zwift,
  peloton, hudl, twitch (sans offre utile) ; choisirleservicepublic et emploi-territorial (rien de junior).

## Ajouts du 2026-10-19
- **Nouveaux portails** : aucun ; aucune source proposée en JSON ou RSS ce jour.
- **Stériles ou bloqués ce jour** : careers.accorarena.com (domaine introuvable), careers.lagardere.com/jobs.rss (pas de sport),
  careers.fdjunited.com (déjà connus), softy.pro Compagnie des Alpes ; sportbuzzbusiness.fr (annonces de 2013-2015), jobteaser (403),
  WTTJ (recherche illisible) ; sportstrategies.com et joinus.canalplus.com (WebFetch refusé) ; talent.com (États-Unis seulement),
  lesportrecrute.fr et wearemeent.com (pas de lien individuel), La Bonne Alternance API (404) ; ffbad.org, fftt.com, ffhandball.fr (404),
  ffa.fr, cnosf.org (DNS), franceolympique.com (certificat) ; choisirleservicepublic, emploi-territorial, Ville de Paris (rien de sport) ;
  Village de la Justice (404) ; UK Sport (coaching) ; Greenhouse/Lever/Ashby/Recruitee des startups testées (404 ou vides ; SmartRecruiters
  répond 200 vide pour tout slug inconnu) ; LinkedIn guest : 429 sous 6 s entre deux requêtes, les mots-clés avec OR donnent du bruit.

## Ajouts du 2026-10-20
- **Nouveaux portails** : aucun ; aucune source proposée en JSON ou RSS ce jour.
- **Stériles ou bloqués ce jour** : OM Taleez (liste vide), GL events get_hr_data (rien de junior sport), Club Brugge (aucune offre),
  Celtic FC (JS), Liverpool FC et Newcastle United (404), UK Sport (Head of Commercial senior), careers.havas.com et beIN (DNS),
  sportfive.com/careers (403), aso.fr et lequipe.fr (WebFetch refusé), sportstrategies.com, Meent (pas de lien individuel),
  La Bonne Alternance API (404), recrutement.credit-agricole.com (DNS), Village de la Justice (404), ffbad.org et ffgolf.org (404),
  jobteaser FFBaD (403), ffnatation.fr (encadrement), emploi-territorial, choisirleservicepublic, Ville de Paris (rien de sport) ;
  Greenhouse, Ashby, Lever, Recruitee, Personio, Workable des startups sportstech testées (404) ; career.hyrox.com (DNS) ;
  LinkedIn guest : 429 après environ 8 requêtes (pause de 20 s nécessaire), Pays-Bas en 429.

## Ajouts du 2026-10-22
- **Nouveaux portails** : aucun en JSON ou RSS ; pages HelloWork `/stage/mot-cle_<mot>.html` et `/alternance/mot-cle_<mot>.html`
  (evenementiel-sportif, marketing-sportif) lisibles avec date relative ; LinkedIn par nom d'agence (« Publicis Sport stage »,
  « Havas Play stage ») productif pour les agences sport des grands groupes.
- **Stériles ou bloqués ce jour** : LinkedIn jobs-guest API (404, utiliser linkedin.com/jobs/search?...&f_E=1&f_TPR=r1209600),
  sportbuzzbusiness.fr/emploi (404), join.com Paris La Défense Arena (404), careers.lagardere.com RSS (édition seulement),
  sportstrategies.com et joinus.canalplus.com (WebFetch refusé), welcometothejungle LFP (403), PSG Workday fiche 014988 (page vide),
  group.bnpparibas (403), careers.fdjunited.com (rien de sport junior), careers.ol.fr, lemans.org, softy.pro, Welcome Kit (déjà vus),
  Eintracht Frankfurt (allemand seul), ffr.fr/emploi (vide), cros-idf.fr (DNS), ffgolf.org (404), Law Profiler, Village de la Justice (404),
  choisirleservicepublic, emploi-territorial, Ville de Paris (rien de sport), Greenhouse, Lever, Ashby, Recruitee des startups (404).
- **Non consultés ce jour** : Wizbii, La Bonne Alternance, Meent, lesportrecrute.fr, talent.com.

## Ajouts du 2026-10-23
- **Nouveaux portails** : aucun en JSON ou RSS ; frontwebservice.ffbad.org/api/career?page=2 (86 offres, dernières en page 2) et
  ffnatation.fr/la-ffn/on-recrute (HTML, surtout encadrement) à examiner ; Personio sportec-solutions valide mais sans offre utile ;
  LinkedIn jobs-guest seeMoreJobPostings répond de nouveau via WebFetch (28 requêtes sans 429, 6 à 8 s d'écart).
- **Stériles ou bloqués ce jour** : sportstrategies.com et joinus.canalplus.com (WebFetch refusé), welcometothejungle (403),
  careers.fdjunited.com, ffr Flatchr, GL events get_hr_data, careers.danone.com (sitemap trop gros), Club Brugge (aucune offre),
  UK Sport (postes seniors), LinkedIn Allemagne (429), ffgolf.org (404), ffvoile.fr (erreur serveur), fftt.com (404),
  Village de la Justice (404), Law Profiler (rien de junior), choisirleservicepublic, emploi-territorial, Ville de Paris (rien de sport),
  Greenhouse, Ashby, Lever, Recruitee, Personio, Teamtailor des startups sportstech (404 ou sans offre), career.zwift.com et
  karriere.rb-leipzig.com (DNS), recherches annonceurs (banques, assureurs) sans résultat exploitable.

## Ajouts du 2026-10-23 : alternance, droit du sport, CDI en Île-de-France

Ajoutées au moissonneur (sources.json) :
- Olympique Lyonnais / Eagle Football Group (careers.ol.fr, RSS SuccessFactors), Hopscotch Groupe (RSS Talentsoft, filtre sport), adidas France (RSS SuccessFactors `locale=fr_FR&keywords=France`), Sport Stratégies (WordPress `offre-emploi`, l'employeur et le contrat sont sur la fiche, « Recrutement terminé » = close).
- Paris Entertainment Company (Accor Arena, adidas arena, Teamtailor), On Air Fitness siège (WordPress).
- Droit : Groupe TF1 (RSS `keywords=sport`), Lefebvre Dalloz (Teamtailor, stage « droit du sport » chaque semestre), De Gaulle Fleurance et Bignon Lebray (cabinets à pratique sport, filtre sport), AFLD (PDF d'offres via WordPress media).

Portails à lire à la main (pas d'API exploitable) :
- Droit : Village de la Justice `browse.php?cat=20&offset=0..1940`, pas de recherche par mot-clé, filtrer « sport » soi-même ; Law Profiler `?page=offres&keyword=sport` ; cabinets Racine, Joffe & Associés, LPA-CGR (simply-jobs), SAJET Avocats (pratique Sports et Médias). August Debouzy et FTPA en 403 le 23/10. TAS : aucun poste. Carrières-Juridiques : 0 offre en droit du sport.
- CDI Île-de-France : join.com/companies/parisladefense-arena (Plenitude Arena, Racing 92, datePosted sur la fiche) ; GL events `webgl_gl/get_hr_data` (JSON de 69 offres avec years_of_experience, dont la société d'exploitation du Stade de France) ; Paris FC renvoie vers LinkedIn ; Paris Basketball (Lucca, JavaScript) ; Viparis sur WTTJ (bloqué) ; Fitness Park et Neoness hébergés par HelloWork.
- Alternance : La Bonne Alternance, fiches lisibles sans compte, mais l'API officielle demande une clé et l'API du site refuse la pagination (pas de lecteur) ; la date de publication est remise à zéro à chaque import. HelloWork `c=Alternance` : environ 75 % d'offres d'écoles.

Règles apprises :
- Une offre d'école (WIN Sport School, School of Sports, ECS...) pour une « entreprise partenaire » anonyme est écartée : postuler revient à s'inscrire dans l'école.
- LinkedIn affiche les republications avec une date récente : contrôler la date d'origine chez l'employeur. Le filtre f_E (niveau d'expérience) ne filtre pas.
- Le moissonneur garde désormais les « Account / Community / Event / Brand... Manager » et « Business Developer » en France (premiers CDI fréquents), et les intitulés juridiques qui contiennent IT, RH, construction, fraude. La relecture lit l'expérience demandée.
- Faux homonymes d'ATS : Greenhouse `psg` (société indienne), Breezy `hopscotch` (Afrique du Sud), SmartRecruiters `asics` (Australie), Teamtailor `fitnesspark` (Espagne), Recruitee `lecoq` (garage).

## Ajouts du 2026-10-26

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Utiles** : Ecofoot lisible en WebFetch (liens employeurs et LinkedIn, déjà couvert en majorité) ; HelloWork en requêtes thématiques (stage hospitalités, stage rugby, stage football) pour ACO, Canal+, TF1 ; ffhockey.org `emploi-formation/bourse-a-l-emploi.html` (10 offres lisibles, sans date de publication) ; ffnatation.fr `la-ffn/on-recrute` (daté, surtout encadrement).
- **Stériles ou bloqués ce jour** : La Bonne Alternance (API 404, page vide sans JavaScript), lesportrecrute.fr (aucun lien individuel), talent.com (éducateurs et écoles), Wizbii (404), sportstrategies.com (WebFetch bloqué), HelloWork par nom de club (Stade Français, Stade Toulousain, LOSC, Reims, Strasbourg, Racing 92, Pau, UBB, USAP, Bayonne : 0 offre), careers.flatchr.io FFR (308), OM Taleez (vide), fff.taleez.com (2 offres seniors), Club Brugge (aucune offre), ffgolf.org, fftt.com, ffjudo.com, sports.gouv.fr (404), ffhockey.org (403 en curl), choisirleservicepublic.gouv.fr (listes vides au fetch), Lever (sorare, spartner, gotenna, sportsmanagement), Greenhouse (ticketmaster, dazn, matchroomsport, sportsbet), Ashby (sportradar, hudl, onefootball), SmartRecruiters Decathlon1 : 404 ou vides. LinkedIn : recherches sponsoring, finance, fan expérience et UK « sports marketing intern » très bruyantes.

## Ajouts du 2026-10-29

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Utiles** : Ecofoot lisible en WebFetch (59 offres avec liens employeurs, déjà couvertes en grande partie) ; Greenhouse `hudl` (valide, 1 poste borderline à Londres sans date), `peloton`, `twitch`, `fanduel` (valides, rien de junior sport business en Europe).
- **Stériles ou bloqués ce jour** : sportstrategies.com (WebFetch refusé), La Bonne Alternance (résultats en JavaScript, API 401), Wizbii (404), lesportrecrute.fr, Meent, talent.com, OM Taleez (liste vide), FFR Flatchr (encadrement seulement), choisirleservicepublic.gouv.fr (résultats non rendus), Village de la Justice cat=20 (aucune annonce sport), racine.eu/fr/carrieres (404), ffgolf.org, ffjudo.com, fftt.com, ffessm.fr (404), ffbb.com/emploi (403), cros-idf.fr (DNS), ffvoile.fr (erreur), UK Sport (aucun junior). Greenhouse statsperform, onefootball, sportsengine, underarmour, blast, dazn ; Lever sportradar, kinexon, vitality, sorare, spartner, sportmonks ; Ashby sportsbet, oura, kickoff, vitality, sportable : 404. Recruitee vitality, karminecorp, blast : 401. LinkedIn guest : 429 après environ 22 requêtes à 6 s (pause de 20 s suffisante), 502 fréquents sur les fiches ; mots-clés avec OR bruyants.

## Ajouts du 2026-11-02

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Utiles** : jobs.fft.fr/jobs liste les stages janvier 2027 de la FFT (déjà moissonné) ; Greenhouse `zwift`, `catapultsports` et SmartRecruiters `Gymshark` valides mais sans offre utile.
- **Stériles ou bloqués ce jour** : sportstrategies.com (WebFetch refusé), La Bonne Alternance, Meent, Wizbii, lesportrecrute.fr, talent.com (non consultés), HelloWork par nom de club (alternance, 0 résultat) et ogc-nice (404), choisirleservicepublic.gouv.fr (JS), emploi-territorial.fr et Ville de Paris (rien de sport business), Village de la Justice offset=0 (rien de sport), racine.eu/fr/carrieres, group.bnpparibas (403), GL events get_hr_data (1 poste senior), GlobalSportsJobs careerStage 1 et 2 (rien d'IDF), CNOSF Taleez (sans lien individuel), FFR Flatchr (1 offre sans date), Club Brugge, UK Sport, adidas Herzogenaurach, Atlético (espagnol). Greenhouse kitmanlabs, freeletics, playtomic ; Lever sportlogiq, blast, teamvitality, playtomic ; Ashby gymshark, statsperform, playtomic, komoot : 404 ; Recruitee vitality : 401. LinkedIn guest : 429 fréquents (droit, étranger, fédérations, annonceurs) ; la route jobs-guest/jobPosting passe mieux avec 8 à 9 s d'écart.

## Ajouts du 2026-11-05

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Utiles** : Events Arena (distributeur B2B d'hospitalités sport, Barcelone) publie ses stages sur LinkedIn ; jobs.fft.fr/jobs/<id> se lit sans compte mais n'affiche pas de datePosted ; Greenhouse `classpass`, `peloton`, `zwift` et Ashby `fnatic` répondent en JSON, sans offre utile.
- **Stériles ou bloqués ce jour** : sportstrategies.com (WebFetch refusé), La Bonne Alternance, Wizbii, lesportrecrute.fr, talent.com (non consultés ou illisibles), PSG Workday en WebFetch (page vide), carrieres.aso.fr (WebFetch bloqué), cnosf.taleez.com (fiche 404), careers.flatchr.io FFR (fiche 404), careers.fdjunited.com (sans date ni sport), careers.ol.fr et fff.taleez.com (seniors), GL events intervieweb (403 sur les fiches), Club Brugge, UK Sport, Everton (JS, page vide), premierleague.com/careers (404), adidas Herzogenaurach, ffhandball.fr/emploi (404), ffvolley.org (aucune offre), choisirleservicepublic.gouv.fr, emploi-territorial.fr, Ville de Paris, Village de la Justice (offset 0-80 sans sport), racine.eu (connexion refusée). Ashby playtomic, hyrox, onefootball, oura, kinexon, sportmonks ; Greenhouse playtomic, onefootball, blast, urbansportsclub ; Lever onefootball, vitality, kiplin ; Recruitee karminecorp, teamvitality, playtomic ; Personio eversports, onefootball : 404. LinkedIn guest : 429 dès la première requête ou après 3 à 8 requêtes malgré 8 à 9 s d'écart (pause longue nécessaire).

## Ajouts du 2026-11-05 : Firecrawl pour les sites en 403 ou en JavaScript

Le moissonneur sait lire une page rendue par un navigateur distant via l'API Firecrawl
(`"ats": "firecrawl"` dans `sources.json`). Chaque page coûte 1 crédit, le palier gratuit en
donne 1 000 par mois ; la clé est dans `~/.config/firecrawl/api_key` (hors dépôt, à créer sur
firecrawl.dev/app/api-keys ; sans clé la source est marquée en erreur et les autres continuent).
Champs : `url` ou `urls` (5 pages au plus), `lien_motif` (regex sur l'URL des liens qui sont des
offres), `lien_forme` (réécriture du lien livré, `{1}` = premier groupe), `champs_br` (morceaux
séparés par `<br>` après le titre, dans l'ordre), `contenu_principal`, `attendre_ms`.
`FIRECRAWL_DUMP=<dossier>` garde le Markdown brut pour régler une source.

- **jobs.sportfive.com** (SuccessFactors, 403 à curl et WebFetch) : la page d'accueil liste 68
  offres datées avec lieu, 10 retenues le 2026-11-05 (stages hospitalité, social media, sponsoring
  à Boulogne, Décines, Camphin-en-Pévèle, Auxerre, Le Havre). Sportfive n'était jusque-là détecté
  que via GlobalSportsJobs.
- **fr.indeed.com** (403 à curl) : deux recherches Île-de-France triées par date (« marketing
  sportif », « stage sport business »), 28 cartes lues, 2 retenues (stage partenariats sportifs
  via Hellowork, stage développement commercial PSG). La liste ne donne pas la date : le relecteur
  la lit sur la fiche `/viewjob?jk=<id>`, lisible sans compte. Indeed peut répéter une offre déjà
  trouvée chez l'employeur (PSG) : dédoublonner à la relecture.
- Testés sans résultat : Welcome to the Jungle (la recherche renvoie vers la création de compte,
  même rendue), JobTeaser (cartes sans intitulé ni lien), lesportrecrute.fr (liste sur `/jobs`,
  pas encore essayée). Une page en 403/404 chez Firecrawl coûte quand même 1 crédit.

## Ajouts du 2026-11-09

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Utiles** : HelloWork `k=fédération+française&st=date` : la FFR y publie ses stages annoncés « CDI » alors que le texte décrit un stage conventionné (lire la fiche) ; LinkedIn `/jobs/search` redirige (301) vers `fr.linkedin.com/jobs/<mot>-emplois-île-de-france`, lisible sans connexion ; carrieres.lfp.fr et carrieres.aso.fr (fiches `/jobs/<id>`) répondent ; Greenhouse `kinexon` et `hudl` répondent en JSON (annonces en allemand ou aux États-Unis, rien de retenu).
- **Stériles ou bloqués ce jour** : sportstrategies.com (WebFetch refusé), Wizbii, La Bonne Alternance, Meent, lesportrecrute.fr, talent.com (non consultés), cnosf.taleez.com (liens 404 pour les candidates, fiches directes lisibles), OM Taleez (vide), fff.taleez.com (1 poste senior), GL events intervieweb (403), careers.fdjunited.com, Decathlon DigitalRecruiters (magasin), group.bnpparibas (403), careers.sncf.com (DNS), groupecreditagricole.jobs (aucun sponsoring sport), Village de la Justice page 1 (0 annonce sport), Law Profiler (masqué sans connexion), PMU et JobTeaser (403), choisirleservicepublic.gouv.fr, emploi-territorial.fr, Ville de Paris, GlobalSportsJobs careerStage 1 et 2 (rien d'IDF junior), adidas Herzogenaurach, Red Bull (allemand). Plus de 100 slugs Greenhouse, Ashby, Lever, Recruitee, Personio et Teamtailor (sportstech, esport, fitness, outdoor) : 404, vides ou sans offre junior en Europe. LinkedIn guest : 429 après 3 à 4 requêtes malgré 7 à 9 s d'écart (pause de 9 à 20 s nécessaire).
- **À essayer (proposés par les familles le 2026-11-09, pas encore dans `sources.json`)** : `frontwebservice.ffbad.org/api/career?page=2` (JSON daté, offres récentes en page 2) ; `ffhandball.fr/wp-json/wp/v2/external-ad` (date par annonce) ; `ffnatation.fr/la-ffn/on-recrute` (HTML daté, 72 pages surtout des clubs : lire pages 0 et 1) ; endpoint LinkedIn invité via WebFetch `linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=...&location=France&f_TPR=r1209600&start=0` (détail via `/jobs-guest/jobs/api/jobPosting/<id>`).
- **Aussi stériles ce jour** : ffbb.com/emploi (403), ffvoile.fr (erreur), fftt.com, ffgolf.org, ffjudo.com (404), CROS (rien), GL events get_hr_data (875 Ko, lecture tronquée), Sport Stratégies (WebFetch refusé), HelloWork par nom de club en OR (0 résultat : un club à la fois).

## Ajouts du 2026-11-12

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Utiles** : Village de la Justice répond de nouveau (`curl` avec globbing `[0-1940:20]` sur cat=20) ; recrutement.lemans.org/search?page=2 et page=3 (22 offres lisibles, date sur chaque fiche) ; taleez.com/apply/<slug> (fiches FFF et CNOSF lisibles, alors que cnosf.taleez.com/job/<id> renvoie 404) ; LinkedIn jobs-guest seeMoreJobPostings lisible via WebFetch pour les recherches par pays.
- **Stériles ou bloqués ce jour** : sportstrategies.com (WebFetch refusé), La Bonne Alternance (rendu JS), HelloWork par noms de clubs combinés (0 résultat) et fr.hellowork.com (DNS), group.bnpparibas (403), choisirleservicepublic.gouv.fr (404 ou listes vides), emploi-territorial.fr et Ville de Paris (rien de sport), racine.eu, joffeassocies.com, sajet-avocats.com (404 ou DNS), OM Taleez (vide), DigitalRecruiters Lacoste (405), FDJ United (sans date), GL events get_hr_data (940 Ko, lecture partielle), Club Brugge (aucune offre), carrières FC Barcelone, AC Milan, Inter, Benfica (404). Plus de 40 slugs Greenhouse, Lever et Ashby (startups, sportstech) : 404. LinkedIn : requêtes génériques bruyantes (hors sport).

## Ajouts du 2026-11-16

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Nouveau portail** : `careers.flatchr.io/fr/company/worldathletics` (World Athletics, Monaco, Flatchr) : 4 offres dont 2 stages, fiches lisibles mais sans date de publication ; pas moissonnable par script. L'ancienne page worldathletics.org/about-iaaf/careers renvoie 404.
- **Utiles** : API WordPress de sportstrategies.com lisible par curl (WebFetch refusé) ; taleez.com/apply/<slug> pour les stages FFF ; carrieres.aso.fr, jobs.fft.fr et carrieres.alpes2030.org (fiches `/jobs/<id>`).
- **Stériles ou bloqués ce jour** : ecofoot.fr (ECONNRESET), La Bonne Alternance (rendu JS, API v1 en 404), HelloWork `c=Alternance` (environ 90 % d'écoles ou d'entreprises anonymes), Meent, Wizbii, lesportrecrute.fr, talent.com (non consultés), jobs.clubbrugge.be (403), OM Taleez (vide), FDJ United (sans date), GL events get_hr_data (gros JSON, rien de junior), groupecreditagricole.jobs (aucun sponsoring sportif), Village de la Justice cat=20 (1 annonce sport sur 1960, déjà livrée), Law Profiler (rien de nouveau), choisirleservicepublic, emploi-territorial et Ville de Paris (rien de sport business), ffbad.org/emploi, ffescrime.fr, ffgolf.org/recrutement, ffsa.org/emploi, ffn.fr/emploi (404), basketfrance.com et ffhockeysurglace.fr (DNS), adidas Herzogenaurach (aucun stage), UK Sport. Environ 150 slugs Greenhouse, Ashby, Lever, Recruitee, Personio, Workable et Welcome Kit (sportstech, esport, fitness, outdoor) : 404 ou sans offre junior.
- **Valides sans offre utile** : Lever `veo`, Ashby `classpass` et `polar`, Greenhouse `gymshark`, `oura`, `hudl`, `kinexon`, Teamtailor `coros` et `matchi`.
- **LinkedIn sans connexion** : requêtes par pays (Allemagne, Suisse, Italie, Portugal, Pays-Bas, Belgique) presque toutes en langue locale ; requêtes « stage rugby », « stage esport », « stage billetterie hospitalités » bruyantes.

## Ajouts du 2026-11-19

Aucune source JSON ou RSS proposée ce jour : `sources.json` inchangé.

- **Utiles** : fff.taleez.com/api/careez et cnosf.taleez.com/api/careez répondent de nouveau en curl (publishDate en millisecondes, lien taleez.com/apply/<slug>) ; GL events get_hr_data lisible avec python (champs published, expires, years_of_experience) ; Decathlon : `api.digitalrecruiters.com/public/v1/careers-site/job-ads/<id>?domainName=joinus.decathlon.fr&withJsonld=1` donne datePosted ; jobsearch.liverpoolfc.com (Tribepad, HTML lisible, clôtures sans date de publication).
- **Stériles ou bloqués ce jour** : sportstrategies.com (WebFetch refusé), Meent (pas de lien individuel), HelloWork alternance (écoles et recruteurs anonymes), OM Taleez (vide), FDJ United (sans date), Lacoste DigitalRecruiters, compagniedesalpes.softy.pro, GL events intervieweb (403), choisirleservicepublic (0 résultat en WebFetch), racine.eu, sajet-avocats.com, fcbarcelona.com, livesport.recruitee.com et zwift Greenhouse (valides mais sans sport business junior), nombreux slugs Greenhouse, Lever, Ashby, Recruitee, Personio (404). LinkedIn guest : 429 fréquents ; seules les pages fr.linkedin.com/jobs/<mot>-emplois répondent pour les recherches de finance.

## Ajouts du 2026-11-23

- **Source ajoutée à `sources.json`** : Greenhouse `gymshark` (Solihull, partenariats athlètes ; 0 candidate ce jour car l'offre est déjà livrée). EGYM (Ashby) y figurait déjà. Greenhouse `gympass` (Wellhub), `octagon`, `geniussports` et `jdsports` repérés mais non ajoutés (hors Europe ou en italien).
- **Nouveaux portails** : Prematch (Cologne, startup football amateur, stages en anglais, via LinkedIn) ; ffme.fr/la-ffme/emploi (fiches PDF datées dans wp-content/uploads, sans API).
- **Stériles ou bloqués ce jour** : talent.com (résultats américains), Meent, La Bonne Alternance (API 404, rendu JS), Wizbii (404), lesportrecrute.fr (SPA illisible en curl), sportstrategies.com (WebFetch refusé), HelloWork par club (0 alternance), groupecreditagricole.jobs, GL events get_hr_data (aucune offre sport business), Village de la Justice cat=20, racine.eu/fr/carrieres (404), choisirleservicepublic (rendu JS), travaillerpourparis.rec.paris.fr (maintenance), ffvb.org, ffbad.org, ffgolf.org (404), ffnatation.fr (403), lnb.fr (vide), inrecruitingfr.intervieweb.it (403). LinkedIn guest : 429 après environ 30 requêtes enchaînées.

## Ajouts du 2026-11-26

- Aucun nouveau portail ni source JSON/RSS proposée ce jour.
- LinkedIn sans connexion : 429 dès les premières requêtes (agences, alternance, annonceurs, federations, finance, etranger) ; seule la famille linkedin a passé ~20 requêtes.
- Stériles ou bloqués : Sport Stratégies (WebFetch refusé), Meent (pas de lien individuel), HelloWork par club (OL, PSG, Racing 92, Paris FC, Stade Français : rien), OM Taleez (liste vide), recrutement.lemans.org (JS), FFR Flatchr (aucune date), FDJ United, ffnatation/ffbb (403), fftt/ffgolf/ffessm (404), ffvolley/ffhockey (pas d'offre), Law Profiler, choisirleservicepublic (0 résultat via fetch), Ville de Paris (maintenance), Greenhouse hudl/kinexon/zwift/seatgeek/viagogo/peloton/oura, Ashby tonal/polar, Lever fantasy.

## Ajouts du 2026-11-30

- Aucun nouveau portail ni source JSON/RSS proposée ce jour (`out/sources-proposees/` vide) : rien ajouté à `sources.json`.
- LinkedIn sans connexion : 429 dès les premières requêtes (agregateurs, alternance, annonceurs, cdi-idf, etranger, finance, linkedin).
- Stériles ou bloqués : Sport Stratégies (WebFetch refusé), Meent, La Bonne Alternance (JS), HelloWork alternance (écoles anonymes), Club Brugge (403), Everton (page vide), UK Sport (coaching/bénévolat), Eintracht Frankfurt (allemand), Atlético (rien de junior), join.com Paris La Défense Arena (API non obtenue), GL events (aucun junior IDF), OM Taleez (vide), FFR Flatchr, Decathlon DigitalRecruiters, careers.ol.fr, ffvoile (erreur), ffgolf (404), ffhockeysurglace (DNS), choisirleservicepublic (0 résultat), Village de la Justice (page 1 seule lue), Ville de Paris travaillerpourparis (maintenance), indeed et jobteaser (403).
- Slugs ATS testés sans résultat : formula1, mclaren, fcbarcelona, realmadrid, bayernmunich, worldrugby, fiba, atp, wta, tottenhamhotspur, chelseafc, liverpoolfc, acmilan, inter, ajax, benfica, laliga, uci ; Greenhouse draftkings, tonal, onefootball, sportradar, dazn, fanatics, sportsbet, trainingpeaks, strava, komoot, playtomic, sofascore ; une quarantaine de slugs startups/esport/fitness/outdoor.
- Valides mais sans offre junior sport business ce jour (non ajoutés) : Greenhouse hudl, fanduel, peloton ; matchi.teamtailor.com ; rapha.teamtailor.com.

## Ajouts du 2026-12-04
- LinkedIn sans connexion : 429 dès la première requête ou après 4 fiches (familles alternance, annonceurs, cdi-idf, finance, etranger). Ne pas insister, passer par les sites employeurs.
- Stériles ce jour : Meent et lesportrecrute.fr (pas de lien individuel), jobteaser (anciennes offres), Racine /fr/carrieres (404), ffgolf, ffjudo, fftt, ffe, cnosf.franceolympique.com/emploi (404), ffbb.com (403), fftri.com (certificat invalide), ffvoile (erreur), choisirleservicepublic, emploi-territorial, travaillerpourparis.
- Village de la Justice cat=20 (offsets 0 à 1940) : 1 seule annonce sport, déjà au tableau.
- GL events get_hr_data : 1 Mo de JSON, à lire avec curl et un filtre plutôt qu'avec WebFetch.
- Startups : une cinquantaine de slugs testés, sans offre utile (Greenhouse oura, zwift, peloton ; Ashby tonal, ladder, polar ; Teamtailor ottobock, rapha, coros, spond).

## Ajouts du 2026-12-07
- Aucune source JSON/RSS proposée ce jour (`out/sources-proposees/` vide) : `sources.json` inchangé.
- LinkedIn sans connexion : 429 dès la première requête ou après 2 à 4 requêtes (agences, alternance, annonceurs, droit, etranger, finance, linkedin).
- Stériles ou bloqués : Sport Stratégies (déjà couvert), La Bonne Alternance (JS), HelloWork par club en alternance (0), HelloWork stage finance sport (0), join.com Paris La Défense Arena (rien de pertinent), OM Taleez (vide), urbansoccer.softy.pro (302), Village de la Justice cat=20 (2 offres sport, déjà livrées), racine.eu/fr/carrieres (404), ffnatation (403), Club Brugge (403), Everton (vide), fcbarcelona/realmadrid/acmilan careers (DNS), uefa.com careers (404), UK Sport (aucun stage), adidas Herzogenaurach (rien de junior en Europe), WADA BambooHR (Montréal), choisirleservicepublic, travaillerpourparis.
- Nouveaux slugs valides mais sans junior : Greenhouse eversports (Paris/Vienne, 10 postes), hudl ; Greenhouse fanduel, prizepicks, underdog, seatgeek (US). À explorer : lagardere.teamtailor.com (751 Ko, non exploré).
- Slugs sans résultat : Lever swish, hudl, teamworks, kinexon, blast, kickoff ; Greenhouse teamliquid, fnatic, ticketswap, sportsengine, vividseats, stats, liquipedia, blitz, twocircles, octagon ; Teamtailor spond, matchi ; Personio outdooractive ; Recruitee puregym.

## Ajouts du 2026-12-10
- Aucune source JSON/RSS proposée ce jour (`out/sources-proposees/` vide) : `sources.json` inchangé.
- À moissonner : carrieres.aso.fr/jobs et carrieres.amaury.com (Teamtailor/Flatchr, JSON-LD datePosted ; 8 offres A.S.O. et 2 Amaury livrées ce jour) ; Greenhouse hudl (boards-api.greenhouse.io/v1/boards/hudl/jobs, filtre Europe) ; frontwebservice.ffbad.org/api/career?page=2 (89 offres, contrôler is_published et published_at).
- LinkedIn sans connexion : 429 dès la première requête ou après 3 à 8 requêtes (agences, alternance, annonceurs, droit, etranger, finance). Pays testés avec location=<pays>&f_TPR=r1209600 : Royaume-Uni, Irlande, Allemagne, Espagne, Suisse, Italie, Pays-Bas, Belgique, Portugal, Danemark.
- Stériles ou bloqués : Club Brugge (403), Euroleague (429), FIBA, UCI, Six Nations (404), Wimbledon AELTC (vide), UK Sport (aucun junior), adidas Herzogenaurach (seniors), OM Taleez (vide), FFR Flatchr (page illisible), ffgolf.org (404), ffvoile.fr (erreur), cros-idf (TLS invalide), racine.eu (404), sajet-avocats.com (DNS), Village de la Justice (1 annonce sport déjà livrée), Law Profiler, choisirleservicepublic, emploi-territorial, travaillerpourparis (403), WTTJ LFP (JS), groupecreditagricole.jobs (CIB seulement), HelloWork (OM 0, alternance sponsoring 0, IDF CDI = vente), Sport Stratégies (WebFetch refusé, curl wp-json OK).
- Slugs 404 ou vides : Greenhouse teamsnap, sportsengine, stats ; Lever kickbase, spond, sportsrocket, outfit7 ; Ashby sportmonks ; Recruitee sportmonks ; SmartRecruiters Hyrox ; Workable fia, euroleague, fcbarcelona, celtic (vides).

## Ajouts du 2026-12-14
- Aucune source JSON/RSS proposée ce jour (`out/sources-proposees/` vide) : `sources.json` inchangé.
- Nouveaux portails : jobsearch.liverpoolfc.com (ATS Liverpool FC, liste lisible avec dates, aucune offre junior ce jour) ; LinkedIn `jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=...&location=<pays>&f_E=1&f_TPR=r1209600` passe en WebFetch (Allemagne, Suisse, Royaume-Uni, Pays-Bas ; 10 résultats par appel, dates relatives). Slugs valides sans offre junior : Workable blast, Greenhouse octagon (hors Europe), Lever alltrails, Ashby tonal, whoop, strava, sorare.
- Stériles ou bloqués : LinkedIn sans connexion (429 depuis l'IP du runner, sur la plupart des familles), Sport Stratégies et carrieres.aso.fr (WebFetch refusé), La Bonne Alternance (JS), HelloWork alternance (écoles), FFR Flatchr (308), Taleez (401), FDJ United (sans date), GL events (rien de junior sport), Club Brugge (403), Tottenham (DNS), FC Barcelone et Six Nations (404), CIO (timeout), Atlético (espagnol), choisirleservicepublic, travaillerpourparis (403), emploi-territorial, groupecreditagricole.jobs (hors sport). Environ 130 slugs Lever, Ashby, Greenhouse, Recruitee, Workable : 404.

## Ajouts du 2026-12-17
- Aucune source JSON/RSS proposée ce jour (`out/sources-proposees/` vide) : `sources.json` inchangé.
- Nouveaux portails : choisirleservicepublic.gouv.fr `/nos-offres/filtres/mot-cles/sport/date-de-publication/14_derniers_jours/` lisible par curl avec User-Agent de navigateur (liens /offre-emploi/... et JSON-LD datePosted sur la fiche, WebFetch ne voit pas les fiches) ; HelloWork `k=fédération+française&st=date` relaie FFF, FFT, FFR (page 1 lue seulement) ; Law Profiler et cidj.com (offres de stage sport) livrent des fiches datées.
- Stériles ou bloqués : LinkedIn sans connexion (429 après 1 à 3 requêtes, toutes familles), Sport Stratégies (WebFetch refusé), La Bonne Alternance (JS/404), Meent (pas de lien individuel), HelloWork par club (OM, OL, LOSC, Stade Toulousain, Racing 92, PSG : 0 ; AS Monaco : bruit), groupecreditagricole.jobs (aucune offre sponsoring), group.bnpparibas (403), Racine, Joffe, August Debouzy, LPA-CGR (404), SAJET (vide), Taleez OM (vide), intervieweb GL events (403), FDJ United, urbansoccer.softy.pro, GL events get_hr_data (aucun junior IDF), Liverpool FC, UK Sport, adidas Herzogenaurach, Club Brugge (403), Everton (vide), travaillerpourparis (403), emploi-territorial.
- Slugs 404 (Lever, Greenhouse, Ashby, Recruitee, Personio, Teamtailor) : pandascore, freeletics, classpass, mindbody, overwolf, hevy, sportheroes, weezevent, ticketmaster, komoot, digitick, wyscout, sorare, onefootball, zwift, etc. Valides sans junior sport business : Ashby classpass/playlist/kalshi, Greenhouse gofundme, Workable (kitman-labs, hawk-eye-innovations, catapult, sportsdata : 0 offre), lagardere.teamtailor.com (hors sport).
- Non testés faute de temps : Taleez FFBB, CROS et ligues régionales.

## Ajouts du 2026-12-21

- Nouveau : `atptourinc.careers.hibob.com` (HiBob, ATP Tour), lisible en HTML.
- Nouveau : `fr.linkedin.com/jobs/<mot>-emplois` lisible en WebFetch (60 offres par page, dates relatives) ; `jobs-guest/.../seeMoreJobPostings` répond en curl avec un User-Agent navigateur. Le 429 arrive après 6 à 8 requêtes, prévoir 45 s de pause.
- Stériles : Meent (pas de lien individuel), `groupecreditagricole.jobs` (fermé du 18/12/2026 au 04/01/2027), Village de la Justice (1 offre sport sur 98 pages), emploi-territorial, careers.flatchr.io worldathletics, urbansoccer.softy.pro, careers.fdjunited.com, recrutement.lemans.org (tout livré).
- En 403 ou 404 : ffnatation, ffbb, ffbad, ffvolley, ffgolf, fftt, ffjudo, ffsa, ffessm, LPA-CGR, travaillerpourparis.rec.paris.fr.
- ATS sans offre : Greenhouse (fanduel, betsson, underdog, seatgeek, monzo), Workable (blast, dice, esl, hawkeye, oneteam), Personio freeletics.

## Ajouts du 2026-12-24
- Sources ajoutées à `sources.json` (testées avec harvest.py) : Recruitee `trackman`, Lever `veo`, Workday VF `vfc_careers` (programme de stages EMEA, en plus de `northface_careers`), SmartRecruiters `Tipico`, Greenhouse `eversports`.
- Nouveaux portails : careers.evertonfc.com (`/sitemap.xml`, JSON-LD datePosted et validThrough sur `/job/<id>`) ; uksport.gov.uk `search-all-vacancies?pg=1..31` (liens `/global/jobs/`, date de clôture seule : dater par LinkedIn) ; travaillerpourparis.offres.paris.fr/search/6-offres-de-stage (lisible en curl, le domaine rec.paris.fr répond 403).
- Stériles ou bloqués : HelloWork en curl (403, WebFetch passe mal ou partiellement), LinkedIn sans connexion (429 toutes les 5 à 10 requêtes, pauses de 30 à 100 s), Village de la Justice cat=20 (aucune nouvelle annonce sport), Law Profiler (rien de junior), Wizbii (offres anciennes ou sans date), La Bonne Alternance (API 404), Meent, PSG Workday (vérification Cloudflare en curl), careers.flatchr.io/fr/company/worldathletics (404 sur la liste), Club Brugge et European Athletics (403), UCI et ITF (404), ffhg.eu et fftri.com (certificat), ffnatation.fr (403), flux RSS Groupe TF1 (délai dépassé).

## Ajouts du 2026-12-28
- Sources ajoutées à `sources.json` (elles répondent avec harvest.py, 0 candidate ce jour) : Teamtailor `careers.cpfc.co.uk` (Crystal Palace, 15 offres), Greenhouse `excelsportsmanagement` (20, bureau de Londres, stages sponsoring) et `hudl` (56, Barcelone et Londres).
- Nouveaux portails hors moissonneur : careers.lta.org.uk/live-jobs.xml (LTA, sitemap, datePosted sur la fiche) ; wiremind-1714146283.teamtailor.com/jobs.rss (activité billetterie sport Eventori, surtout transport et tech).
- À vérifier : le poste CAA Portas à Londres (Workday CAA, dans `sources.json`) n'était pas remonté par le moissonneur, probablement à cause du filtre « sport ».
- LinkedIn sans connexion : 429 par intermittence, pauses de 30 à 90 s. HelloWork : 403 en curl, lisible en WebFetch.
- Stériles ou bloqués : Village de la Justice cat=20 (rien de nouveau), Law Profiler, Joffe et August Debouzy (404), SAJET (DNS), join.com Paris La Défense Arena, GL events get_hr_data (aucun CDI junior), annonceurs sur LinkedIn et HelloWork (rien de nouveau), Sport Stratégies (aucune alternance depuis le 01/11), La Bonne Alternance (JS), Ecofoot (ECONNRESET), Wizbii, lesportrecrute.fr, talent.com, Meent, HelloWork par nom de club (rien dans la cible).
- En 403, 404 ou 503 : jobs.sportfive.com, ffnatation, ffvolley, ffs.fr/carrieres, ffgolf, france-paralympique.fr, Liverpool Tribepad, careers.danone.com.

## Ajouts du 2026-12-31
- Sources ajoutées à `sources.json` (testées avec harvest.py, toutes répondent) : Teamtailor `pmu.teamtailor.com` (PMU publie de nouveau ses stages en accès libre), `career.fjallraven.com` (0 candidate au test), `jobs.virtuagym.com`, `careers.bsport.io`.
- Nouveaux portails hors moissonneur : recrutement.lemans.org/sitemap.xml (fiches ACO en curl, datePosted dans la page, 410 = close) ; careers.wrexhamafc.co.uk/sitemap.xml et careers.newcastleunited.com/job/sitemap.xml (JSON-LD, aucun junior sport business) ; jobs.dayforcehcm.com/en-GB/bhafc (Brighton) ; emduk.org/wp-json/wp/v2/job (dates ; à tester comme source WordPress) ; system.citrushr.com (Leicestershire CCC, JSON-LD datePosted) ; Welcome to the Jungle, fiches individuelles lisibles en curl avec User-Agent navigateur (dont l'agence IDEACTIF, pôle Sport) ; thehub.io (startups nordiques) ; freehire.me (miroir daté de sites carrières, pour la détection seulement).
- À nouveau lisibles : jobsinfootball.com/categories/finance/ (WebFetch, répondait 403), irecruit.efl.com (bourse d'emploi EFL).
- LinkedIn sans connexion : 429 sur la plupart ou la totalité des requêtes (cdi-idf n'a rien pu lire). La famille linkedin n'a produit ni lot ni journal.
- Stériles ou bloqués : PSG Workday (Cloudflare en curl), HelloWork en curl (403, WebFetch passe) et par nom de club (rien), SportBuzz Business (dernières offres de début 2026), Meent, lesportrecrute.fr, La Bonne Alternance (JS, API 404), Wizbii, talent.com, JobTeaser Aono et Marvesting (404), Village de la Justice (cat=20, 174, 175 : rien de nouveau), Law Profiler, travaillerpourparis, join.com Plenitude Arena, GL events get_hr_data, Club Brugge et Euroleague (403/429), ffnatation (403), ffvolley (503), fftri et ffhg (certificat), lfhf.fff.fr (403).
