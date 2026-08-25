# Mode Penjaga & Anjing Sentinel

*[[id_id-Home|id_id-Home]] / Mode Penjaga*

---

## 🛡️ Rangkuman Mode Penjaga

| Parameter | Spesifikasi |
| :--- | :--- |
| **Aktivasi** | Jongkok (Shift) + Klik Kanan dengan Tulang (Khusus Pemilik) |
| **Konsumsi Item** | 1 Tulang dalam Mode Bertahan Hidup (Bypass dalam Kreatif) |
| **Jangkauan Pengejaran** | 16 blok (`bd_guard_range`) |
| **Garis Pandang (*Line of Sight*)** | Wajib bebas rintangan blok solid (`bd_guard_line_of_sight`) |
| **Efek Status Pemilik** | Regenerasi & Ketahanan (*Resistance*) dari Anjing Pasifis (`bd_guard_buffs`) |

---

## 🚨 1. Alarm Pengawas & Sikap Siaga Waspada

Ketika anjing Pasifis dalam Mode Penjaga mendeteksi monster jahat dalam radius 16 blok:
1. **Sikap Siaga**: Serigala langsung berdiri seketika, menghentikan navigasi jalurnya, dan mengunci arah kepala serta badannya menghadap langsung ke arah ancaman terdekat setiap tick.
2. **Peringatan Suara & Visual**: Serigala merengek waspada dan menembakkan semprotan partikel penunjuk arah.
3. **Buff Pemilik**: Memberikan efek status Regenerasi dan Ketahanan (*Resistance*) kepada pemilik dan sekutu di sekitarnya jika GameRule diaktifkan.

---

## 📐 2. Semprotan Partikel Trigonometri Berarah

Saat Alarm Pengawas aktif, partikel debu merah ditembakkan ke arah depan sesuai dengan sudut pandang serigala:
* Proyeksi kerucut 3D bersudut $60^\circ$ di depan mulut anjing.
* Kerapatan partikel dapat diatur melalui menu konfigurasi GUI (`guardParticleDensity`).

---

*Kembali ke [[Beranda|id_id-Home]] | Lihat [[Kepribadian Serigala|id_id-Wolf-Personalities]]*
