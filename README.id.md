<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# FreshCart: aplikasi belanja sayur

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

FreshCart adalah toko sayur seperti brokoli, kubis, wortel, dan pakcoy. Pembeli menjelajah beranda, membuka produk, menambahkannya ke keranjang, dan melihat keranjang dalam tampilan ringkas atau lengkap.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan data contoh buatan (faker), bukan toko sungguhan.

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

Keranjang belanja sering dibuka dan diperiksa cepat. Proyek ini memberinya dua tampilan, ringkasan singkat dan halaman detail lengkap, serta memakai faker agar daftar tampak nyata tanpa back end.

## Fitur

**Belanja**
- Beranda dengan sayuran dan carousel.
- Detail produk dengan Tambah ke Keranjang.
- Tampilan keranjang ringkas dan detail keranjang lengkap.

**Sentuhan**
- Indikator memuat dari flutter_spinkit.
- Ikon SVG dan Google Fonts.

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
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | Google Fonts, carousel_slider, flutter_svg |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/freshcart.git
cd freshcart
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
