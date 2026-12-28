# Kalkulator HR

Kumpulan tools hitung & administrasi HR gratis untuk HR, admin, payroll, dan karyawan Indonesia. Semua perhitungan berjalan di browser tanpa server.

## Tools

| Tool | Folder | Status |
|---|---|---|
| Kalkulator Lembur (PP 35/2021) | [`kalkulator-lembur/`](kalkulator-lembur/) | ✅ Live |
| Kalkulator BPJS (tarif & batas upah 2026) | [`kalkulator-bpjs/`](kalkulator-bpjs/) | ✅ Live |
| Kalkulator PPh 21 (TER PP 58/2023) | [`kalkulator-pph21/`](kalkulator-pph21/) | ✅ Live |
| Masa Kerja & Pesangon (PP 35/2021) | [`kalkulator-pesangon/`](kalkulator-pesangon/) | ✅ Live |
| Kalkulator THR Keagamaan (Permenaker 6/2016) | [`kalkulator-thr/`](kalkulator-thr/) | 🆕 Baru |
| Kalkulator Bonus Karyawan | [`kalkulator-bonus/`](kalkulator-bonus/) | 🆕 Baru |
| Pembuat Slip Gaji (Payslip Generator PDF) | [`payslip-generator/`](payslip-generator/) | 🆕 Baru |
| Generator Jadwal Shift Kerja (.xlsx) | [`shift-generator/`](shift-generator/) | 🆕 Baru |
| Penggabung File Excel | [`penggabung-excel/`](penggabung-excel/) | ✅ Live |
| Penghapus Data Duplikat | [`penghapus-duplikat/`](penghapus-duplikat/) | ✅ Live |
| File Latihan Excel (Shorts) | [`file-latihan/`](file-latihan/) | 🆕 Baru |

## Struktur

```
/
├── index.html                  # Portal utama, filter & pencarian semua tools
├── sitemap.xml                 # Daftar halaman untuk Google
├── kalkulator-lembur/          # Kalkulator lembur
├── kalkulator-bpjs/            # Kalkulator BPJS
├── kalkulator-pph21/           # Kalkulator PPh 21
├── kalkulator-pesangon/        # Kalkulator masa kerja & pesangon
├── kalkulator-thr/             # Kalkulator THR penuh & prorata
├── kalkulator-bonus/           # Kalkulator bonus (% gaji, KPI, profit, prorata)
├── payslip-generator/          # Pembuat slip gaji siap PDF
├── shift-generator/            # Generator jadwal shift & ekspor Excel
├── penggabung-excel/           # Gabung banyak file Excel/CSV
├── penghapus-duplikat/         # Hapus baris duplikat
├── file-latihan/               # Katalog file latihan Excel Shorts + rumus
├── latihan/                    # File contoh .xlsx siap unduh
├── assets/theme.css            # Tema bersama (mode terang ala SaaS + mode gelap opsional)
└── assets/vendor/xlsx-js-style/
    └── xlsx.bundle.js          # Library baca/tulis Excel (Apache 2.0)
```

Setiap tool berada di foldernya sendiri dengan file `index.html`, sehingga URL-nya rapi (misalnya `/kalkulator-thr/`).

## Yang perlu diganti sebelum online

Cari kata `GANTI` di setiap file:

1. Alamat `fahrurrozim67-beep.github.io/kalkulator-hr` (canonical, og:url, `sitemap.xml`) → domain sendiri, jika nanti pindah domain.
2. Link "traktir kopi" → link Saweria/Trakteer.
3. Slot `SLOT IKLAN` / `TEMPAT KODE GOOGLE ADSENSE` → kode AdSense setelah disetujui.

## Hosting gratis

- **Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → pilih repo ini. Build command dikosongkan, output directory `/`.
- **GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → `main` / `root`.

## Dasar hukum

- Kalkulator lembur & pesangon mengacu pada PP No. 35 Tahun 2021.
- Kalkulator PPh 21 mengacu pada tarif TER PP No. 58 Tahun 2023.
- Kalkulator THR mengacu pada Permenaker No. 6 Tahun 2016.
- UU Pelindungan Ketenagakerjaan disahkan DPR pada 6 Oktober 2026 dengan masa transisi satu tahun. Rumus perlu ditinjau ulang jika terbit aturan pelaksana baru.
