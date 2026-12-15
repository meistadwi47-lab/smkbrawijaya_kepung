# Website Profil SMK Brawijaya

Website profil sekolah statis, dibuat menggunakan **HTML, CSS, dan JavaScript murni** dalam satu file `index.html`. Tidak memerlukan Node.js, framework, database, atau proses build.

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka `index.html` di browser.

## Deploy ke GitHub
1. Buat repository baru di GitHub.
2. Upload `index.html`, `vercel.json`, dan `README.md` ke root repository.
3. Commit perubahan.

## Deploy ke Vercel
1. Login ke https://vercel.com.
2. Pilih **Add New → Project**.
3. Import repository GitHub yang sudah dibuat.
4. Untuk project ini, pilih **Other** atau biarkan pengaturan static default.
5. Tidak perlu Build Command dan Output Directory khusus.
6. Klik **Deploy**.

File `vercel.json` sudah disertakan untuk mengarahkan URL root ke `index.html`.

## Bagian yang perlu disesuaikan
Konten di website sengaja dibuat sebagai dummy. Sebelum dipublikasikan, ubah:
- Alamat, nomor telepon, email, dan jam layanan.
- Jumlah siswa, guru, dan program keahlian.
- Nama program keahlian agar sesuai data resmi sekolah.
- Foto ilustrasi Unsplash dengan foto asli sekolah.
- Logo/identitas visual sekolah.

## Catatan formulir kontak
Formulir saat ini hanya melakukan validasi di browser dan menampilkan pesan demo. Formulir belum mengirim email atau menyimpan data. Untuk menerima pesan sungguhan, sambungkan ke backend atau layanan formulir.

Website menggunakan Google Fonts dan foto Unsplash melalui internet; koneksi internet diperlukan untuk memuat font dan foto tersebut.
