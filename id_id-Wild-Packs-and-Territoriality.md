# Kawanan Liar & Wilayah Kekuasaan

*[[id_id-Home|id_id-Home]] / Kawanan Liar*

---

## 🐺 Rangkuman Ekosistem Kawanan Liar

| Parameter | Spesifikasi |
| :--- | :--- |
| **Kapasitas Kawanan** | Hingga 8 anggota serigala per kawanan |
| **Jangkar Pemimpin** | Anggota kawanan melacak koordinat pemimpin secara dinamis |
| **Taktik Tempur (*Flanking*)** | AI pengepungan dari arah samping/belakang (`bd_pack_flanking_tactics`) |
| **Peluang Duel 1v1** | 30% peluang sengketa wilayah diselesaikan dengan duel (`bd_wild_pack_duel_chance`) |
| **Penggabungan Kawanan** | Kawanan yang kalah bergabung ke kawanan pemenang |

---

## ⚔️ 1. Matriks Probabilitas Sengketa Wilayah

| Pemimpin A | Pemimpin B | Perang (Duel/Tempur) | Penggabungan (Dominasi) | Mundur (Mengalah) |
| :--- | :--- | :--- | :--- | :--- |
| **Agresif** | **Agresif** | **$80\%$** | $10\%$ | $10\%$ |
| **Agresif** | **Normal** | **$50\%$** | $30\%$ | $20\%$ |
| **Agresif** | **Pasifis** | $10\%$ | **$60\%$** | $30\%$ |
| **Normal** | **Normal** | $30\%$ | $30\%$ | **$40\%$** |
| **Normal** | **Pasifis** | $10\%$ | $40\%$ | **$50\%$** |
| **Pasifis** | **Pasifis** | $0\%$ | $20\%$ | **$80\%$** |

---

*Kembali ke [[Beranda|id_id-Home]]*
