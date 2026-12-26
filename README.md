# RESTRO Online — Panduan hosting gratis

## Yang diperlukan
- Akun Supabase (database + login)
- Akun GitHub
- Akun Vercel (hosting)

## 1. Buat database Supabase
1. Buka https://supabase.com lalu buat project baru.
2. Catat Project URL dan anon/public key dari Project Settings > API.
3. Buka SQL Editor, tempel seluruh isi file `supabase.sql`, lalu klik Run.

## 2. Buat akun staf
1. Di Supabase buka Authentication > Users > Add user, buat akun email/password untuk admin, kasir, dan dapur.
2. Salin UUID setiap user.
3. Di SQL Editor jalankan perintah berikut untuk setiap user (ganti UUID dan nama):
   `insert into public.profiles(id,display_name,role) values ('UUID-USER','Admin Restro','admin');`
   Gunakan role `kasir` atau `dapur` untuk staf lainnya.
4. Jangan bagikan akun admin kepada staf biasa.

## 3. Hubungkan aplikasi
1. Buka `index.html` dengan editor teks.
2. Cari `ISI_SUPABASE_PROJECT_URL` dan ganti dengan Project URL.
3. Cari `ISI_SUPABASE_ANON_KEY` dan ganti dengan anon/public key.
4. Jangan pernah memasukkan `service_role` key ke file website.

## 4. Hosting gratis di Vercel
1. Buat akun https://github.com dan repository baru bernama `restro`.
2. Upload `index.html` ke repository (boleh juga upload `supabase.sql` dan README).
3. Buka https://vercel.com, login dengan GitHub, pilih Add New > Project.
4. Import repository `restro`, Framework Preset pilih Other, Build Command kosong, Output Directory `.`.
5. Klik Deploy. Vercel akan memberi alamat seperti `restro-nama-anda.vercel.app`.

## Catatan penting sebelum dipakai operasional
Ini adalah paket awal untuk uji coba, bukan sistem kasir produksi yang sudah diaudit. Uji akun dan hak akses sebelum dipakai untuk transaksi sungguhan. Kebijakan SQL di paket ini masih versi dasar: akses baca pesanan diberikan ke semua staf login, dan pembatasan akses perlu diperketat sesuai alur kerja restoran. Backup database secara berkala. Paket gratis memiliki batas penggunaan dan ketentuan yang dapat berubah.
