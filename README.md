# Flutter Profile App

Aplikasi ini dibuat sebagai pemenuhan tugas Flutter untuk membuat halaman profil sederhana dengan desain yang elegan dan mengikuti best practices.

## 📱 Fitur & Tampilan

Aplikasi ini menampilkan halaman profil pengguna yang terdiri dari:
- **AppBar**: Header navigasi sederhana.
- **Avatar**: Icon profil dengan animasi dan shadow yang elegan.
- **Informasi User**: Nama dan profesi pengguna.
- **Form**: Input field untuk email.
- **Action**: Tombol simpan.

<img src="assets/image.png" alt="Tampilan Aplikasi" width="300" />

## 🛠️ Best Practices yang Diterapkan

Sesuai dengan panduan "Kesalahan Umum", aplikasi ini telah menerapkan:

1.  **Menggunakan Scaffold**: Struktur dasar aplikasi menggunakan widget `Scaffold` untuk layout material standar (AppBar, Body, dll).
2.  **Menghindari Overflow**: Menggunakan `SingleChildScrollView` pada body untuk memastikan konten bisa di-scroll pada layar kecil dan tidak terjadi overflow saat keyboard muncul.
3.  **Penggunaan SizedBox**: Menggunakan `SizedBox` untuk memberikan jarak antar elemen, bukan membungkus setiap elemen dengan `Container` + padding/margin, sehingga tree widget lebih bersih.
4.  **Efisiensi Widget**: Tidak ada penggunaan `Container` yang tidak perlu. `Container` hanya digunakan saat membutuhkan dekorasi spesifik (seperti bayangan pada avatar).

## 🚀 Cara Menjalankan

Pastiin Flutter SDK sudah terinstall.

1.  Clone atau buka folder project ini.
2.  Jalankan perintah berikut di terminal untuk mengambil dependencies:
    ```bash
    flutter pub get
    ```
3.  Jalankan aplikasi:
    ```bash
    flutter run
    ```

## 📂 Struktur Project

- `lib/main.dart`: Entry point aplikasi dan konfigurasi tema.
- `lib/screens/profile_screen.dart`: Halaman profil utama.
