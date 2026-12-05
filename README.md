# Game Pengemasan BDKT

Game edukasi di peramban untuk berlatih menakar dan menimbang isi kemasan sesuai label (BDKT, Barang Dalam Keadaan Terbungkus). Pemain mengisi kemasan dengan produk sampai jumlah isi, berat bersih, bobot tuntas, atau isi bersih (mL) tepat sesuai label, sambil menjaga kepercayaan pelanggan dan kas usaha.

Satu file saja (`index.html`), tanpa instalasi, tanpa server, dan bisa dimainkan di komputer maupun ponsel.

## Cara memainkan

Buka `index.html` di peramban, atau gunakan tautan GitHub Pages repositori ini.

- **Mulai Main**: permainan penuh 100 level dengan pangkat dari Karyawan Magang sampai CEO. Urutan awalnya: pilih **tingkat kesulitan** (`1` Mudah, `2` Normal, `3` Sulit), isi **nama pemain** (maksimal 10 karakter, `Esc` untuk kembali), lalu muncul narasi Karyawan Magang.
- **Latihan Dahulu**: empat latihan tanpa skor, kas, dan kepercayaan, boleh diulang sebanyak mungkin, dengan waktu 150% dari waktu normal dan penjelasan cara bermain sebelum mulai. Pilih dengan tombol angka:
  1. Menakar Jumlah Isi: permen buah, label 5 sampai 10.
  2. Menimbang Berat Bersih: tepung terigu, 10 sampai 40 g.
  3. Menimbang Bobot Tuntas: jamur kancing, bobot tuntas 10 sampai 40 g (berat bersih = bobot tuntas + cairan pengisi 5 sampai 20%, dibulatkan 1 g).
  4. Menimbang Isi Bersih: air mineral (massa jenis 1,111 g/mL), 20 sampai 60 mL.

### Aturan singkat

