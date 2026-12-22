<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Putarin: mini game mesin slot

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Putarin adalah game mesin slot. Pemain memakai koin untuk memutar gulungan, simbol yang cocok memberi hadiah, dan efek suara diputar lewat just_audio.

**Bentuk produk:** game Flutter kecil dengan koin mainan saja. Tidak ada uang sungguhan.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Mesin slot adalah latihan ringkas untuk animasi, hasil acak, dan state permainan. Proyek ini memisahkan logika game ke service, serta gulungan dan penghitung koin ke widget.

## Fitur

**Permainan**
- Gulungan berputar dengan simbol acak.
- Saldo koin yang berubah setiap putaran.
- Efek suara dengan just_audio.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=2.19.6 <3.0.0`) |
| Media | just_audio |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Game kecil untuk latihan. Koin bukan uang dan tidak ada yang disimpan antar sesi.

## Memulai

### Prasyarat

- Flutter 3.7 (Dart SDK `>=2.19.6 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/putarin.git
cd putarin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
