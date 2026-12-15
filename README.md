# ToplesRaya — Website Kue Kering

Website e-commerce demo untuk bisnis kue kering rumahan ToplesRaya. Dibangun dengan HTML5, CSS3, dan Vanilla JavaScript tanpa framework, npm, atau proses build.

## Fitur

- Landing page responsif: hero, koleksi produk, cerita brand, manfaat, testimoni contoh, jurnal, dan footer.
- Halaman admin terpisah di `admin.html`.
- Demo login admin: `admin` / `toplesraya`.
- CRUD produk dan catatan (microblog): tambah, lihat, ubah, hapus.
- Data disimpan di `localStorage` browser.
- Tampilan awal tetap tersedia tanpa koneksi database.
- Layout mobile, navigasi mobile, status kosong, dan notifikasi.
- Menghormati preferensi `prefers-reduced-motion`.

## Struktur proyek

```text
toplesraya/
├── index.html
├── admin.html
├── vercel.json
├── netlify.toml
├── .nojekyll
├── README.md
├── css/
│   └── style.css
└── js/
    ├── data.js
    ├── store.js
    ├── main.js
    └── admin.js
```

## Menjalankan secara lokal

1. Ekstrak ZIP.
2. Buka `index.html` langsung di browser, atau jalankan static server dari folder proyek, misalnya:
   - Python: `python -m http.server 8000`
   - Buka `http://localhost:8000`
3. Buka `admin.html` untuk masuk ke dashboard.

Tidak perlu `npm install` atau build command. Font Google Fonts dan library Three.js dimuat dari CDN jika koneksi internet tersedia. Ilustrasi utama dibuat dengan CSS sehingga halaman tetap berfungsi ketika CDN atau WebGPU tidak tersedia.

## Mengelola konten

1. Buka `admin.html`.
2. Masuk dengan username `admin` dan password `toplesraya`.
3. Gunakan tab **Kelola Produk** atau **Kelola Catatan**.
4. Tambahkan, ubah, atau hapus item. Konten publik akan membaca data yang tersimpan pada browser yang sama.

**Penting — batasan demo:** autentikasi hanya simulasi sisi browser, bukan keamanan produksi. Data `localStorage` hanya tersimpan pada browser/perangkat yang digunakan, tidak tersinkron antarperangkat, dan dapat diubah oleh pengguna browser. Jangan gunakan login ini untuk data sensitif atau transaksi nyata. Untuk produksi, gunakan backend, database, autentikasi server-side, validasi server, dan layanan pembayaran/pemesanan yang sesuai.

## Deployment

### Vercel

1. Buat repository GitHub dan unggah seluruh isi folder proyek.
2. Masuk ke Vercel, pilih **Add New → Project**, lalu impor repository.
3. Framework Preset: **Other**.
4. Build Command: kosongkan / override menjadi kosong.
5. Output Directory: `.` (root proyek).
6. Klik **Deploy**. `vercel.json` sudah menyertakan `cleanUrls`.

### Netlify

1. Masuk ke Netlify.
2. Pilih **Add new site → Import an existing project** dan hubungkan repository GitHub, atau drag-and-drop folder hasil ekstrak ke area deploy manual Netlify.
3. Build command: kosongkan.
4. Publish directory: `.`.
5. Deploy. Header keamanan dasar sudah ditentukan di `netlify.toml`.

### GitHub Pages

1. Buat repository GitHub baru, lalu unggah semua file dan folder proyek (termasuk `.nojekyll`).
2. Buka repository → **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu proses deployment selesai. URL website akan muncul di bagian Pages.

Semua asset menggunakan path relatif (`css/...` dan `js/...`) sehingga mendukung GitHub Pages project site seperti `username.github.io/nama-repo/`.

## Catatan penyesuaian sebelum bisnis diluncurkan

- Ganti email contoh `halo@toplesraya.example` dan akun Instagram dengan kontak bisnis yang aktif.
- Ubah harga, deskripsi, serta daftar produk melalui dashboard admin.
- Testimoni pada halaman publik adalah **konten demonstrasi**, bukan ulasan pelanggan terverifikasi.
- Tombol `+` pada produk saat ini memberi notifikasi minat pemesanan. Hubungkan ke WhatsApp atau sistem checkout setelah nomor bisnis dan alur pemesanan ditentukan.
- Foto produk dapat ditambahkan dari admin menggunakan URL gambar HTTPS.
- Tanggal jurnal awal merupakan konten contoh.
