# trip-companion

**[Voir la démo →](https://gozegoze.github.io/trip-companion/example/)**

Une méthode, et le code qui va avec, pour fabriquer une app compagnon de voyage taillée pour un séjour précis : agenda jour par jour, contexte de la région, adresses de quartier, cartes importables, et selon les cas vocabulaire local et sélection musicale.

Le dépôt contient un skill réutilisable et un exemple complet, une semaine au Caire en famille, anonymisé.

## Le problème

Un guide de voyage générique ne sait rien de vos contraintes. Or ce sont elles qui décident de tout : des adolescents libres uniquement le week-end, un enfant de moins de 3 ans qui dort l'après-midi, un régime végétarien, un quartier de séjour excentré.

Et l'app elle-même devrait changer de forme selon le voyage. Une semaine au Caire a besoin d'un onglet de vocabulaire arabe. Un week-end à Honfleur n'en a aucun usage, mais a toujours besoin de comprendre pourquoi le port est là.

D'où le parti pris central de ce dépôt : **un questionnaire d'intro décide des modules à construire.**

## La méthode

Sept questions avant toute recherche. La plus structurante n'est pas la destination, c'est la troisième : qui est disponible quand.

| Module | Déclencheur |
|---|---|
| Agenda jour par jour | Toujours |
| Contexte de la région et des lieux | Toujours |
| Cartes par journée (KML) | Toujours |
| Adresses par quartier | Toujours, filtrées par contraintes alimentaires et âges |
| Liens pour approfondir | Toujours |
| Vocabulaire local | Langue étrangère **et** envie déclarée |
| Musique | Demandé, ou destination à scène musicale forte |
| Quiz | Enfants ou adolescents dans le groupe |

Un week-end en France active cinq modules sur huit. Les trois autres ne sont pas construits, plutôt que livrés vides.

## Ce que contient le dépôt

```
skill/SKILL.md          la méthode complète, réutilisable telle quelle
example/index.html      l'app d'exemple, page autonome, navigation par onglets
example/maps/*.kml      sept fichiers à importer dans Google My Maps, un par journée
```

L'exemple est une page HTML unique, sans dépendance ni build. Le routage se fait sur le hash, ce qui permet de créer un raccourci vers un onglet précis sur l'écran d'accueil d'un téléphone.

## Les décisions qui ont compté

**Vérifier les horaires change le programme.** Les boutiques du Khan el-Khalili n'ouvrent qu'à 11 h. Un créneau de 9 h à midi n'aurait donné qu'une heure utile. La matinée a été décalée, et la rue al-Muizz, qui est une enfilade de monuments et non de commerces, placée avant l'ouverture.

**Compter les activités contre les créneaux.** Sept envies pour six matinées. Plutôt que d'en supprimer une en silence, deux sites voisins ont été regroupés sur une même matinée, avec la raison affichée dans l'app.

**La langue standard n'est pas la langue parlée.** La première version du vocabulaire était en arabe littéraire correct, et inutilisable au Caire. Une relecture par des proches sur place, puis la fiche d'un tuteur natif, ont imposé les formes cairotes et une notation de prononciation unique. Les noms décoratifs (statue, momie, palais) ont été coupés au profit des questions, des verbes et des formules de politesse.

**Les contraintes de la plateforme orientent l'architecture.** Les artefacts Claude s'exécutent dans un cadre qui bloque les iframes de sites tiers : ni carte ni lecteur audio intégrés. D'où l'enchaînement retenu : itérer dans l'artefact, qui est immédiat, puis transmettre à une plateforme qui autorise l'intégration une fois le contenu validé.

**Les limites d'une API se vérifient avant de promettre.** L'URL d'intégration Google My Maps n'accepte aucun paramètre pour isoler un calque. Seuls le centre et le zoom fonctionnent. La vue est donc cadrée par journée, et la limite est documentée plutôt que contournée par une solution inventée.

**La longueur se mesure, elle ne se discute pas.** Une première refonte avait été demandée sur une impression, « il faut trop scroller », et n'a presque rien changé parce qu'elle visait les mauvais écrans. En relevant la hauteur réelle de chaque page à 390 pixels de large, le coupable est apparu : une journée faisait sept écrans et demi, et la page de vocabulaire seize, alors que personne ne l'avait jamais regardée. Une journée en fait aujourd'hui moins de trois, le vocabulaire moins de trois également.

**La hiérarchie vaut mieux que la coupe.** Le réflexe, face à une page trop longue, est de supprimer du contenu. Ici rien n'a été retiré : les neuf sections d'une journée sont passées derrière quatre onglets dont un seul s'affiche, et la liste des choses à voir est devenue une timeline horaire avec vignettes. Le contenu est intact, la page tient à l'écran, et on se projette mieux qu'avant.

**Un agent sur une autre plateforme ne voit que son message.** La demande de portage renvoyait, pour une partie du contenu, à la maquette de référence par un lien. L'agent n'a pas pu l'ouvrir, et cette partie manque dans l'app, alors que tout le reste est passé. La règle était écrite dans le skill avant d'être enfreinte : elle y est désormais accompagnée du contre-exemple.

**Le droit d'auteur fixe des bornes.** Pas de reproduction d'affiche de film ni de fiche pédagogique payante. Les sources servent à vérifier, leurs auteurs sont crédités avec un lien, et ce qui est publié est original.

## Réutiliser

`skill/SKILL.md` est un skill au format Claude. Déposé dans un dossier de skills, il se déclenche sur une demande de préparation de voyage et déroule la méthode : questionnaire, sélection des modules, recherche, construction, transmission.

Les fichiers KML sont lisibles par Google My Maps, Google Earth et la plupart des outils cartographiques. Dans My Maps, un fichier par calque, puis la carte apparaît dans l'application Google Maps sous Enregistré, Cartes.

## Crédits et limites

Horaires, adresses et notes proviennent de fiches Google Maps relevées à une date donnée : à reconfirmer avant toute visite. Le contexte historique s'appuie sur des sources ouvertes citées dans l'app. Le vocabulaire a été vérifié contre la fiche *Spoken Egyptian Survival Sheet* de Hamid Mostafa ([Linguamid](https://arabicwithhamid.com/online-shop)), qui n'est pas reproduite ici.

L'exemple est anonymisé : les journées sont numérotées, les dates réelles retirées.

Construit avec Claude.

## Licence

MIT, voir [LICENSE](LICENSE).
