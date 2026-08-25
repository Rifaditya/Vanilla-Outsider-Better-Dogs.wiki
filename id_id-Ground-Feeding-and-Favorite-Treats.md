# Makanan di Tanah, Makanan Favorit & Hadiah Pagi

*[[id_id-Home|id_id-Home]] / Makanan & Hadiah Pagi*

---

## 🥩 Rangkuman Mekanik Makanan & Hadiah

| Parameter | Spesifikasi |
| :--- | :--- |
| **Makan di Tanah** | Otomatis memakan daging mentah/matang di tanah saat terluka (`bd_scavenge_feeding`) |
| **Makanan Favorit** | Ditentukan secara deterministik berdasarkan UUID serigala (`bd_favorite_treats`) |
| **Syarat Hadiah Pagi** | 10 interaksi positif (`bd_gift_feed_threshold`) & darah 100% penuh |
| **Jeda Interaksi Hadiah** | 100 tick (5 detik) (`bd_gift_interaction_cooldown`) |

---

## 🍖 1. Penyembuhan Otomatis di Tanah

Serigala jinak yang terluka akan memindai daging yang tergeletak di sekitarnya, mendekatinya, dan memakannya untuk memulihkan darah serta memicu partikel hati.

---

## 🎁 2. Makanan Favorit & Hadiah Pagi

* **Makanan Favorit**: Memberi makan camilan favorit unik anjing akan menyembuhkan darah secara instan, memicu partikel hati ganda, dan memicu lari gembira (*Zoomies*)!
* **Hadiah Pagi**: Anjing dengan poin kebaikan tinggi membawakan hadiah saat fajar dari tabel loot datapack (`aggressive.json`, `pacifist.json`, `normal.json`, `rare_treasure.json`).

---

*Kembali ke [[Beranda|id_id-Home]]*
