# Proyek Android WebView — SI-MONJA PA Metro

Proyek Android Studio siap-build APK untuk membuka aplikasi web **SI-MONJA** di alamat:
`https://192.168.100.117/simonja`

## Fitur yang Sudah Disiapkan
- **WebView layar penuh** dengan tema hijau tua & kuning **Pengadilan Agama Metro** + ikon aplikasi dari logo PA Metro.
- **Mendukung upload file / foto (`onShowFileChooser`)** untuk upload **bukti nota ganti oli & servis kendaraan**.
- **Dukungan SSL lokal (`192.168.100.117`)** agar HTTPS self-signed dari XAMPP lokal tidak tampil layar putih. *(Jika nanti sudah memakai domain & SSL resmi, hapus `handler.proceed()` pada `MainActivity.java`.)*
- **Pull-to-refresh** (tarik layar ke bawah untuk muat ulang).
- **Tombol Back Android** mengikuti riwayat halaman aplikasi.
- **Halaman error ramah pengguna** lengkap dengan tombol **Coba Lagi** jika HP belum terhubung ke Wi-Fi kantor.

## Cara Build Menjadi File `.apk` di Android Studio
1. Ekstrak folder `simonja_android_webview` dari arsip ZIP ini.
2. Buka **Android Studio** → klik **Open** → pilih folder `simonja_android_webview`.
3. Tunggu **Gradle Sync** selesai (pastikan komputer terhubung internet saat sinkronisasi pertama kali).
4. Setelah selesai, klik menu atas:
   **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Jika berhasil, klik **locate** pada notifikasi kanan bawah. File APK berada di:
   `app/build/outputs/apk/debug/app-debug.apk`
6. Kirim file `.apk` tersebut ke HP Android pegawai dan install (izinkan *"Install dari sumber tidak dikenal"* saat diminta).

## Catatan Penting
- Pastikan `$config['base_url']` di server `https://192.168.100.117/simonja/application/config/config.php` sudah diubah ke alamat server atau dinamis (bukan `localhost`).
- Jika ingin mengganti alamat server di kemudian hari, cukup ubah baris `SERVER_URL` dan `SERVER_HOST` di:
  `app/src/main/java/id/go/pametro/simonja/MainActivity.java`.

## Cara Build `.apk` Otomatis via GitHub Actions (Tanpa Android Studio)
1. Buat repositori baru di **GitHub** (boleh *Public* atau *Private*).
2. Ekstrak `simonja_android_webview.zip`, lalu **unggah semua isi folder** (termasuk folder `.github/`, `app/`, `build.gradle`, `settings.gradle`, `gradle.properties`) ke root repositori GitHub Anda.
   - Pastikan file `.github/workflows/build-apk.yml` berada tepat di jalur tersebut.
3. Buka tab **Actions** di repositori GitHub Anda.
4. Klik workflow **Build APK SI-MONJA** → tunggu hingga tanda centang hijau selesai (± 2–4 menit).
   - Jika belum berjalan otomatis, klik tombol **Run workflow**.
5. Klik hasil run yang hijau, gulir ke bagian **Artifacts**, lalu unduh **`SIMONJA-PA-Metro-APK`**.
6. Ekstrak ZIP tersebut untuk mendapatkan file **`app-debug.apk`** siap install di HP Android.