- Isi kemasan sampai isinya sama dengan label, lalu tekan **Kemas**.
- **Kurang**: kepercayaan turun 2x persen kekurangan (maksimal 20%).
- **Berlebih**: kepercayaan naik 0,5x persen kelebihan (maksimal 5%), tetapi untung berkurang. Lebih dari 10% menjadi kerugian kas.
- **Waktu habis**: kemasan kosong, kepercayaan turun 20% tanpa kerugian kas. Kemasan sudah berisi tetapi belum dikemas, kepercayaan turun 25% dan kas berkurang sebesar nilai produk di kemasan.
- **Salah cairan**: Tuang Cairan pada produk selain bobot tuntas membuat isi terkontaminasi.
- **Bobot tuntas**: untung = 10% x nilai bobot tuntas (hanya produk utama, bukan 10% x berat bersih). Kelebihan cairan pengisi dihargai Rp 20 per gram dan mengurangi untung. Kelebihan produk utama (jamur, buah, sarden) tetap mengurangi untung sesuai harga produknya, dan bila lebih dari bobot tuntas +10% untung habis dan kas berkurang. Sebelum level 66 belum ada aturan tumpah, jadi kelebihan bisa sangat banyak sampai merugikan kas.
- **Mode Latihan**: tidak ada produk tumpah, hanya informasi bahwa menimbang berlebih mengurangi untung di permainan utama.
- **Satuan**: berat bersih dan bobot tuntas memakai g (gram), isi bersih memakai mL, dan massa jenis cairan memakai g/mL. Mode jumlah isi (permen, wafer, coklat) hanya menampilkan angka tanpa satuan di belakangnya. Butiran permen pada mode jumlah dibuat kecil (setara ukuran butiran produk lain) dan kemasannya menyesuaikan jumlah butir.
- **Harga bantuan** (memotong kas, dibeli di **Toko**): Target Menimbang Rp 1.500, Tambahan Waktu 2x Rp 2.000, Perisai Pengaman Rp 3.000.
- **Toko**: tombol berbentuk ruko di kiri bawah area permainan (atau tombol `0`). Hanya ada di permainan utama (saat bermain atau di layar hasil level). Membuka Toko saat bermain otomatis menjeda permainan. Lihat bagian [Toko](#toko).
- **Daya baca timbangan**: pembacaan timbangan dibulatkan sesuai daya baca, yaitu 2 g di permainan utama (naik lewat Toko sampai 0,1 g) dan 1 g di Latihan.
- **Kurangi**: bekerja seperti tombol tuang tetapi sebagai pengurang (laju dan langkah sama: satu butir untuk produk padat, satu tetes untuk cairan; tahan = makin cepat). Pada bobot tuntas yang dikurangi mengikuti tombol tuang yang terakhir ditekan: Tuang Produk = produk, Tuang Cairan = cairan pengisi.
- **Poin dan bintang**: poin = 100 dikurangi 10 x persen kelebihan. Bintang: 1 bila ada poin, 2 bila poin 50 atau lebih, 3 bila poin 80 atau lebih. SEMPURNA bila menakar atau menimbang tepat sesuai label; kelebihan sampai 2% dari label masih dianggap SEMPURNA.
- **Kas awal** permainan utama menurut tingkat kesulitan: Mudah Rp 2.000, Normal Rp 1.000, Sulit Rp 0 (mode latihan tanpa kas).
- **Efek segel**: setiap kali menekan Kemas muncul efek singkat sesuai kemasan (stempel segel untuk permen, wafer, coklat, ubi, tepung, dan jamur; tutup untuk kacang; tutup kaleng untuk buah dan sarden; tutup botol untuk kecap, minyak, dan air). Hasil tampil sesudah efek selesai.
- **Rapor Pemain** menyimpan 2 permainan: permainan terakhir yang berakhir (kalah atau menang) dan permainan yang sedang berjalan (kosong bila belum dimulai), ditampilkan berdampingan beserta perbandingannya.
- **Kartu Bagikan** memuat nama, pangkat, tingkat kesulitan, skor, level, kas, dan produk yang sudah dibuka. Makin tinggi pangkat makin mewah: Karyawan Magang sangat sederhana, naik bertahap dengan bingkai, permata, dan kilau, sampai CEO dengan mahkota, sinar, serta emas dan permata.
- **Kuis pelabelan**: muncul sebelum level 3, 8, 13, 18, dan seterusnya (tiap 5 level). Waktu menjawab 9 sampai 18 detik, menyesuaikan panjang soal dan pilihan jawaban (makin panjang makin lama). Jawaban benar mendapat 1 bantuan acak (Target Menimbang, Tambahan Waktu 2x, atau Perisai Pengaman). Jawaban salah atau waktu habis tidak mendapat bantuan dan tidak mengurangi kepercayaan atau kas. Soal diundi dari 30 soal.
- **Tips dan Trik**: muncul sebelum level 10, 20, 30, dan seterusnya sampai 100 (Tips dan Trik 1 sampai 10, berurutan), berisi saran pengemasan BDKT yang berguna di dunia nyata. Tidak memengaruhi skor, kas, atau kepercayaan. Kuis dan Tips tidak muncul lagi bila level diulang dengan Restart.
- **Batas waktu pengemasan**: standar (Normal) adalah 150% dari waktu rumus awal. **Tingkat kesulitan** mengalikan waktu itu: Mudah 1,5x, Normal 1x, Sulit 0,7x (hanya permainan utama). Mode Latihan tetap 150% dari waktu Normal (225% dari rumus awal).
- **Waktu mengikuti label**: pada produk, level, dan mode yang sama, makin besar jumlah isi, berat bersih, bobot tuntas, atau isi bersih (mL) pada label, makin lama waktunya (label yang sama selalu mendapat waktu yang sama). Untuk bobot tuntas, waktu dihitung dari label bobot tuntas ditambah cairan pengisi 20% (batas atas). Untuk cairan, dihitung dari isi bersih (mL) dengan massa jenis tertinggi produk itu, sehingga massa jenis yang diundi tidak membuat waktunya naik turun. Makin tinggi level, waktu untuk label yang sama makin ketat.
- **Tinggi isi sebanding berat**: kemasan penuh berarti isi mencapai ujung atas bagian bening (tepi jendela, bibir kaleng, atau leher botol), yaitu berat label +10% (minimal +1 g). Mulai level 66, isi sampai titik itu tumpah.
- Mulai level 61 kemasan bisa bocor (baru ketahuan setelah diisi), mulai level 66 isi berlebih bisa tumpah, dan mulai level 76 cairan tertentu merusak timbangan.
- **Kerusakan timbangan** (bocor = 50% dari biaya tumpah):

| Cairan | Bocor | Tumpah |
|---|---|---|
| Kecap (level 76) | Rusak ringan, Rp 1.000 | Rusak ringan, Rp 2.000 |
| Minyak (level 86) | Rusak ringan, Rp 2.000 | Rusak berat, Rp 4.000 |
| Air mineral (level 96) | Rusak berat, Rp 3.000 | Rusak fatal, Rp 6.000 |

  Bocor atau tumpah produk padat Rp 500 dan cairan lain Rp 1.000. Saat kejadian muncul kartu keterangan beserta ikon kerusakan, dan seluruh kotak area permainan berkedip transparan sebagai peringatan (ikut pengaturan Efek, tombol `P`).
- **Kalah** jika kepercayaan 0%, kas negatif 5 level berturut-turut, atau level 100 selesai dengan kas negatif.
- **Menang** jika level 100 selesai dengan kas positif.

Penjelasan lengkap dengan gambar ada di menu **Info** di dalam game (tombol `K`).

## Toko

Dibuka dengan tombol ruko di kiri bawah area permainan atau tombol `0` (lencana angka 0 di kiri bawah ikon). Di sebelah kanannya ada tombol bulat **Tera Ulang** (segi lima bertulisan TU, pintasan `U`) untuk tera ulang langsung. Semua pembelian dan upgrade, termasuk tombol Tera Ulang, meminta konfirmasi "apakah ingin membeli / upgrade ... dengan biaya ...?" (**Ya** = `Enter`, **Tidak** = `Space`). Bila kas kurang, tombol dinonaktifkan dan muncul keterangan "Kas kurang". `Esc` atau `0` menutup Toko. Di dalam Toko, `Q` `W` `E` membeli bantuan, `U` tera ulang, dan upgrade memakai `1` Marketing, `2` Kemasan, `3` Daya Baca, `4` Ketahanan. Menu **Info** slide pertama (Tampilan dan Toko) memuat tampilan mini Toko beserta fungsi tiap tombolnya. Toko tidak tersedia di Latihan.

| Isi Toko | Keterangan |
|---|---|
| Bantuan | Target Menimbang Rp 1.500, Tambahan Waktu 2x Rp 2.000, Perisai Pengaman Rp 3.000. |
| Tera Ulang | Acuannya jumlah pemakaian timbangan, bukan level. Tiap pemakaian (kemasan baru, ganti kemasan, restart, dan pengulangan karena bocor, waktu habis, atau takaran kurang) pembacaan bergeser 0,1% dari pembacaan nyata. Pembacaan 100 g setelah 100 pemakaian berarti isi sebenarnya 110 g, sehingga takaran berlebih dan untung berkurang. Biaya tergantung jumlah pemakaian sejak tera ulang terakhir (awal permainan dihitung dari 0): sampai 10 kali Rp 0; lebih dari itu timbangan harus direparasi: 11 sampai 20 kali Rp 200, 21 sampai 30 Rp 500, 31 sampai 50 Rp 1.000, 51 sampai 75 Rp 2.000, lebih dari 75 Rp 4.000. Mulai pemakaian ke-10 muncul kotak "Sudah saatnya tera ulang" di sebelah lingkaran kecil di kiri bawah timbangan. Lingkaran itu menampilkan jumlah pemakaian sejak tera ulang terakhir (hijau sampai 5, kuning 6 sampai 9, oranye 10 sampai 19, merah 20 sampai 39, merah gelap 40 sampai 74, hitam 75 ke atas). Setelah tera ulang pergeseran kembali 0%. |
| Marketing (untung) | Upgrade 1: untung 120% dari standar (Rp 1.000). Upgrade 2: 150% (Rp 2.000). Upgrade 3: 200% (Rp 4.000). Hanya menaikkan untung standar (10% nilai takaran); pengurang akibat kelebihan isi tidak berubah. |
| Kemasan (risiko bocor) | Upgrade 1: risiko bocor turun 25% (Rp 1.000). Upgrade 2: 50% (Rp 2.000). Upgrade 3: 100%, tidak ada kemasan bocor lagi (Rp 4.000). Berlaku mulai kemasan berikutnya. |
| Daya Baca Timbangan | Awal 2 g (Latihan 1 g). Upgrade 1: 1 g (Rp 1.000). Upgrade 2: 0,5 g (Rp 2.000). Upgrade 3: 0,1 g (Rp 4.000). Angka di timbangan dibulatkan sesuai daya baca, sedangkan penilaian memakai berat sebenarnya. |
| Ketahanan | Upgrade 1 (Rp 2.000): bocor atau tumpah produk padat dan cairan pengisi tanpa biaya pembersihan. Upgrade 2 (Rp 4.000): ditambah kecap dan minyak, tanpa biaya pembersihan dan tanpa kerusakan. Upgrade 3 (Rp 8.000): ditambah air mineral. |

Upgrade bertahap (1, lalu 2, lalu 3), masing-masing dibayar sendiri, dan ikut tersimpan di slot simpanan. Upgrade dan tera ulang dimulai dari nol setiap permainan baru.

## Kode Unik

Setiap perangkat (peramban) mendapat Kode Unik 6 karakter yang dibuat sekali, saat game pertama kali dibuka, lalu disimpan permanen di `localStorage` (dengan cadangan cookie). Kode tampil kecil di kanan bawah menu Credit > **Tentang Game**, dan di kanan bawah gambar kartu skor saat **Bagikan**. Kode ditulis langsung tanpa label. Menu Tentang Game juga memuat catatan update: ini versi pertama yang diluncurkan secara umum, setelah penyempurnaan dari versi Beta.

Susunan kode: tahun (2 angka terakhir), bulan, hari, jam, menit, detik, masing-masing satu karakter dengan urutan acuan:

| Nilai | Karakter |
|---|---|
| 1 sampai 9 | `1` sampai `9` |
| 10 | `0` |
| 11 sampai 36 | `a` sampai `z` |
| 37 sampai 62 | `A` sampai `Z` |
| 0 (tahun 00, jam, menit, atau detik 00) | `Z` |

Contoh: 4 Desember 2026 pukul 13:59:37 menjadi `pb4cWA`. Tahun di atas 62 (2063 ke atas) dihitung modulo 63. Kode hilang bila data situs dihapus, kecuali cookie masih ada.

## Menu, simpan, dan rekor

Di bawah judul ada tiga tombol menu: **Utama** (`M`), **Info** (`K`), dan **Credit** (`N`). Menu terbuka sebagai daftar turun tepat di bawah tombolnya. Membuka menu saat bermain otomatis menjeda permainan, dan `Esc` menutupnya (permainan lanjut lagi). Menu tidak bisa dibuka saat kuis pelabelan, animasi naik pangkat, atau dialog konfirmasi.

### Utama

| Menu | Tombol | Fungsi |
|---|---|---|
| Permainan Baru | `A` | Mulai dari level 1 (pilih tingkat kesulitan dan isi nama lagi). Minta konfirmasi bila ada permainan berjalan. Tombol `Del` mengulang dari awal dengan pemain dan tingkat yang sama, tanpa konfirmasi. |
| Lanjutkan Permainan | `D` | Memuat simpanan otomatis terakhir. Muncul hanya bila ada simpanan. |
| Simpan Permainan | `S` | Pilih slot manual 1 sampai 3 (tombol `1` `2` `3`). |
| Muat Penyimpanan | `F` | Daftar slot (level, pangkat, skor, kas, tanggal). Tombol ✕ menghapus slot. |
| Latihan | `G` | Menuju empat latihan. |
| Level | `L` | Pindah level (perlu password). Setelah memakai menu Level, rekor tidak tercatat lagi sampai permainan baru dimulai. |
| Restart | `J` | Mengulang level yang sama dengan produk, label, dan berat kemasan yang sama (tidak diacak ulang). Minta konfirmasi. Kerugian yang sudah terjadi (kontaminasi cairan, kemasan bocor, penuangan berlebih) tetap tercatat di kas walaupun level diulang. Tidak bisa dipakai setelah level berhasil (layar hasil dengan hasil Pas atau SEMPURNA), supaya skor level yang sama tidak bisa diulang. Tekan Lanjut untuk ke level berikutnya. |
| Rekor | `H` | Tiga kolom (Mudah, Normal, Sulit): skor terbaik, level tertinggi, pangkat tertinggi, jumlah SEMPURNA dalam satu permainan, beserta nama pemegang rekornya. Tombol **Reset** (`R`) meminta pilihan tingkat (`1` `2` `3`), lalu konfirmasi "Apakah kamu yakin akan mereset rekor?" (Ya `Enter` / Tidak `Space`). Mereset satu tingkat juga mengosongkan Skor Tertinggi tingkat itu. |
| Rapor Pemain | `R` | Statistik pemain (menurut nama) dari permainan utama: persentase takaran tepat (SEMPURNA), rata-rata selisih dari label, jumlah kurang dan berlebih, waktu habis dan kontaminasi, produk yang paling sering salah, dan satu saran latihan. |

Konfirmasi memakai `Enter` = Ya dan `Space` = Tidak. Di sub-menu (Simpan, Muat, Rekor, dan isi Credit) tombol **Kembali** dan `Esc` kembali ke daftar menu; `Esc` sekali lagi menutup menu.

### Info

Langsung membuka slide yang dipilih. Pintasan saat daftar tampil: `1` Tampilan Permainan, `2` Tombol Permainan (kontrol, bantuan, dan pintasan digabung), `3` Cara Bermain, `4` Kepercayaan dan Untung, `5` Skor dan Bonus, `6` Latihan dan Mini Games, `7` Produk, `8` Pangkat, `9` Aturan Khusus, `0` Menang dan Kalah. Urutan slide sama dengan urutan daftar ini. Di dalam slide: panah kiri dan kanan untuk pindah, `Esc` untuk keluar.

### Credit

Pintasan `1` sampai `7`: Tentang Game (versi, tanggal rilis, dan Kode Unik yang tertulis kecil di kanan bawah), Tujuan Game, Pencipta, Hak Cipta, Donasi (kode QR dan tautan Saweria), Terima Kasih, Kontak. Di dalam salah satu isi ada tombol **Kembali** (`Esc`) ke daftar Credit. Nomor WhatsApp di Kontak berupa tautan langsung ke `https://wa.me/6281334417788`.

### Cara kerja simpan

- Disimpan di peramban (`localStorage`), jadi per perangkat dan per peramban. Data hilang bila data situs dihapus atau memakai mode privat.
- Yang disimpan: level, skor, kas, kepercayaan, jumlah bantuan, rangkaian SEMPURNA, hitungan level kas negatif berturut-turut, kombo, nama pemain, tingkat kesulitan, jumlah SEMPURNA permainan itu, serta upgrade Toko (Marketing, Kemasan, Daya Baca, Ketahanan) dan level tera ulang terakhir.
- Simpanan otomatis dibuat setiap awal level baru. Simpan manual menyalin simpanan otomatis terakhir ke slot yang dipilih, jadi tidak pernah menyimpan di tengah penuangan (mencegah celah "simpan, tuang berisiko, muat ulang"). Simpan manual baru bisa dipakai setelah satu level selesai.
- Setelah Muat, level dimulai lagi dari awal level itu (kuis, tips, dan perkenalan produk mengikuti aturan level tersebut).
- Rekor dicatat terpisah untuk tiap tingkat kesulitan beserta nama pemain, dan Skor Tertinggi di layar permainan mengikuti tingkat yang sedang dimainkan. Rekor tercatat selama pemain bermain bertahap level demi level, termasuk permainan hasil Muat (nama dan tingkat ikut tersimpan). Begitu pemain memakai menu Level untuk melompat ke level tertentu, rekor berhenti tercatat sampai permainan baru dimulai (rekor yang sudah tercatat sebelumnya tidak berubah). Penanda ini ikut tersimpan di slot simpanan. Latihan dan tantangan harian tidak masuk rekor.

## Narasi naik pangkat

Saat permainan utama dimulai (Karyawan Magang) dan setiap naik pangkat (level 11, 26, 41, 56, 71, 86), muncul pop-up narasi sebelum perkenalan produk atau aturan baru di level berikutnya. Isinya ucapan selamat, nama pangkat, kalimat penutup nama ("perjalanan pun dimulai" untuk Karyawan Magang, "usaha pun berkembang" untuk pangkat lainnya), dan cerita singkat. Efeknya mengikuti pengaturan Efek (tombol `P`):

- Avatar berganti dari pangkat lama ke baru: kemeja, dasi, dan jas berganti lebih dulu (tersapu dari bawah), lalu lingkaran avatar berganti dari tengah, disertai cincin dan kilau.
- Latar pabrik tumbuh: dari rumah pabrik kecil, gudang dan cerobong, pabrik menengah, tangki dan truk, kawasan modern dan area logistik, pelabuhan dan derek dengan kapal peti kemas, sampai pabrik raksasa dengan jaringan global dan pesawat kargo. Bangunan lama yang diganti memudar, bangunan baru tumbuh.
- Lanjut dengan `Enter`, `Space`, `Esc`, atau tombol **Lanjut**. Tidak tampil di Latihan, saat Muat, atau saat pindah level lewat password.

## Bentuk kemasan

Setiap produk punya bentuk kemasan sendiri, tetap dengan bagian bening untuk melihat isi, merek, keterangan kuantitas, angka, dan satuan. Ukuran kemasan menyesuaikan label (jumlah isi, berat bersih, bobot tuntas, atau isi bersih): label kecil = kemasan kecil, label besar = kemasan besar, tetapi selalu muat di antara corong dan timbangan. Ukuran butiran produk tetap untuk tiap produk dan jenis takaran, sama dengan butiran di corong dan yang masuk ke kemasan. Kemasan penuh tepat pada label +10%. Kaca pembesar memperbesar keterangan pada label.

| Produk | Kemasan |
|---|---|
| Permen buah | Kantong permen kenyal bergigi segel |
| Wafer vanila | Bungkus flow-pack dengan ujung bergerigi |
| Coklat bar | Bar berbungkus foil ungu |
| Keripik ubi | Pouch berdiri premium dengan zipper |
| Kacang oven | Toples bening bertutup merah |
| Tepung terigu | Kantong kertas berjendela plastik |
| Jamur kancing | Pouch bening dengan kartu header |
| Potongan buah | Kaleng tinggi |
| Ikan sarden | Kaleng sarden lebar dengan cincin tarik |
| Kecap manis | Botol plastik bahu lebar |
| Minyak sawit | Botol minyak bergagang |
| Air mineral | Botol PET bergelombang |

## Bobot butir, label, dan urutan produk

Bobot tiap butir diundi acak dalam rentang berikut (dan massa jenis cairan diundi per ronde). Berat sebenarnya dihitung 0,1 g; yang tampil di timbangan dibulatkan sesuai daya baca (lihat Toko).

| Produk | Bobot butir / massa jenis | Label (di luar mode jumlah) |
|---|---|---|
| Permen buah | 0,95 – 1,05 g | berat bersih = 1X g |
| Wafer vanila | 2,90 – 3,10 g | berat bersih = 3X - 1 g |
| Coklat bar | 4,85 – 5,15 g | berat bersih = 5X - 1 g |
| Tepung terigu | 0,15 – 0,35 g | bilangan bulat |
| Keripik ubi | 1,55 – 2,45 g | bilangan bulat |
| Kacang oven | 0,55 – 1,05 g | bilangan bulat |
| Jamur kancing | 1,65 – 2,35 g | bobot tuntas = 2X - 2 g |
| Potongan buah | 3,35 – 4,65 g | bobot tuntas = 4X - 2 g |
| Ikan sarden | 5,05 – 6,95 g | bobot tuntas = 6X - 3 g |
| Kecap manis | 1,1 – 1,3 g/mL | isi bersih 50 - 100 mL |
| Minyak sawit | 0,75 – 0,95 g/mL | isi bersih 50 - 100 mL |
| Air mineral | 0,875 – 1,125 g/mL | isi bersih 50 - 100 mL |

X adalah bilangan bulat yang membuat label tetap berada di rentang level (tabel di bawah). Semua label berat bersih, bobot tuntas, dan isi bersih bulat 1 g atau 1 mL, tanpa koma. Pada mode jumlah isi, penilaian berdasarkan hitungan butir, bukan berat.

Rentang label per level:

| Jenis label | Sebelum level 31 | level 31 - 45 | level 46 - 70 | level 71 ke atas |
|---|---|---|---|---|
| Jumlah isi | 2 - 10 | 5 - 20 | 10 - 25 | 10 - 25 |
| Berat bersih | 10 - 50 g | 10 - 50 g | 25 - 75 g | 50 - 100 g |
| Bobot tuntas | - | - | 25 - 75 g | 50 - 100 g |
| Isi bersih (cairan) | - | - | - | 50 - 100 mL |

Berat bersih pada bobot tuntas = bobot tuntas + cairan pengisi (5 - 20% dari bobot tuntas), dibulatkan 1 g. Mode latihan memakai rentang sendiri (jumlah 5 - 10, berat 10 - 40 g, bobot tuntas 10 - 40 g, isi bersih 20 - 60 mL dengan massa jenis 1,111 g/mL).

Ukuran kemasan mengikuti label: label kecil = kemasan kecil, label besar = kemasan besar (cairan mengikuti label mL), dengan ukuran butiran tetap tiap produk.

Urutan produk: Tepung terigu diperkenalkan pada level 11 dan Keripik ubi (lebih sulit) pada level 26.

## Bagikan skor

Di layar akhir permainan, tombol **Bagikan** mengirim teks berikut beserta gambar kartu skor (judul game, avatar dan pangkat, skor, jumlah level selesai, kas, kemasan produk yang sudah dibuka, dan Kode Unik tertulis kecil di kanan bawah gambar):

> Game Pengemasan BDKT: skor ..., pangkat ..., ... level pengemasan, penakaran dan penimbangan BDKT berhasil. Bisa kalahkan saya? https://lufiaysidalim.github.io/timbang-bdkt/

- HP (Android, iPhone): gambar dan teks dikirim lewat lembar bagikan bawaan (WhatsApp, Telegram, dan lain-lain). Beberapa aplikasi hanya menampilkan gambar atau teksnya saja.
- Browser desktop tanpa fitur bagikan berkas: gambar disalin ke papan klip (atau diunduh sebagai `skor-bdkt.png`) lalu WhatsApp Web dibuka berisi teksnya. Gambar tinggal ditempel (Ctrl+V) di chat.

## Pintasan keyboard

| Tombol | Fungsi |
|---|---|
| `Space` | Tuang Produk (tahan) |
| `Shift` | Tuang Cairan (mulai level 46) |
| `Enter` | Kemas, lanjut, atau mulai |
| `Backspace` | Kurangi (kebalikan tombol tuang, tahan = makin cepat) |
| `Y` | Ganti kemasan (1x per level, kecuali kemasan bocor) |
| `T` | Tare |
| `1` `2` `3` | Pakai bantuan: Target Menimbang, Tambahan Waktu 2x, Perisai Pengaman |
| `Q` `W` `E` | Beli bantuan (pintasan, tanpa membuka Toko) |
| `0` | Buka atau tutup Toko |
| `U` | Tera Ulang (dengan konfirmasi) |
| `1` `2` `3` `4` (di dalam Toko) | Upgrade Marketing, Kemasan, Daya Baca, Ketahanan |
| `Esc` | Jeda, menutup menu, atau batal di dialog |
| `J` | Restart (minta konfirmasi) |
| `Del` | Reset dari awal (tanpa konfirmasi) |
| `L` | Pilih level (perlu password) |
| `M` `K` `N` | Menu Utama, Info, Credit |
| `A` `D` `S` `F` `G` `H` `R` | Menu Utama: Permainan Baru, Lanjutkan, Simpan, Muat, Latihan, Rekor, Rapor Pemain |
| `1`-`9`, `0` | Di menu Info: lompat ke slide. Di menu Credit: `1`-`7`. |
| `Home` | Kembali ke menu awal (konfirmasi: `Enter` = Ya, `Space` = Tidak) |
| `I` `O` `P` | Suara, Getar, Efek |

Tata letak dari atas: ikon Home dan judul, baris menu (Utama, Info, Credit), bar kepercayaan, area permainan (tombol **Toko** berbentuk ruko di kiri bawah, di bawah tombol Suara, Getar, Efek), bar waktu dengan tombol **Jeda** di kanannya, tombol permainan, lalu tulisan `mildandtheproject@2027` rata tengah. Tombol pembelian bantuan sudah pindah ke Toko, sehingga area permainan lebih tinggi. Tombol Level, Reset, dan Restart tidak lagi ada di bawah area permainan (Level dan Restart ada di menu Utama, Reset diganti Permainan Baru atau tombol `Del`).

Tampilan menyesuaikan perangkat. Di browser HP (layar sentuh, posisi potret) area permainan dibuat lebih tinggi (sekitar 1,2:1) sehingga timbangan, corong produk dan cairan pengisi, serta kemasan tampil lebih besar. Tombol bantuan di kanan dan tombol bulat Suara, Getar, Efek serta Toko di kiri diperbesar dan disusun vertikal rapi, semua tombol di bawah kotak permainan dibuat 140% lebih tinggi, dan kemasan sedikit lebih besar. Tampilan browser desktop tidak berubah.

Di layar sentuh: tekan dan tahan kemasan untuk menuang, ketuk dua kali untuk ganti produk atau cairan, geser atas untuk Tare, kiri untuk Kurangi, bawah untuk Ganti, dan kanan untuk Kemas. Tombol Kurangi di layar juga bisa ditahan.

## Memasang di GitHub Pages

1. Unggah `index.html` ke root repositori (bukan di dalam folder).
2. Buka **Settings > Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, lalu branch `main` dan folder `/ (root)`.
4. Tunggu beberapa menit. Game bisa dimainkan di `https://NAMAAKUN.github.io/NAMAREPO/`.

Semua gambar permainan sudah tertanam di dalam `index.html`, jadi tidak ada berkas lain yang perlu diunggah. Kode QR donasi di menu Credit juga sudah tertanam, jadi tampil tanpa koneksi. Skor terbaik, rekor, dan simpanan tiap pemain disimpan di peramban masing-masing (`localStorage`).

## Catatan

- Versi: mild-01012027 (rilis 1 Januari 2027). Nomor versi kini ada di menu Credit.
- Seluruh grafik dibuat sebagai SVG, sehingga tajam di semua ukuran layar.
- Game ini untuk pembelajaran dan hiburan. Angka harga dan biaya di dalam game hanya contoh dan bukan acuan resmi.

## Mini Games
Menu Utama > Mini Games (pintasan B, karena D sudah dipakai Lanjutkan Permainan). Pilih dengan tombol angka atau klik. Tanpa skor, kas, dan kepercayaan, tetapi tiap soal punya batas waktu yang tampil di bar hijau di bawah area permainan. Waktu habis: pop-up WAKTU HABIS (Coba Lagi), soal diganti. Jeda (Esc) menghentikan waktu; Home kembali ke Mini Games. HUD permainan utama disembunyikan dan tombol permainan dipudarkan selama Mini Games.

1. **Membeli Timbangan Elektronik** (30 sampai 50 detik). Produk dengan Berat Bersih tertentu dan modal terbatas (modal = kombinasi sah termurah + 5 sampai 15%, dibulatkan ke Rp 250 ribu). Pemain memilih kapasitas maksimal dan daya baca lewat dropdown (harga langsung tampil), lalu Bayar (Enter). Aturan: kapasitas harus muat produk dan produk harus lebih dari 1% kapasitas; daya baca harus lebih kecil dari 1/3 BKD (BKD = 1% label). Pop-up KURANG TEPAT menjelaskan semua alasan (terlalu mahal, kapasitas terlalu kecil/besar, daya baca terlalu besar); TERBAIK bila semua syarat dan modal terpenuhi. Daftar harga sesuai catatan; kapasitas 70 kg tidak ada di catatan sehingga tidak dimasukkan.
2. **Mendatarkan Timbangan Elektronik** (15 sampai 25 detik, makin jauh gelembung dari tengah makin lama). Tampak atas: plat timbangan, mata kucing (waterpas), empat kaki penyetel yang sebagian tertutup plat. Gelembung naik ke sisi yang lebih tinggi: kaki diputar searah jarum jam (naik) membuat gelembung mendekat ke kaki itu, berlawanan (turun) membuatnya menjauh; gelembung bergerak lambat seperti cairan. Gelembung di lingkaran tengah selama sekitar 0,9 detik menampilkan OK, 1,5 detik kemudian pop-up SEMPURNA (Lanjut, Enter). Kontrol: klik atau tahan tombol putar di dekat tiap kaki; keyboard 1 sampai 4 memilih kaki, panah kiri/kanan memutar.
3. **Menggunakan Timbangan Meja** (40 sampai 80 detik, makin besar permintaan makin lama). Pembeli meminta beras 100 sampai 1000 g (kelipatan 50), 1100 sampai 2500 g (kelipatan 100), atau 2600 sampai 5000 g (kelipatan 200). Tampak depan timbangan meja besi cor merah (neraca lengan sama): anak timbang di plat datar kiri, beras di mangkuk kuningan kanan, dua penunjuk berupa bilah datar di tengah dengan garis putus-putus sebagai acuan titik setimbang. Anak timbang: 2 kg x2, 1 kg x2, 500 g, 200 g x2, 100 g x2, 50 g, 20 g x2, 10 g; bentuknya silinder kuningan berleher dan berknop (tinggi 60% dari aset acuan), ukurannya proporsional, tertata kecil ke besar di wadah bawah. Tekan sekali untuk menaikkan, tekan lagi untuk mengembalikan; tumpukan di plat bersusun dari yang terbesar di bawah. Sekop di kanan atas: tahan untuk menuang (makin lama makin deras, 1 sekop = 1 kg, lalu terisi ulang sendiri); tahan wadah untuk mengambil kelebihan. Fisika: batang bergerak sebanding akar selisih massa kiri dan kanan, dengan pegas teredam yang makin cepat bila selisih besar, sehingga 100 g bergerak pelan dan 2 kg cepat dan lebar; tiap perubahan memicu efek pegas. Kemas (Enter): jika jumlah anak timbang tidak sama dengan permintaan muncul STANDAR SALAH; jika selisih beras dan anak timbang 2% atau lebih muncul BELUM SETIMBANG (terlalu banyak/sedikit), keduanya dengan Coba Lagi pada soal yang sama; jika tepat, wadah diangkat (sisi kiri jadi lebih berat), beras dituang ke plastik transparan yang diikat, lalu pop-up SETIMBANG. Soal berikutnya mengosongkan timbangan dulu (anak timbang kembali dengan efek pegas). Keyboard: 1 sampai 8 anak timbang 10 g sampai 2 kg, Space (tahan) menuang, Backspace (tahan) mengambil, Enter kemas.
4. **Mengkonversi Volume ke Massa** (30 sampai 60 detik). Isi bersih 100 sampai 990 mL (kelipatan 10), massa jenis 0,80 sampai 1,20 g/mL (kelipatan 0,01); pemain mengetik massa dalam gram (titik atau koma, 1 angka di belakang koma). Cek (Enter): tepat = pop-up TEPAT; selain itu notifikasi: sangat terlalu banyak/sedikit (lebih dari 20%), kelebihan/kekurangan banyak (5% sampai 20%), kelebihan/kekurangan sedikit (0 sampai 5%). Waktu lebih lama bila angka lebih rumit (digit terakhir massa jenis bukan 0, 1, 5, 9; isi bersih bukan kelipatan 100 atau 500 ke atas). Hasil = isi bersih x massa jenis, dibulatkan ke 0,1 g (contoh: 920 mL x 0,91 g/mL = 837,2 g).
5. **Mana Yang Salah** (15 sampai 25 detik; makin sulit dilihat, makin lama: tinggi angka 25, satuan 23, nominal dan alamat 20, lainnya 15 sampai 18). Label kemasan acak (warna gradasi acak) dengan tepat 1 pelanggaran dari 8 aturan: nama produk, keterangan kuantitas, tinggi angka dan satuan, penulisan nominal angka, penulisan satuan ukuran, nama perusahaan, alamat perusahaan, bahasa Indonesia. Pemain menekan langsung bagian label yang salah (tidak ada tombol pilihan; bila bagian hilang, tekan tempatnya). Bobot Tuntas dan Berat Bersih berselisih sedikit: tuntas di bawah 100 g tambah 5/10/15/20 g, 100 sampai 999 g tambah 20 sampai 100 g (kelipatan 10), 1000 g ke atas tambah 50 sampai 500 g (kelipatan 50). Benar: HEBAT dengan penjelasan; salah: KURANG TEPAT (Coba Lagi) pada soal yang sama sampai benar. Penggaris di bawah label (1 garis = 1 mm) membantu menilai tinggi angka. Acuan tinggi minimal: 5 sampai 50 g/mL 2 mm; 50 sampai 200 3 mm; 200 sampai 1000 4 mm; di atas 1000 6 mm.

Catatan: memilih Latihan atau Mini Games dari tengah permainan utama (termasuk saat pop-up Tingkat Kesulitan, Nama Pemain, atau pop-up level masih tampil) langsung menutup semua pop-up permainan utama setelah konfirmasi Ya (Enter) / Tidak (Space).

## Pilihan Bahasa

Tombol kecil **INA | ENG** di kanan judul mengganti seluruh teks permainan (menu, pop-up, Info, Kredit, kartu bagikan) antara Bahasa Indonesia dan Inggris tanpa mengulang permainan. Pilihan tersimpan di peramban. Label kemasan pada gambar tetap berbahasa Indonesia karena merupakan bagian dari materi aturan BDKT.
