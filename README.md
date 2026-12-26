# galeri_foto

Galeri Foto Kelompok 7

Aplikasi Galeri Foto berbasis Flutter dengan penyimpanan online (Supabase) dan lokal (SQLite) untuk tugas proyek P13–P15 mata kuliah Pemrograman Berorientasi Objek.

Anggota Kelompok
Peran	Nama	NIM	Tugas Utama
Mahasiswa A	Moza Anindia Saefudin	[25090048]	Repo & Integrasi
Mahasiswa B	Muhamad Tubagus Mufti	[23090158]	Data & Halaman Galeri
Mahasiswa C	M Farhan Asidqi	[25090067]	Form & Dokumentasi
Setup Supabase
Buat proyek baru di Supabase.
Buka menu SQL Editor, salin dan jalankan isi file supabase/setup.sql.
Pastikan:
Tabel photos sudah dibuat dan Realtime dalam keadaan aktif.
Bucket storage photos sudah dibuat dan berstatus Public.
Cara Menjalankan Aplikasi
Clone repository ini:
bash
git clone https://github.com/mozaanindya-bit/galeri-photo-kelompok7.git
cd galeri-photo-kelompok7
Install dependensi:
bash
flutter pub get
Duplikat file env.example.json menjadi env.json, lalu isi SUPABASE_URL dan SUPABASE_ANON_KEY dari dashboard Supabase kalian.

Catatan: Jangan pernah memasukkan service_role key atau meng-commit file env.json ke GitHub (sudah dimasukkan ke .gitignore).

Jalankan aplikasi dengan konfigurasi env.json:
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
