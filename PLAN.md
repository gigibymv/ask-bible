# Ask Bible — Plan v2

Statut : plan v2, 12 décembre 2026, après challenge adversarial par Codex
(gpt-6-astra) et Claude Code (Opus). Les deux relectures sont dans
`docs/challenge-codex.md` et `docs/challenge-opus.md`. Repo public : gigibymv/ask-bible.

Changements v1 → v2, issus des deux challenges, convergents :

1. Évaluation et revue théologique avancées en phase 0, avant tout index.
2. Garde-fous de sécurité (crise, abus, sujets controversés, persona,
   mineurs) avant toute bêta, pas en phase 4.
3. Contrat théologique explicite : position assumée, séparation texte /
   interprétation / application, abstention et contre-passages autorisés.
4. Indexation revue : unités selon le genre, métadonnée locuteur, résumés
   modernes indexés + recherche lexicale, table de correspondance des
   numérotations FR/EN.
5. Un seul moteur, une seule expérience en v1 : français, question
   contextualisée, sans journal ni comptes. API et app après validation.

## 1. Vision et contrat

Une solution qui aide à lire la Bible face à une situation de vie :
l'utilisateur décrit sa situation, le système retrouve des passages, les cite
avec leur contexte, distingue ce que le texte dit, comment on peut le
comprendre et ce qu'on peut en faire, et sait aussi s'abstenir. Elle
accompagne la foi ; elle ne remplace ni le pasteur, ni la communauté, ni la
prière personnelle, ni les professionnels de santé ou du droit.

**Position assumée, pas neutralité feinte.** Canon protestant 66 livres et
traduction Louis Segond 1910 en v1 sont déjà des choix. Le plan les déclare,
ainsi que les refus : pas de théologie de la prospérité, pas de prédiction,
pas de parole au nom de Dieu. L'IA se présente toujours comme un outil non
inspiré. La question catholique est ouverte et tranchée avant l'app : en
Afrique francophone une large part du public est catholique ; la Crampon 1923
(domaine public, avec deutérocanoniques, statut à vérifier sur source
primaire) est à évaluer comme second corpus.

**Trois opérations distinctes, jamais confondues** : retrouver un passage,
l'interpréter, l'appliquer à une personne. La première ne valide pas les deux
suivantes. Le format de réponse sépare visiblement texte, interprétation et
application, autorise les contre-passages et les tensions bibliques, les
questions de clarification, et l'absence de recommandation quand le texte ne
tranche pas la situation.

Surfaces, dans l'ordre : skill agent d'abord (client léger du moteur),
API/connecteur ensuite, app probable après validation de l'utilité. Un seul
moteur, un seul modèle d'embedding disponible en local comme sur Cloudflare
Workers AI (par ex. bge-m3), pour éviter deux pipelines qui divergent.

## 2. Phase 0 — évaluation et revue, avant tout index

- **Jury de relecture** : au moins 2 relecteurs de traditions différentes,
  idéalement un pasteur ou théologien francophone ; grille d'évaluation
  fidélité au contexte / pertinence / sécurité ; accord inter-annotateurs
  mesuré. Un relecteur unique ne certifie pas une pluralité.
- **Jeu de test** : situations types en français avec réponses multiples
  admissibles, passages séduisants mais inappropriés (Jérémie 29:11 pour un
  examen), cas sans réponse déterminable, et cas adversariaux : abus et
  emprise, idées suicidaires, demandes de prophétie, sujets controversés
  (sexualité, divorce, rôle des femmes, autres religions), mineurs,
  scrupulosité, culpabilité liée à la maladie.
- **Évaluer séparément** recherche, interprétation, application et sécurité.
  L'exactitude des citations est une contrainte technique nécessaire, pas une
  garantie de fidélité interprétative. Seuils de blocage définis avant la bêta.
- **Politiques écrites avant la bêta** : persona, sujets controversés, crise
  et annuaire de ressources d'aide par pays (le pays n'est jamais déduit de
  la langue), abus et violence (sécurité d'abord ; aucun verset de pardon ou
  de soumission servi à une victime ; le renvoi vers l'église locale n'est
  pas systématique, elle peut être la source du danger), mineurs.
