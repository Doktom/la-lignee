# Cahier des charges — v1

## Vision

Jeu de dynastie uchronique mêlant gestion économique, automatisation, choix narratifs et roguelite. On part d'un enfant seul dans l'Antiquité ; l'objectif à long terme est une dynastie qui domine la galaxie.

- **Ton** : sérieux dans les mécaniques, absurde dans les événements.
- **Plateforme** : web d'abord, pensé pour le mobile dès le départ.
- **Durée visée d'une partie** : 1 à 2 heures.

## Boucle de jeu

Gagner → investir → déléguer → affronter un événement → transmettre.

À chaque palier, ce qui se faisait à la main devient automatique.

## Paliers (à terme)

| Palier | Tu es | Menace principale |
|---|---|---|
| 1. Survie | un orphelin | la misère, la maladie |
| 2. Commerce | un marchand | la faillite, les voleurs |
| 3. Maison | un notable | les rivaux, la succession |
| 4. Pouvoir | un seigneur, un souverain | révoltes, complots |
| 5. Monde | une dynastie-État | les blocs adverses |
| 6. Galaxie | un empire | la fragmentation |

Le prototype couvre les paliers 1 à 3.

## Équilibre : quatre ressources qui se bloquent entre elles

| Ressource | Sert à | S'obtient par |
|---|---|---|
| Argent | construire, acheter | travail, commerce |
| Temps | les actions du chef | délégation |
| Réputation | ouvrir les portes | dons, banquets, événements |
| Famille | héritiers, main-d'œuvre gratuite | mariage, naissances, adoption |

## Décisions prises pour le prototype 1.0

- **Cadre** : Thalyra, cité portuaire inventée, an 412 après la Fondation.
- **Temps** : 1 s = 1 jour, années de 360 jours. Vitesses pause, ×1, ×7, ×30 (×30 exige un intendant). Pause automatique sur les événements. Le temps s'arrête hors du jeu.
- **Visuel** : carte illustrée de la cité (6 lieux) et panneaux de gestion. Direction artistique « fresque pompéienne » (enduit, bleu égyptien, rouge pompéien, ocre). Thèmes clair et sombre.
- **Morale** : vol, corruption et achat de voix possibles, avec risques (amende, prison, scandale).
- **Rival** : la maison Crassidès, dont la puissance croît chaque année.
- **Victoire** : être élu édile avec un héritier vivant.
- **Échec** : la lignée s'éteint quand le chef meurt sans héritier.
- **Roguelite** : points d'Héritage à la fin de chaque lignée, pour débloquer origines, reliques, savoirs et événements.

## Pistes pour la suite

- Tests de jeu humains et réglage du rythme.
- Palier 4 : le Sénat, les provinces, les armées.
- Plus d'événements, dont des chaînes d'événements sur plusieurs générations.
- Mariages des enfants et alliances entre maisons.
- Sauvegarde dans le cloud, version mobile installable.
