# Panduan Memasang Kasir Toko Hanas Husen di Android

Isi folder:
- `index.html` : aplikasi kasir (versi v12 + fitur PWA)
- `manifest.webmanifest` : nama, ikon, dan warna aplikasi
- `sw.js` : membuat aplikasi tetap bisa dibuka saat internet mati
- `icons/` : ikon aplikasi

PENTING: PWA hanya bisa dipasang jika folder ini dibuka dari alamat **https://** (bukan dibuka langsung sebagai file di HP).

## Langkah 1 - Upload ke hosting gratis (pilih salah satu)

**Netlify (paling mudah, tanpa akun teknis):**
1. Buka https://app.netlify.com/drop di laptop/HP.
2. Ekstrak file ZIP ini, lalu seret (drag) **folder** hasil ekstrak ke halaman tersebut.
3. Netlify memberi alamat seperti `https://nama-acak.netlify.app`. Buat akun gratis agar alamat itu tidak hilang, lalu ganti namanya, misalnya `https://hanas-husen.netlify.app`.

**GitHub Pages:** buat repository baru, upload semua isi folder, lalu buka Settings > Pages > pilih branch `main` > Save.

## Langkah 2 - Pasang di HP Android (cara PWA)
1. Buka alamat https tadi di **Google Chrome** di HP.
2. Tekan tombol hijau **"Pasang Aplikasi"** di pojok kanan bawah, atau menu titik tiga > **Instal aplikasi / Tambahkan ke layar utama**.
3. Ikon "Hanas Husen" muncul di layar HP dan terbuka layar penuh seperti aplikasi biasa.

## Langkah 3 (opsional) - Membuat file installer APK
1. Buka https://www.pwabuilder.com, masukkan alamat https aplikasi, tekan **Start**.
2. Pilih **Package For Stores > Android > Generate Package**.
3. Unduh ZIP hasilnya. Di dalamnya ada file **.apk** (untuk dipasang langsung di HP) dan **.aab** (untuk Play Store), serta file kunci `signing.keystore` + `signing-key-info.txt`. **Simpan kunci ini baik-baik**; tanpa kunci yang sama, versi berikutnya tidak bisa memperbarui aplikasi yang sudah terpasang.
4. Kirim file .apk ke HP, buka, lalu izinkan "Instal dari sumber tidak dikenal".
5. Agar bilah alamat browser tidak muncul di atas aplikasi APK, upload file `assetlinks.json` dari ZIP PWABuilder ke hosting di folder `.well-known/` (alamatnya menjadi `https://alamat-anda/.well-known/assetlinks.json`).

## Data penjualan
- Data tersimpan di memori browser HP **per alamat website**. Data dari file HTML lama **tidak otomatis pindah** ke aplikasi baru.
- Cara memindahkan: di aplikasi lama tekan sinkron ke Google Sheets, lalu di aplikasi baru isi URL Google Apps Script yang sama pada menu Koneksi Cloud. Data akan tertarik otomatis.
- Jangan "Hapus data" Chrome / aplikasi tanpa sinkron ke Google Sheets terlebih dulu.

## Memperbarui aplikasi
Ganti `index.html` di hosting dengan versi baru, lalu ubah teks `VERSION` di baris atas `sw.js` (misal `hanas-v12-1` menjadi `hanas-v12-2`). HP akan memakai versi baru saat aplikasi dibuka dengan internet. Aplikasi APK dari PWABuilder ikut terbarui otomatis karena ia membuka alamat yang sama.
