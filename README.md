# Arah Kiblat Theodolit (PWA)

Aplikasi web progresif (PWA) untuk menghitung azimut kiblat, azimut matahari, dan jam rashdul kiblat harian.
Bisa dipasang di Android dan iPhone seperti aplikasi biasa, dan tetap berjalan tanpa internet setelah dibuka sekali.

Disusun dari program Excel M. Zaki Mubarok, M.H. (2016).

## Isi folder

| Berkas | Fungsi |
|---|---|
| `index.html` | Aplikasi utama |
| `manifest.webmanifest` | Nama, ikon, dan warna aplikasi saat dipasang |
| `sw.js` | Service worker (mode offline) |
| `icons/` | Ikon untuk Android, iPhone, dan tab browser |
| `.nojekyll` | Agar GitHub Pages menyajikan berkas apa adanya |

## Deploy ke GitHub Pages

1. Masuk ke github.com, klik **New repository**. Beri nama, misalnya `kiblat-teodolit`, pilih **Public**, lalu **Create repository**.
2. Di halaman repo, klik **uploading an existing file**. Seret **isi** folder ini (bukan foldernya) — `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `.nojekyll`, dan folder `icons`. Klik **Commit changes**.
   - Berkas `.nojekyll` tersembunyi di sebagian komputer. Jika tidak ikut terunggah, aplikasi tetap jalan; berkas ini hanya pengaman.
3. Buka **Settings → Pages**. Pada *Source* pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
4. Tunggu 1–2 menit. Alamat aplikasi muncul di halaman yang sama, contohnya:
   `https://NAMA-AKUN.github.io/kiblat-teodolit/`

GitHub Pages sudah memakai HTTPS, syarat wajib PWA.

## Memasang di HP

**Android (Chrome):** buka alamat aplikasi → menu ⋮ → **Instal aplikasi** / **Tambahkan ke layar utama**.

**iPhone (Safari):** buka alamat aplikasi di **Safari** → tombol **Bagikan** (kotak dengan panah ke atas) → **Tambah ke Layar Utama** → **Tambah**.
Di iPhone, pemasangan hanya bisa lewat Safari (atau browser lain di iOS 16.4 ke atas yang menampilkan menu yang sama).

## Memperbarui aplikasi

1. Ubah `index.html`, lalu di `sw.js` naikkan versi: `kiblat-v1` → `kiblat-v2`.
2. Unggah ulang berkas yang berubah ke repo.
3. HP yang sudah memasang akan mengambil versi baru saat aplikasi dibuka dalam keadaan online (kadang perlu ditutup lalu dibuka lagi).
