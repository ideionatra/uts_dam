# UTS Data Aqcuisition & Management (REVISI)

## Profil Mahasiswa
| **Name**   | **Value**                            |
| ------- | --------------------------------- |
| Nama    | I Made Dio Kartiana Putra         |
| NIM     | 2501010142                        |
| Kelas   | F                                 |
| Jurusan | Informatika Manajemen Data Analis |


## 1. Deskripsi Project

Project ini mengintegrasikan data destinasi wisata Bali dengan data ketinggian lokasi dan karakteristik administratif wilayah. Akuisisi data menggunakan tiga metode, yaitu download manual dataset terbuka, REST API, dan web scraping.

Tujuan project ini adalah menghasilkan dataset terintegrasi yang dapat digunakan untuk menganalisis distribusi destinasi wisata berdasarkan lokasi geografis, elevasi, dan karakteristik kabupaten/kota di Bali.

## 2. Sumber Data

| Sumber | Data | Metode |
|---|---|---|
| [Kaggle](https://www.kaggle.com/datasets/bertnardomariouskono/bali-tourist-destinations) | Bali Tourist Destinations | Download manual CSV |
| [Open-Meteo Elevation API](https://open-meteo.com/en/docs/elevation-api) | Ketinggian lokasi destinasi dalam meter | REST API |
| [Wikipedia](https://en.wikipedia.org/wiki/List_of_regencies_and_cities_in_Bali) | Kabupaten/kota, luas wilayah, penduduk, dan jumlah kecamatan | Web scraping |

Dataset Kaggle tetap digunakan sebagai dataset utama. Data elevasi dan data wilayah berfungsi sebagai sumber tambahan untuk penggabungan. Data penduduk Wikipedia merujuk pada periode Juni 2022, sesuai tabel yang direncanakan sebagai sumber scraping.

## 3. Teknologi yang Digunakan

- Python
- Jupyter Notebook
- Pandas
- Requests
- BeautifulSoup4
- Lxml
- Matplotlib
- Hashlib dan urllib.robotparser

## 4. Struktur Project

Struktur berikut menunjukkan target susunan project setelah seluruh tahapan revisi dijalankan.

```text
uts_dam/
├── data/
│   ├── raw/
│   │   ├── bali_tourist_destination.csv
│   │   ├── elevation_001.json
│   │   ├── ...
│   │   ├── wikipedia_bali.html
│   │   └── wikipedia_robots.txt
│   ├── interim/
│   │   ├── destinasi_clean.csv
│   │   ├── elevation.csv
│   │   └── wilayah_bali.csv
│   └── processed/
│       ├── destinasi_wisata_bali_final.csv
│       └── ringkasan_wilayah.csv
├── docs/
│   ├── provenance.csv
│   ├── data_ethics_checklist.md
│   ├── bukti_lisensi_kaggle.png
│   ├── bukti_pii.json
│   ├── bukti_robots.json
│   ├── request_log.csv
│   ├── validasi_merge.csv
│   ├── validasi_integritas.csv
│   └── metadata.json
├── uts_dam_revisi.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 5. Tahapan Pengerjaan

### Soal 1: Pembacaan dan Identifikasi Dataset

Dataset CSV dibaca menggunakan Pandas dengan parameter pembacaan yang disesuaikan dengan format berkas. Identifikasi meliputi jumlah baris dan kolom, tipe data, satuan, missing value, cakupan wilayah dan waktu, serta ukuran berkas.

Estimasi kebutuhan storage selama satu tahun dihitung menggunakan rumus:

```text
Storage tahunan = ukuran berkas × 12 × 1.30
```

Perhitungan mengasumsikan satu pembaruan dataset setiap bulan dengan ukuran yang sama dan cadangan penyimpanan sebesar 30%.

### Soal 2: Data Ethics

Pemeriksaan etika data meliputi lisensi, ketentuan portal, PII, quasi-identifier, minimalisasi data, tujuan penggunaan, potensi bias, kepatuhan akses, dan retensi data. Hasil pemeriksaan didokumentasikan dalam Data Ethics Checklist sembilan butir beserta bukti pendukung.

### Soal 3: Akuisisi REST API

Open-Meteo Elevation API digunakan untuk mendapatkan ketinggian lokasi berdasarkan latitude dan longitude destinasi wisata. Request dilakukan secara bertahap dengan timeout, jeda antar-request, penanganan status HTTP, dan retry. Respons JSON asli disimpan dalam folder `data/raw/`, kemudian dinormalisasi menjadi tabel dengan target minimal 30 baris.

Endpoint:

```text
https://api.open-meteo.com/v1/elevation
```

### Soal 4: Web Scraping

Scraping dilakukan pada halaman Wikipedia yang memuat tabel kabupaten dan kota di Bali. Sebelum mengakses halaman target, notebook memeriksa [robots.txt](https://en.wikipedia.org/robots.txt) menggunakan `can_fetch()`. Scraping hanya dilanjutkan jika hasil pemeriksaan mengizinkan akses.

HTML asli, robots.txt, dan bukti pemeriksaan disimpan untuk keperluan verifikasi.

### Soal 5: Penggabungan Data

Penggabungan dilakukan dalam dua tahap menggunakan `pandas.merge()`.

| Tahap | Sumber | Kunci penggabungan | Metode | Validasi |
|---|---|---|---|---|
| 1 | Kaggle dan Elevation API | `latitude`, `longitude` | Left join | `many_to_one` |
| 2 | Hasil tahap 1 dan Wikipedia | `wilayah_key` | Left join | `many_to_one` |

Left join mempertahankan destinasi pada dataset utama. Parameter `validate="many_to_one"` memastikan kunci pada tabel sebelah kanan unik. Pemeriksaan juga mencakup jumlah baris sebelum dan sesudah merge, keunikan `id_tempat`, duplikasi baris, data yang tidak cocok, dan missing value.

## 6. Data Provenance

Setiap berkas mentah dicatat dalam `docs/provenance.csv` dengan informasi berikut:

- Nama sumber dan URL.
- Tanggal akses atau download.
- Lisensi dan metode akuisisi.
- Nama serta ukuran berkas.
- Hash MD5 untuk pemeriksaan integritas berkas.

Data mentah tidak diubah selama pengolahan. Pembersihan dan normalisasi dilakukan pada salinan data.

## 7. Etika Akuisisi Data

Setiap request menggunakan User-Agent dengan identitas bot akademik dan email kampus mahasiswa sendiri, timeout, serta jeda antar-request. Email dimasukkan saat notebook dijalankan dan tidak ditulis langsung dalam kode. API key atau kredensial tidak boleh disimpan dalam repository.

Project tidak melakukan request ke Google Maps maupun platform lain yang dilarang dalam soal UTS. Lisensi dataset Kaggle dan izin publikasi ulang harus diperiksa sebelum mengunggah data. Apabila asal data Kaggle berkaitan dengan platform yang dilarang, kesesuaiannya perlu dikonfirmasi kepada dosen.

## 8. Cara Menjalankan Project

1. Clone repository:

   ```bash
   git clone https://github.com/ideionatra/uts_dam.git
   cd uts_dam
   ```

2. Instal library:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Download dataset Kaggle secara manual dan ekstrak CSV asli ke folder `data/raw/` dengan nama `bali_tourist_destination.csv`.
4. Catat tanggal download dan lisensi dataset. Simpan bukti lisensi pada folder `docs/`.
5. Buka `uts_dam_revisi.ipynb` melalui VS Code atau Jupyter Notebook.
6. Jalankan seluruh cell secara berurutan. Masukkan email kampus dan informasi lisensi saat diminta.
7. Periksa hasil penggabungan, provenance, metadata, dan seluruh bukti validasi.

## 9. Hasil Project

Target keluaran project meliputi:

| Berkas | Keterangan |
|---|---|
| `data/processed/destinasi_wisata_bali_final.csv` | Dataset hasil penggabungan |
| `data/processed/ringkasan_wilayah.csv` | Ringkasan karakteristik destinasi per wilayah |
| `docs/validasi_merge.csv` | Bukti validasi penggabungan |
| `docs/provenance.csv` | Riwayat akuisisi dan hash MD5 |
| `docs/metadata.json` | Metadata dataset akhir |
| `docs/data_ethics_checklist.md` | Checklist etika data beserta bukti |

Visualisasi dalam notebook mencakup jumlah destinasi per wilayah, distribusi elevasi, dan persebaran koordinat destinasi berdasarkan ketinggian.

Jumlah baris akhir, tingkat kecocokan merge, dan hasil validasi aktual perlu diperbarui setelah seluruh notebook berhasil dijalankan.

## 10. Keterbatasan

Dataset Kaggle belum tentu mencakup seluruh destinasi wisata di Bali. Data elevasi berbasis Copernicus DEM memiliki keterbatasan resolusi spasial, sedangkan data penduduk wilayah menggunakan periode historis. Perbedaan cakupan dan periode data perlu diperhatikan ketika menafsirkan hasil analisis.

## 11. Atribusi dan Referensi

- [Bali Tourist Destinations, Kaggle](https://www.kaggle.com/datasets/bertnardomariouskono/bali-tourist-destinations). Lisensi spesifik mengikuti halaman dataset yang telah diverifikasi.
- [Kaggle Terms of Use](https://www.kaggle.com/terms).
- [Open-Meteo Elevation API](https://open-meteo.com/en/docs/elevation-api).
- [Open-Meteo Terms](https://open-meteo.com/en/terms).
- [Copernicus DEM GLO-90](https://doi.org/10.5270/ESA-c5d3d65).
- [Wikipedia contributors: List of regencies and cities in Bali](https://en.wikipedia.org/wiki/List_of_regencies_and_cities_in_Bali), CC BY-SA 4.0 untuk konten yang tercakup lisensi tersebut.
- [Wikimedia Terms of Use](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use).
- [Wikimedia User-Agent Policy](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy/en).

Project ini disusun untuk kebutuhan akademik mata kuliah Data Acquisition & Management.
