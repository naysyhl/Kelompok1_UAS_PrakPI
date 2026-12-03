# Mesin Pencari Artikel Teknologi dan Review Gadget

UAS Praktikum Penelusuran Informasi

## Anggota Kelompok

| No | Nama | NIM |
|---|---|---|
| 1 | [Nayla Nabila Syahel] | [2408107010005] |
| 2 | [Rahmatul Uliya] | [2408107010012] |
| 3 | [Azira Kania] | [2408107010025] |
| 4 | [Ulfa Khairina] | [2408107010013] |

## Deskripsi Project

Project ini membangun mesin pencari untuk artikel teknologi dan review gadget berbahasa Indonesia.
Alurnya: crawling korpus, duplicate checking, custom preprocessing, indexing dengan Lucene
(Elasticsearch), retrieval dengan dua model, query expansion dan relevance feedback (Rocchio),
evaluasi, dan antarmuka pencarian berbasis Gradio.

- **Sumber korpus:** jagatreview.com (kategori artikel teknologi / review gadget)
- **Jumlah dokumen:** 1000 hasil crawling, 998 dokumen unik setelah pembersihan
- **Duplicate checking:** hash MD5 (duplikat persis) dan cosine similarity TF-IDF dengan ambang 0,95.
  Tidak ditemukan duplikat. Kemiripan tertinggi antar dokumen 0,7548.
- **Preprocessing custom:** cleaning dan case folding, tokenisasi, normalisasi, stopword removal
  (NLTK Indonesia + stopword domain), stemming Sastrawi dengan daftar pengecualian
- **Mesin indeks:** Elasticsearch 7.17.9 (berbasis Apache Lucene 8.11)
- **Model retrieval:**
  1. BM25 (k1 = 1,2; b = 0,75) dengan custom preprocessing
  2. LM Jelinek-Mercer (lambda = 0,1) dengan custom preprocessing
  3. Baseline: StandardAnalyzer pada teks asli (BM25)

## Dependencies

Python 3.10 ke atas (diuji di Google Colab). Daftar pustaka ada di `requirements.txt`:
trafilatura, beautifulsoup4, lxml, requests, pandas, numpy, tqdm, scikit-learn, nltk,
Sastrawi, matplotlib, gradio.

Elasticsearch 7.17.9 diunduh otomatis oleh notebook (tidak lewat pip). Elasticsearch membutuhkan Java,
tetapi sudah termasuk di paket Elasticsearch (JDK bawaan), jadi tidak perlu instal Java terpisah.

## Instalasi dan Menjalankan

Cara yang disarankan adalah Google Colab.

### 1. Siapkan notebook
1. Unggah `UAS_PRAK_PI.ipynb` ke Google Colab.
2. Siapkan folder `UAS_Penelusuran_Informasi` di Google Drive dan salin isi folder
   `korpus_bersih/` serta `korpus_preprocessing/` ke dalamnya, dengan susunan:
   ```
   MyDrive/UAS_Penelusuran_Informasi/HASIL_AKHIR/korpus_bersih/korpus_bersih.csv
   MyDrive/UAS_Penelusuran_Informasi/Preprocessing/korpus_preprocessing.csv
   ```
   Dengan begitu crawling (Bagian A) dan preprocessing (Bagian B) tidak perlu diulang.

### 2. Instal dependensi
```bash
pip install -r requirements.txt
```
Di Colab, sel pertama notebook sudah menjalankan instalasi ini.

### 3. Jalankan Elasticsearch (Bagian C)
Jalankan sel setup. Sel ini otomatis:
1. mengunduh Elasticsearch 7.17.9 dan mengaturnya (single node, security dimatikan),
2. menjalankannya di background pada `http://localhost:9200`,
3. membaca korpus dari Drive dan membangun indeks `artikel_gadget` (998 dokumen) dengan tiga field:
   `isi_bm25`, `isi_lmjm`, `isi_std`,
4. memuat fungsi `preprocess()` untuk memproses query.

Cek bahwa Elasticsearch berjalan:
```bash
curl http://localhost:9200/artikel_gadget/_count
```

Menjalankan di komputer sendiri (tanpa Colab):
```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.9-linux-x86_64.tar.gz
tar -xzf elasticsearch-7.17.9-linux-x86_64.tar.gz
cd elasticsearch-7.17.9
# set di config/elasticsearch.yml:
#   discovery.type: single-node
#   xpack.security.enabled: false
./bin/elasticsearch    # Elasticsearch tidak boleh dijalankan sebagai root
```
Jalankan notebook secara lokal, ubah `BASE_DIR` ke folder data, dan lewati sel `drive.mount`.

### 4. Urutan notebook
| Bagian | Isi |
|---|---|
| A | Crawling dan korpus, duplicate checking |
| B | Custom preprocessing |
| C | Indexing dan retrieval (BM25, LM-JM), baseline |
| D | Query expansion dan relevance feedback (Rocchio) |
| E | Evaluasi sistem |
| F | Antarmuka pencarian |

Jangan menjalankan sel pembersih Elasticsearch (`pkill elasticsearch`) sebelum Bagian E dan F selesai.

## Menjalankan Search Engine (Bagian F)

1. Pastikan Elasticsearch menyala dan sel setup sudah selesai.
2. Jalankan sel Bagian F (Gradio).
3. Buka tautan lokal atau tautan publik `https://xxxx.gradio.live` yang muncul.
   Tautan publik hanya aktif selama sesi Colab berjalan.
4. Isi query, pilih metode (BM25 custom, LM Jelinek-Mercer custom, atau Baseline), lalu tekan **Cari**.

Setiap hasil menampilkan skor, judul, potongan isi dengan kata query yang di-highlight, dan link sumber.
Fitur tambahan: filter sumber, jumlah hasil, riwayat pencarian, dan grafik evaluasi.

## Contoh Query dan Hasil

Query diproses dengan `preprocess()` untuk model custom, sedangkan baseline memakai query mentah.

| Query | Token query (custom) | Dokumen cocok BM25 / LM-JM | Dokumen cocok baseline |
|---|---|---:|---:|
| laptop gaming murah | laptop gaming murah | 360 | 355 |
| RAM dan SSD laptop | ram ssd laptop | 347 | 992 |
| peluncuran laptop baru | luncur laptop | 407 | 635 |
| fitur AI pada laptop | ai laptop | 588 | 940 |

Pada baseline, kata seperti `dan` dan `pada` ikut dicocokkan sehingga hampir seluruh korpus terambil.
Query custom membuang stopword tersebut.

## Hasil Evaluasi

10 query uji, relevance judgment manual (0/1) oleh anggota kelompok dengan pooling top-20 dari ketiga
konfigurasi (264 dokumen dinilai). Qrels yang sama dipakai untuk semua konfigurasi.

| Model | P@10 | Recall@10 | F1 | MAP |
|---|---:|---:|---:|---:|
| BM25 (custom) | 0,5500 | 0,4942 | 0,4944 | 0,6324 |
| LM Jelinek-Mercer (custom) | 0,5600 | 0,4969 | 0,5016 | 0,6414 |
| Baseline (StandardAnalyzer) | 0,5200 | 0,4676 | 0,4665 | 0,5697 |

Kesimpulan singkat: custom preprocessing menaikkan MAP sekitar 0,06 sampai 0,07 dibanding baseline.
BM25 dan LM-JM setara (selisih MAP 0,009, terlalu kecil untuk 10 query). Keterbatasan: hanya 10 query,
penilaian berdasarkan judul dan cuplikan awal artikel, dan Recall dihitung terhadap dokumen relevan di pool.
