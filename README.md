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
- **Harga bantuan** (memotong kas): Target Menimbang Rp 1.500, Tambahan Waktu 2x Rp 2.000, Perisai Pengaman Rp 3.000.
- **Kurangi**: bekerja seperti tombol tuang tetapi sebagai pengurang (laju dan langkah sama: satu butir untuk produk padat, satu tetes untuk cairan; tahan = makin cepat). Pada bobot tuntas yang dikurangi mengikuti tombol tuang yang terakhir ditekan: Tuang Produk = produk, Tuang Cairan = cairan pengisi.
- **Poin dan bintang**: poin = 100 dikurangi 10 x persen kelebihan. Bintang: 1 bila ada poin, 2 bila poin 50 atau lebih, 3 bila poin 80 atau lebih. SEMPURNA bila menakar atau menimbang tepat sesuai label; kelebihan sampai 2% dari label masih dianggap SEMPURNA.
- **Kas awal** permainan utama Rp 2.000 (mode latihan tanpa kas).
- **Kuis pelabelan**: muncul sebelum level 3, 8, 13, 18, dan seterusnya (tiap 5 level). Waktu menjawab 9 sampai 18 detik, menyesuaikan panjang soal dan pilihan jawaban (makin panjang makin lama). Jawaban benar mendapat 1 bantuan acak (Target Menimbang, Tambahan Waktu 2x, atau Perisai Pengaman). Jawaban salah atau waktu habis tidak mendapat bantuan dan tidak mengurangi kepercayaan atau kas. Soal diundi dari 30 soal.
- **Tips dan Trik**: muncul sebelum level 10, 20, 30, dan seterusnya sampai 100 (Tips dan Trik 1 sampai 10, berurutan), berisi saran pengemasan BDKT yang berguna di dunia nyata. Tidak memengaruhi skor, kas, atau kepercayaan. Kuis dan Tips tidak muncul lagi bila level diulang dengan Restart.
- **Batas waktu pengemasan**: standar (Normal) adalah 150% dari waktu rumus awal. **Tingkat kesulitan** mengalikan waktu itu: Mudah 1,5x, Normal 1x, Sulit 0,7x (hanya permainan utama). Mode Latihan tetap 150% dari waktu Normal (225% dari rumus awal).
- **Waktu mengikuti label**: pada produk, level, dan mode yang sama, makin besar jumlah isi, berat bersih, bobot tuntas, atau isi bersih (mL) pada label, makin lama waktunya (label yang sama selalu mendapat waktu yang sama). Untuk bobot tuntas, waktu dihitung dari label bobot tuntas ditambah cairan pengisi 20% (batas atas). Untuk cairan, dihitung dari isi bersih (mL) dengan massa jenis tertinggi produk itu, sehingga massa jenis yang diundi tidak membuat waktunya naik turun. Makin tinggi level, waktu untuk label yang sama makin ketat.
- **Tinggi isi sebanding berat**: kemasan penuh berarti isi mencapai ujung atas bagian bening (tepi jendela, bibir kaleng, atau leher botol), yaitu berat label +10% (minimal +1 g). Mulai level 66, isi sampai titik itu tumpah.
- Mulai level 61 kemasan bisa bocor (baru ketahuan setelah diisi), mulai level 66 isi berlebih bisa tumpah, dan mulai level 76 cairan tertentu merusak timbangan.
- **Kerusakan timbangan** (bocor = 50% dari biaya tumpah):

| Cairan | Bocor | Tumpah |
|---|---|---|
| Kecap (Lv 76) | Rusak ringan, Rp 1.000 | Rusak ringan, Rp 2.000 |
| Minyak (Lv 86) | Rusak ringan, Rp 2.000 | Rusak berat, Rp 4.000 |
| Air mineral (Lv 96) | Rusak berat, Rp 3.000 | Rusak fatal, Rp 6.000 |

  Bocor atau tumpah produk padat Rp 500 dan cairan lain Rp 1.000. Saat kejadian muncul kartu keterangan beserta ikon kerusakan, dan seluruh kotak area permainan berkedip transparan sebagai peringatan (ikut pengaturan Efek, tombol `P`).
- **Kalah** jika kepercayaan 0%, kas negatif 5 level berturut-turut, atau level 100 selesai dengan kas negatif.
- **Menang** jika level 100 selesai dengan kas positif.

Penjelasan lengkap dengan gambar ada di menu **Info** di dalam game (tombol `K`).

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
| Rekor | `H` | Tiga kolom (Mudah, Normal, Sulit): skor terbaik, level tertinggi, pangkat tertinggi, jumlah SEMPURNA dalam satu permainan, beserta nama pemegang rekornya. Tombol **Reset** (`R`) meminta pilihan tingkat (`1` `2` `3`), lalu konfirmasi "Apakah kamu yakin akan mereset rekor?" (Ya `Enter` / Tidak `Space`). Mereset satu tingkat juga mengosongkan Top Score tingkat itu. |
| Rapor Pemain | `R` | Statistik pemain (menurut nama) dari permainan utama: persentase takaran tepat (SEMPURNA), rata-rata selisih dari label, jumlah kurang dan berlebih, waktu habis dan kontaminasi, produk yang paling sering salah, dan satu saran latihan. |

Konfirmasi memakai `Enter` = Ya dan `Space` = Tidak. Di sub-menu (Simpan, Muat, Rekor, dan isi Credit) tombol **Kembali** dan `Esc` kembali ke daftar menu; `Esc` sekali lagi menutup menu.

### Info

