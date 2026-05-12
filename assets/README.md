# 📁 Direktori Aset - Seragaman

Ganti file placeholder di bawah ini dengan foto/logo asli Anda.

---

## 📂 Struktur Folder

```
seragaman/
├── index.html                        ← File utama halaman web
└── assets/
    ├── README.md                     ← File ini
    ├── logo/
    │   ├── logo.png                  → Logo utama (rekomendasi: 400×120px, PNG transparan)
    │   ├── logo-dark.png             → Logo versi putih/gelap (opsional)
    │   └── favicon.png               → Favicon browser (rekomendasi: 64×64px)
    │
    └── images/
        ├── hero/
        │   └── hero-bg.jpg           → Foto banner utama (rekomendasi: 1920×1080px)
        │
        ├── gallery/
        │   ├── 01.jpg                → Produk 1: Seragam Sekolah
        │   ├── 02.jpg                → Produk 2: Seragam Kantor
        │   ├── 03.jpg                → Produk 3: Jersey Olahraga
        │   ├── 04.jpg                → Produk 4: Kaos Custom
        │   ├── 05.jpg                → Produk 5: Seragam SMA
        │   └── 06.jpg                → Produk 6: Kemeja PDH
        │
        ├── team/
        │   └── team-1.jpg            → Foto workshop/owner (rekomendasi: 600×800px)
        │
        ├── clients/
        │   ├── client-1.png          → Logo klien/mitra 1
        │   ├── client-2.png          → Logo klien/mitra 2
        │   ├── client-3.png          → Logo klien/mitra 3
        │   ├── client-4.png          → Logo klien/mitra 4
        │   └── client-5.png          → Logo klien/mitra 5
        │
        └── testimonials/
            ├── cust-1.jpg            → Foto pelanggan 1 (rekomendasi: 200×200px)
            ├── cust-2.jpg            → Foto pelanggan 2
            └── cust-3.jpg            → Foto pelanggan 3
```

---

## ✏️ Cara Kustomisasi di index.html

Cari komentar `<!-- Ganti ... -->` di dalam `index.html` untuk menemukan bagian yang perlu diubah:[[]]

| Yang Diubah | Cara Ubah |
|---|---|
| **Logo** | Uncomment tag `<img>` di navbar, arahkan ke `assets/logo/logo.png` |
| **Foto hero** | Ubah `src` pada `<img>` di section `#hero` |
| **Foto galeri** | Ubah `src` pada `<img>` di section `#galeri` |
| **Foto workshop** | Ubah `src` pada `<img>` di section `#keunggulan` |
| **Nomor WhatsApp** | Cari `628123456789` → ganti dengan nomor Anda (format: 628xxxxxxxxxx) |
| **Alamat** | Cari teks `Jl. Konveksi No. 12` → ganti dengan alamat Anda |
| **Email** | Cari `order@seragaman.id` → ganti email Anda |
| **Jam operasional** | Cari `Sen–Sab: 08.00 – 17.00 WIB` → sesuaikan |
| **Statistik hero** | Cari `500+`, `15k+`, `14 Th` → sesuaikan angka Anda |
| **Nama klien** | Cari section `#klien` → ganti teks placeholder atau upload logo |

---

## 📌 Tips

- Kompres gambar sebelum upload: [tinypng.com](https://tinypng.com)
- Format gambar: **JPG** untuk foto, **PNG** untuk logo (dengan background transparan)
- Jika gambar tidak ditemukan, web akan menampilkan placeholder emoji otomatis
- Ukuran ideal galeri: **800×800px** (rasio 1:1) agar tampil rapi di grid
