---
name: carnet-de-voyage
description: Construit une app compagnon de voyage sur mesure à partir d'un questionnaire d'intro, puis la transmet à Lovable une fois validée.
---

# Carnet de voyage

Construire une app compagnon pour un séjour : agenda jour par jour, contexte de la région, adresses, cartes, et selon les cas vocabulaire et musique.

Deux principes structurent tout le reste :

1. **Le questionnaire décide des modules.** Une semaine au Caire et un week-end à Honfleur ne produisent pas la même app. Ne jamais construire tous les modules par défaut.
2. **L'artefact sert à itérer, Lovable à faire vivre.** On construit et on corrige dans l'artefact, qui est rapide et ne consomme rien. Une fois validé, on transmet à Lovable en une fois.

## 1. Le questionnaire d'intro

Poser ces questions avant toute recherche, avec l'outil de questions à choix quand il existe, en deux tours maximum. Ne pas demander ce qui a déjà été dit.

1. **Destination, quartier de séjour, dates exactes.** Le quartier compte autant que la ville : il détermine les trajets et les adresses de proximité.
2. **Qui voyage.** Âges, mobilité, et surtout les disponibilités qui diffèrent : des adolescents libres seulement le week-end, un parent qui travaille, une sieste de tout-petit. C'est la contrainte qui structure le plus l'agenda.
3. **Le rythme voulu.** Une sortie par jour, des journées pleines, ou un mélange. Avec des enfants de moins de 3 ans, une sortie le matin et un après-midi libre est le schéma qui tient.
4. **Les centres d'intérêt.** Patrimoine, nature, gastronomie, artisanat, détente. Demander aussi ce qu'ils ne veulent **pas**.
5. **Les contraintes alimentaires.** Végétarien, allergies, enfants difficiles.
6. **La langue locale.** Étrangère ou non, et envie réelle d'en apprendre quelques mots.
7. **La destination finale de l'app.** Par défaut : artefact d'abord, Lovable ensuite. Demander s'il existe déjà un projet Lovable à compléter ou s'il faut en créer un, et prévenir que les fonctions qui exigent une intégration (carte ou lecteur audio dans la page) n'existeront qu'après le passage à Lovable.

## 2. Les modules, et ce qui les déclenche

| Module | Déclencheur |
|---|---|
| Agenda jour par jour | Toujours |
| Contexte de la région et des lieux | Toujours |
| Cartes par journée (KML) | Toujours |
| Adresses par quartier | Toujours, filtrées par les contraintes alimentaires et les âges |
| Liens pour approfondir | Toujours, calés sur le contexte |
| Vocabulaire local | Langue étrangère **et** envie déclarée. Sinon zéro, c'est du poids mort |
| Musique | Demandé, ou destination à scène musicale forte |
| Quiz | Enfants ou adolescents dans le groupe |

Un week-end en France active donc l'agenda, le contexte, les cartes, les adresses et les liens. Il n'active ni le vocabulaire ni la musique. Le dire explicitement plutôt que de livrer des onglets vides.

## 3. Le contexte, le module qui fait la différence

Il est toujours actif, y compris pour une destination familière ou un simple week-end. Il y a partout des sorties culturelles à prévoir, et comprendre l'environnement dans lequel on se trouve vaut pour la Normandie comme pour l'Égypte.

Ce module répond à **pourquoi c'est ici et pourquoi ça ressemble à ça**, pas seulement à une date de construction. Pour chaque journée, deux à quatre paragraphes qui couvrent, selon ce qui s'applique :

- **La géographie qui commande.** Pourquoi une ville est née à cet endroit précis : un gué, un estuaire, un verrou entre vallée et delta, un col.
- **Ce qui a fait vivre la région.** Le port, la pierre, le textile, le commerce caravanier, le tourisme. L'économie explique le bâti.
- **La situation politique au moment de la construction.** Une occupation, une rivalité entre dynasties, une commande de prestige. C'est souvent là que se trouve l'explication la plus parlante.
- **Le courant artistique ou architectural**, nommé et situé, pas juste « de style ancien ».
- **Ce qui est encore visible aujourd'hui** de tout cela, et ce qui a disparu.
- **Une idée reçue à corriger**, quand il y en a une bien installée.

Pour un week-end en Normandie cela donne l'estuaire et son commerce, la construction navale, les peintres venus pour la lumière, le cidre et le bâti à pans de bois. Pour Le Caire, le verrou entre vallée et delta, les capitales successives, l'occupation britannique derrière un palais néo-islamique.

