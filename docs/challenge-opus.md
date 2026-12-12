🟢 [Ventures] Le plan tient sur le corpus, mais il protège la mauvaise chose. Il vérifie que les citations sont exactes, alors que le vrai risque est la mauvaise application d'un passage à la vie de quelqu'un, et le plan ne mesure pas ce risque. Il retarde aussi la sécurité et la revue théologique jusqu'en phase 4.

**1. Failles techniques**
- **Péricopes probablement introuvables :** la LSG 1910 d'origine n'a sans doute pas de titres de sections, et l'USFM fraLSG en a peut-être peu (à vérifier sur le fichier). Le plan retomberait alors sur la « fenêtre glissante », qui découpe arbitrairement. Il faut une liste de découpages libre de droits, alignée verset par verset et commune au français et à l'anglais
- **Une taille unique ne marche pas :** 5 à 15 versets ne conviennent ni aux Proverbes (unité = 1 à 2 versets), ni aux Psaumes (unité = le psaume entier ; le Ps 119 en compte 176), ni aux généalogies. La taille de l'unité doit dépendre du genre
- **Écart de langue :** une question en français de 2026 (« burn-out », « licenciement ») est loin du français de 1910 dans l'espace des embeddings. Mieux vaut indexer un résumé moderne de chaque péricope, ajouter une recherche lexicale (BM25), et afficher seulement le texte d'origine
- **Numérotation FR/EN différente :** la LSG et la WEB ne numérotent pas toujours les versets pareil (Malachie, Joël, titres des Psaumes). « 31 102 » est le chiffre de la KJV, sans doute recopié. Une table de correspondance est indispensable, sinon les liens croisés et la recherche cross-lingue cassent
- **Deux pipelines qui vont diverger :** SQLite pour le skill, D1/Vectorize pour l'API. Il faut un seul cœur, un seul modèle d'embedding disponible en local comme sur Workers AI (par ex. bge-m3), et un skill réduit à un client léger de l'API

**2. Failles théologiques**
- **Le risque principal n'est pas la fausse citation :** c'est l'eisegesis, du type Jérémie 29:11 appliqué à un examen. L'étape « pourquoi il parle à ta situation » est exactement là où le LLM invente un lien de sens. Aucun critère d'évaluation ne mesure la fidélité au contexte
- **Qui parle dans le passage :** les amis de Job, l'Ecclésiaste ou le serpent disent des choses que le texte lui-même réfute. Une métadonnée « locuteur » est vitale ; « personnages » ne sert à rien
- **« Neutralité » contredite par le plan lui-même :** canon protestant, LSG protestante, refus de la prospérité, prière générée par une IA, ce sont des positions théologiques. Il faut les assumer et les écrire. En Afrique francophone, une large part du public est catholique : la Crampon 1923 (domaine public, avec deutérocanoniques, à vérifier) mérite d'être évaluée
- **Abus et emprise, le garde-fou le plus dangereux à oublier :** pardon, soumission (Éph 5) et Matthieu 18 servent à maintenir des victimes dans des relations violentes. Il faut une règle explicite : violence = sécurité d'abord, aucun verset de pardon ou de soumission
- **Sujets controversés absents :** sexualité, divorce, rôle des femmes, autres religions. Le plan ne couvre que des « situations », alors que ces questions arriveront dès le premier jour. Il faut une politique de réponse écrite avant la bêta

