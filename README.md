# Praktikum Modul 13 – Flutter Pendahuluan

Tugas Mata Kuliah Pengembangan Aplikasi Mobile

- **Nama:** Qoisy Ahmad Furqon
- **NIM:** 1247050062
- **Prodi/Kelas:** Teknik Informatika/C

## Isi Praktikum

| No | Praktikum | File | Cara menjalankan |
|----|-----------|------|------------------|
| 1 | Stateless Widget | [lib/stateless_widget.dart](lib/stateless_widget.dart) | `flutter run -t lib/stateless_widget.dart` |
| 2 | Stateful Widget | [lib/stateful_widget.dart](lib/stateful_widget.dart) | `flutter run -t lib/stateful_widget.dart` |
| 3 | Latihan 1: Tampilan Detail Tempat Wisata | [lib/main.dart](lib/main.dart) | `flutter run` |

## Dokumentasi

### 1. Stateless Widget
Widget `Heading` bersifat statis (immutable) dan hanya menampilkan teks "Hello world!".

![Stateless Widget](docs/1_stateless_widget.png)

### 2. Stateful Widget
Widget `BiggerText` menyimpan state `_textSize`. Saat tombol **Perbesar** ditekan, `setState()` mengubah ukuran teks dari 16 menjadi 32.

Sebelum tombol ditekan:

![Stateful Widget - sebelum](docs/2a_stateful_widget_sebelum.png)

Sesudah tombol ditekan:

![Stateful Widget - sesudah](docs/2b_stateful_widget_sesudah.png)

### 3. Latihan 1: Membuat Tampilan Detail Tempat Wisata
Halaman `DetailScreen` untuk Farm House Lembang, disusun dengan `Column`, `Row`, `Container`, `Icon`, dan `Text`.

![Latihan 1 - Detail Wisata](docs/3_latihan1_detail_wisata.png)
