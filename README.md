# Jaringan Ko-kemunculan Bahan Masakan Nusantara - Kelompok 7

## Bahasa Indonesia

### Ringkasan dataset
Jaringan tidak berarah dan berbobot. Simpulnya adalah bahan masakan, dan sisinya menghubungkan dua bahan yang muncul dalam resep yang sama. Bobot `weight` menyatakan jumlah resep yang memuat pasangan bahan tersebut, sedangkan `pmi` (pointwise mutual information) mengurangi dominasi bahan umum seperti garam dan air.

| Ukuran | Tahap 1: Pilot (13–14 Nov 2026) | Tahap 2: Dataset penuh (30 Nov 2026) |
|---|---|---|
| Sumber | Cookpad Indonesia, pencarian "rendang" + uji 5 masakan daerah | Cookpad Indonesia, pencarian per nama masakan |
| Jumlah resep | 60 (rendang) + 50 (uji 5 masakan) | 625 (626 dikurangi 1 duplikat) |
| Masakan / provinsi | 6 masakan / 6 provinsi | 51 masakan / 32 provinsi |
| Simpul | 233 (label mentah, rendang); 97 setelah normalisasi | 822 (setelah normalisasi) |
| Sisi | 2.343 (rendang); 1.751 setelah normalisasi | 17.638 |
| Density / diameter / rata-rata panjang jalur | 0,087 / 4 / 2,22 (rendang) | 0,0523 / 4 / 2,035 |
| Komunitas Louvain / modularity | - | 7 / 0,1445 |
| Berarah / berbobot | Tidak / Ya | Tidak / Ya |

Pada Tahap 2, normalisasi nama bahan memakai pustaka dan leksikon open-source: stopword Sastrawi, Daftar Kata Baku-Tidak Baku (merujuk KBBI), kelas kata dan frasa majemuk KBBI, Tesaurus Bahasa Indonesia Pusat Bahasa, dan RapidFuzz. Tidak ada kamus sinonim buatan sendiri. Pemetaan setiap label mentah ada di `tahap2/output_final/mapping_bahan.csv`.

Pada Tahap 3, jaringan disaring menjadi *backbone* (weight ≥ 3 dan PMI ≥ 1) agar pengaruh bahan umum seperti garam dan air hilang. Backbone berisi 238 simpul dan 1.422 sisi. Louvain menghasilkan 5 komunitas dengan modularity 0,443, dan NMI komunitas terhadap daerah adalah 0,304 (label daerah acak: 0,125).

### Berkas
| Berkas | Isi |
|---|---|
| **Tahap 1 (pilot)** | |
| `notebook.ipynb` | Kode scraping pilot, normalisasi awal, pembentukan jaringan, dan statistik pilot |
| `recipes_raw.json` | Data mentah rendang: url, judul, dan daftar bahan per resep |
| `recipes_multidaerah.json` | Uji 5 masakan daerah lain (gudeg, rawon, woku, ayam betutu, soto betawi), 10 resep per masakan |
| `nodes.csv`, `edges.csv` | Jaringan pilot rendang (label mentah) |
| `output_clean/` | Jaringan pilot setelah normalisasi awal: `nodes_clean.csv`, `edges_clean.csv`, `mapping_bahan.csv`, `ringkasan_normalisasi.csv` |
| **Tahap 2** | |
| `tahap2/notebook_tahap2.ipynb` | Notebook final Tahap 2: scraping (Bianka), normalisasi open-source, jaringan, metrik, komunitas, visualisasi, dan datasheet (Rosa) |
| `tahap2/output_penuh/recipes_penuh.json` | Data mentah scraping penuh: 516 resep dari 45 masakan |
| `tahap2/output_final/nodes.csv` | `id, label, frekuensi, daerah_dominan, jumlah_daerah, komunitas_louvain` |
| `tahap2/output_final/edges.csv` | `source, target, weight, pmi` |
| `tahap2/output_final/metadata.json` | Metadata dataset: definisi simpul dan sisi, ukuran, sumber, lisensi |
| `tahap2/output_final/datasheet_draft.md` | Draf datasheet (7 butir) |
| `tahap2/output_final/jaringan_tahap2.gexf` | Jaringan untuk dibuka di Gephi |
| `tahap2/output_final/*.csv` lainnya | Mapping normalisasi, kandidat sinonim, statistik dasar, uji power-law, sentralitas, komunitas |
| `tahap2/figures/` | Gambar hasil: tahapan normalisasi, jaringan, distribusi derajat, sentralitas, komunitas × provinsi |
| **Tahap 3** | |
| `tahap3/notebook_tahap3.ipynb` | Sentralitas, backbone PMI, Louvain, Girvan-Newman, NMI terhadap daerah, dan visualisasi |
| `tahap3/output_tahap3/` | Tabel hasil Tahap 3 (CSV): sentralitas, perbandingan ambang, komunitas backbone, komunitas × masakan dan provinsi, NMI |

### Cara menjalankan
1. Buka `tahap2/notebook_tahap2.ipynb` di Google Colab (tombol **Open in Colab** di sel pertama), lalu pilih *Runtime → Run all*. Notebook mengambil data dari repositori ini, memasang pustaka yang dibutuhkan, dan mengunduh leksikon open-source ke `tahap2/sumber_eksternal/`.
2. Scraping tidak dijalankan ulang secara default (`JALANKAN_SCRAPING = False`) karena hasil pencarian Cookpad berubah dari waktu ke waktu; notebook memakai snapshot `recipes_penuh.json`. Bila dijalankan ulang, scraping memakai jeda 2 detik per permintaan.
3. Hasil tersimpan di `tahap2/output_final/` dan `tahap2/figures/`.
4. Notebook pilot Tahap 1 (`notebook.ipynb`) tetap bisa dijalankan; data pilot yang dipakai di proposal adalah `recipes_raw.json` di repositori ini.
5. Notebook Tahap 3 (`tahap3/notebook_tahap3.ipynb`) dijalankan dengan cara yang sama. Notebook membaca hasil Tahap 2 dari repositori ini dan menyimpan tabelnya ke `output_tahap3/`.