**3. Failles juridiques et données**
- **Données religieuses = catégorie sensible :** RGPD art. 9 (consentement explicite, analyse d'impact). Le Cameroun a aussi adopté une loi sur les données personnelles fin 2024 (à vérifier sur le texte). Les données de crise sont en plus proches des données de santé
- **« Chiffré » est trompeur :** chaque situation part en clair vers un LLM hébergé, donc chez un sous-traitant. Il faut le dire, choisir un fournisseur sans conservation ni entraînement, et minimiser ce qui est envoyé
- **Licences :** le nom « World English Bible » est une marque, son usage pour un texte modifié est encadré. Les conditions de YouVersion et l'existence de « Midvash » ne sont pas vérifiées dans le plan : citer la source primaire et la dater
- **Mineurs et responsabilité en cas de crise :** pas de contrôle d'âge, et pas d'annuaire de ressources d'aide pays par pays avant la phase 4, alors qu'une bêta privée touche déjà des personnes réelles

**4. Produit, économie, ordre des phases**
- **Utilisateur non défini :** « francophone » ne suffit pas. Qui exactement, quel usage, quel canal de distribution (églises, WhatsApp) ? Aucun entretien utilisateur n'est prévu avant de construire
- **La LSG 1910 contredit la promesse grand public :** le levier produit est la licence d'une traduction moderne (Segond 21, Parole de Vie). C'est une négociation à lancer dès maintenant, pas une question ouverte
- **Différenciation faible :** les « Bible chat » IA sont déjà nombreux. Le seul angle défendable est la confiance (validée par des pasteurs, sources visibles), et le plan le traite en dernier
- **Ordre des phases inversé :** le jeu d'évaluation et le relecteur théologique arrivent en phase 1 et 4 ; ils doivent être en phase 0. Le protocole de crise et la conformité données doivent précéder toute bêta, et la politique de données doit précéder les comptes et le journal
- **Économie :** le verset du jour et les plans peuvent être pré-générés et mis en cache, donc sans coût LLM par requête. Il manque un chiffrage coût/requête × volume, avec la part fixe et la part variable séparées

**5. Évaluation, superflu, nom**
- **Jeu de test mal conçu :** un seul passage « attendu » par situation fait passer pour erreurs des réponses valides. Il faut un jury d'au moins 2 relecteurs de traditions différentes, une grille fidélité au contexte / pertinence / sécurité, et un accord inter-annotateurs. Il faut aussi des cas adversariaux : abus, suicide, demandes de prophétie, questions controversées
- **Taxonomie trop étroite :** 12 thèmes, sans culpabilité, colère, solitude, injustice, addiction, doute, persécution ni violence
- **En trop pour la v1 :** 3 surfaces, plans de 21 jours, lecture suivie, journal, multi-langues, Midvash, métadonnée personnages
- **Nom :** « Ask Bible » présente la Bible comme un oracle qu'on interroge (bibliomancie), ce qui contredit vos garde-fous. Le nom est aussi en anglais, et aucune recherche d'antériorité de marque n'est faite
- **Persona non définie :** au nom de qui parle l'IA ? Il faut une règle explicite : jamais au nom de Dieu, toujours se présenter comme un outil non inspiré

**Les 5 changements les plus importants, par ordre**
1. **Avancer l'évaluation et la revue théologique en phase 0 :** jury multi-tradition, grille de fidélité au contexte, cas adversariaux. Aucun index avant cela
2. **Garde-fous de sécurité avant toute bêta :** crise, abus/emprise, sujets controversés, persona, mineurs. Rien de tout cela en phase 4
3. **Revoir l'indexation :** découpage selon le genre, table de correspondance des numérotations, métadonnée « locuteur », indexation de résumés modernes + recherche lexicale, un seul modèle d'embedding pour le local et Workers
4. **Un seul moteur, une seule surface d'abord :** API + skill comme client léger, et suppression du superflu de la v1
5. **Trancher tôt la traduction et les données :** démarche de licence pour une traduction moderne, décision protestant/catholique selon le public visé, analyse d'impact RGPD art. 9 et choix du fournisseur LLM avant les comptes

Prochaine action : vérifier sur le fichier fraLSG s'il contient des titres de sections (`\s`) et des marques de paragraphes (`\p`). De ce point dépend tout le §3.

Je n'ai lancé aucun outil ni aucune recherche. Ces points sont donc à vérifier sur les sources primaires avant de les reprendre : titres dans fraLSG, nombre de versets de la LSG, marque WEB, conditions YouVersion, Midvash, Crampon 1923, loi camerounaise 2024.

Skills : aucun · MCP : aucun · Sources : le plan fourni uniquement
