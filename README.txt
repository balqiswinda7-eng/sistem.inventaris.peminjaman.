SIPB — Sistem Inventaris Peminjaman Barang Universitas PGRI Delta
Prototype front-end HTML, CSS, JavaScript (tanpa backend).

CARA MENJALANKAN
1. Ekstrak folder inventaris_pgr_delta.
2. Buka index.html di browser (Chrome/Edge/Firefox).
3. Gunakan akun demo:
   Admin:    username admin, password admin123
   Pengguna: username pengguna, password pengguna123

FITUR DEMO
- Login satu pintu, tampilan menu menyesuaikan role.
- Admin: dashboard, kelola barang, kategori, data pengguna, daftar pengajuan,
  persetujuan/penolakan, pemeriksaan pengembalian, riwayat, laporan, profil.
- Pengguna: dashboard, katalog barang, kategori, pengajuan peminjaman,
  status, pengembalian, riwayat, profil.
- Simulasi data disimpan di localStorage browser; sesi login di sessionStorage.
- Cetak laporan menggunakan dialog print browser.

BATASAN PROTOTYPE
- Tidak ada backend, database server, autentikasi aman, atau unggah file sungguhan.
- Surat peminjaman & gambar pendukung disimpan di localStorage (gambar dikompres otomatis,
  dokumen maks 1,5 MB) dan bisa dibuka/diunduh admin. Ini simulasi, bukan server sungguhan.
- Akun demo ditulis di JavaScript sehingga tidak boleh dipakai untuk sistem produksi.
- Data demo dapat direset dengan menghapus Local Storage browser untuk halaman ini.

FOTO KATEGORI & BARANG
- Taruh foto di images/kategori/ (elektronik.jpg, peralatan.jpg, audio.jpg) dan
  images/barang/ (nama file = kode barang huruf kecil, mis. elk-001.jpg).
- Atau ubah path di objek categoryImages / field image pada app.js.
- Jika file belum ada, otomatis tampil placeholder.

PENGEMBANGAN LANJUTAN
Hubungkan antarmuka ke API/backend, gunakan autentikasi dan otorisasi server,
validasi file di server, dan simpan data pada database.
