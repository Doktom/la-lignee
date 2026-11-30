# La Lignée

Un jeu de dynastie uchronique dans le navigateur. Tu commences enfant, seul, sur les quais d'une cité antique. À toi de bâtir une Maison qui dominera la cité… puis, un jour, les étoiles.

**Une seconde = un jour.** Le temps s'accélère (×7, ×30) ou se met en pause.

> Prototype 1.2 : l'Antiquité, de la survie à la conquête de la cité.

**Jouer en ligne : https://doktom.github.io/la-lignee/**

## Jouer

Ouvre `index.html` dans un navigateur. Aucune installation, aucune dépendance (seules les polices viennent de Google Fonts).

La partie et la progression roguelite sont enregistrées dans le navigateur (`localStorage`).

## Le jeu

Trois paliers :

| Palier | Tu es | Tu gères |
|---|---|---|
| I · Survie | un orphelin | ton pain, tes petits boulots |
| II · Commerce | un marchand | étals, ateliers, ouvriers, intendant |
| III · Maison | un notable | mariage, héritiers, citoyenneté, élections |

**Victoire** : être élu édile de Thalyra avec un héritier vivant.

### Mécaniques

- **Économie** : 5 marchandises (blé, poteries, étoffes, huile, vin) dont les cours varient avec l'offre, la demande et les **saisons** (moisson, vendanges, olivaison).
- **Commandes** : des clients demandent une quantité avant une date et paient au-dessus du cours.
- **Bilan** : revenus et dépenses moyens par jour, poste par poste.
- **Construction** : étals, ateliers (poterie, tissage, huile, vin), entrepôts, logis (taudis, maison, domus).
- **Automatisation** : l'intendant vend, achète et embauche selon tes règles, et débloque la vitesse ×30.
- **Famille** : mariages selon ta réputation, enfants avec traits de caractère, éducation, maladies, succession, adoption.
- **Politique** : réputation, corporation, citoyenneté, banquets, élections annuelles contre le rival Crassos le Gras.
- **Expéditions** en mer : risquées, parfois très rentables.
- **34 événements** absurdes à choix, chacun avec un effet réel sur la partie.
- **Roguelite** : quand la lignée s'éteint, tu gagnes des points d'Héritage pour débloquer origines, reliques et savoirs.

### Pour bien démarrer

Des **objectifs guidés** avec récompenses accompagnent toute la partie : la carte « Ton objectif » dit quoi faire et le bouton « Aller » mène au bon endroit. Le bouton **?** rappelle les règles. Le portrait du chef de famille évolue avec son âge.

### Raccourcis

`Espace` : pause · `1` `2` `3` : vitesses ×1, ×7, ×30 · `Échap` : fermer une fenêtre.

## Visuels

Portraits et illustration générés avec Magnific (Google Nano Banana 2.1), consignes dans [assets/PROMPTS.md](assets/PROMPTS.md).

## Conception

Voir [CAHIER-DES-CHARGES.md](CAHIER-DES-CHARGES.md).
