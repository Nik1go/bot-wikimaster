# Sélectionner les Ultra Rare à 50 % de décote minimum

Cet outil hors ligne applique un seuil de **50 % de décote minimum** à un
instantané enregistré, avec son portefeuille et ses ventes historiques. Il
retient au plus une carte, classée par écart en WB. Le plafond de 3 500 WB et
la réserve du portefeuille restent contraignants. Les anciens scénarios à
20 % et 30 % sont remplacés par ce seuil unique.
Le ciblage est spécialisé sur les **Ultra Rare (UR)** ; les Rares (R) et
Légendaires (L) sont rejetées.

## Démonstration

```bash
npm run market:compare -- --demo
```

Ou dans l’image reconstruite :

```bash
sudo docker compose run --rm wiki-bot market-compare --demo
```

Les données sont **fictives**. Une carte à 3 100 WB contre une référence de
4 000 WB est refusée : sa décote de 22,5 % est insuffisante. La sélection retient
une carte à 1 000 WB contre 2 400 WB, soit 58,33 % de décote et 1 400 WB d’écart.
Ce résultat vérifie le fonctionnement, pas la performance sur le marché.

Voir le [rapport de démonstration](market-comparison-demo.md) et le
[fichier d’exemple](market-comparison-example.json).

## Comparer des observations enregistrées

```bash
node src/index.mjs market-compare /chemin/instantane.json
node src/index.mjs market-compare /chemin/instantane.json --json
```

Le fichier JSON suit le format de l’exemple :

- `schemaVersion: 1` et `source: "saved_snapshot"` ;
- `observedAt` : date ISO de l’observation, avec fuseau ;
- `account` : `userId`, `balance`, `positionOccupied` et éventuellement `reserveWB` ;
- `auctions` : annonces enregistrées, au format de la réponse marketplace ;
- `salesByCard` : objet associant chaque `card_id` à son tableau de ventes.

Le fichier est limité à 8 Mio et 1 000 annonces, avec identifiants uniques.
`positionOccupied` doit être vrai si le compte suit déjà une position, y compris
une carte achetée en attente de revente. Une enchère active déjà menée, lorsqu’elle
figure dans le fichier, bloque également un nouveau choix. Les données du compte
doivent correspondre à l’instant de l’observation ; leur exactitude et leur
exhaustivité ne peuvent pas être vérifiées hors ligne.

L’outil ne télécharge aucun historique : un historique absent ou trop court
produit un rejet explicite. Il ne lit pas de session ni de portefeuille actuel.
Il n’envoie pas de requête, ne crée pas d’état de suivi et ignore les réglages
live de l’environnement. Les plafonds du service d’achat restent ceux de la V1 ;
le ciblage UR et la décote minimale de 50 % sont partagés avec le service.
Le service d’achat utilise encore la moyenne historique d’au moins trois ventes,
tandis que cet outil conserve le quartile bas d’au moins cinq ventes.

## Référence et comparaison

La référence est le quartile inférieur empirique : après tri croissant,
prendre la valeur de rang `ceil(n/4)` (rangs commençant à 1). Au moins cinq ventes
sont requises ; au plus les dix dernières ventes comparables sur 30 jours sont
retenues. Les ventes postérieures à `observedAt`, doublons, autres cartes/raretés,
invendus et variantes explicitement shiny sont exclus. Le rapport signale les
variantes inconnues ; les statistiques exactes des exemplaires ne sont pas
garanties comparables. Ce choix de référence est une hypothèse à évaluer.

Le plafond est le minimum de 3 500 WB, du solde moins la réserve, et de **50 %
de cette référence**, arrondi vers le bas. Une mise exactement à moitié prix
est admissible ; un WB au-dessus est refusé. Une décote plus forte reste admissible.
Le prix comparé inclut le prochain incrément autorisé. Les filtres sont :
UR, image présente, variante non shiny et fenêtre de 30 à 120 secondes.

Pour chaque annonce, le rapport indique son admissibilité, les motifs de rejet,
sa référence et l’échantillon utilisé. La sortie JSON ajoute la prochaine mise,
le plafond, l’écart et le rang lorsqu’ils sont calculables. Le tableau JSON
`strategies` contient un seul scénario, avec `minDiscountPercent: 50`.
Le classement reste l’écart absolu, puis la décote, l’échéance et l’identifiant stable.

Les résultats sont avant frais. La concurrence, les futures contre-enchères,
la liquidité et les délais de revente ne sont pas modélisés. Cette comparaison
ne déclare ni gagnant hypothétique ni bénéfice réalisé. Des observations réelles
restent nécessaires pour évaluer les résultats de ce ciblage.
