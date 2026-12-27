# galeri_foto

# Aplikasi Galeri Foto — Kelompok 7

Proyek kelompok mata kuliah Pemrograman Berorientasi Objek (Pertemuan 13–15) berupa aplikasi Galeri Foto berbasis Flutter yang terintegrasi dengan penyimpanan cloud Supabase serta basis data lokal SQLite.

## Tim Pengembang & Pembagian Tugas

| Peran | Nama Lengkap | NIM | GitHub | Fokus Pekerjaan |
| :--- | :--- | :--- | :--- | :--- |
| Mahasiswa A | Moza Anindya Saefudin | 25090048 | mozaanindya-bit | Pengelolaan repositori & integrasi tim, model Photo, konfigurasi app_info.dart, halaman detail foto, serta kontrak PhotoService |
| Mahasiswa B | Muhamad Tubagus Mufti | 23090158 | bagusirawan | Konfigurasi backend Supabase (setup.sql & env.example.json), halaman beranda galeri, serta layanan lokal SqlitePhotoService |
| Mahasiswa C | M. Farhan Assidiqi | 25090067 | farhanassidiqi05-max | Penyusunan README.md, integrasi photo_service.dart, halaman formulir tambah/ubah foto, serta penyimpanan berkas lokal & mode aplikasi |

## Susunan Direktori Proyek

- lib/models/ — menyimpan kelas model data aplikasi (photo.dart)
- lib/services/ — berisi antarmuka dan layanan pengelola data (photo_service.dart)
- lib/pages/ — kumpulan halaman antarmuka pengguna (beranda galeri, detail foto, dan formulir)
- lib/app_info.dart — menyimpan informasi dasar dan identitas aplikasi
- supabase/setup.sql — skrip SQL untuk inisialisasi tabel photos, aturan RLS, fitur Realtime, serta bucket penyimpanan photos
- env.example.json — contoh templat kredensial Supabase tanpa mencantumkan kunci asli

## Panduan Konfigurasi Supabase

1. Masuk ke https://supabase.com/ dan buat satu proyek baru.
2. Buka menu *SQL Editor, salin seluruh kode dari berkas supabase/setup.sql, lalu tekan **Run*.
3. Verifikasi bahwa tabel public.photos, kebijakan Row Level Security (RLS), layanan Realtime, dan storage bucket photos berstatus publik sudah aktif.
4. Masuk ke *Project Settings → API* untuk mengambil *Project URL* serta *anon / publishable key* (jangan pernah membagikan atau mengunggah service_role key ke GitHub).

## Langkah Menjalankan Proyek Menggunakan env.json

1. Unduh seluruh dependensi Flutter dengan menjalankan perintah ini di terminal:

   bash
   flutter pub get


2. Duplikasi berkas env.example.json di folder utama proyek dan ubah namanya menjadi env.json (berkas env.json telah didaftarkan pada .gitignore agar kredensial tetap tersimpan aman secara lokal).
3. Isi nilai SUPABASE_URL dan SUPABASE_ANON_KEY di dalam env.json sesuai Project URL dan anon / publishable key dari proyek Supabase kelompok.
4. Jalankan aplikasi dengan menyertakan berkas konfigurasi tersebut melalui perintah berikut:

   bash
   flutter run --dart-define-from-file=env.json



## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
