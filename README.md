# KITACOBA — Ujian Digital

Paket sumber KITACOBA dengan identitas logo baru, favicon, animasi loading masuk, preferensi tema, pengaturan bahasa dasar, halaman Tentang, dan form pengaturan informasi website. Semua file aplikasi berada langsung di root ZIP.

## Isi paket
- `index.html`, `style.css`, `app.js` — aplikasi web.
- `kitacoba-icon.png` — ikon browser/aplikasi (gambar 1).
- `kitacoba-logo.png` — logo di dalam website (gambar 2).
- `firebase-config.js` — konfigurasi Firebase Web.
- `firestore.rules` — aturan akses Firestore.
- `template-soal.xlsx` — template impor soal.

## Konfigurasi Firebase
1. Buat project di [Firebase Console](https://console.firebase.google.com/).
2. Tambahkan aplikasi Web, lalu isi nilai konfigurasi di `firebase-config.js`.
3. Authentication → Sign-in method → aktifkan Email/Password.
4. Buat Firestore Database.
5. Deploy isi `firestore.rules` melalui Firebase Console atau Firebase CLI.
6. Buat akun Admin melalui Authentication. Berikan custom claim `{ admin: true }` dari lingkungan tepercaya menggunakan Firebase Admin SDK. Jangan pernah menaruh service-account key atau password admin di JavaScript publik.
7. Jalankan lewat server lokal seperti VS Code Live Server atau deploy ke GitHub Pages.

Contoh pemberian claim (jalankan hanya di server/komputer tepercaya):

```js
import admin from 'firebase-admin';
await admin.auth().setCustomUserClaims('UID_ADMIN', { admin: true });
```

Admin harus login ulang setelah claim diperbarui.

## Preferensi dan Tentang
Tema dan bahasa dasar disimpan di `localStorage` browser. Informasi Tentang KITACOBA disimpan di Firestore `siteSettings/public` dan hanya dapat diubah Admin (custom claim). Nama pembuat dan tanggal pembuatan sengaja tidak diisi otomatis.

## Catatan penting — status kesiapan
Paket sumber yang diterima adalah starter/MVP ringkas, bukan sistem ujian produksi lengkap. Perubahan ini menambahkan identitas, loading, preferensi, halaman Tentang/Pengaturan, dan memperketat izin tulis nilai. Namun beberapa fitur pada spesifikasi belum tersedia atau belum aman untuk ujian resmi:

- Skema soal saat ini menyimpan kunci jawaban di dokumen yang sama. Karena itu Rules tidak membuka koleksi `questions` kepada siswa. Diperlukan Cloud Function/backend tepercaya untuk menyajikan soal tanpa kunci dan memeriksa jawaban.
- Penilaian saat ini masih dihitung di browser. Rules baru menolak siswa menulis nilai langsung; alur pengumpulan dan penilaian server-side perlu dibuat sebelum ujian siswa digunakan.
- Token ujian masih berada pada dokumen ujian yang dapat dibaca akun login. Pindahkan token ke penyimpanan privat/backend dan validasi di server sebelum produksi.
- Monitoring peserta, pelanggaran/blokiran, pembukaan blokir, analitik, ekspor XLSX, pemulihan draft, pengacakan opsi, timer server, dan dukungan lengkap tiga jenis soal belum seluruhnya diimplementasikan pada starter yang diterima.
- Terjemahan English saat ini mencakup label antarmuka utama; belum semua pesan, form, notifikasi, dan konten dinamis diterjemahkan menyeluruh.

Jangan gunakan untuk ujian resmi sebelum backend penilaian, distribusi soal aman, validasi token, dan fitur operasional yang belum tersedia selesai dibangun serta diuji.

## Template Excel
Kolom template: `No`, `Kelas`, `Jenis Soal`, `Soal`, `A`, `B`, `C`, `D`, `E`, `Kunci Jawaban`. Pastikan nama kelas sama persis dengan data kelas.
