# Product Requirements Document (PRD): HydroHabit V1.1

| **Dokumen** | PRD - HydroHabit V1.1 (Revisi Skor)      |
| :---------- | :--------------------------------------- |
| **Penulis** | Aldino (Mahasiswa Teknik Informatika)    |
| **Tanggal** | 7 November 2025                          |
| **Status**  | **Draf Revisi ** |

## 1. Pendahuluan

### 1.1. Objektif

**HydroHabit** adalah aplikasi pelacak kebiasaan (habit tracker) berbasis web yang dirancang untuk membantu pengguna membangun dan memelihara rutinitas harian yang sehat.

**Revisi V1.1:** Fokus utama diperluas untuk tidak hanya melacak penyelesaian, tetapi juga untuk **memotivasi pengguna melalui sistem skor (poin)**. Aplikasi ini memberikan skor untuk setiap _habit_ yang diselesaikan dan _pencapaian_ yang dibuka, memungkinkan pengguna untuk melacak performa harian mereka.

### 1.2. Latar Belakang Masalah

Banyak orang kesulitan untuk tetap konsisten dengan tujuan kesehatan mereka. Mereka sering lupa, kehilangan motivasi, dan tidak memiliki cara yang jelas untuk melihat kemajuan mereka selain dari _checklist_ sederhana.

### 1.3. Visi Produk

Menjadi aplikasi pendamping yang sederhana, menarik, dan **memotivasi melalui skor**, di mana pengguna dapat bersaing dengan diri mereka sendiri untuk membangun kebiasaan positif dan **memecahkan rekor skor harian mereka**.

### 1.4. Target Audiens

Pengguna umum, pelajar, dan profesional sibuk yang membutuhkan pengingat dan motivasi visual (termasuk gamifikasi skor) untuk tetap berpegang pada tujuan kesehatan harian mereka.

---

## 2. User Stories (Kebutuhan Pengguna)

| Sebagai...          | Saya ingin...                                                       | Sehingga saya bisa...                                                                     |
| :------------------ | :------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- |
| **Pengguna Baru**   | Melakukan registrasi akun                                           | Mulai menggunakan aplikasi untuk melacak habit saya.                                      |
| **Pengguna**        | Masuk (Login) ke akun saya                                          | Mengakses dashboard dan data habit saya yang tersimpan.                                   |
| **Pengguna**        | Melihat dashboard utama                                             | Mendapat ringkasan cepat tentang progres harian saya (air, habit, dan **skor hari ini**). |
| **Pengguna**        | Menambahkan habit baru (misal: "Meditasi")                          | Melacak kebiasaan pribadi saya selain yang sudah disediakan.                              |
| **Pengguna**        | Menandai habit sebagai "selesai"                                    | Mencatat kemajuan harian saya.                                                            |
| **Pengguna (BARU)** | **Mendapatkan skor** setiap kali saya menyelesaikan _habit_ harian  | Merasa termotivasi untuk menyelesaikan semua habit harian saya.                           |
| **Pengguna (BARU)** | **Mendapatkan skor bonus** saat saya membuka _pencapaian_ (lencana) | Merasa pencapaian saya lebih berharga dan signifikan.                                     |
| **Pengguna (BARU)** | **Melihat Total Skor saya** di halaman Pencapaian                   | Tahu seberapa besar akumulasi progres saya selama menggunakan aplikasi.                   |
| **Pengguna**        | Melihat halaman "Statistik"                                         | Menganalisis konsistensi saya (misalnya dalam seminggu) secara visual.                    |
| **Pengguna (BARU)** | **Melihat "Papan Skor Harian"** (urutan skor per hari)              | Membandingkan performa harian saya dan terpacu untuk mendapatkan skor lebih tinggi besok. |
| **Pengguna**        | Mengatur nama dan target minum saya                                 | Mempersonalisasi aplikasi sesuai kebutuhan saya.                                          |
| **Pengguna**        | Keluar (Logout) dari akun saya                                      | Menjaga privasi akun saya di perangkat bersama.                                           |

---

## 3. Fitur dan Persyaratan (V1.1)

### 3.1. F1: Autentikasi & Onboarding

- Splash Screen (3 detik)
- Onboarding Page (perkenalan)
- Registrasi (form Nama, Email, Password, Konfirmasi Password)
- Login (form Email, Password)
- Logout (di Pengaturan)

### 3.2. F2: Dashboard

- Menampilkan progres utama (fokus pada minum air).
- Menampilkan sapaan pengguna.
- **Revisi:** Menampilkan **skor yang didapat hari ini** (diambil dari `dailyScores`).

### 3.3. F3: Tracker Harian (Dengan Skor)

- CRUD (Create, Read, Update, Delete) habit.
- **Revisi:** Setiap _habit_ kini memiliki **Skor Dasar (Base Score)** yang ditentukan saat dibuat.
- **Logika:** Saat pengguna menandai _habit_ sebagai "selesai", `userData.totalScore` dan `dailyScores[today]` akan bertambah sesuai `baseScore` _habit_ tersebut.
- **Contoh Skor Dasar:**
  - "Minum Air 8 Gelas" = **50 Poin**
  - "Olahraga" = **100 Poin**
  - "Baca Buku" = **75 Poin**

