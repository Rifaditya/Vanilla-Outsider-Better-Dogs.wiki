# Guide de configuration et intégration GUI

*[[Accueil|fr_fr-Home]] / Configuration et GUI*

---

## ⚙️ Architecture de configuration et autorité serveur

**Vanilla Outsider: Better Dogs** utilise un modèle de configuration à deux niveaux garantissant l'autorité absolue du serveur :

```
┌─────────────────────────────────────────────────────────┐
│                   Fichier de configuration globale      │
│                      (config/betterdogs.json)           │
│   Définit les paramètres UNIQUEMENT pour les NOUVEAUX mondes│
└────────────────────────────┬────────────────────────────┘
                             │ (Initialisation à la création du monde)
                             ▼
┌─────────────────────────────────────────────────────────┐
│                      GameRules du monde actif           │
│                          (betterdogs:bd_*)              │
│   Autorité dynamique du serveur pour les mondes existants│
└─────────────────────────────────────────────────────────┘
```

> [!WARNING]
> **Avertissement sur le fichier de configuration**: Modifier `config/betterdogs.json` sur le disque ou via le menu principal **ne définit les valeurs que pour les futurs nouveaux mondes**. Pour modifier un monde existant, utilisez `/gamerule betterdogs:<règle> <valeur>`.

---

## 🎨 Intégration GUI client (ModMenu et YACL v3)

**Better Dogs** propose une interface de configuration avec **ModMenu** et **YetAnotherConfigLib v3 (YACL)** :

### 1. Intégration ModMenu
Accédez à la configuration depuis ModMenu en sélectionnant **Vanilla Outsider: Better Dogs** puis en cliquant sur **Configurer**.

### 2. Catégories de configuration YACL
L'interface est structurée par catégories claires :

* **Options générales** : Vitesse globale, anxiété d'orage, sécurité des falaises et évitement des creepers.
* **Personnalités des loups** : Bonus de santé, vitesse, dégâts et distances pour Agressif, Pacifiste et Normal.
* **Génétique et élevage** : Pourcentages d'héritage, mutations et guérison de la consanguinité.
* **Territoires sauvages** : Tailles des meutes, matrices de conflit et rayons de détection.
* **Cadeaux et récompenses** : Seuils d'interaction et délais pour les cadeaux matinaux.
* **Visuel et performances** : Densité des particules de garde et particules d'avorton.

---

## 🛡️ Protection contre les plantages serveur

Tous les composants GUI sont isolés derrière des points d'entrée clients. Le mod s'installe sur serveur dédié sans ModMenu ni YACL **sans aucun risque de crash**.

---

*Retour à [[Accueil|fr_fr-Home]]*
