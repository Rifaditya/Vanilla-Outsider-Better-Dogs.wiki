# Pembiakan, Genetika & Kelahiran Banyak

*[[id_id-Home|id_id-Home]] / Pembiakan & Genetika*

---

## 🧬 Rangkuman Genetika & Silsilah

| Parameter | Nilai / Rumus |
| :--- | :--- |
| **Pewarisan Kepribadian Sama** | 80% mewarisi kepribadian yang sama (`bd_breeding_same_parent_chance`) |
| **Pewarisan Kepribadian Beda** | 40% Induk A, 40% Induk B, 20% Kepribadian Lain |
| **Ukuran Maksimal Kelahiran** | 4 anak anjing per kelahiran (`bd_litter_max_size`) |
| **Penskalaan Ukuran Tubuh** | $\text{Skala} = 1.0 + (\text{healthBonus} \times 0.012)$ |
| **Penalti Inbreeding** | Darah -50%, Kecepatan -30%, Skala $0.808\times$ |
| **Penyembuhan Inbreeding** | Beri makan Apel Emas (*Golden Apple*) |

---

## 🧪 1. Mesin Silsilah & Anti-Inbreeding

Sistem melacak UUID leluhur untuk mendeteksi perkawinan sedarah antar kerabat dekat:
* Perkawinan antar saudara kandung atau induk dengan keturunan langsungnya memicu status **Anak Kerdil Sedarah (*Inbred Runt*)**.
* Anak anjing sedarah dapat disembuhkan menjadi normal menggunakan **Apel Emas**.

---

## 🐕 2. Sistem Kelahiran Banyak (*Litter System*)

Membiakkan serigala dapat menghasilkan 1 hingga 4 anak anjing sekaligus:
* Setiap anak serigala dalam kelompok kelahiran mengundi kepribadian, statistik, dan ukurannya secara independen.

---

*Kembali ke [[Beranda|id_id-Home]] | Lihat [[Makanan & Hadiah Pagi|id_id-Ground-Feeding-and-Favorite-Treats]]*