### 3.4. F4: Statistik

- Menampilkan progres visual (heatmap kalender) dari penyelesaian habit.
- Menampilkan _streak_ (hari beruntun).

### 3.5. F5: Pencapaian (Dengan Skor Total & Bonus)

- Menampilkan daftar lencana yang didapat dan yang terkunci.
- **Revisi 1 (Skor Bonus):** Setiap lencana kini memberikan **Skor Bonus (Bonus Score)** satu kali saat didapat.
  - Contoh: Lencana "Peminum Pemula" = **200 Poin Bonus**.
- **Revisi 2 (Total Skor):** Halaman ini **wajib** menampilkan **"Total Skor Anda"** secara akumulatif (diambil dari `userData.totalScore`).
- **Logika:** Saat lencana dibuka, `userData.totalScore` dan `dailyScores[today]` bertambah sesuai `bonusScore` lencana tersebut.

### 3.6. F6: Pengaturan

- Ubah nama pengguna.
- Atur target minum harian.
- Tombol Logout.

### 3.7. F7: Papan Skor Harian (Fitur Baru)

- **Tujuan:** Memenuhi permintaan "urutan setiap skor perhari".
- **Deskripsi:** Halaman baru (atau bagian di `Statistik`) yang menampilkan riwayat total skor yang didapat pengguna, diurutkan per tanggal.
- **Tampilan:** Daftar sederhana yang diurutkan dari skor tertinggi atau tanggal terbaru.
  - 🥇 7 Nov 2025: **350 Poin** (Rekor Baru!)
  - 🥈 5 Nov 2025: **300 Poin**
  - 🥉 6 Nov 2025: **250 Poin**

---

## 4. Arsitektur & Lingkup Teknis (V1.1)

### 4.1. Alur Pengguna (User Flow)

- Alur utama tetap sama.
- `tracker.html` -> Memicu penambahan skor.
- `achievements.html` -> Membaca `userData.totalScore`.
- `statistik.html` (atau halaman baru) -> Membaca `dailyScores` untuk F7.

### 4.2. Teknologi

- Frontend: HTML, CSS, JavaScript
- Penyimpanan: **LocalStorage**
- Autentikasi: Simulasi lokal

### 4.3. Struktur Data (LocalStorage) - REVISI BESAR

Untuk mendukung fitur skor, struktur data JSON di LocalStorage diubah sebagai berikut:

**1. `habits` (Daftar Habit)**

- **Lama:** `[{ "id": 1, "text": "Olahraga", "completed": false }]`
- **Baru:** `[{ "id": 1, "text": "Olahraga", "completed": false, "baseScore": 100 }]`

**2. `achievements` (Data Lencana - BARU)**

- _Deskripsi:_ Menyimpan definisi lencana dan skor bonusnya.
- **Struktur:** `[{ "id": "ach01", "name": "Peminum Pemula", "unlocked": false, "bonusScore": 200 }]`

**3. `userData` (Data Pengguna - REVISI)**

- _Deskripsi:_ Menyimpan data pengguna tunggal, termasuk total skor.
- **Struktur:** `{ "userName": "Aldino", "totalScore": 0 }`

**4. `dailyScores` (Papan Skor Harian - BARU)**

- _Deskripsi:_ Menyimpan riwayat skor harian untuk fitur F7.
- **Struktur:** `[ { "date": "2025-11-06", "score": 250 }, { "date": "2025-11-07", "score": 350 } ]`

### 4.4. Logika Aplikasi (Alur Skor)

1.  **Aksi:** Pengguna mencentang "Olahraga" (`baseScore: 100`).
2.  **Hitung:**
    - Ambil `userData` dari LocalStorage.
    - `userData.totalScore += 100`.
    - Simpan `userData` kembali ke LocalStorage.
3.  **Catat Harian:**
    - Ambil `dailyScores` dari LocalStorage.
    - Cari entri untuk tanggal hari ini (misal: "2025-11-07").
    - **Jika ada:** `entry.score += 100`.
    - **Jika tidak ada:** `dailyScores.push({ "date": "2025-11-07", "score": 100 })`.
    - Simpan `dailyScores` kembali ke LocalStorage.
4.  **Cek Pencapaian:**
    - Aksi ini (misal) membuka lencana "Atlet" (`bonusScore: 500`).
    - Ambil `userData`. `userData.totalScore += 500`. Simpan `userData`.
    - Ambil `dailyScores`. `dailyScores[today].score += 500`. Simpan `dailyScores`.
5.  **Tampilkan:**
    - `achievements.html` membaca `userData.totalScore` untuk ditampilkan.
    - `papan_skor.html` (F7) membaca `dailyScores`, mengurutkannya, lalu menampilkannya.

---

## 5. Pengembangan Mendatang

- Integrasi Backend (Firebase / Appwrite)
- Papan Skor Global (Leaderboard) antar pengguna.
- Versi Mobile (Flutter)
