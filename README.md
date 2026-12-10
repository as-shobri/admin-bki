# Website Administrasi Prodi BKI – STAI Al Falah Pamekasan

Teknologi: HTML, Bootstrap 5, JavaScript, Google Apps Script + Google Sheets, hosting GitHub Pages.

## Struktur folder

```
admin-bki/
├── index.html          ← halaman utama (dashboard)
├── css/
│   └── style.css       ← warna & tampilan
├── js/
│   ├── config.js       ← PENGATURAN (URL API, kontak, daftar modul)
│   └── app.js          ← logika halaman utama
├── assets/
│   └── logo.png        ← taruh logo STAIFA di sini
├── apps-script/
│   └── Code.gs         ← kode backend (disalin ke Google Apps Script, bukan diunggah ke GitHub Pages)
└── README.md
```

Halaman modul berikutnya (mahasiswa.html, judul.html, surat.html, dst.) akan ditambahkan di folder utama.

## Langkah 1 – Siapkan Google Sheets
1. Buat spreadsheet baru, misalnya "Database Prodi BKI".
2. Buat sheet: `Pengumuman`, `Mahasiswa`, `Judul`, `Surat`, `Jadwal`.
3. Di sheet `Pengumuman`, baris 1 isi: `tanggal | judul | isi`, lalu tambahkan satu contoh pengumuman.

## Langkah 2 – Pasang Apps Script
1. Di spreadsheet: **Ekstensi → Apps Script**.
2. Hapus isi bawaan, tempel isi `apps-script/Code.gs`, simpan.
3. **Terapkan → Deployment baru → Jenis: Aplikasi web**.
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja**
4. Izinkan akses, lalu salin **URL aplikasi web** (berakhiran `/exec`).
5. Tempel URL itu di `js/config.js` pada bagian `API_URL`.

> Setiap kali Code.gs diubah: **Terapkan → Kelola deployment → Edit → Versi baru**, agar URL tetap sama.

## Langkah 3 – Unggah ke GitHub Pages
1. Buat repository baru di GitHub (misalnya `admin-bki`), unggah semua file.
2. **Settings → Pages → Branch: main → / (root) → Save**.
3. Website tampil di `https://NAMA-AKUN.github.io/admin-bki/` setelah 1–2 menit.

## Mengaktifkan modul
Buka `js/config.js`, ubah `aktif: false` menjadi `aktif: true` pada modul yang halamannya sudah dibuat.

## Brief untuk chat Claude berikutnya
```
PROYEK: Website Administrasi Prodi BKI STAI Al Falah Pamekasan
Teknologi: HTML, Bootstrap 5, JavaScript, Google Apps Script + Google Sheets, GitHub Pages
Struktur: index.html, judul.html, css/style.css, js/config.js (CONFIG.API_URL, CONFIG.modul), js/app.js, js/judul.js, apps-script/Code.gs (doGet ?aksi= dan doPost {aksi, data}; POST memakai Content-Type text/plain)
Warna: hijau tua #0f5132 & emas #f4b400, font Plus Jakarta Sans
Modul selesai: Halaman utama (dashboard), Pengajuan Judul Skripsi (judul.html, sheet "Judul", nomor JDL-tahun-urut, cek status per NIM)
TUGAS HARI INI: Buat modul [nama] berisi [field]. Tambahkan fungsi baru di Code.gs (doGet/doPost). Kode lengkap per file.
```
