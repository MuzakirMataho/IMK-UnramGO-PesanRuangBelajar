# IMK-UnramGO-PesanRuangBelajar
# UnramGo – Prototipe Layanan Pemesanan Ruang Belajar

Prototipe antarmuka (*interface*) sistem informasi **UnramGo**, aplikasi layanan kampus Universitas Mataram dengan fitur utama **pemesanan ruang belajar**. Proyek ini dibuat untuk **Tugas Kelompok Mata Kuliah Interaksi Manusia Komputer (IMK)**, Program Studi Teknik Informatika, Fakultas Teknik, Universitas Mataram.

> **Catatan:** Seluruh data (ruang, jadwal, mahasiswa, dan pesanan) adalah **data contoh** untuk keperluan demonstrasi. Prototipe ini bukan sistem resmi Universitas Mataram dan tidak terhubung ke SIA.

## Demo

🔗 **[Buka prototipe]((https://muzakirmataho.github.io/IMK-UnramGO-PesanRuangBelajar/#beranda))**

Prototipe dirancang untuk layar ponsel, tetapi juga dapat dibuka di komputer.

## Latar Belakang

Mahasiswa membutuhkan ruang untuk belajar kelompok, berdiskusi, dan berlatih presentasi. Pada Sistem Informasi Akademik (SIA) belum tersedia layanan pemesanan ruang belajar secara daring, sehingga informasi ketersediaan ruang sulit diketahui dan pemakaian ruang berpotensi bentrok. UnramGo dirancang untuk menjawab kebutuhan tersebut dengan tampilan yang mengikuti pola SIA Unram terbaru agar mudah dikenali mahasiswa.

## Fitur

| Menu | Fungsi |
|------|--------|
| **Beranda** | Profil, ringkasan sesi kosong hari ini, pesanan aktif, jam belajar, status pemesanan, dan daftar *Perlu tindakan* |
| **Pesan Ruang** | Memilih ruang, tanggal, sesi, jumlah orang, dan tujuan, lalu meninjau dan mengajukan pesanan |
| **Pesanan Saya** | Melihat bukti pemesanan (kode dan QR), *check-in*, menyelesaikan, membatalkan, dan memesan lagi |
| **Peta Kampus** | Melihat lokasi ruang dan fasilitas kampus |
| **Kartu Mahasiswa** | Kartu mahasiswa digital dengan kode QR |
| **Akun & Keamanan** | Pengaturan verifikasi dua langkah dan reset data demo |
| **Bantuan** | Cara memesan dan kendala yang sering terjadi |

## Prinsip Interaksi Manusia dan Komputer yang Diterapkan

- **Status sistem terlihat** – ringkasan di beranda dan status pesanan (Dipesan, Digunakan, Selesai, Dibatalkan).
- **Pencegahan kesalahan** – sesi yang penuh tidak dapat dipilih dan jumlah orang dibatasi sesuai kapasitas ruang.
- **Umpan balik** – tombol berubah menjadi "Memproses pesanan…", lalu muncul bukti pemesanan dan pemberitahuan singkat.
- **Pemulihan kesalahan dan kendali pengguna** – konfirmasi sebelum membatalkan, serta tombol "Pesan lagi".
- **Konsistensi** – pola tampilan mengikuti SIA Unram (menu, tab, kartu ringkasan, dan daftar *Perlu tindakan*).

## Cara Menjalankan

### Secara lokal
1. Unduh atau *clone* repositori ini.
2. Buka file `index.html` (atau `unramgo.html`) menggunakan peramban (*browser*).

Tidak perlu instalasi apa pun. Seluruh kode berada dalam satu file HTML.

```bash
git clone https://github.com/USERNAME/NAMA-REPO.git
cd NAMA-REPO
```

### Lewat GitHub Pages
1. Buka **Settings → Pages** pada repositori.
2. Pada **Source**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu beberapa menit. Prototipe dapat diakses di `https://USERNAME.github.io/NAMA-REPO/`.

> Jika file bernama `unramgo.html`, tambahkan nama file di akhir tautan. Agar tautan lebih singkat, ubah nama file menjadi `index.html`.

## Struktur Repositori

```
.
├── index.html      # Prototipe UnramGo (HTML, CSS, dan JavaScript dalam satu file)
├── README.md       # Dokumentasi proyek
└── docs/           # (opsional) screenshot dan laporan
```

## Teknologi

- HTML, CSS, dan JavaScript murni (*vanilla*), tanpa *framework* dan tanpa *library* eksternal.
- Penyimpanan pesanan memakai `localStorage` pada peramban masing-masing pengguna.

## Tampilan

<!-- Tambahkan screenshot ke folder docs/, lalu hapus tanda komentar pada baris di bawah -->
<!--
![Beranda](docs/beranda.png)
![Pesan Ruang](docs/pesan-ruang.png)
![Bukti Pemesanan](docs/bukti-pemesanan.png)
-->

## Tim Pengembang

| Nama | NIM |
|------|-----|
| Muzakir Mataho | F1D02510018 |
| ISI_NAMA_2 | ISI_NIM_2 |
| ISI_NAMA_3 | ISI_NIM_3 |
| ISI_NAMA_4 | ISI_NIM_4 |

**Kelas:** B  
**Mata kuliah:** Interaksi Manusia Komputer  
**Program Studi:** Teknik Informatika, Fakultas Teknik, Universitas Mataram

## Lisensi

Proyek ini dibuat untuk keperluan pembelajaran. Logo dan nama Universitas Mataram merupakan milik Universitas Mataram.