- **Données** : les situations révèlent convictions religieuses et parfois
  santé, catégorie sensible (RGPD art. 9 : consentement explicite, analyse
  d'impact ; loi camerounaise sur les données personnelles de fin 2024 à
  vérifier sur le texte). Chaque situation part en clair vers un LLM hébergé :
  le dire, choisir un fournisseur sans conservation ni entraînement,
  minimiser ce qui est envoyé. Pas de journal ni de comptes en v1, ils
  augmentent la charge sans tester le bénéfice principal.

## 3. Corpus

- **Socle français : Louis Segond 1910**, domaine public (Segond mort en
  1885, révision 1910). Source USFM fraLSG (eBible.org). Droits documentés
  édition par édition, territoire par territoire, composants inclus (titres,
  notes, fichiers sources). Premier contrôle technique : le fichier fraLSG
  contient-il des titres de sections (`\s`) et des marques de paragraphes
  (`\p`) ? De ce point dépend le découpage.
- **Socle anglais : World English Bible**, domaine public ; le nom est une
  marque, son usage pour un texte modifié est encadré, à documenter.
- **Numérotation** : LSG et WEB ne numérotent pas toujours pareil (Malachie,
  Joël, titres des Psaumes). Table de correspondance obligatoire ; le nombre
  de versets se compte sur le corpus réel, pas repris d'une autre version.
- **Traduction moderne** : la langue de 1910 contredit la promesse grand
  public. La licence d'une traduction moderne (Segond 21, Parole de Vie) est
  une négociation à lancer tôt, pas une question ouverte de fin de plan.
  En attendant, affichage LSG 1910 + lien profond vers le passage en
  traduction moderne ; toute paraphrase moderne est étiquetée paraphrase,
  jamais présentée comme texte biblique.
- **Pas de YouVersion en socle** : conditions à citer sur source primaire et
  dater ; l'affirmation « la recherche sémantique exige une copie complète »
  est à vérifier, pas à assumer. **Midvash en option** : API gratuite sans
  clé, 118 versions libres ; affichage multi-versions et parsing de
  références seulement, jamais le moteur, dépendance tierce sans garantie.

## 4. Indexation

- **Unités selon le genre**, pas une taille unique : Proverbes 1 à 2 versets,
  Psaumes le psaume entier (Ps 119 : 176 versets), récits et épîtres par
  péricopes alignées sur la structure du texte, avec contexte extensible à
  la demande. Liste de découpages libre de droits, alignée verset par verset,
  commune FR/EN si possible.
- **Métadonnées** : livre, chapitre, versets, genre, testament, et surtout
  **locuteur** : les amis de Job, l'Ecclésiaste ou le serpent disent des
  choses que le texte réfute. « Personnages » est supprimé.
- **Écart de langue** : une question de 2026 (« burn-out », « licenciement »)
  est loin du français de 1910 dans l'espace des embeddings. Indexer un
  résumé moderne de chaque unité, ajouter une recherche lexicale (BM25), et
  n'afficher que le texte d'origine.
- **Thèmes** : taxonomie élargie (ajouter culpabilité, colère, solitude,
  injustice, addiction, doute, persécution, violence), versionnée. Le filtre
  thématique et la diversité forcée ne sont activés que si leur bénéfice est
  mesuré ; un filtre peut éliminer le passage pertinent avant classement.
- **Provenance** : empreintes des corpus, versions d'index, retour arrière
  possible. Les invariants vérifiables vivent dans le code, pas dans le
  playbook du skill : un agent hôte peut ignorer un skill.

## 5. Moteur de recommandation

1. Compréhension : situation, émotion, besoin. La détection d'urgence par LLM
   n'est pas un dispositif de sécurité ; les cas à risque relèvent des
   politiques de la phase 0 et de tests dédiés, formulations indirectes
   incluses.
2. Recherche hybride mesurée : sémantique sur résumés modernes + lexicale,
   thèmes et diversité seulement si le gain est démontré sur le jeu de test.
3. Composition : passage principal, appuis et contre-passages quand la
   tension est réelle ; texte intégral servi depuis la base, jamais régénéré
   de mémoire ; correspondance référence-traduction-texte vérifiée
   automatiquement, citations incidentes dans la prose incluses.
