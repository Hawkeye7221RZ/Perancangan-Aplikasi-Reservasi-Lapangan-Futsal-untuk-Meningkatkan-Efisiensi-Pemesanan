<h1 align="center">⚽ Sistem Reservasi Lapangan Futsal</h1>
<p align="center">
  Aplikasi desktop berbasis Java untuk manajemen dan pemesanan lapangan futsal secara efisien.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-OOP-orange?style=for-the-badge&logo=java" />
  <img src="https://img.shields.io/badge/Build-Maven-red?style=for-the-badge&logo=apachemaven" />
  <img src="https://img.shields.io/badge/Storage-Local-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-green?style=for-the-badge" />
</p>

---

## 📌 Deskripsi

Aplikasi ini merupakan Tugas Besar mata kuliah **Dasar Pemrograman Berorientasi Objek (DPBO)** yang dibangun menggunakan bahasa pemrograman **Java**. Sistem ini dirancang untuk mempermudah proses pemesanan lapangan futsal, baik dari sisi pelanggan maupun admin pengelola. Data disimpan secara lokal tanpa menggunakan database eksternal.

---

## ✨ Fitur Utama

- 👤 **Manajemen Pengguna** — Pengelolaan data Admin dan Pelanggan
- 📅 **Reservasi Lapangan** — Pemesanan lapangan berdasarkan jadwal yang tersedia
- 🏟️ **Manajemen Fasilitas** — Input dan pengelolaan data fasilitas lapangan
- 💳 **Metode Pembayaran** — Mendukung E-Wallet dan Transfer Bank
- 📋 **Riwayat Booking** — Melihat histori reservasi yang telah dilakukan
- ⭐ **Ulasan** — Pelanggan dapat memberikan ulasan reservasi
- 💾 **Penyimpanan Lokal** — Data tersimpan secara lokal tanpa database eksternal

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Keterangan |
|-----------|------------|
| Java | Bahasa pemrograman utama |
| Java Swing | Framework GUI desktop |
| Maven | Build tool & dependency management |
| DatabaseLokal | Penyimpanan data berbasis file lokal |

---

## 🗂️ Struktur Proyek

```
Tubes_DPBO/
├── pom.xml
├── README.md
└── src/
    └── main/
        └── java/
            └── com/bakekok/tubes_dpbo/
                ├── TubesDPBO.java          # Entry point aplikasi
                ├── database/
                │   └── DatabaseLokal.java  # Manajemen penyimpanan lokal
                ├── interfaces/
                │   ├── IMetodePembayaran.java
                │   └── IPenyimpananData.java
                └── model/
                    ├── lapangan/
                    │   ├── Fasilitas.java
                    │   ├── Jadwal.java
                    │   └── Lapangan.java
                    ├── pembayaran/
                    │   ├── EWallet.java
                    │   └── TransferBank.java
                    ├── pengguna/
                    │   ├── Admin.java
                    │   ├── Pelanggan.java
                    │   └── Pengguna.java
                    └── transaksi/
                        ├── Pembayaran.java
                        ├── Pemesanan.java
                        ├── RiwayatBooking.java
                        └── Ulasan.java
```

---

## 🚀 Cara Menjalankan

1. **Clone repository ini**
   ```bash
   git clone https://github.com/Hawkeye7221RZ/Perancangan-Aplikasi-Reservasi-Lapangan-Futsal-untuk-Meningkatkan-Efisiensi-Pemesanan.git
   ```

2. **Buka project di NetBeans IDE** atau IDE Java lainnya yang mendukung Maven

3. **Build project**
   ```bash
   mvn clean install
   ```

4. **Jalankan aplikasi**
   ```bash
   mvn exec:java
   ```
   Atau langsung run `TubesDPBO.java` dari IDE

---

## 👥 Tim Pengembang

| Nama | GitHub |
|------|--------|
| Muhammad Febryan Akbar | [@Hawkeye7221RZ](https://github.com/Hawkeye7221RZ) |
| Danish Raditya Rabbani | — |
| Lucky Darmawan | — |
| Lukman Hakim A | — |
| Fauzan Nur Hafizh Y | — |

---

## 📄 Lisensi

Project ini dibuat untuk keperluan akademik — Tugas Besar DPBO.
