# Product Requirements Document (PRD): HydroHabit

| **Dokumen** | PRD - HydroHabit V1.0  |
| :--- | :--- |
| **Penulis** | Aldino (Mahasiswa Teknik Informatika) |
| **Tanggal** | 25 Oktober 2025 |
| **Status** | Draf Awal |

## 1. Pendahuluan

### 1.1. Objektif
**HydroHabit** adalah aplikasi pelacak kebiasaan (habit tracker) berbasis web yang dirancang untuk membantu pengguna membangun dan memelihara rutinitas harian yang sehat. Fokus utamanya adalah memastikan hidrasi yang cukup (konsumsi air) dengan gamifikasi sebagai motivator utama. Aplikasi ini juga memungkinkan pengguna untuk melacak kebiasaan kustom lainnya untuk mendukung gaya hidup sehat secara menyeluruh.

### 1.2. Latar Belakang Masalah
Banyak orang kesulitan untuk tetap konsisten dengan tujuan kesehatan mereka, seperti minum air yang cukup, berolahraga, atau membaca buku. Mereka sering lupa, kehilangan motivasi, dan tidak memiliki cara yang jelas untuk melihat kemajuan mereka.

### 1.3. Visi Produk
Menjadi aplikasi pendamping yang sederhana, menarik, dan memotivasi bagi siapa saja yang ingin membangun kebiasaan positif dalam hidup mereka.

### 1.4. Target Audiens
Pengguna umum, pelajar, dan profesional sibuk yang membutuhkan pengingat dan motivasi visual untuk tetap berpegang pada tujuan kesehatan harian mereka.

---

## 2. User Stories (Kebutuhan Pengguna)

| Sebagai... | Saya ingin... | Sehingga saya bisa... |
| :--- | :--- | :--- |
| **Pengguna Baru** | Melakukan registrasi akun | Mulai menggunakan aplikasi untuk melacak habit saya. |
| **Pengguna** | Masuk (Login) ke akun saya | Mengakses dashboard dan data habit saya yang tersimpan. |
| **Pengguna** | Melihat dashboard utama | Mendapat ringkasan cepat tentang progres harian saya (air, habit, dan streak). |
| **Pengguna** | Menambahkan habit baru (misal: "Meditasi") | Melacak kebiasaan pribadi saya selain yang sudah disediakan. |
| **Pengguna** | Menandai habit sebagai "selesai" | Mencatat kemajuan harian saya. |
| **Pengguna** | Mengedit nama habit yang ada | Memperbaiki kesalahan ketik atau mengubah tujuan saya. |
| **Pengguna** | Menghapus habit yang tidak relevan lagi | Menjaga daftar tracker saya tetap bersih dan fokus. |
| **Pengguna** | Tahu habit mana yang terkait pencapaian | Fokus menyelesaikan habit tersebut untuk mendapatkan lencana. |
| **Pengguna** | Melihat halaman "Statistik" | Menganalisis konsistensi saya (misalnya dalam seminggu) secara visual. |
| **Pengguna** | Melihat halaman "Pencapaian" | Merasa termotivasi dengan melihat lencana yang sudah saya dapatkan dan yang belum. |
| **Pengguna** | Mengatur nama dan target minum saya | Mempersonalisasi aplikasi sesuai kebutuhan saya. |
| **Pengguna** | Keluar (Logout) dari akun saya | Menjaga privasi akun saya di perangkat bersama. |

---

## 3. Fitur dan Persyaratan (V1.0 - Rilis Skripsi)

### 3.1. F1: Autentikasi & Onboarding
* Splash Screen (3 detik)
* Onboarding Page (perkenalan)
* Registrasi (form Nama, Email, Password, Konfirmasi Password)
* Login (form Email, Password)
* Logout (di Pengaturan)

### 3.2. F2: Dashboard
Menampilkan progres air, habit aktif, dan pencapaian terbaru.

### 3.3. F3: Tracker Harian
CRUD habit menggunakan LocalStorage:
- Tambah habit
- Lihat habit
- Edit nama habit
- Hapus habit
- Tandai habit selesai/belum selesai

### 3.4. F4: Statistik
Menampilkan grafik dan progress bar mingguan (mockup).

### 3.5. F5: Pencapaian (Gamifikasi)
Lencana habit dan pencapaian pengguna (mockup).

### 3.6. F6: Pengaturan
Ubah nama, target minum, dan logout.

---

## 4. Arsitektur & Lingkup Teknis

### 4.1. Alur Pengguna (User Flow)
1. splash.html → onboarding.html
2. onboarding.html → login.html
3. login.html ↔ register.html
4. login.html → dashboard.html
5. dashboard.html ↔ tracker/statistik/achievements/pengaturan.html
6. pengaturan.html → login.html (logout)

### 4.2. Teknologi
- Frontend: HTML, CSS, JavaScript
- Penyimpanan: LocalStorage
- Autentikasi: Simulasi lokal

### 4.3. Batasan
- Tidak ada sinkronisasi antar perangkat
- Statistik & notifikasi hanya mockup

---

## 5. Pengembangan Mendatang
- Integrasi Firebase / Appwrite
- Notifikasi Push
- Statistik Dinamis
- Gamifikasi Otomatis
- Versi Mobile (Flutter)
