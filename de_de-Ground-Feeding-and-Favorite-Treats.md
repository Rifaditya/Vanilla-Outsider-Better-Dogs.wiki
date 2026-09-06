# Bodenfütterung & Lieblingsleckerlis

*[[Startseite|de_de-Home]] / Bodenfütterung & Leckerlis*

---

## 🥩 Übersicht: Bodenfütterung & Geschenke

| Parameter | Spezifikation |
| :--- | :--- |
| **Bodenfutter fressen** | Automatisches Fressen von rohem/gebratenem Fleisch (`bd_dogs_eat_raw_food`, `bd_dogs_eat_cooked_food`) |
| **Futterverweigerungs-Eigenschaft** | 30% Chance bei zahm geborenen Hunden (`bd_refuse_ground_food_chance`) |
| **Lieblingsleckerli-Zuweisung** | Deterministisch per UUID-Seed ermittelt (`bd_favorite_treats`) |
| **Interaktionsschwelle für Geschenke** | **10 positive Interaktionen** (`bd_gift_feed_threshold`) |
| **Interaktions-Abklingzeit** | **100 Ticks** (5 Sekunden) (`bd_gift_interaction_cooldown`) |

---

## 🍖 1. Bodenfütterung & Selbstheilung

Verletzte gezähmte Hunde suchen automatisch nach herabgefallenem Fleisch am Boden:

* **Heilung**: Fressen vom Boden stellt Gesundheit wieder her (Fortschritt `self_service`).
* **Verweigerungs-Eigenschaft**: Hunde mit dieser Eigenschaft ignorieren Bodenfutter und müssen von Hand gefüttert werden.

---

## 🎁 2. Lieblingsleckerlis & Morgengeschenke

### Lieblingsleckerlis (`bd_favorite_treats`)
Jeder Wolf besitzt ein einzigartiges geheimes Lieblingsleckerli:
* **Effekt**: Das Füttern des Lieblingsleckerlis heilt sofort komplett und löst freudige **Zoomies** aus!

### Morgengeschenke
Wölfe mit hoher Zuneigung (`bd_gift_feed_threshold`) bringen bei Sonnenaufgang Geschenke:
* **Aggressive Geschenke**: Knochen (40%), Verrottetes Fleisch (35%), Pfeile (15%).
* **Pazifistische Geschenke**: Süßbeeren (30%), Samen (25%), Blumen (20%), Pilze (15%).

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Zucht, Genetik & Wurfgrößen|de_de-Breeding-and-Genetics]]*
