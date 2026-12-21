# 🌙 Malam Kamis Iuran (PWA)

Aplikasi web progresif (**Progressive Web App**) ringan dan responsif untuk mencatat kas masuk/keluar, mengelola daftar anggota, menghitung pembagian iuran otomatis, serta mengarsipkan laporan keuangan PDF langsung ke **Google Drive**.

---

## ✨ Fitur Utama

- **📊 Pencatatan Kas Masuk & Keluar:** Kelola transaksi secara lengkap dengan ringkasan otomatis Total Kas Masuk, Total Kas Keluar, dan Saldo Akhir.
- **👥 Manajemen Anggota (CRUD):** Tambah, ubah, dan hapus data anggota beserta status jabatan (Ketua, Bendahara, Sekretaris, Anggota Aktif, Non-Aktif).
- **🧮 Kalkulator Iuran Terintegrasi:** Hitung nominal langsung di aplikasi, fitur bagi rata otomatis sesuai jumlah anggota aktif, dan tombol kirim hasil langsung ke form Kas Masuk/Keluar.
- **☁️ Sinkronisasi Google Drive (OAuth 2.0):** Simpan dan muat database JSON (`malam_kamis_iuran_db.json`) secara otomatis ke akun Google Drive pengguna.
- **📄 Laporan PDF Bertabel:** Unduh laporan keuangan rapi (Ringkasan, Tabel Mutasi Utama, Rincian Kas Masuk/Keluar, & Rekap Saldo) yang otomatis diarsipkan ke Google Drive.
- **💱 Multi-Mata Uang:** Mendukung konversi tampilan 12 mata uang (IDR, USD, EUR, GBP, JPY, SGD, MYR, AUD, KRW, SAR, CAD, CHF).
- **🎨 Kustomisasi Tampilan:** Ubah nama aplikasi, ikon logo, jenis huruf (font), serta 7 pilihan tema warna.
- **📱 Siap PWA & APK:** Mendukung instalasi langsung di layar utama (Android/Desktop), mode offline (lokal), dan siap dibungkus menjadi APK menggunakan PWABuilder.

---

## 📁 Struktur File

```text
malam-kamis-iuran/
├── index.html        # File utama aplikasi (HTML, CSS/Tailwind, JavaScript)
├── manifest.json     # Konfigurasi Progressive Web App (nama, ikon, tema)
├── sw.js             # Service Worker untuk caching offline & syarat PWA
├── icon-192.png      # Ikon aplikasi ukuran 192x192 px
├── icon-512.png      # Ikon aplikasi ukuran 512x512 px
└── README.md         # Dokumentasi proyek
