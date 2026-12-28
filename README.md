# Cartographie des acteurs — Data center de Béthune

Cartographie documentaire interactive de la reconversion de l'ancien site Bridgestone, aménagé par Azur Datacenter pour Nebius. Base arrêtée au 28 décembre 2026.

## Publication

Déposer tous les fichiers à la racine du dépôt GitHub. Le site est statique, sans dépendance de construction ni service payant. Dans **Settings → Pages**, sélectionner **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**. L'absence de fichier Jekyll est gérée par `.nojekyll`.

Le site doit alors être disponible à l'adresse `https://zoruohorse.github.io/cartographies_Bethune/` si le dépôt porte ce nom et si Pages est activé.

## Fonctionnalités

Modèle de référence : `Zoruohorse/cartographies_Fos`, qui inclut la vue en cartes et la vue réseau (moteur et styles repris du projet existant). Les cinq onglets sont conservés :

- **Cartographie des acteurs** — recherche, filtres catégories et positions, fiches, certification documentaire, accès aux preuves et liens entre acteurs.
- **Synthèse des oppositions** — griefs documentés, arguments et points de divergence, sans généralisation à la population.
- **Points de vigilance et sources** — enjeux ouverts, références cliquables et qualification des limites.
- **Chronologie** — jalons documentés et prévisions séparés, fiche de repères techniques sourcés.
- **Évolution des acteurs** — histogramme mensuel selon catégorie ou position, modes nouveaux et cumulés, périmètres direct/contexte, légende interactive, liste par période et sources. Les médias et groupes composites ne sont pas comptés dans l'histogramme.
- **Réseau** — nœuds, liens, recherche, catégories, zoom, déplacement et recentrage, panneaux de justification et preuves.

## Corpus et méthode

14 lignes (2–15) du classeur `Data center - Béthune.xlsx` examinées individuellement, plus 8 compléments publics ciblés. Le journal de décision se trouve dans [le rapport](docs/RAPPORT_INITIAL.md) et dans `data/qualification-audit-20261228.json`. Aucun texte intégral, export de veille, donnée confidentielle ou fichier Excel n'est publié.

- 43 fiches hors projet central, 53 relations, 35 preuves de synthèse, 22 sources ;
- 18 jalons, 13 repères techniques, 6 synthèses des oppositions et 13 vigilances ;
- 26 acteurs directs et 3 acteurs de contexte datés pour les histogrammes ; les fiches non datées restent consultables, les médias sont exclus des calculs.

Les positions sont attribuées et nuancées ; un rôle de gestionnaire ou de pétitionnaire n'est pas assimilé à un soutien politique. Certitude = qualité documentaire de la qualification de la fiche, et non probabilité que l'acteur ait une opinion. Une date de première source ne prouve pas une première prise de position réelle. Les montants, puissances, émissions et consommations annoncés ne sont pas assimilés à des mesures.

**Points à vérifier** : texte intégral de l'APC du 27 octobre 2026 ; portée exacte et conditions de fonctionnement ; divergences de consommation d'eau ; mise à disposition commerciale des capacités ; calendrier ferme du raccordement RTE, heures d'emploi des groupes gaz et réalité des engagements de biogaz/chaleur.

## Architecture / maintenance

`index.html`, `apps/cards/` et `apps/network/` sont les entrées HTML ; `assets/` contient CSS et JavaScript. Le référentiel unique est dans `data/`, la taxonomie dans `config/`.

- `meta.json` : titre, contexte, date et provenance du corpus.
- `actors.json`, `claims.json`, `relations.json`, `sources.json`, `evidence.json` : identités, positions, relations, sources et résumés factuels référencés.
- `timeline.json` : première apparition documentaire, portée et catégorie.
- `content.json` : état du projet, chiffres et chronologie.
- `cards-content.json` : synthèses et vigilances.
- `qualification-audit-20261228.json` : journal initial de traitement et limites.
- `validate.py`, `tests/smoke.mjs`, `.github/workflows/validate.yml` : validation et tests automatisés.

## Vérification locale

```bash
npm run validate
python3 -m http.server 8000
```

Ouvrir http://localhost:8000. Le protocole `file://` ne permet pas le chargement normal des données.

Les tests vérifient schémas, URL, références, absence de doublons, cinq onglets, filtres, recherche, fiches, preuves, chronologie, trois modes d'évolution, réseau, métriques, zoom et 60 itérations de simulation. Les interactions sont testées dans un DOM simulé ; aucun rendu dans un navigateur local réel n'a pu être contrôlé.