Sourcer et citer. Ouvrir les pages d'où viennent les dates et les noms, un extrait de recherche ne suffit pas.

## 4. L'ordre de travail

Rechercher avant de construire. Un gabarit rempli de contenu mince se voit immédiatement.

1. Vérifier les **horaires et jours de fermeture** de chaque lieu avant de le caler dans un créneau.
2. Compter les activités contre les créneaux disponibles. S'il y a plus d'activités que de matinées, le dire et proposer un regroupement géographique, ne jamais en supprimer une en silence.
3. Chercher le contexte dans des sources vérifiables, et citer.
4. Chercher les adresses avec un outil de lieux, relever note, nombre d'avis et horaires.
5. Construire l'artefact et itérer dessus jusqu'à validation.
6. Transmettre à Lovable, puis basculer la référence (section 5).

## 5. Le passage à Lovable

Itérer dans l'artefact, parce que c'est immédiat et que rien n'est consommé. Transmettre une fois que la personne a validé, parce que Lovable autorise ce que l'artefact interdit : cartes et lecteurs intégrés, et une app qui appartient à la personne.

**Avant de transmettre**, lister les projets existants et demander lequel viser, ou s'il faut en créer un. Ne jamais créer un doublon sans demander : un projet existant a déjà pu diverger.

**Le message doit se suffire à lui-même.** L'agent Lovable ne voit pas l'artefact. Tout le contenu voyage dans le message : textes complets, listes complètes, coordonnées, liens. Jamais de renvoi à « ce qui a été fait à côté ».

**Vérifié à ses dépens.** Un message qui disait « reprends les étapes horodatées de la maquette de référence », avec le lien vers cette maquette, a produit une app sans ces étapes : l'agent n'avait pas pu ouvrir le lien, et rien dans le message ne les contenait. Tout le reste de la demande est passé. Avant d'envoyer, relire le message et chercher chaque phrase qui renvoie ailleurs : chacune est un trou dans le résultat, et c'est le seul défaut qu'on ne voit pas en relisant la demande, seulement en relisant la livraison.

**Structurer le message** dans cet ordre : ce qu'il faut construire ou remplacer, **ce qu'il ne faut surtout pas toucher** nommément, le contenu lui-même, puis les contraintes de langue et de style. La liste de ce qu'on ne touche pas évite que l'agent reconstruise l'app entière.

**Grouper les changements.** Chaque message consomme des crédits, donc une transmission complète vaut mieux que cinq retouches.

**Nommer les contraintes techniques connues**, sinon l'agent invente une solution qui n'existe pas. Exemple vécu : l'URL d'intégration Google My Maps n'accepte aucun paramètre pour isoler un calque, il faut le dire et imposer le cadrage par centre et zoom.

**Après la transmission**, rappeler à la personne de publier depuis l'éditeur : l'agent ne publie pas, et l'adresse de prévisualisation ne prouve pas que la version est en ligne.

**Choisir une référence et le dire.** Une fois l'app sur Lovable, c'est elle la version qui vit. Les modifications suivantes y vont directement. Maintenir l'artefact et l'app en parallèle à la main est du travail perdu.

## 6. Les pièges vérifiés sur le terrain

**Les horaires cassent les créneaux.** Un bazar dont les boutiques n'ouvrent qu'à 11 h ne tient pas dans une sortie de 9 h à midi. Vérifier d'abord, adapter le créneau ensuite, et signaler l'exception.

**Langue standard contre langue parlée.** Ne jamais livrer de l'arabe littéraire pour un séjour au Caire, ni du castillan de manuel pour Buenos Aires. Chercher explicitement les formes locales, proposer une relecture par des proches sur place, et adopter **une seule** notation de prononciation dans toute l'app. Deux systèmes concurrents coûtent plus cher qu'ils ne rapportent.

**Une seule banque de vocabulaire.** Si plusieurs sources arrivent, fusionner et élaguer plutôt qu'empiler des onglets. Couper les noms décoratifs (statue, momie, palais) au profit des questions, des verbes et des formules de politesse, qui seront réellement prononcés.

**Les artefacts bloquent aussi les images externes.** La politique de sécurité n'admet que les fichiers de l'artefact lui-même. Une photo appelée par son adresse chez un service d'images ne s'affiche pas, et la personne croit que son lien est mauvais. Redimensionner les images et les publier comme fichiers de l'artefact. Prévoir systématiquement un repli (`onerror`) vers un aplat coloré, pour qu'une image absente ne laisse jamais une icône cassée.

