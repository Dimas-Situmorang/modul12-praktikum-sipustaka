# SiPustaka Flutter — Modul 12 Praktikum

Aplikasi Flutter yang mengonsumsi REST API SiPustaka pada [repo Laravel Modul 11](https://github.com/Dimas-Situmorang/modul11-praktikum-sipustaka). Fitur mencakup sesi token, katalog dan detail buku, peminjaman, formulir, unggah sampul, dan state Cubit.

## Menjalankan

1. Jalankan backend Modul 11 pada port 8000.
2. Jalankan `flutter pub get` lalu `flutter run`.
3. Emulator Android memakai `http://10.0.2.2:8000/api`; ubah `lib/config/api_config.dart` untuk perangkat fisik.

Modul 12 menyimpan token sesi di SharedPreferences. Offline-first dan cache SQLite dilanjutkan pada Modul 13.
