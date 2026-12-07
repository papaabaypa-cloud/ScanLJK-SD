# Panduan Instalasi Aplikasi Android: ScanLJK SD

Paket ini sudah disiapkan agar **100% berjalan offline** di HP Android (semua desain CSS, ikon aplikasi, izin kamera, dan penyimpanan nilai sudah tertanam mandiri tanpa butuh koneksi internet saat dipakai di kelas).

---

## Cara 1: Mendapatkan File `.apk` Resmi Otomatis (Tanpa Install Android Studio)

1. Ekstrak file `ScanLJK-SD-Android.zip` ini.
2. Buat repository baru di akun **GitHub** Anda (misalnya bernama `scanljk-sd`).
3. Unggah seluruh isi folder hasil ekstrak (termasuk folder `.github`, `www`, `package.json`, dan `capacitor.config.json`) ke repository tersebut.
4. Buka tab **Actions** di GitHub, pilih workflow **Build APK Android (ScanLJK SD)**, lalu tunggu sekitar 2–3 menit hingga selesai (centang hijau).
5. Unduh file **`ScanLJK-SD-APK`** di bagian **Artifacts**, ekstrak, lalu instal **`ScanLJK-SD.apk`** di HP Android Anda.

*(Alternatif offline di Windows: Anda juga bisa menggunakan software **Website 2 APK Builder** lalu arahkan folder sumber ke folder `www/` di dalam paket ini).*

---

## Cara 2: Instal Instan ke Layar Utama HP Android (PWA Tanpa Build APK)

Jika ingin langsung memasangnya ke HP Android tanpa melalui proses build `.apk`:
1. Unggah isi folder `www/` ke layanan hosting gratis seperti **Netlify Drop** (`app.netlify.com/drop`) atau **GitHub Pages**.
2. Buka tautannya melalui **Google Chrome** di HP Android.
3. Ketuk menu titik tiga (`⋮`) di pojok kanan atas Chrome -> pilih **Tambahkan ke Layar Utama / Instal Aplikasi**.
4. Ikon **ScanLJK SD** akan muncul di layar utama HP dan berjalan layar penuh (*fullscreen*) secara offline.
