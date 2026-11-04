# Matriks Kompatibilitas Versi & Siklus Hidup

*[[id_id-Home|id_id-Home]] / Matriks Kompatibilitas Versi*

Better Dogs dirawat secara paralel di berbagai era versi Minecraft untuk menjamin pengalaman pemain yang konsisten.

---

## 🎮 Matriks Kompatibilitas 6 Era

| Versi Minecraft | Status Dukungan | Java Runtime | Mod Loader | Versi Rilis |
| :--- | :---: | :---: | :---: | :---: |
| **Minecraft 1.20.1** | 🏛️ Legacy Anchor | Java 17 | Fabric Loader | `1.0.70+1.20.1` |
| **Minecraft 1.21.1** | 🌿 Transitional Early | Java 21 | Fabric Loader | `1.0.70+1.21.1` |
| **Minecraft 1.21.11** | ❄️ Winter Drop | Java 21 | Fabric Loader | `1.0.73+1.21.11` |
| **Minecraft 26.1.2** | 👑 Modern Sovereign | Java 25+ | Fabric Loader | `4.24.1+26.1.2` |
| **Minecraft 26.2** | 🎯 Target Stabil Utama | Java 25+ | Fabric Loader | `4.24.74+26.2` |
| **Minecraft 26.3** | ⚡ Snapshot Terbaru | Java 25+ | Fabric Loader | `5.0.76+26.3` |

---

## 🛡️ Kebijakan Keselamatan Dunia & Pemasangan

1. **Pemasangan Aman di Tengah Permainan**:
   * Mod ini 100% aman dipasang pada dunia yang sudah ada (*existing world*).
   * Serigala yang telah dijinakkan sebelumnya akan secara otomatis mendapatkan kepribadian dan data genetik saat pertama kali dimuat.
2. **Pencopotan Mod yang Bersih**:
   * Jika mod dicopot, semua serigala kembali ke tingkah laku serigala vanilla tanpa merusak data dunia atau menyebabkan *crash*.
3. **Kompatibilitas Multipemain**:
   * Mod ini berfungsi penuh di sisi server. Pemain dengan klien Minecraft vanilla murni dapat bergabung ke server tanpa perlu memasang mod.
---

## ❓ Tanya Jawab: Peringatan Log Konsol NeoForge

### Peringatan: "Identified an attempt to add synced data to a foreign entity"

#### 1. Pesan apa yang muncul di konsol?
Saat meluncurkan Better Dogs pada NeoForge (MC 1.20.1, 1.21.1, dan 1.21.11), log konsol mencatat:
```text
[modloading-sync-worker/WARN]: Identified an attempt to add synced data to a foreign entity: this is highly discouraged.
Entity class: net.minecraft.world.entity.animal.wolf.Wolf
Mixins into entity class: net.vanillaoutsider.betterdogs.mixin.WolfMixin
Modders should use syncable data attachments instead, as they do not suffer from potential ID mismatches.
```

#### 2. Apakah ini kesalahan atau crash?
**Tidak. Pesan ini 100% tidak berbahaya.**
* Ini adalah pemberitahuan penasihat tingkat **`WARN`** yang dicetak **hanya satu kali** saat peluncuran game.
* Pesan ini **tidak** menyebabkan crash, lag, desync multipemain, maupun kerusakan berkas simpanan dunia.

#### 3. Mengapa pesan ini muncul?
Better Dogs menyelaraskan 2 status visual anjing:
1. `isSubdued` — Menampilkan postur tunduk saat anjing dewasa kalah bermain dengan anak anjing.
2. `isSpectatorWagging` — Membuat anjing menggoyangkan ekor saat mendeteksi pemain dalam Mode Spectator.

Better Dogs menggunakan sistem bawaan resmi Minecraft **`SynchedEntityData`**—sistem inti yang sama yang digunakan Minecraft vanilla untuk menyinkronkan warna kalung, postur duduk, dan kesehatan serigala. NeoForge menyarankan penggunaan sistem *Data Attachments* miliknya sendiri saat memodifikasi entitas vanilla, sehingga memunculkan pesan penasihat ini.

#### 4. Mengapa Better Dogs menggunakan SynchedEntityData vanilla?
* **Kompatibilitas Multi-Loader Universal**: Better Dogs dibangun dari modul `:common` bersama untuk Fabric dan NeoForge. Fabric tidak memiliki sistem Data Attachments NeoForge.
* **Bebas Bloatware Pihak Ketiga**: Penggunaan sistem vanilla membuat Better Dogs tidak memerlukan pustaka jembatan pihak ketiga yang berat (seperti Architectury API).
* **Perilaku 100% Identik**: Logika yang sama dieksekusi secara mulus dan konsisten di kedua mod loader dengan pengaman *try-catch fail-safe*.

---
*Kembali ke [[Beranda|id_id-Home]]*
