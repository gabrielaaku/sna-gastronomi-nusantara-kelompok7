# Datasheet: Jaringan Ko-kemunculan Bahan Masakan Nusantara
Draf Tahap 2 - Kelompok 7

## Motivasi
Dataset ini dibuat untuk memetakan hubungan antarbahan masakan daerah Indonesia
yang selama ini tersebar sebagai teks bebas di situs resep online, sehingga belum
bisa dianalisis secara sistematis. Tujuannya mendukung kajian identitas rasa
kedaerahan dan dokumentasi warisan kuliner Nusantara memakai Social Network Analysis.
Dataset disusun oleh Kelompok 7 (Rosalina Siagian, Bianka Rosa, Vito Natael Reinhard
Palebangan) sebagai bagian dari tugas besar mata kuliah Analisis Jejaring Sosial,
Universitas Telkom.

## Komposisi
- Jumlah resep (setelah buang duplikat): 626
- Jumlah bahan unik (simpul, setelah normalisasi): 875
- Jumlah pasangan bahan (sisi, berbobot): 14527
- Jumlah masakan berbeda: 51
- Jumlah provinsi/daerah berbeda: 32
- Setiap simpul punya atribut: label, frekuensi kemunculan, daerah dominan.
- Setiap sisi punya atribut: source, target, weight (jumlah resep yang memuat
  pasangan bahan tersebut).
- Tidak ada data pribadi: hanya judul resep dan nama bahan yang dikumpulkan, nama
  penulis, foto, komentar, dan lokasi pengguna tidak diambil.

## Proses pengumpulan
- Sumber: Cookpad Indonesia (https://cookpad.com/id), diakses lewat halaman
  pencarian publik per kata kunci masakan.
- Metode: script Python (requests + BeautifulSoup), jeda 2 detik antarpermintaan,
  checkpoint JSON per masakan supaya scraping bisa dilanjutkan tanpa mengulang
  halaman yang sudah diambil.
- Kepatuhan: robots.txt Cookpad mengizinkan seluruh user-agent dan tidak
  memblokir /id/cari maupun /id/resep. Ketentuan Penggunaan Cookpad membatasi
  pemakaian untuk non-komersial dan melarang permintaan yang mengganggu
  operasional situs, keduanya dipatuhi oleh script ini.
- Nama bahan dinormalisasi secara manual (aturan regex + kamus sinonim) untuk
  menyatukan variasi ejaan, merek dagang, dan takaran (mis. "santan kental murni",
  "santan kara" -> "santan").

## Keterbatasan dan bias (temuan awal)
- Resep Cookpad adalah masakan rumahan modern, sehingga cenderung bias ke bahan
  yang praktis/instan dan ke daerah dengan jumlah pengguna aktif lebih banyak
  (mis. Jawa dan Sumatera Barat lebih terwakili dibanding daerah timur Indonesia).
- Daftar sinonim bahan masih manual dan belum tentu menangkap semua variasi ejaan
  daerah; beberapa label mentah masih terbuang karena belum dikenali kamus
  (lihat kolom "label dibuang" di ringkasan_normalisasi.csv).
- Dataset baru mencakup 51 masakan dari target akhir
  40-50 masakan, sehingga cakupan daerah belum selengkap rencana akhir di Tahap 3.

## Rencana perbaikan (Tahap 3)
- Menambah kamus sinonim berdasarkan label yang masih sering terbuang
  (lihat output "label mentah paling sering dibuang" di cell normalisasi).
- Melengkapi cakupan masakan/provinsi sampai target akhir proposal.
- Menjalankan analisis lengkap: backbone jaringan, Girvan-Newman, perbandingan
  komunitas dengan label daerah memakai NMI, dan analisis bumbu instan vs racik.
