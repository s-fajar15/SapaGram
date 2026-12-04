# Panduan SapaGram: dari fork sampai jadi APK

Panduan ini ditulis untuk pemula. Ikuti urutannya, jangan loncat.

## Istilah singkat
- **Repo** (repository): folder proyek yang disimpan di GitHub.
- **Fork**: menyalin repo orang lain ke akun GitHub-mu, supaya kamu bebas mengubahnya.
- **Commit**: menyimpan satu paket perubahan.
- **Actions**: komputer gratis milik GitHub yang bisa membangun (build) aplikasimu.
- **Secret**: kata sandi rahasia yang disimpan di GitHub, tidak terlihat oleh orang lain.

## Bagian 1. Fork repo (tanpa terminal, lewat browser)
1. Masuk ke akun GitHub, lalu buka https://github.com/im030/Momogram
2. Klik tombol **Fork** di kanan atas.
3. Di kolom *Repository name*, ganti `Momogram` menjadi `SapaGram`. Pilih **Create fork**.
   Sekarang kamu punya repo sendiri di `github.com/USERNAMEMU/SapaGram`.
4. Ekstrak (unzip) file `SapaGram-overlay.zip` di komputermu. Hasilnya ada folder `TMessagesProj`,
   `.github`, dan file `gradle.properties` serta `SAPAGRAM.md`.
5. Di halaman repo SapaGram, klik **Add file > Upload files**.
6. Seret (drag) semua isi hasil ekstrak ke halaman itu: folder `TMessagesProj`, folder `.github`
   (folder berawalan titik, di Mac tekan Cmd+Shift+titik untuk menampilkannya), dan dua file tadi.
   Tunggu sampai semua terunggah.
7. Di bagian bawah, pilih **Commit directly to the main branch**, lalu klik **Commit changes**.
   File lama dengan nama sama akan tergantikan.

Catatan: kalau zip proyekmu berasal dari branch selain `main` (misalnya `lifesupport`),
pilih branch itu di pojok kiri atas halaman repo sebelum langkah 5, dan commit ke branch tersebut.

### Alternatif: lewat terminal (kalau sudah terbiasa)
    git clone https://github.com/USERNAMEMU/SapaGram.git
    cd SapaGram
    unzip -o ../SapaGram-overlay.zip
    git add -A
    git commit -m "SapaGram: nama, paket, ikon, tema"
    git push

## Bagian 2. Aktifkan Actions
1. Di repo SapaGram, buka tab **Actions**.
2. Kalau muncul tombol hijau *I understand my workflows, go ahead and enable them*, klik tombol itu.

## Bagian 3. Buat kunci tanda tangan APK (keystore)
APK harus ditandatangani. Kunci ini dibuat sekali saja.

**Cara 1: pakai Android Studio.** Menu *Build > Generate Signed App Bundle / APK > APK > Create new...*.
Isi sandi, alias `sapagram`, dan simpan sebagai `sapagram.jks`.

**Cara 2: pakai terminal** (perlu Java/JDK):

    keytool -genkeypair -v -keystore sapagram.jks -alias sapagram -keyalg RSA -keysize 4096 -validity 10000

Simpan `sapagram.jks` beserta sandinya di tempat aman (misalnya flashdisk dan pengelola kata sandi).
Kalau hilang, kamu tidak bisa merilis pembaruan untuk pengguna yang sudah memasangnya.

## Bagian 4. Simpan kunci ke GitHub sebagai Secret
Buat dulu file teks bernama `local.properties` dengan isi (ganti sandinya):

    KEYSTORE_PATH=/tmp/ci.jks
    KEYSTORE_PASS=sandi_keystore
    ALIAS_NAME=sapagram
    ALIAS_PASS=sandi_alias

Ubah dua file itu menjadi teks base64.
- Windows (PowerShell):

      [Convert]::ToBase64String([IO.File]::ReadAllBytes("sapagram.jks"))
      [Convert]::ToBase64String([IO.File]::ReadAllBytes("local.properties"))

- Mac atau Linux:

      base64 -w0 sapagram.jks        (di Mac: base64 -i sapagram.jks | tr -d '\n')
      base64 -w0 local.properties

Lalu di GitHub: **Settings > Secrets and variables > Actions > New repository secret**. Buat dua secret:
- Nama `APK_CERT`: isi dengan teks base64 dari `sapagram.jks`.
- Nama `LOCAL_PROPERTIES`: isi dengan teks base64 dari `local.properties`.

## Bagian 5. Jalankan build
1. Buka tab **Actions**, pilih **Release Build** di daftar kiri.
2. Klik **Run workflow**. Kolom `tag` isi `v0.1.0`. Kolom `publish` kosongkan.
3. Klik tombol hijau **Run workflow**, lalu tunggu. Build pertama sekitar 1 sampai 2 jam.
   Build berikutnya jauh lebih cepat.
4. Setelah selesai, APK ada di dua tempat:
   - halaman run itu, bagian **Artifacts** di paling bawah, dan
   - tab **Releases** di halaman utama repo (ditandai pre-release).
5. Unduh APK yang cocok dengan HP-mu (kebanyakan HP memakai `arm64-v8a`), lalu pasang.

Kalau ada langkah yang merah (gagal), buka langkah itu, salin pesan error-nya, dan kirim ke saya.

## Bagian 6. Sebelum dibagikan ke orang lain
- Ganti `APP_ID` dan `APP_HASH` di `TMessagesProj/src/main/java/org/telegram/messenger/BuildVars.java`
  dengan milikmu dari https://my.telegram.org (menu API development tools).
- Lisensi proyek ini GPL: kode SapaGram harus tetap terbuka. Jangan memakai nama atau logo Telegram.
- Ada 4 rujukan ke repo `im030/Momogram` (CustomStatusHelper, NekoXConfig, MomoSettingsActivity, MomoConfig),
  misalnya tautan pembaruan. Arahkan ke repo SapaGram milikmu.

## Yang sudah diterapkan dari desain
- Nama SapaGram dan paket `id.sapagram`.
- Tema bawaan **SapaGram** (terang): latar abu kebiruan, aksen teal, gelembung masuk putih, gelembung keluar teal.
  Tema **SapaGram Gelap** tersedia untuk mode gelap sistem.
- Ikon launcher: gelembung chat teal dengan tiga titik.

## Belum diterapkan (perlu Android Studio)
Efek timbul dan cekung (neumorphism) pada tombol dan kolom isian, font Nunito, serta tata letak khusus
(misalnya tab segmented Semua/Pribadi/Grup). Tema warna sudah mengikuti desain, tetapi bentuk komponen
masih bawaan Momogram.