**Les photos, c'est la personne qui les trouve le plus vite.** Les chercher soi-même une par une est lent et donne un résultat moyen. Demander des liens, puis vérifier trois choses : que chacun pointe vers une photo et non vers une page de résultats de recherche, que le sujet est bien celui annoncé (un texte alternatif générique ne prouve rien), et que la licence autorise l'usage. Créditer les auteurs.

**Les artefacts bloquent les iframes de sites tiers.** Pas de lecteur YouTube ou Spotify intégré, pas de carte intégrée. C'est précisément ce que le passage à Lovable débloque : l'annoncer au moment du questionnaire plutôt que de livrer des cadres vides.

**Droit d'auteur.** Ne pas reproduire d'affiche de film, de pochette, ni le contenu d'une fiche pédagogique payante. S'en servir comme source de vérification, créditer l'auteur avec un lien vers sa boutique, et livrer une création originale. C'est encore plus vrai si la page est publique.

**Hygiène des liens.** Retirer les paramètres de suivi et de partage des URL que la personne envoie avant de les poser sur une page publique. Vérifier que chaque lien existe. Préférer un lien de recherche, toujours valide, à un identifiant de playlist ou de vidéo deviné.

**Page publique.** Rappeler que l'app est accessible à qui a le lien, et n'y mettre aucune donnée sensible.

## 7. Les cartes

Générer un fichier KML par journée, avec pour chaque repère son nom, ses coordonnées et une description utile (horaires, note, raison d'être). La personne les importe dans Google My Maps, un calque par journée.

À savoir : l'URL d'intégration My Maps n'accepte **aucun** paramètre pour isoler un calque. Seuls `ll` (centre) et `z` (zoom) fonctionnent. Pour une vue par journée, cadrer sur la zone du jour, ou créer autant de cartes distinctes que de journées. Vérifier que la carte est partagée en « tout utilisateur disposant du lien », sinon l'intégration est vide pour les autres.

Sur Android, une carte My Maps apparaît dans l'application Google Maps sous Enregistré puis Cartes, donc utilisable sur le terrain.

## 8. La livraison

Une page HTML autonome avec une navigation par onglets fonctionne bien : vue d'ensemble, une page par journée, puis les onglets transverses. Router sur le hash pour que chaque onglet ait son adresse, ce qui permet des raccourcis vers l'écran d'accueil du téléphone.

**Une page de journée tient en trois blocs, et rien d'autre n'est visible au chargement.**

1. Un bandeau photo du lieu, titre en surimpression sur un voile sombre monté du bas. Le voile n'est pas décoratif : sans lui, le titre disparaît sur une photo claire.
2. Une timeline horaire. Une colonne d'heures à gauche, un filet vertical avec une pastille par étape, le titre et une ligne de description au centre, une vignette à droite. C'est ce qui transforme une liste de choses à voir en déroulé de matinée, et c'est ce qui permet de se projeter.
3. Une rangée d'onglets, **un seul panneau affiché à la fois**. Contexte, adresses, liens, vocabulaire et quiz vivent derrière.

Sans le troisième point, une journée bien documentée empile neuf sections et dépasse sept écrans de téléphone. Avec, elle en fait moins de trois.

**Mesurer la longueur, ne pas en débattre.** Avant et après toute retouche de mise en page, relever `document.documentElement.scrollHeight` à 390 pixels de large, page par page. Un chiffre tranche une discussion sur « ça scrolle trop » que les impressions ne trancheront pas, et il révèle les pages qu'on avait oubliées. Sur l'exemple de ce dépôt : une journée est passée de 6 440 à 2 380 pixels, l'accueil de 3 682 à 1 959, et la page de vocabulaire, que personne n'avait regardée, de 14 091 à 2 244.

**Replier tout ce qui est long.** Une banque de 91 mots en dix groupes est illisible déroulée. Chaque groupe devient un bloc repliable fermé, avec le nombre d'entrées affiché à droite du titre, de sorte que la page se parcourt des yeux avant de se lire. Même traitement pour une page de sélections musicales.

**Tronquer les textes longs** à une dizaine de lignes avec un fondu et un bouton pour dérouler, plutôt que de les raccourcir à la rédaction. Le contexte reste complet pour qui le veut, sans peser pour les autres.

Finir en disant ce qui reste à faire côté de la personne : publier l'app Lovable, partager la carte, vérifier un horaire.
