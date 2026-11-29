# Datasheet: Jaringan Ko-kemunculan Bahan Masakan Nusantara
Draf Tahap 2 (versi 0.2.0 (draf Tahap 2, 30 November 2026)) - Kelompok 7, Analisis Jejaring Sosial 2026-1, Universitas Telkom

## 1. Motivasi
- **Tujuan.** Dataset dibuat untuk menjawab: bahan apa yang paling sentral dan menjadi penghubung antarmasakan Nusantara,
  apakah komunitas bahan mencerminkan klaster cita rasa kedaerahan, dan bagaimana bumbu instan memengaruhi struktur jaringan.
- **Celah.** Resep Indonesia tersebar sebagai teks bebas di situs resep dan buku. Dataset jaringan bahan sudah ada untuk
  masakan India (INDoRI), tetapi sejauh penelusuran kelompok belum ada jaringan bahan Indonesia lintas provinsi yang terbuka dan terdokumentasi.
- **Pembuat.** Rosalina Siagian, Bianka Rosa, Vito Natael Reinhard Palebangan (S1 Informatika, Universitas Telkom), tugas besar
  mata kuliah Analisis Jejaring Sosial. Tidak ada pendanaan.

## 2. Komposisi
- **Simpul:** 822 bahan masakan hasil normalisasi. **Sisi:** 17638 pasangan bahan yang muncul
  dalam resep yang sama (tidak berarah, berbobot).
- **Sumber simpul/sisi:** 625 resep dari 51 masakan dan 32 provinsi
  (pilot rendang 60 resep, uji 5 masakan 50 resep, scraping penuh 516 resep).
- **Atribut simpul:** id, label, frekuensi (jumlah resep), daerah_dominan (provinsi dengan proporsi kemunculan tertinggi),
  jumlah_daerah, komunitas_louvain. **Atribut sisi:** source, target, weight (jumlah resep), pmi.
- **Data hilang/tidak lengkap.** 10 masakan belum mencapai target 12 resep:
  sinonggi (4), pendap (5), nasi kuning samarinda (7), ikan bakar manokwari (9), gudeg (10), soto betawi (10), ayam betutu (10), woku (10), rawon (10), gohu ikan (11). Label provinsi diberikan per kata kunci masakan,
  bukan lokasi pembuat resep. Atribut kategori bahan (rempah, protein, sayur, dll.) belum tersedia.
- **Ekor panjang.** 468 dari 822 bahan hanya muncul di satu resep; sebagian adalah bahan khas daerah,
  sebagian sisa penulisan bebas yang belum tertangani normalisasi.
- **Data pribadi.** Tidak ada. Hanya judul resep dan nama bahan; nama penulis, foto, komentar, dan lokasi pengguna tidak diambil.
  Rilis korpus hanya memuat data agregat (nodes/edges).

## 3. Proses pengumpulan
- **Sumber:** Cookpad Indonesia, halaman pencarian publik `https://cookpad.com/id/cari/<masakan>` dan halaman resep `/id/resep/<id>`.
- **Alat:** Python (requests, BeautifulSoup), jeda 2 detik antarpermintaan, User-Agent berisi tujuan riset dan kontak,
  checkpoint JSON per masakan sehingga halaman tidak diminta ulang.
- **Waktu:** pilot 13-14 November 2026; uji 5 masakan 14 November 2026; scraping penuh sampai 2026-11-29.
- **Sampel:** maksimal 12 resep per masakan dari 3 halaman pertama hasil pencarian (urutan relevansi Cookpad), sehingga sampel
  tidak acak.
- **Kepatuhan:** robots.txt Cookpad mengizinkan /id/cari dan /id/resep; Ketentuan Penggunaan membatasi pemakaian non-komersial
  dan melarang permintaan yang mengganggu operasional. Izin riset akademik direncanakan diajukan ke info-id@cookpad.com.
- **Kendala:** masakan dari Sulawesi Tenggara, Bengkulu, Kalimantan Timur, Papua Barat, dan Maluku Utara memiliki sedikit
  resep di Cookpad; sebagian resep ditulis dalam bahasa Inggris atau memuat merek dagang.

## 4. Prapemrosesan, pembersihan, dan penyatuan entitas
- Pembersihan saat scraping: huruf kecil, buang takaran/satuan dan tanda baca, buang teks dalam kurung.
- Penghapusan duplikat: URL sama atau judul + daftar bahan sama (1 resep dibuang).
- Penyaringan: 129 label mentah berupa judul bagian resep ("bumbu halus", "pelengkap", "bahan utama") dibuang.
- Normalisasi nama bahan memakai pustaka/leksikon open-source (bukan kamus buatan kelompok): stopword Sastrawi; Daftar
  Kata Baku-Tidak Baku berbasis KBBI; kelas kata KBBI Edisi IV dan frasa majemuk KBBI untuk membuang keterangan olahan,
  ukuran, dan merek; Tesaurus Bahasa Indonesia Pusat Bahasa untuk sinonim; RapidFuzz untuk entity resolution label langka.
  Hasil: 2201 label mentah menjadi 822 bahan. Pemetaan lengkap per label ada di `mapping_bahan.csv`;
  kandidat sinonim beserta keputusan validasinya di `kandidat_sinonim.csv` (folder `output_final/`).
- Pembobotan: weight = jumlah resep yang memuat pasangan; pmi untuk mengurangi dominasi bahan umum (garam, air, bawang).

## 5. Penggunaan (draf)
- Cocok untuk: analisis jaringan bahan, deteksi klaster cita rasa, rekomendasi/substitusi bahan, bahan ajar SNA.
- Tidak cocok untuk: klaim gizi atau takaran (takaran dibuang), klaim representatif atas seluruh kuliner daerah.

## 6. Distribusi (draf)
- Repositori GitHub kelompok; rencana deposit ke Zenodo/Mendeley Data bila terpilih. Dataset CC BY-NC 4.0, kode MIT.
  Langkah memasak dan foto tidak disalin.

## 7. Pemeliharaan (draf)
- Dipelihara Kelompok 7 sampai akhir semester (Desember 2026). Perbaikan dicatat sebagai versi baru pada `metadata.json`.

## Keterbatasan dan bias
- Resep Cookpad adalah masakan rumahan modern, sehingga condong ke bahan praktis/instan dan ke daerah dengan pengguna aktif.
- Satu masakan mewakili satu provinsi; label provinsi berasal dari kata kunci pencarian.
- Normalisasi otomatis masih menyisakan kesalahan, mis. "bumbu" menampung berbagai bumbu jadi, "bawang goreng" menyatu ke
  "bawang", dan beberapa label berbahasa Inggris belum disatukan dengan padanannya.