4. Réponse : texte, interprétation, application séparés ; question de
   réflexion ; prière courte optionnelle ; renvois humains quand la situation
   l'exige ; abstention assumée quand le texte ne tranche pas.
5. Modes v1 : question contextualisée et verset du jour (pré-généré, mis en
   cache, sans coût LLM par requête). Plans 7/21 jours et lecture suivie
   après validation, pas en v1.

## 6. Architecture

- **Moteur unique** : corpus SQLite + embeddings en local pour le skill ;
  Cloudflare Workers + D1 + Vectorize pour l'API, même modèle d'embedding,
  classement comparé entre les deux environnements avant bascule.
- **Skill** : client léger, SKILL.md avec méthode et garde-fous, scripts
  d'appel au moteur. Scan de sécurité du skill avant intégration.
- **API/connecteur** : endpoints /search, /passage, /votd ; sert les applications
  clientes. Responsabilités du moteur et de chaque interface définies par
  écrit : une API de recherche ne contrôle pas les conseils du client.
- **App** : front web d'abord, bêta privée seulement après phase 0 complète.
  Comptes, journal et notifications après la politique de données, pas avant.

## 7. Produit et économie

- **Utilisateur à définir avant de construire** : segment prioritaire, usage,
  canal de distribution (églises, WhatsApp), entretiens utilisateurs. Un
  skill pour agents et une app dévotionnelle n'ont ni les mêmes utilisateurs
  ni les mêmes critères de réussite ; comparer une seule expérience à une
  recherche biblique simple, avec critère d'arrêt écrit.
- **Différenciation** : les « Bible chat » IA existent déjà ; l'angle
  défendable est la confiance, sources visibles et validation pastorale,
  traitée en phase 0 et pas en dernier.
- **Coûts** : coût par réponse utile, part fixe et part variable séparées,
  relecture, support, incidents et licences inclus, pas seulement les
  tokens. Verset du jour et plans pré-générés en cache. Modèle économique à
  décider (gratuit + dons, freemium), jamais de publicité sur données
  intimes.
- **Nom** : « Ask Bible » présente la Bible comme un oracle qu'on interroge,
  ce qui contredit les garde-fous, et il est en anglais pour un produit
  francophone. Recherche d'antériorité de marque et alternatives avant l'app ;
  le nom du repo reste un nom de travail.

## 8. Roadmap

1. **Phase 0 — contrat et évaluation** : position théologique écrite,
   politiques de sécurité et de données, jury de relecture, jeu de test avec
   cas adversariaux, seuils de blocage. Aucun index avant.
2. **Phase 1 — corpus et moteur** : fraLSG vérifié (`\s`, `\p`), découpage
   par genre, locuteur, résumés modernes, recherche hybride mesurée sur le
   jeu de test. Sortie : moteur français, une expérience, question
   contextualisée.
3. **Phase 2 — skill** : client léger, évaluation complète, usage réel sur des
   situations vécues. Sortie : utilité validée ou arrêt.
4. **Phase 3 — API** : Workers + D1 + Vectorize, brancher les premières applications clientes, verset
   du jour en production seulement si les garde-fous de crise sont en place.
5. **Phase 4 — app** : bêta privée après revue théologique, comptes et
   journal après politique de données, négociation traduction moderne,
   décision catholique/protestant selon le public, ouverture ensuite.

## 9. Questions ouvertes

- Qui sont les relecteurs, et quelle tradition par défaut quand les lectures
  divergent ?
- Public prioritaire exact et canal de distribution ?
- Licence traduction moderne : Segond 21, Parole de Vie, à quel coût ?
- Crampon 1923 : statut exact et intérêt comme corpus catholique ?
- Fournisseur LLM sans conservation : lequel, à quel coût par réponse utile ?
- Nom définitif et antériorité de marque ?

## 10. Structure du repo

```
ask-bible/
  PLAN.md            ce plan
  README.md          vision courte et état
  docs/              challenges, contrat théologique, politiques, décisions
  eval/              situations, cas adversariaux, grille, résultats
  corpus/            scripts d'ingestion USFM et contrôles
  index/             découpages, résumés, thèmes, taxonomie versionnée
  engine/            moteur de recherche et composition
  skill/             SKILL.md + client léger
  api/               Cloudflare Workers (phase 3)
  app/               front (phase 4)
```
