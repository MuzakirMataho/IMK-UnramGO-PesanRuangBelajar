<div align="center">

# 🏫 UnramGo

### Pesan ruang belajar kampus, cepat dan jelas.

Prototipe layanan pemesanan ruang belajar untuk mahasiswa **Universitas Mataram**

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Mobile First](https://img.shields.io/badge/Mobile-First-2F5BE0?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototipe-B58F2E?style=for-the-badge)

<br>

### [🚀 Buka Demo](https://muzakirmataho.github.io/IMK-UnramGO-PesanRuangBelajar/#beranda)

</div>

---

> [!NOTE]
> Seluruh data (ruang, jadwal, mahasiswa, dan pesanan) adalah **data contoh** untuk demonstrasi. Prototipe ini bukan sistem resmi Universitas Mataram dan tidak terhubung ke SIA.

## ✨ Sekilas

Mahasiswa sering membutuhkan ruang untuk belajar kelompok, berdiskusi, dan berlatih presentasi, tetapi layanan pemesanan ruang belajar secara daring belum tersedia pada SIA. **UnramGo** hadir sebagai prototipe untuk menjawab kebutuhan itu, dengan tampilan yang mengikuti pola SIA Unram terbaru agar terasa familier.

| | |
|---|---|
| 🎯 **Tujuan** | Mahasiswa tahu sesi ruang yang kosong, memesan dalam beberapa langkah, dan mendapat bukti pemesanan |
| 📱 **Perangkat** | Dirancang untuk ponsel, tetap nyaman di komputer |
| 🧩 **Teknologi** | HTML, CSS, dan JavaScript murni dalam satu file, tanpa instalasi |
| 🎓 **Konteks** | Tugas Mata Kuliah Interaksi Manusia Komputer (IMK) |

## 🧭 Fitur

| Menu | Yang bisa dilakukan |
|------|---------------------|
| 🏠 **Beranda** | Melihat profil, sesi kosong hari ini, pesanan aktif, jam belajar, dan daftar *Perlu tindakan* |
| 📅 **Pesan Ruang** | Memilih ruang, tanggal, sesi, jumlah orang, dan tujuan, lalu meninjau dan mengajukan pesanan |
| 🎟️ **Pesanan Saya** | Melihat bukti (kode dan QR), *check-in*, menyelesaikan, membatalkan, dan memesan lagi |
| 🗺️ **Peta Kampus** | Melihat lokasi ruang dan fasilitas kampus |
| 🪪 **Kartu Mahasiswa** | Kartu digital dengan kode QR |
| 🔐 **Akun & Keamanan** | Mengatur verifikasi dua langkah dan mereset data demo |
| 💬 **Bantuan** | Cara memesan dan kendala yang sering terjadi |

## 🔄 Alur Pemesanan

```mermaid
flowchart TD
  A([Mulai]) --> B["Buka menu Pesan Ruang"]
  B --> C["Pilih ruang"]
  C --> D["Pilih tanggal"]
  D --> E["Pilih sesi"]
  E --> F{"Sesi tersedia?"}
  F -- Tidak --> E
  F -- Ya --> G["Isi jumlah orang dan tujuan"]
  G --> H{"Syarat lengkap dan kapasitas sesuai?"}
  H -- Tidak --> G
  H -- Ya --> I["Tinjau pesanan"]
  I --> J["Ajukan pesanan"]
  J --> K["Bukti pemesanan: kode dan QR"]
  K --> L["Check-in dengan QR"]
  L --> M([Selesai])
```

## 🗂️ Site Map

```mermaid
graph LR
  U["UnramGo"] --> B["Beranda"]
  U --> P["Pesan Ruang"]
  U --> S["Pesanan Saya"]
  U --> M["Peta Kampus"]
  U --> K["Kartu Mahasiswa"]
  U --> A["Akun dan Keamanan"]
  U --> H["Bantuan"]
```

## 🧠 Prinsip IMK yang Diterapkan

| Prinsip | Penerapan pada UnramGo |
|---------|------------------------|
| 👁️ **Status sistem terlihat** | Ringkasan di beranda dan status pesanan: Dipesan, Digunakan, Selesai, Dibatalkan |
| 🛡️ **Pencegahan kesalahan** | Sesi penuh tidak bisa dipilih dan jumlah orang dibatasi sesuai kapasitas ruang |
| 🔔 **Umpan balik** | Tombol berubah menjadi "Memproses pesanan…", lalu muncul bukti dan pemberitahuan singkat |
| ↩️ **Pemulihan dan kendali pengguna** | Konfirmasi sebelum membatalkan, serta tombol "Pesan lagi" |
| 🎨 **Konsistensi** | Pola tampilan mengikuti SIA Unram: menu, tab, kartu ringkasan, dan *Perlu tindakan* |

## 📏 Aturan Pemakaian

- Satu sesi berdurasi **2 jam**.
- Maksimal **2 pesanan aktif** sekaligus.
- Ruang **tutup pada hari Minggu**.
- Batalkan sebelum jam mulai agar sesi bisa dipakai teman lain.
- Lakukan *check-in* dengan QR saat tiba di ruangan.

## 🚀 Cara Menjalankan

<details>
<summary><b>💻 Secara lokal</b></summary>

<br>

```bash
git clone https://github.com/USERNAME/NAMA-REPO.git
cd NAMA-REPO
```

Lalu buka file `index.html` dengan peramban (*browser*). Tidak perlu instalasi apa pun.

</details>

<details>
<summary><b>🌐 Lewat GitHub Pages</b></summary>

<br>

1. Buka **Settings → Pages** pada repositori.
2. Pada **Source**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu beberapa menit. Prototipe dapat diakses di `https://USERNAME.github.io/NAMA-REPO/`.

> Jika file bernama `unramgo.html`, tambahkan nama file di akhir tautan. Agar lebih singkat, ubah nama file menjadi `index.html`.

</details>

<details>
<summary><b>📁 Struktur repositori</b></summary>

<br>

```
.
├── index.html     # Prototipe UnramGo (HTML, CSS, dan JavaScript dalam satu file)
├── README.md      # Dokumentasi proyek
└── docs/          # (opsional) screenshot dan laporan
```

Pesanan disimpan memakai `localStorage` pada peramban masing-masing pengguna.

</details>

## 🖼️ Tampilan

<!-- Tambahkan screenshot ke folder docs/, lalu hapus tanda komentar di bawah -->
<!--
<p align="center">
  <img src="docs/beranda.png" width="240" alt="Beranda">
  <img src="docs/pesan-ruang.png" width="240" alt="Pesan Ruang">
  <img src="docs/bukti-pemesanan.png" width="240" alt="Bukti Pemesanan">
</p>
-->

## 🛣️ Rencana Pengembangan

- [x] Pemesanan ruang belajar dengan validasi kapasitas dan ketersediaan sesi
- [x] Bukti pemesanan, *check-in*, dan pembatalan
- [x] Peta kampus dan kartu mahasiswa digital
- [ ] Halaman pengelola ruang (kelola data ruang dan jam buka)
- [ ] Notifikasi pengingat sebelum sesi dimulai
- [ ] Penyimpanan data di server dan integrasi dengan sistem kampus

## 👨‍💻 Penyusun

<div align="center">

**Muzakir Mataho**

Teknik Informatika · Fakultas Teknik · Universitas Mataram

[![GitHub](https://img.shields.io/badge/GitHub-@USERNAME-181717?style=for-the-badge&logo=github)](https://github.com/USERNAME)

</div>

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran. Logo dan nama Universitas Mataram merupakan milik Universitas Mataram.

---

<div align="center">

Dibuat dengan ☕ untuk mahasiswa Universitas Mataram

</div>