Langsung membuka slide yang dipilih. Pintasan saat daftar tampil: `1` Tampilan Permainan, `2` Tombol Permainan (kontrol, bantuan, dan pintasan digabung), `3` Cara Bermain, `4` Kepercayaan dan Untung, `5` Skor dan Bonus, `6` Mode Latihan, `7` Produk, `8` Pangkat, `9` Aturan Khusus, `0` Menang dan Kalah. Urutan slide sama dengan urutan daftar ini. Di dalam slide: panah kiri dan kanan untuk pindah, `Esc` untuk keluar.

### Credit

Pintasan `1` sampai `7`: Tentang Game (versi dan tanggal rilis), Tujuan Game, Pencipta, Hak Cipta, Donasi (kode QR dan tautan Saweria), Terima Kasih, Kontak. Di dalam salah satu isi ada tombol **Kembali** (`Esc`) ke daftar Credit. Nomor WhatsApp di Kontak berupa tautan langsung ke `https://wa.me/6281334417788`.

### Cara kerja simpan

- Disimpan di peramban (`localStorage`), jadi per perangkat dan per peramban. Data hilang bila data situs dihapus atau memakai mode privat.
- Yang disimpan: level, skor, kas, kepercayaan, jumlah bantuan, rangkaian SEMPURNA, hitungan level kas negatif berturut-turut, kombo, nama pemain, tingkat kesulitan, dan jumlah SEMPURNA permainan itu.
- Simpanan otomatis dibuat setiap awal level baru. Simpan manual menyalin simpanan otomatis terakhir ke slot yang dipilih, jadi tidak pernah menyimpan di tengah penuangan (mencegah celah "simpan, tuang berisiko, muat ulang"). Simpan manual baru bisa dipakai setelah satu level selesai.
- Setelah Muat, level dimulai lagi dari awal level itu (kuis, tips, dan perkenalan produk mengikuti aturan level tersebut).
- Rekor dicatat terpisah untuk tiap tingkat kesulitan beserta nama pemain, dan Top Score di layar permainan mengikuti tingkat yang sedang dimainkan. Rekor tercatat selama pemain bermain bertahap level demi level, termasuk permainan hasil Muat (nama dan tingkat ikut tersimpan). Begitu pemain memakai menu Level untuk melompat ke level tertentu, rekor berhenti tercatat sampai permainan baru dimulai (rekor yang sudah tercatat sebelumnya tidak berubah). Penanda ini ikut tersimpan di slot simpanan. Latihan dan tantangan harian tidak masuk rekor.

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

Bobot tiap butir diundi acak dalam rentang berikut (dan massa jenis cairan diundi per ronde). Timbangan membaca 0,1 g.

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

| Jenis label | Sebelum Lv 31 | Lv 31 - 45 | Lv 46 - 70 | Lv 71 ke atas |
|---|---|---|---|---|
| Jumlah isi | 2 - 10 | 5 - 20 | 10 - 25 | 10 - 25 |
| Berat bersih | 10 - 50 g | 10 - 50 g | 25 - 75 g | 50 - 100 g |
| Bobot tuntas | - | - | 25 - 75 g | 50 - 100 g |
| Isi bersih (cairan) | - | - | - | 50 - 100 mL |

Berat bersih pada bobot tuntas = bobot tuntas + cairan pengisi (5 - 20% dari bobot tuntas), dibulatkan 1 g. Mode latihan memakai rentang sendiri (jumlah 5 - 10, berat 10 - 40 g, bobot tuntas 10 - 40 g, isi bersih 20 - 60 mL dengan massa jenis 1,111 g/mL).

Ukuran kemasan mengikuti label: label kecil = kemasan kecil, label besar = kemasan besar (cairan mengikuti label mL), dengan ukuran butiran tetap tiap produk.

Urutan produk: Tepung terigu diperkenalkan pada level 11 dan Keripik ubi (lebih sulit) pada level 26.

## Bagikan skor

Di layar akhir permainan, tombol **Bagikan** mengirim teks berikut beserta gambar kartu skor (judul game, avatar dan pangkat, skor, jumlah level selesai, kas, kemasan produk yang sudah dibuka):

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
| `Q` `W` `E` | Beli bantuan |
| `Esc` | Jeda, menutup menu, atau batal di dialog |
| `J` | Restart (minta konfirmasi) |
| `Del` | Reset dari awal (tanpa konfirmasi) |
| `L` | Pilih level (perlu password) |
| `M` `K` `N` | Menu Utama, Info, Credit |
| `A` `D` `S` `F` `G` `H` `R` | Menu Utama: Permainan Baru, Lanjutkan, Simpan, Muat, Latihan, Rekor, Rapor Pemain |
| `1`-`9`, `0` | Di menu Info: lompat ke slide. Di menu Credit: `1`-`7`. |
| `Home` | Kembali ke menu awal (konfirmasi: `Enter` = Ya, `Space` = Tidak) |
| `I` `O` `P` | Suara, Getar, Efek |

Tata letak dari atas: ikon Home dan judul, baris menu (Utama, Info, Credit), bar kepercayaan, area permainan, lalu bar waktu dengan tombol **Jeda** di kanannya. Tombol Level, Reset, dan Restart tidak lagi ada di bawah area permainan (Level dan Restart ada di menu Utama, Reset diganti Permainan Baru atau tombol `Del`).

Tampilan menyesuaikan perangkat. Di browser HP (layar sentuh, posisi potret) area permainan dibuat lebih tinggi (sekitar 1,2:1) sehingga timbangan, corong produk dan cairan pengisi, serta kemasan tampil lebih besar. Tombol bantuan di kanan dan tombol bulat Suara, Getar, Efek di kiri diperbesar 150% dan disusun vertikal rapi, semua tombol di bawah kotak permainan dibuat 140% lebih tinggi, dan kemasan sedikit lebih besar. Tampilan browser desktop tidak berubah.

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
