# Komputasi Paralel: Analisis Performa Filter Konvolusi dan Upscaling Citra
**Perbandingan kinerja CPU multi-thread vs GPU CUDA** untuk filter konvolusi 3x3 (Sobel, Gaussian blur, sharpening) dan peningkatan resolusi citra (Nearest Neighbor, Bilinear, Bicubic) pada resolusi 1080p, 4K, dan 8K.

Tugas UTS mata kuliah **Komputasi Paralel**, Program Studi Rekayasa Sistem Komputer, FMIPA Universitas Tanjungpura.

**Demo online:** [Dashboard Streamlit](https://komputasi-paralel-uts-windranatan.streamlit.app/). Demo berjalan di CPU cloud tanpa CUDA. Angka benchmark laptop ada di [REKAP_BENCHMARK.md](REKAP_BENCHMARK.md).

## Tim
| Nama | NIM |
|---|---|
| Alfonso Andrano | H1051241031 |
| Windra Maxwall Dari Natalius | H1051241073 |
| Rizal Saputra | H1051241095 |
| Muhammad Rifqi Maulana | H1051241101 |

## Ringkasan Proyek
- **Objek uji:** konvolusi (Sobel, Gaussian, Sharpen) dan upscaling (Nearest, Bilinear, Bicubic)
- **Resolusi:** 1080p, 4K, 8K (citra DIV2K valid HR, 100 citra)
- **Platform:** CPU Intel Core 5 210H (4 P-core ber-SMT, dikunci topeng 0xFF) vs GPU NVIDIA RTX 3050 Laptop
- **Metode:** benchmark terkontrol, median 100 citra, speedup dihitung per citra lalu diambil median
- **Hasil utama:**
  - Gaussian 8K: CPU 8 thread sekitar 3,44x lebih cepat dari 1 thread; GPU total 7,03x
  - Sobel 8K: kernel GPU 4,44x lebih cepat dari CPU 1 thread, tapi total hanya 1,25x karena didominasi transfer
  - Upscaling 8K: GPU bilinear mencapai 10,89x dari CPU 1 thread (1080p ke 8K)
  - Selisih maksimum CPU vs GPU: 0 untuk konvolusi, sampai 4,7e-10 untuk upscaling

## Struktur
- `benchmark_v2.py`: benchmark utama (CPU 1/2/4/8 thread dan GPU)
- `benchmark_8k.py`: benchmark citra 8K
- `kernels_paralel.py`: kernel konvolusi dan interpolasi
- `app_komputasi_paralel.py`: dashboard Streamlit
- `prepare_dataset_uji.py`: menyiapkan citra uji dari DIV2K (Lanczos)
- `generate_laporan_docx.py`: generator laporan .docx
- `run_app.bat`, `bench.bat`: menjalankan dashboard / benchmark
- `hasil_*.csv`: data pengukuran mentah
- `REKAP_BENCHMARK.md`: rekap angka benchmark
- `Laporan_UTS_Komputasi_Paralel.docx`
- `Proposal_Tugas_Akhir_ReSiskom_Untan.docx`

## Menjalankan
### Prasyarat
- Python dan dependensi dashboard ada di `requirements.txt`.
- GPU NVIDIA dan CUDA Toolkit hanya diperlukan untuk jalur CUDA. Demo CPU tetap jalan tanpa GPU.
- Dataset DIV2K valid HR hanya diperlukan untuk mode batch. Unduh dari [sumber resmi](https://data.vision.ee.ethz.ch/cvl/DIV2K/) lalu ekstrak ke `DIV2K_valid_HR/`.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Generator dokumen butuh dependensi tambahan: `python -m pip install python-docx`.

### Siapkan citra uji
```bash
python prepare_dataset_uji.py
```

### Benchmark
```bash
python benchmark_v2.py
# atau lewat batch dengan afinitas 4 P-core dan prioritas tinggi:
bench.bat
```

### Dashboard Streamlit
```bash
python -m streamlit run app_komputasi_paralel.py
# Windows: run_app.bat memakai .venv kalau tersedia.
```

### Streamlit Community Cloud
Pakai repository `WindraNatan/komputasi-paralel-uts`, branch `main`, dan entrypoint `app_komputasi_paralel.py`. Dependensi diambil dari `requirements.txt`.

Community Cloud tidak menyediakan GPU CUDA. Dashboard menguji CPU host pada konfigurasi 1/2/4/8 thread yang didukung pool Numba, tanpa diam-diam mengganti 8 thread menjadi 2. Preset Peppers dan unggah citra tidak memerlukan dataset DIV2K. Mode batch butuh dataset lokal yang tidak ikut dibundel.

Hasil uji interaktif di cloud bukan hasil laptop pada laporan. Angka final CPU Intel/NVIDIA di bagian Ringkasan Proyek berasal dari `REKAP_BENCHMARK.md`.

**Kalau muncul "Zzzz":** Community Cloud menidurkan aplikasi setelah 12 jam tanpa kunjungan. Klik **"Yes, get this app back up!"** lalu tunggu aplikasi aktif lagi. Ini bukan pesan error dan waktu aktivasinya bisa berbeda-beda. Lihat [panduan hibernasi Streamlit](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app#app-hibernation).

## Peringatan
- Dataset DIV2K (449 MB) dan citra uji turunan tidak disertakan karena ukuran. Unduh atau siapkan ulang.
- CUDA Toolkit tidak dibundel karena lisensi dan ukuran.
