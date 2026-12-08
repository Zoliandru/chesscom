# Forces et faiblesses

État au 8 décembre 2026. La longue fenêtre reste celle du [bilan du 19 novembre](../analyses/2026-11-19-bilan-initial.md) (806 parties, 2 août – 18 novembre). La mise à jour vient des 39 parties du 20 novembre au 7 décembre, dans le [bilan du 8 décembre](../analyses/2026-12-08-bilan.md).

Le plan courant est celui du [8 décembre](../plans/2026-12-08-plan.md) : deux phrases, pas un chapitre de plus.

## Forces

- **Le système blanc est déjà là.** 402 parties sur 403 avec les Blancs commencent par `1.d4`. Le schéma fou f4, cavalier f3, puis e3 et c3, revient tout le temps. Score avec les Blancs : 52 %. Plusieurs lignes habituelles (`...d5`, fou f4, cavalier f3) sont entre 60 et 75 % sur 12 à 22 parties. Des parties de cette structure passent l'échantillon sans gaffe de 3 points, avec un ACPL plafonné entre 14 et 23.
- **La conversion suit, une fois la pièce gardée.** Sur août-novembre : quand Zoliandru est le premier à conserver au moins une pièce d'avance, 262 parties, score 84 %. Sur la quinzaine du 20 novembre au 7 décembre, 18 parties, score 72 %. Le geste reste le bon. Il se fait moins souvent, et il se rend parfois par une prise non jouée (`Rxc7` le 3 décembre).
- **Le temps est un outil, pas le trou.** 81 gains au temps, 8 pertes au temps. 17 parties seulement descendent sous 10 secondes, et aucune perte au temps avec encore une pièce d'avance à la fin. Les coups 1 à 8 sont joués en une seconde environ : l'habitude bullet est là, et ces coups rapides ne sont presque pas les gaffes (1 gaffe sur 593 coups d'ouverture joués en moins de 2 secondes dans l'échantillon).
- **Le roque se fait.** Dans les parties d'au moins 15 coups complets, le roque a lieu dans 87 % des cas, vers le coup 10.
- **Les puzzles sont au-dessus des parties.** Fourchette publique 1489-1659, pour un blitz autour de 1030. Le calcul existe à côté de la partie. Le transfert vers le blitz est le sujet.

## Faiblesses

- **La pièce tombe au milieu, avec du temps.** Août-novembre : 0,59 perte nette ≥ 2 par partie, 0,38 pièce entière, 97 % de ces coups avec encore 20 secondes. Du 20 novembre au 7 décembre, le même compteur donne 0,95 et 0,51, et 36 coups sur 37 avec encore 20 secondes. Le moteur (profondeur 10, 37 blitz) ne valide pas tout le compteur : 79 coups coûtent au moins 200 centipions depuis une position tenable, 76 avec du temps, et la plupart sont une prise en un coup, laissée ou manquée. `12...Qh5` (30 novembre) et `13...d6` (2 décembre, de +4 au mat en deux) sont le modèle.
- **C'est toi qui la donnes le plus souvent, et tu la récupères rarement.** Août-novembre : l'adversaire garde la pièce le premier dans 397 parties, score ensuite 24 %. Toi d'abord : 262 parties, 84 %. Sur la quinzaine : 24 % (17 parties) et 72 % (18 parties). Le 24 % n'a pas bougé.
- **Les Noirs contre `1.e4`.** 246 parties en `1...e5`, score 46 %. La ligne `1.e4 e5 2.Nf3 Nc6 3.d4 exd4` : 37 parties, score 34 %. L'italienne `3.Bc4 Nf6` : 87 parties, score 46 %, et 0,21 perte nette de matériel dans les dix premiers coups, par partie — le plus haut taux des lignes courantes. Contre `1.d4`, `1...Nf6` (souvent `...g6`) : 110 parties, score 53 %.
- **Le roi entre dans l'échec alors que la position est tenable.** Le 28 novembre, `22...Kf8` avec la dame adverse en h5, encore 1 min 37 s, suit `Ng6+`. Six défaites de la quinzaine finissent par un mat. La plupart commencent par la prise du point précédent. Le mat n'est pas un second chapitre : c'est la phrase « le coup suivant est-il un échec ».
- **La séance longue remet les mêmes coups.** Le 2 décembre, cinq parties, cinq défaites. Le 20 novembre et le 6 décembre, six parties. Le volume de septembre (vers 930) n'est pas revenu. La cinquième partie, si.

## Ce qui n'est pas le sujet, pour l'instant

- Le zeitnot. Il est rare, et mauvais quand il arrive (score 21 % sous 10 secondes). Ce n'est pas là que part le classement.
- Apprendre une nouvelle ouverture blanche.
- Un cycle de finales. La finale du 3 décembre était gagnante (+4,9) et s'est perdue sur `Re3` au lieu de `Rxc7`, puis un pas de roi. C'est la prise et l'échec, pas une finale de tours.
- Le bullet. Historique massif, pratique actuelle marginale, et il entretient le coup d'ouverture en une seconde.