### Etika dan lisensi
- Hanya judul resep dan nama bahan yang diambil. Nama penulis, foto, langkah memasak, komentar, dan lokasi pengguna tidak dikumpulkan.
- Penggunaan untuk tugas akademik non-komersial. Rilis korpus final hanya memuat data agregat (nodes/edges).
- Dataset turunan: CC BY-NC 4.0. Kode: MIT. Leksikon eksternal tidak didistribusikan ulang di repositori ini; notebook mengunduhnya dari sumber aslinya.

### Cara mengutip
Kelompok 7 (2026). *Jaringan Ko-kemunculan Bahan Masakan Nusantara* (versi 0.2.0, Tahap 2) [dataset]. https://github.com/gabrielaaku/sna-gastronomi-nusantara-kelompok7

## English

### Dataset summary
An undirected, weighted ingredient co-occurrence network built from Indonesian recipes. Nodes are ingredients; an edge links two ingredients that appear in the same recipe. `weight` is the number of recipes containing the pair, and `pmi` (pointwise mutual information) reduces the dominance of ubiquitous ingredients such as salt and water.

Stage 1 (pilot, 13–14 Nov 2026) covered 60 "rendang" recipes from Cookpad Indonesia (233 nodes, 2,343 edges) plus a test scrape of five dishes from other regions (10 recipes each); after normalization the combined pilot had 109 recipes, 97 ingredients and 1,751 edges.

Stage 2 (30 Nov 2026) covers 625 recipes (626 minus 1 duplicate) from 51 dishes across 32 provinces, collected between 13 and 29 November 2026. Ingredient-name normalization reduces 2,201 raw labels to 822 nodes connected by 17,638 edges (density 0.0523, diameter 4, average path length 2.035, one connected component; Louvain finds 7 communities with modularity 0.1445). Normalization relies only on open-source libraries and lexicons: Sastrawi stopwords, a KBBI-based standard/non-standard spelling list, KBBI word classes and compound lemmas, the Pusat Bahasa Indonesian Thesaurus, and RapidFuzz.

Stage 3 filters the network into a backbone (weight ≥ 3 and PMI ≥ 1) to remove the influence of ubiquitous ingredients such as salt and water. The backbone has 238 nodes and 1,422 edges. Louvain finds 5 communities with modularity 0.443, and the NMI between communities and provinces is 0.304 (shuffled province labels: 0.125).

### Files
| File | Contents |
|---|---|
| **Stage 1 (pilot)** | |
| `notebook.ipynb` | Pilot scraping, early normalization, network construction, pilot statistics |
| `recipes_raw.json`, `recipes_multidaerah.json` | Raw pilot recipes (rendang) and the five-dish test scrape |
| `nodes.csv`, `edges.csv`, `output_clean/` | Pilot network (raw labels) and pilot network after early normalization |
| **Stage 2** | |
| `tahap2/notebook_tahap2.ipynb` | Final Stage 2 notebook: scraping, open-source normalization, network, metrics, communities, visualization, datasheet |
| `tahap2/output_penuh/recipes_penuh.json` | Raw full scrape: 516 recipes from 45 dishes |
| `tahap2/output_final/nodes.csv`, `edges.csv`, `metadata.json` | Corpus files (nodes, weighted edges with PMI, metadata) |
| `tahap2/output_final/datasheet_draft.md` | Draft datasheet (7 sections) |
| `tahap2/output_final/jaringan_tahap2.gexf` | Network for Gephi |
| `tahap2/figures/` | Result figures |
| **Stage 3** | |
| `tahap3/notebook_tahap3.ipynb` | Centrality, PMI backbone, Louvain, Girvan-Newman, NMI against provinces, and visualization |
| `tahap3/output_tahap3/` | Stage 3 result tables (CSV) |

### Usage
1. Open `tahap2/notebook_tahap2.ipynb` in Google Colab (the **Open in Colab** badge in the first cell) and run all cells. Missing packages are installed and the open-source lexicons are downloaded to `tahap2/sumber_eksternal/`.
2. Scraping is skipped by default (`JALANKAN_SCRAPING = False`) because Cookpad search results change over time; the notebook uses the `recipes_penuh.json` snapshot. When re-run, scraping waits 2 seconds per request.
3. Outputs are written to `tahap2/output_final/` and `tahap2/figures/`.
4. Run the Stage 3 notebook (`tahap3/notebook_tahap3.ipynb`) the same way. It reads the Stage 2 outputs from this repository and writes its tables to `output_tahap3/`.

### Ethics and license
- Only recipe titles and ingredient names are collected. Author names, photos, cooking steps, comments and user locations are not.
- For non-commercial academic use. The final corpus release contains only aggregated data (nodes/edges).
- Derived dataset: CC BY-NC 4.0. Code: MIT. External lexicons are not redistributed here; the notebook downloads them from their original sources.

### Citation
Group 7 (2026). *Jaringan Ko-kemunculan Bahan Masakan Nusantara* (Nusantara Ingredient Co-occurrence Network), version 0.2.0 (Stage 2) [dataset]. https://github.com/gabrielaaku/sna-gastronomi-nusantara-kelompok7
