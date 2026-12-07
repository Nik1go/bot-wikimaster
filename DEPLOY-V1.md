# Récupérer la V1 sur le VPS

La modification du 3 novembre 2026 préparée dans cette copie locale spécialise
le bot sur les **Ultra Rare (UR), avec au moins 50 % de décote**. Elle devra être transférée ou publiée avant
que les commandes Git ci-dessous puissent la récupérer. Après reconstruction,
`market-demo` doit annoncer « Ultra Rare (UR) » et `market-status` doit afficher
`rarity: "UR"` et `minDiscountPercent: 50`. Le changement local ne met pas à jour le VPS.

La V1 est désormais publiée sur `main`, au commit
`ee9f659b38756262f64beb21621dec154a2fc9c4`, avec les logs de latence et le
comparateur hors ligne des décotes de 20 % et 30 %.
Le fichier `wiki-market-v1-0d2679d.bundle` conserve la version initiale antérieure
à ces mesures ; privilégie maintenant la récupération depuis GitHub ci-dessous.
Les fichiers privés `.env`, profil navigateur et données du compte restent hors
du dépôt.

## Sur le VPS

Dans le dossier existant `bot-wikimaster`, arrête d’abord l’ancienne version :

```bash
sudo docker compose stop wiki-bot
```

Récupère le code publié dans le dépôt existant :

```bash
git pull --ff-only origin main
git rev-parse --short HEAD
```

Le résultat attendu est `ee9f659` ou un commit publié ultérieurement. Si Git signale des modifications locales ou
une divergence, conserve-les et examine-les avant de poursuivre. La récupération
du code ne modifie pas les réglages privés du profil navigateur.

Reconstruis l’image et lis la démo entièrement locale :

```bash
sudo docker compose build wiki-bot
sudo docker compose run --rm wiki-bot market-demo
sudo docker compose run --rm wiki-bot market-compare --demo
```

La sélection à 50 % de décote minimum utilise ici des données fictives. Elle peut aussi
lire un instantané JSON enregistré ; voir [son format](docs/market-comparison.md).
Elle ne modifie pas le seuil à 50 % du service d’achat V1.

Les paquets sont en veille par défaut. Pour un premier suivi en simulation sur
le site, avec le profil déjà connecté du VPS :

```bash
sudo docker compose run --rm -e MARKET_MODE=simulation -e MARKET_LIVE_ENABLED=false wiki-bot market-once
sudo docker compose run --rm -e MARKET_MODE=simulation wiki-bot market-report
```

La simulation fait des lectures de l’API mais n’envoie aucune enchère. Un refus
du site la met en pause. Les critères, les limites de la référence de prix,
la reprise après blocage et les commandes du service horaire sont dans
[MARKET.md](MARKET.md).
