# SmartVision - Aplikasi Penghitung Pengunjung Cerdas

## 📋 Daftar Isi
1. [Fitur Utama](#fitur-utama)
2. [Teknologi yang Digunakan](#teknologi-yang-digunakan)
3. [Struktur Proyek](#struktur-proyek)
4. [Instalasi & Konfigurasi](#instalasi--konfigurasi)
5. [Arsitektur & Alur Aplikasi](#arsitektur--alur-aplikasi)
6. [Penjelasan Komponen Utama](#penjelasan-komponen-utama)
7. [Struktur Database](#struktur-database)
8. [Algoritma Deteksi Pengunjung](#algoritma-deteksi-pengunjung)

---

## ✨ Fitur Utama

### 1. **Monitoring Real-Time**
- Deteksi pengunjung secara real-time menggunakan kamera depan/selfie
- Penghitungan otomatis pengunjung masuk dan keluar
- Menampilkan jumlah pengunjung saat ini (occupancy)
- Visualisasi deteksi dengan bounding box hijau dan titik penanda kaki (merah)

### 2. **Pengaturan yang Dapat Disesuaikan**
- **Threshold Kepercayaan ML Kit**: Slider untuk mengatur batas minimal confidence deteksi (0.20 - 0.90)
- **Tampilkan Garis Virtual**: Toggle untuk menampilkan/menyembunyikan garis pembatas
- **Feedback Suara**: Toggle untuk mengaktifkan suara beep saat terdeteksi
- **Feedback Getar**: Toggle untuk mengaktifkan getaran saat terdeteksi

### 3. **Penyimpanan Data Otomatis**
- Data disimpan secara otomatis per jam ke Firebase Firestore
- Setiap sesi monitoring otomatis menyimpan log dengan timestamp
- Informasi user yang melakukan pencatatan tersimpan di setiap log

### 4. **Riwayat & Laporan**
- **Filter Waktu**: Hari ini, Minggu ini, atau rentang tanggal kustom
- **Tampilan Grafik**: Line chart untuk melihat tren pengunjung
- **Ringkasan Data**: Total masuk, keluar, dan statistik lainnya
- **Ekspor PDF**: Laporan lengkap dengan tabel, grafik, dan statistik
  - Laporan harian: Data dikelompokkan per jam
  - Laporan mingguan: Data dikelompokkan per hari

### 5. **Autentikasi & Manajemen Profil**
- Login dengan Firebase Authentication (Email & Password)
- Dashboard dengan informasi user
- Pengaturan profil (ubah nama, email)
- Ganti password dengan validasi

### 6. **Manajemen Data**
- Hapus log individual dari Firebase
- Refresh data dengan pull-to-refresh
- Tampilan data dalam format card yang rapi

---

## 🛠 Teknologi yang Digunakan

### Backend & Database
- **Firebase Authentication**: Sistem autentikasi user
- **Firebase Firestore**: Database NoSQL untuk menyimpan log pengunjung
- **Firebase Analytics**: Analitik aplikasi

### Computer Vision
- **Google ML Kit - Object Detection & Tracking (Streaming)**: Deteksi manusia real-time di perangkat
- **OpenCV 4.12.0**: Pengambilan frame kamera & visualisasi (garis virtual, bounding box)
 
1. ### OpenCV (Open Source Computer Vision Library)
Peran: "Mata" dan "Tangan"

OpenCV adalah perpustakaan pengolah citra yang sangat tua dan kuat. Di aplikasi Anda, dia tidak lagi "berpikir" (mendeteksi), tapi dia mengurus hal-hal teknis visual.

Sebagai "Mata" (Akses Kamera):
   Komponen JavaCameraView yang ada di layout XML itu milik OpenCV.
   Dialah yang menyalakan hardware kamera HP, mengatur fokus, mengatur cahaya, dan mengambil gambar puluhan kali per detik (frame) untuk diserahkan ke kode Java. Tanpa OpenCV, aplikasi Anda "buta".

Sebagai "Editor Foto" (Manipulasi):
   Saat pakai kamera depan, gambar biasanya terbalik (kiri jadi kanan). Perintah Core.flip(...) milik OpenCV-lah yang membaliknya agar terlihat seperti cermin.

Sebagai "Tangan" (Visualisasi/Menggambar):
   Google ML Kit hanya memberi tahu koordinat (angka). Dia tidak bisa menggambar di layar.
   OpenCV-lah yang "memegang pensil". Perintah Imgproc.line (gambar garis merah), Imgproc.rectangle (kotak hijau), dan Imgproc.putText (tulisan ID) semuanya dilakukan oleh OpenCV.

2. ### Google ML Kit (Machine Learning Kit)
Peran: "Otak" (Kecerdasan Buatan)

Google ML Kit adalah teknologi yang lebih modern (berbasis Deep Learning). Dia tidak peduli soal cara buka kamera atau cara menggambar garis. Tugas dia hanya satu: Menganalisis Gambar.

Deteksi (Melihat Objek):
   OpenCV menyodorkan gambar, lalu ML Kit melihatnya dan berkata: "Hei, kumpulan piksel di koordinat X:100 Y:200 ini bentuknya seperti Manusia."

Klasifikasi (Membedakan Benda):
   HOG (OpenCV lama) sering salah mengira pohon goyang sebagai orang.
   ML Kit punya otak yang sudah dilatih. Dia bisa membedakan: "Ini Manusia, ini Kursi, ini Kucing." Makanya di kode kita ada filter if label == "Person".

Tracking (Mengingat Identitas):
   Ini fitur paling mahal. ML Kit bisa mengingat: "Orang yang ada di kiri tadi, sekarang pindah ke kanan. Ini masih Orang ID #1, bukan orang baru."

### Ringkasan Alur Kerja (Siapa Mengerjakan Apa?)
Bayangkan sebuah pabrik pengolahan data di dalam HP Anda:

- OpenCV (Mata): "Saya tangkap satu foto dari kamera!" 📸
- OpenCV (Editor): "Saya balik fotonya biar jadi mirror." 🔄
- Aplikasi: "Oke, kirim foto ini ke Google ML Kit." 📤
- Google ML Kit (Otak): Berpikir... "Oke, saya menemukan satu Manusia di tengah layar. ID-nya 5." 🧠
- Aplikasi: "Terima kasih infonya. Sekarang OpenCV, tolong gambar kotak di posisi itu."
- OpenCV (Tangan): "Siap! Saya gambar kotak hijau dan garis merah di posisi itu." ✏️
- Layar HP: Menampilkan hasil akhirnya ke mata Anda. 📱


### UI & UX
- **Material Design Components**: UI komponen modern
- **MPAndroidChart**: Library untuk membuat grafik (Line Chart, Bar Chart)
- **RecyclerView**: Tampilan list yang efisien
- **CardView**: Tampilan card untuk menu dan item

### Android Framework
- **Java 11**: Bahasa pemrograman utama
- **Android SDK**: Min SDK 24 (Android 7.0), Target SDK 35
- **Room Database**: (Tersedia, namun tidak digunakan aktif - data langsung ke Firestore)
- **SharedPreferences**: Penyimpanan pengaturan lokal

### Utility Libraries
- **Gson**: Serialisasi JSON (tersedia)
- **SwipeRefreshLayout**: Pull-to-refresh functionality

---

## 📁 Struktur Proyek

```
SmartVision/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/smartvision/
│   │   │   │   ├── activity/
│   │   │   │   │   ├── SplashActivity.java          # Splash screen (2 detik)
│   │   │   │   │   ├── LoginActivity.java           # Autentikasi login
│   │   │   │   │   ├── DashboardActivity.java       # Menu utama
│   │   │   │   │   ├── CameraActivity.java          # Deteksi & counting (CORE)
│   │   │   │   │   ├── HistoryActivity.java         # Riwayat & laporan
│   │   │   │   │   ├── SettingsActivity.java        # Pengaturan & profil
│   │   │   │   │   └── AboutActivity.java           # Tentang aplikasi
│   │   │   │   ├── adapter/
│   │   │   │   │   └── HistoryAdapter.java          # Adapter untuk RecyclerView
│   │   │   │   ├── database/
│   │   │   │   │   └── VisitorLog.java              # Model data log pengunjung
│   │   │   │   └── utils/                           # (Kosong, siap untuk utility)
│   │   │   ├── res/
│   │   │   │   ├── layout/                          # XML layouts
│   │   │   │   ├── values/                          # Colors, strings, themes
│   │   │   │   └── xml/                             # FileProvider paths, etc.
│   │   │   └── AndroidManifest.xml
│   ├── google-services.json                         # Konfigurasi Firebase
│   └── build.gradle.kts                            # Dependencies app module
│
├── opencv/                                          # OpenCV Module (4.12.0)
│   ├── java/src/                                    # Java bindings
│   ├── native/                                      # Native libraries (.so)
│   ├── etc/                                         # Haar cascades, licenses
│   └── build.gradle                                 # OpenCV module config
│
├── build.gradle.kts                                # Root project config
├── settings.gradle.kts                             # Module dependencies
└── readme.md                                       # Dokumentasi ini
```

---

## 🚀 Instalasi & Konfigurasi

### Prasyarat
1. **Android Studio** (Versi Ladybug atau lebih baru)
2. **JDK 11** atau lebih tinggi
3. **Android SDK** dengan:
   - Compile SDK: 35
   - Min SDK: 24
   - Target SDK: 35
4. **Akun Firebase** dengan project sudah dibuat

---

## 📦 Langkah Instalasi & Konfigurasi Module

### I. Setup Awal Proyek

1. **Clone atau buka proyek** di Android Studio
2. **Sync Gradle** untuk mengunduh dependencies
3. **Setup Firebase**:
   - Buka [Firebase Console](https://console.firebase.google.com)
   - Buat project baru atau gunakan project yang sudah ada
   - Tambahkan aplikasi Android dengan package name: `com.example.smartvision`
   - Download file `google-services.json`
   - Letakkan file tersebut di folder `app/`

---

### II. Instalasi & Konfigurasi OpenCV

#### 1. Import OpenCV Module

1. **Download OpenCV Android SDK** dari situs resmi [opencv.org](https://opencv.org/releases/)
   - Versi yang digunakan: **OpenCV 4.12.0**
   - Pilih platform: Android

2. **Ekstrak file `.zip`** yang sudah didownload

3. **Import Module ke Android Studio**:
   - Buka menu: `File` → `New` → `Import Module`
   - Arahkan ke folder `.../OpenCV-android-sdk/sdk`
   - Klik `Finish`

4. **Catatan Penting**: 
   - Android Studio secara default akan menamai module ini sebagai `:sdk`
   - Module OpenCV akan muncul di panel Project

#### 2. Refactoring Nama Module (Best Practice)

Agar kode lebih rapi dan konsisten, disarankan untuk mengubah nama module dari `:sdk` menjadi `:opencv`:

1. **Klik kanan** pada folder `sdk` di panel Project
2. Pilih `Refactor` → `Rename Module`
3. Ubah nama menjadi: `opencv`
4. Klik `Refactor` dan ikuti petunjuk yang muncul

**Catatan**: Proses ini akan mengubah referensi module di file `settings.gradle.kts` secara otomatis.

#### 3. Integrasi Module ke App

Edit file `app/build.gradle.kts` dan pastikan dependency OpenCV sudah ditambahkan:

```kotlin
dependencies {
    // ... dependencies lainnya
    
    // OpenCV Module
    implementation(project(":opencv"))
    
    // ... dependencies lainnya
}
```

Pastikan juga file `settings.gradle.kts` sudah include module OpenCV:

```kotlin
rootProject.name = "SmartVision"
include(":app")
include(":opencv")  // Pastikan baris ini ada
```

#### 4. Sync Project

1. Klik **Sync Project with Gradle Files** (ikon gajah di toolbar)
2. Tunggu hingga proses sync selesai
3. Pastikan tidak ada error

---

### III. Konfigurasi Google ML Kit

1. Buka `app/build.gradle.kts` dan pastikan dependency ML Kit sudah ada:
   ```kotlin
   dependencies {
       implementation("com.google.mlkit:object-detection:17.0.0")
   }
   ```
2. Sync Gradle untuk menarik library ML Kit
3. Pastikan permission kamera sudah disetel (sudah dicakup di `AndroidManifest.xml`)
4. Jika menggunakan ProGuard/R8, pastikan rules default ML Kit digunakan (library ini non-obfuscated secara default)

---

### IV. Penanganan Error (Troubleshooting)

Bagian ini mencatat error spesifik yang mungkin muncul karena perbedaan versi Android Studio Ladybug dengan OpenCV 4.12.0.

#### Error 1: Versi SDK Tidak Cocok

**Gejala:**
- Error saat **Gradle Sync** menyatakan perbedaan `compileSdk`
- Pesan error: `compileSdk version X doesn't match`

**Penyebab:**
- Versi `compileSdk` dan `targetSdk` di module `:opencv` berbeda dengan module `:app`

**Solusi:**
Samakan versi SDK di kedua file:

**File: `app/build.gradle.kts`**
```kotlin
android {
    compileSdk = 35  // Harus sama
    
    defaultConfig {
        minSdk = 24
        targetSdk = 35  // Harus sama
    }
}
```

**File: `opencv/build.gradle`**
```groovy
android {
    compileSdkVersion 35  // Harus sama dengan app module
    
    defaultConfig {
        minSdkVersion 24
        targetSdkVersion 35  // Harus sama dengan app module
    }
}
```

Setelah disamakan, lakukan **Sync Project** lagi.

---

#### Error 2: Konflik `androidx.activity` (Dependency Issue)

**Gejala:**
- Error: `Dependency 'androidx.activity:activity:1.11.0' requires compileSdk 36`
- Build gagal dengan pesan dependency conflict

**Penyebab:**
- Template default Android Studio Ladybug menggunakan library versi Alpha yang belum stabil
- Library tersebut memerlukan SDK versi yang lebih tinggi

**Solusi:**
Downgrade versi library ke versi stabil:

1. Buka file `Gradle Scripts` → `libs.versions.toml`
2. Cari baris yang berisi:
   ```toml
   activity = "1.11.0"
   ```
3. Ubah menjadi versi stabil:
   ```toml
   activity = "1.9.3"
   ```
4. **Sync Project** dan build ulang

**Alternatif (jika menggunakan `build.gradle.kts` langsung):**
Edit file `app/build.gradle.kts` dan tambahkan:

```kotlin
dependencies {
    // Force menggunakan versi stabil
    implementation("androidx.activity:activity:1.9.3")
    
    // ... dependencies lainnya
}
```

---

#### Error 3: OpenCV Library Tidak Ter-load

**Gejala:**
- Aplikasi crash saat membuka CameraActivity
- Error log: `java.lang.UnsatisfiedLinkError`

**Solusi:**
Pastikan OpenCV di-initialize dengan benar di `CameraActivity.java`:

```java
@Override
protected void onResume() {
    super.onResume();
    if (OpenCVLoader.initDebug()) {
        checkCameraPermission();
    } else {
        Log.e(TAG, "OpenCV initialization failed!");
        Toast.makeText(this, "OpenCV gagal diinisialisasi", Toast.LENGTH_SHORT).show();
    }
}
```

**Catatan**: Metode `OpenCVLoader.initDebug()` digunakan untuk development. Untuk production, gunakan `System.loadLibrary("opencv_java4")`.

---

#### Error 4: Permission Camera Tidak Diberikan

**Gejala:**
- Aplikasi tidak dapat mengakses kamera
- Toast error: "Camera permission denied"

**Solusi:**
1. Pastikan permission sudah dideklarasikan di `AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.CAMERA" />
   <uses-feature android:name="android.hardware.camera" android:required="true" />
   ```

2. Pastikan runtime permission request sudah diimplementasi di `CameraActivity.java` (sudah ada di kode)

3. Berikan permission secara manual di Settings → Apps → SmartVision → Permissions → Camera

---

### V. Konfigurasi Firebase

1. **Setup Firebase Authentication**:
   - Buka Firebase Console → Authentication
   - Aktifkan metode **Email/Password**
   - Buat user admin pertama secara manual

2. **Setup Firestore Database**:
   - Buka Firebase Console → Firestore Database
   - Buat database baru (mode production atau test)
   - Buat koleksi berikut:
     - `users` - untuk menyimpan data user
     - `visitor_logs` - untuk menyimpan log pengunjung

3. **Atur Firestore Rules** (untuk development):
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```

4. **Setup Firestore Index** (opsional, jika perlu):
   - Untuk query berdasarkan timestamp, pastikan index sudah dibuat
   - Firebase akan memberikan link untuk membuat index otomatis jika diperlukan

---

## 🏗 Arsitektur & Alur Aplikasi

### Flow Aplikasi

```
┌─────────────────┐
│ SplashActivity  │ (2 detik)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ LoginActivity   │ (Email & Password)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│DashboardActivity│
│  - Monitoring   │───┐
│  - Laporan      │   │
│  - Tentang      │   │
│  - Pengaturan   │   │
│  - Logout       │   │
└─────────────────┘   │
         │            │
         │            │
    ┌────┴────┬───────┼──────┬──────┐
    │         │       │      │      │
    ▼         ▼       ▼      ▼      ▼
┌────────┐ ┌──────┐ ┌────┐ ┌──────┐ ┌─────────┐
│Camera  │ │History│ │About│ │Settings│ │Login   │
│Activity│ │Activity│ │Act. │ │Activity│ │Activity│
└────────┘ └──────┘ └────┘ └──────┘ └─────────┘
```

### Arsitektur Komponen

```
┌─────────────────────────────────────────────────────┐
│                  UI Layer                            │
│  (Activities, Adapters, Layouts)                     │
└────────────┬────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────┐
│              Business Logic Layer                    │
│  (CameraActivity, Detection Algorithm, Counting)     │
└────────────┬────────────────────────────────────────┘
             │
    ┌────────┴────────┐
    │                 │
    ▼                 ▼
┌────────────────┐    ┌──────────────┐
│ OpenCV + ML Kit│    │   Firebase   │
│ (deteksi & UI) │    │  (Firestore) │
└────────────────┘    └──────────────┘
```

---

## 🔧 Penjelasan Komponen Utama

### 1. SplashActivity
- **Fungsi**: Tampilan awal aplikasi selama 2 detik
- **Alur**: Otomatis pindah ke LoginActivity setelah delay
- **Catatan**: Activity ini ditutup setelah pindah (tidak bisa di-back)

### 2. LoginActivity
- **Fungsi**: Autentikasi user dengan Firebase Auth
- **Validasi**: 
  - Email harus valid format
  - Password minimal 6 karakter
- **Proses**: 
  - Login sukses → DashboardActivity
  - Login gagal → Tampilkan error message
- **Keamanan**: Clear task stack agar tidak bisa kembali ke login

### 3. DashboardActivity
- **Fungsi**: Menu utama aplikasi
- **Fitur**:
  - Menampilkan greeting dengan nama user
  - Menu card untuk navigasi ke fitur lain
  - Tombol logout (kembali ke login)
- **Data**: Load profil user dari Firestore collection `users`

### 4. CameraActivity (CORE COMPONENT)
Ini adalah komponen paling penting dalam aplikasi.

#### Fungsi Utama:
1. **Inisialisasi OpenCV & ML Kit**
   - Load OpenCV dan setup kamera dengan `JavaCameraView`
   - Inisialisasi **Google ML Kit Object Detection & Tracking (STREAM_MODE)** dengan multi-object + classification
   - Mapping slider sensitivitas lama menjadi **threshold confidence ML Kit** (0.20 - 0.90)

2. **Deteksi Real-Time**
   - Setiap frame kamera di-mirror lalu dikirim **asinkron** ke ML Kit
   - ML Kit mengembalikan daftar objek dengan `boundingBox`, `trackingId`, dan `labels`
   - Filter hanya objek **Person/Fashion good/Top** dengan confidence >= threshold slider
   - Visualisasi: bounding box hijau + titik tengah, garis virtual vertikal di tengah frame (opsional)

3. **Tracking & Counting**
   - Gunakan `trackingId` ML Kit + posisi tengah X bounding box (side-view)
   - Garis virtual berada di tengah frame (sumbu X)
   - **MASUK**: bergerak dari kiri garis ke kanan garis
   - **KELUAR**: bergerak dari kanan garis ke kiri garis (tidak melebihi total masuk)

4. **Penyimpanan Data**
   - Group data per jam (hour bucket)
   - Auto-save ke Firestore setiap pergantian jam
   - Reset counter per sesi

5. **Feedback User**
   - Suara beep (jika diaktifkan)
   - Getaran (jika diaktifkan)
   - Update UI counter secara real-time

#### Variabel Penting:
```java
- minConfidenceThreshold   // Batas confidence ML Kit dari slider (0.20 - 0.90)
- trackedObjectsX          // Map<trackingId, centerX> untuk tracking per frame
- lineX = cols() / 2.0     // Posisi garis virtual vertikal
```

#### Algoritma Counting:
1. Ambil semua objek berlabel manusia hasil ML Kit dengan confidence memenuhi threshold
2. Ambil `centerX` bounding box untuk setiap `trackingId`
3. Bandingkan pergerakan posisi sebelumnya:
   - **MASUK**: `prevX < lineX` dan `currX >= lineX`
   - **KELUAR**: `prevX > lineX` dan `currX <= lineX` (hanya jika keluar <= masuk)
4. Update counter, trigger suara/getar (opsional), dan simpan posisi untuk frame berikutnya

### 5. HistoryActivity
- **Fungsi**: Menampilkan riwayat dan generate laporan
- **Filter**:
  - Hari ini: Data dari 00:00 hingga 23:59 hari ini
  - Minggu ini: Data 7 hari terakhir
  - Kustom: Pilih rentang tanggal dengan date picker
- **Tampilan**:
  - RecyclerView dengan card untuk setiap log
  - Line chart untuk visualisasi tren
  - Ringkasan total masuk/keluar
- **Ekspor PDF**:
  - Generate PDF dengan tabel data
  - Include grafik line chart
  - Statistik: total, rata-rata, tersibuk, tersepi
  - Share via intent (email, WhatsApp, dll)

### 6. SettingsActivity
- **Fungsi**: Konfigurasi aplikasi dan manajemen profil
- **Bagian Camera Settings**:
  - Slider threshold confidence ML Kit (mapped 0.20 - 0.90)
  - Toggle tampilkan garis virtual
  - Toggle suara feedback
  - Toggle getar feedback
  - Disimpan di SharedPreferences
- **Bagian Profile**:
  - Edit nama lengkap
  - Edit email (perlu re-authenticate)
  - Ganti password (perlu password lama)
- **Penyimpanan**: Settings disimpan lokal (SharedPreferences), Profile disimpan di Firestore

### 7. AboutActivity
- **Fungsi**: Informasi tentang aplikasi
- **Konten**: Deskripsi aplikasi, teknologi yang digunakan, developer info

### 8. HistoryAdapter
- **Fungsi**: Adapter untuk RecyclerView di HistoryActivity
- **Data**: List of VisitorLog objects
- **Interaksi**: Delete button untuk setiap item

### 9. VisitorLog
- **Fungsi**: Model data untuk log pengunjung
- **Field**:
  - `tanggalString`: Format "dd-MM-yyyy"
  - `waktuString`: Format "HH:00 - HH:00" (sesi jam)
  - `timestamp`: Firestore Timestamp (untuk query)
  - `jumlahMasuk`: Jumlah pengunjung masuk
  - `jumlahKeluar`: Jumlah pengunjung keluar
  - `totalSaatIni`: Selisih masuk - keluar
  - `dicatatOleh`: Nama user yang melakukan pencatatan
  - `idFirestore`: ID dokumen di Firestore (untuk delete)

---

## 💾 Struktur Database

### Firebase Firestore

#### Collection: `users`
Struktur dokumen:
```javascript
{
  "fullName": "John Doe",
  "email": "john@example.com"
}
```
- **Document ID**: User UID dari Firebase Authentication
- **Akses**: Hanya user yang login bisa akses datanya sendiri

#### Collection: `visitor_logs`
Struktur dokumen:
```javascript
{
  "tanggalString": "27-11-2024",
  "waktuString": "09:00 - 10:00",
  "timestamp": Timestamp(2024, 11, 27, 9, 0, 0),
  "jumlahMasuk": 15,
  "jumlahKeluar": 8,
  "totalSaatIni": 7,
  "dicatatOleh": "John Doe (Auto)",
  "jamMulaiInt": 9
}
```
- **Document ID**: Auto-generated oleh Firestore
- **Query**: 
  - Filter berdasarkan timestamp (range)
  - Order by timestamp (ASC/DESC)

### SharedPreferences
**Nama**: `SmartVisionPrefs`

**Keys**:
- `hog_sensitivity`: Integer (slider lama yang kini memetakan threshold confidence ML Kit; default 105 ≈ 0.52)
- `pref_show_line`: Boolean (default: true)
- `pref_enable_sound`: Boolean (default: true)
- `pref_enable_vibration`: Boolean (default: true)

---

## 🧮 Algoritma Deteksi Pengunjung

### Overview
Aplikasi menggunakan pendekatan **Virtual Line Counting** dengan **Google ML Kit Object Detection & Tracking (Streaming)** untuk mendeteksi dan melacak manusia secara real-time, lalu menentukan arah pergerakan terhadap garis virtual.

### Langkah-langkah Deteksi & Counting

#### 1. Inisialisasi
```java
ObjectDetectorOptions options = new ObjectDetectorOptions.Builder()
    .setDetectorMode(ObjectDetectorOptions.STREAM_MODE)   // Video mode
    .enableClassification()                               // Keluarkan label
    .enableMultipleObjects()                              // Multi target
    .build();

objectDetector = ObjectDetection.getClient(options);
```

#### 2. Preprocessing Frame
- Frame OpenCV di-mirror (side view)
- Konversi `Mat` → `Bitmap` → `InputImage`

#### 3. Deteksi Manusia
- ML Kit mengembalikan daftar `DetectedObject`
- Filter label `Person/Fashion good/Top` dengan confidence >= **threshold slider** (0.20 - 0.90, konversi dari `hog_sensitivity`)
- Simpan `trackingId`, `boundingBox`, dan confidence terakhir untuk visualisasi

#### 4. Tracking & Line Crossing (sumbu X)
- Gunakan `trackingId` ML Kit untuk melacak objek antar frame
- Simpan posisi X pusat bounding box sebelumnya
- Garis virtual: tengah frame (vertikal)
- **MASUK**: pergerakan dari kiri → kanan
- **KELUAR**: pergerakan dari kanan → kiri (dengan guard agar keluar ≤ masuk)

#### 5. Persistensi & UI
- Pembaruan counter real-time (in/out/occupancy)
- Bucket per jam tersimpan otomatis ke Firestore
- Feedback suara/getar sesuai setting

### Optimasi

1. **Async pipeline**: Hindari pemrosesan ganda dengan flag `isProcessingFrame`
2. **Confidence slider**: Threshold tinggi → lebih ketat, rendah → lebih sensitif
3. **Garis virtual opsional**: Bisa disembunyikan via pengaturan
4. **Mirror frame**: Side-view memudahkan deteksi arah kiri/kanan

---


## 📝 Catatan Pengembangan

### Timeline Pengembangan

1. **Setup Project**
   - Inisialisasi Android project
   - Setup Firebase project
   - Import OpenCV module

2. **UI Development**
   - Design layout untuk semua activity
   - Implementasi navigation flow
   - Setup Material Design components

3. **Authentication**
   - Implementasi Firebase Auth
   - Login & logout functionality
   - User profile management

4. **Vision Integration (OpenCV + ML Kit)**
   - Setup camera view + garis virtual
   - Integrasi ML Kit Object Detection & Tracking (Streaming)
   - Testing deteksi manusia & tuning confidence slider

5. **Counting Algorithm**
   - Implementasi tracking logic
   - Line crossing detection
   - Counter management

6. **Data Management**
   - Firestore integration
   - Auto-save per jam
   - Model data VisitorLog

7. **History & Reporting**
   - Implementasi filter
   - Chart visualization
   - PDF export functionality

8. **Settings & Optimization**
   - Settings persistence
   - Feedback system (sound/vibration)
   - Performance optimization

### Best Practices yang Diterapkan

1. **Separation of Concerns**: Setiap activity memiliki tanggung jawab yang jelas
2. **SharedPreferences**: Settings disimpan lokal untuk akses cepat
3. **Firestore Timestamp**: Menggunakan Timestamp untuk query yang efisien
4. **Error Handling**: Try-catch untuk operasi yang berisiko
5. **Logging**: Log untuk debugging (dapat dihapus di production)
6. **Code Comments**: Dokumentasi inline untuk logika kompleks

---
## 🙏 Acknowledgments

- **OpenCV** - Computer Vision Library
- **Firebase** - Backend as a Service
- **MPAndroidChart** - Chart Library
- **Material Design** - UI Guidelines

---

