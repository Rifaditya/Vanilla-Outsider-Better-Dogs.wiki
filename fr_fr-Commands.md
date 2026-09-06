# Référence de la suite de commandes Brigadier

*[[Accueil|fr_fr-Home]] / Commandes*

---

## 💻 Suite de commandes et syntaxe Brigadier

Les administrateurs du serveur (Niveau de permission 2 / `LEVEL_GAMEMASTERS`) peuvent gérer les règles du serveur et tester les scénarios :

### 1. Administration dynamique des GameRules (`/gamerule`)
Les options peuvent être modifiées dynamiquement à tout moment via la commande native `/gamerule` :

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. Arborescence de commandes de débogage (`/betterdogs`)

L'arborescence `/betterdogs` offre des outils avancés de test d'IA. Les sous-commandes sont débloquées par `/gamerule betterdogs:bd_debugging true` :

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: Force dynamiquement le trait de personnalité des loups ciblés.
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: Force les loups ciblés à exécuter immédiatement une action sociale (`howl`, `zoomies`, `beg`, `fetch`).
* **`/betterdogs debug territory`**: Génère un scénario de dispute territoriale de meutes sauvages autour du joueur.

---

*Retour à [[Accueil|fr_fr-Home]] | Voir [[Référence des GameRules avec espace de noms|fr_fr-GameRules]]*
