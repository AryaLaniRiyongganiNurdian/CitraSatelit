<p align="center"><img width="640" alt="Banner CitraSatelit" src="https://github.com/user-attachments/assets/ae69e584-e9ae-40be-922c-e0b16324f7a2"></p>
<h1 align="center">CitraSatelit</h1>
<p align="center">Laboratorium interaktif EuroSAT untuk pencarian citra berbasis konten, analisis multispektral, dan berbagi rahasia XOR.</p>
<p align="center"><a href="https://citrasatelit.blueisland-248683e9.indonesiacentral.azurecontainerapps.io">Aplikasi Web Azure</a> · <a href="https://colab.research.google.com/github/AryaLaniRiyongganiNurdian/CitraSatelit/blob/main/notebooks/citrasatelit.ipynb">Google Colab</a></p>

CitraSatelit memakai koleksi EuroSAT untuk mencari citra satelit yang mirip berdasarkan isinya. Program juga membagi sebuah citra menjadi beberapa *share* (bagian data) dan menggabungkannya kembali. Kedua proses bertemu pada percobaan C4b. Gabungan sebagian share dipakai sebagai gambar pencarian untuk melihat apakah ciri kelas sumber, misalnya hutan, masih bisa dikenali.

[Alur dan diagram](#alur) · [Tombol dan input](#kontrol) · [Rumus dan notasi](#matematika) · [Lokasi materi dan kode](#materi) · [Menjalankan lokal](#lokal) · [Cloud dan Colab](#cloud)

<a id="alur"></a>

## Alur kerja aplikasi

Buka CitraSatelit untuk menjelajahi koleksi EuroSAT atau masuk ke ruang kerja sesuai kebutuhan. React menangani interaksi di browser, sedangkan FastAPI menerima masukan, menjalankan operasi, dan mengirim hasil ke halaman yang sedang dibuka.

### 1. Beranda dan penjelajah citra

Cari citra EuroSAT berdasarkan ID atau kelas. Setelah memilih citra, pengguna bisa melihat warna alami, peta vegetasi (NDVI), atau peta air permukaan (NDWI). Warna alami memakai thumbnail RGB. Pratinjau NDVI dan NDWI tersedia jika piksel TIFF multispektral citra tersedia. [Penjelajah citra](frontend/src/components/hero-two-tracks.tsx) · [API citra dan pratinjau](src/api/routers/images.py) · [Fungsi spektral](src/core/spectral.py)

```mermaid
flowchart TD
    home["Buka beranda CitraSatelit"] --> search["Cari berdasarkan ID atau kelas"]
    search --> image["Pilih citra dari galeri"]
    image --> view{"Pilih tampilan"}
    view -->|Warna alami| rgb["Lihat citra RGB"]
    view -->|NDVI| vegetation["Lihat peta vegetasi"]
    view -->|NDWI| water["Lihat peta air permukaan"]
```

### 2. Pencarian citra dan klasifikasi Bayes

Di halaman CBIR, pilih panel sesuai tujuan. Pencarian menampilkan citra yang paling mirip beserta jaraknya dan menambahkan Precision@k jika kueri memiliki label EuroSAT. Klasifikasi Bayes menampilkan kelas prediksi dan probabilitas posterior. Panel evaluasi menyediakan hasil prahitung, pengujian konfigurasi secara langsung, dan perbandingan ukuran bin. [Halaman CBIR](frontend/src/pages/cbir.tsx) · [Panel Bayes](frontend/src/pages/cbir/bayes-panel.tsx) · [Panel evaluasi](frontend/src/pages/cbir/evaluation-panels.tsx) · [API CBIR](src/api/routers/cbir.py) · [API percobaan langsung](src/api/routers/live.py)

Pemilih citra di CBIR dan Berbagi Rahasia menerima citra galeri atau unggahan. Format unggahan yang didukung adalah JPG/PNG hingga 2 MiB dan TIFF 13 band bertipe `uint16` hingga 5 MiB. Unggahan disimpan sementara tanpa label EuroSAT. [Pemilih citra](frontend/src/components/image-picker.tsx) · [API unggahan](src/api/routers/images.py) · [Penyimpanan sementara](src/api/state.py)

```mermaid
flowchart TD
    page["Buka ruang kerja CBIR"] --> goal{"Pilih tujuan"}
    goal -->|Cari citra serupa| search["Pilih citra kueri, fitur, metrik, dan k"]
    search --> matches["Lihat daftar top-k dan jarak"]
    goal -->|Prediksi kelas| classify["Pilih citra kueri dan metode Bayes"]
    classify --> prediction["Lihat kelas prediksi dan posterior"]
    goal -->|Evaluasi pencarian| evaluate["Pilih konfigurasi dan jenis evaluasi"]
    evaluate --> report["Lihat hasil evaluasi atau perbandingan bin"]
```

### 3. Berbagi Rahasia dengan XOR

Pilih citra dan jumlah share untuk membuat sesi pembagian. Dari sesi itu, pengguna dapat melihat statistik share, menggabungkan share, mengunduhnya, atau menguji dampak perubahan share dan galat bit. Halaman yang sama menerima berkas share untuk rekonstruksi. Seluruh share utuh dari pembagian yang sama memulihkan citra seperti semula. Demo pemakaian ulang kunci XOR dan paritas RAID 5 memakai masukan sendiri. [Halaman Berbagi Rahasia](frontend/src/pages/sharing.tsx) · [Panel rekonstruksi](frontend/src/pages/sharing/reconstruction.tsx) · [Panel simulasi](frontend/src/pages/sharing/simulations.tsx) · [Panel demo XOR](frontend/src/pages/sharing/attack-tabs.tsx) · [API Berbagi Rahasia](src/api/routers/sharing.py)

```mermaid
flowchart TD
    page["Buka ruang kerja Berbagi Rahasia"] --> goal{"Pilih kegiatan"}
    goal -->|Bagi citra| prepare["Pilih citra, mode kanal, dan jumlah share"]
    prepare --> shares["Buat sesi pembagian dan lihat share"]
    shares --> combine["Gabungkan share dan lihat hasil rekonstruksi"]
    shares --> simulate["Jalankan simulasi dan lihat dampaknya"]
    shares --> download["Unduh share sebagai NPY atau PNG sesuai mode"]
    goal -->|Rekonstruksi dari berkas| upload["Unggah berkas share"]
    download --> upload
    upload --> result["Lihat hasil rekonstruksi dari berkas"]
    goal -->|Demo XOR| demo["Pilih demo pemakaian ulang kunci atau RAID 5"]
    demo --> outcome["Lihat hasil demo XOR"]
```

### 4. Lab Boolean

Pilih alat sesuai tugas. Lab dapat membuat tabel kebenaran dari ekspresi, memeriksa ekuivalensi dua ekspresi, memperlihatkan rangkaian pembentuk gerbang XOR, dan menyederhanakan SOP dari minterm pada peta Karnaugh 2–4 variabel. [Halaman Lab Boolean](frontend/src/pages/boolean.tsx) · [API Boolean](src/api/routers/boolean.py) · [Inti Boolean](src/core/boolean_lab.py)

```mermaid
flowchart TD
    page["Buka Lab Boolean"] --> tool{"Pilih alat"}
    tool -->|Ekspresi| expression["Masukkan ekspresi Boolean"]
    expression --> truth["Lihat tabel kebenaran, SOP kanonis, dan rangkaian"]
    tool -->|Pembuktian| compare["Masukkan dua ekspresi"]
    compare --> proof["Lihat hasil uji ekuivalensi dan contoh penyangkal jika ada"]
    tool -->|Gerbang XOR| xor["Buka demo gerbang XOR"]
    xor --> circuit["Lihat rangkaian dan verifikasi tabel kebenaran"]
    tool -->|K-Map| terms["Pilih jumlah variabel dan masukkan minterm"]
    terms --> sop["Lihat pengelompokan sel dan SOP minimal"]
```

### 5. Hasil percobaan C1–C4c

Buka menu **Percobaan** dan pilih salah satu pengujian. Aplikasi membaca hasil yang sudah disimpan oleh runner dan menampilkan parameter, grafik, tabel, serta temuan. [Halaman Percobaan](frontend/src/pages/experiments.tsx) · [API percobaan](src/api/routers/experiments.py) · [Runner percobaan](src/experiments/run_all.py)

```mermaid
flowchart TD
    page["Buka menu Percobaan"] --> choose["Pilih percobaan C1 sampai C4c"]
    choose --> available{"Hasil tersedia?"}
    available -->|Ya| show["Lihat parameter, grafik, tabel, dan temuan"]
    available -->|Tidak| missing["Lihat informasi ketersediaan hasil"]
```

| Percobaan | Masukan dan proses | Hasil | Lokasi kode di GitHub |
| --- | --- | --- | --- |
| C1 · Jumlah bin | Ubah jumlah bin dan jalankan CBIR. | Presisi, dimensi fitur, dan waktu. | [Uji jumlah bin dan ukur waktu (12–26)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c1_bins.py#L12-L26) |
| C2 · Metode pencarian dan klasifikasi | Uji tiga metrik histogram RGB dan Euclidean pada MLE. Bandingkan juga klasifikasi k-NN, GNB, dan Bayes diskret. | Presisi untuk pencarian, akurasi klasifikasi, serta matriks kebingungan terpilih. | [Bandingkan metrik dan k-NN (9–19)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c2_metrics.py#L9-L19)<br>[Bandingkan GNB dan Bayes diskret (21–41)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c2_metrics.py#L21-L41) |
| C3 · Galat bit | Balik bit pada satu atau dua share untuk citra 8 dan 16 bit. | Selisih empiris terhadap teori, distribusi galat pertama, dan batas Chebyshev. | [Balik bit dan hitung galat (11–21)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c3_bitflip.py#L11-L21)<br>[Bandingkan galat dengan teori (24–54)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c3_bitflip.py#L24-L54) |
| C4a · Modalitas | Bandingkan fitur warna, spasial, MLE, dan multispektral pada kelas tutupan vegetasi yang mirip. | Presisi dan akurasi per konfigurasi serta matriks kebingungan terbaik. | [Pilih kelas dan bandingkan modalitas (5–22)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c4a_modalities.py#L5-L22) |
| C4b · Share parsial | Bentuk 2, 3, 4, atau 8 share. Uji gabungan parsial dan lengkap dengan CBIR serta ubah satu piksel share. | Presisi, statistik share, dan dampak perubahan piksel. | [Uji CBIR dan statistik share (23–38)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c4b_partial_shares.py#L23-L38)<br>[Uji perubahan satu piksel (39–42)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c4b_partial_shares.py#L39-L42) |
| C4c · Kompleksitas | Ubah ukuran koleksi. Ukur waktu top-k CBIR dan jumlah perbandingan pencarian ID eksak. | Waktu per kueri dan rata-rata perbandingan empiris serta teoretis. | [Ukur waktu top-k dan hitung perbandingan ID (7–25)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c4c_complexity.py#L7-L25) |

### 6. Inspektor Matematika

Tinjau langkah terakhir yang dikirim dari CBIR, Berbagi Rahasia, atau Lab Boolean. Untuk mencoba XOR secara langsung, pilih citra, koordinat piksel, kanal, dan jumlah share. Inspektor menampilkan nilai biner piksel, share, dan hasil penggabungan. [Halaman Inspektor](frontend/src/pages/inspector.tsx) · [Tampilan langkah perhitungan](frontend/src/components/inspector-view.tsx) · [API XOR piksel](src/api/routers/inspector.py)

```mermaid
flowchart TD
    page["Buka Inspektor Matematika"] --> source{"Pilih sumber perhitungan"}
    source -->|Operasi dari ruang kerja| steps["Buka langkah terakhir yang dikirim"]
    steps --> values["Lihat rumus, nilai, dan tabel"]
    source -->|Demo XOR piksel| pixel["Pilih citra, koordinat, kanal, dan jumlah share"]
    pixel --> recon["Lihat nilai biner, share, dan hasil rekonstruksi"]
```

<a id="kontrol"></a>

## Panduan tombol dan input

Nama pada kolom pertama mengikuti tulisan di aplikasi. Untuk tombol bergambar, gunakan nama di samping ikon dalam tabel. Tombol hitung biasanya menjadi nonaktif sementara permintaan sedang diproses. Panduan ini mengikuti [antarmuka versi d4e4022](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/tree/d4e4022/frontend/src).

**Langsung ke panel**

[Navigasi dan beranda](#kontrol-1) · [Penjelajah Citra di Beranda](#kontrol-2) · [Pemilih citra bersama](#kontrol-3) · [CBIR · Pencarian](#kontrol-4) · [CBIR · Evaluasi dan percobaan langsung](#kontrol-5) · [CBIR · Klasifikasi Bayes](#kontrol-6) · [Berbagi Rahasia · Pembagian, rekonstruksi, dan berkas](#kontrol-7) · [Berbagi Rahasia · Perubahan share, keamanan, dan bit-flip](#kontrol-8) · [Berbagi Rahasia · Demo XOR](#kontrol-9) · [Lab Boolean · Editor, pembuktian, dan gerbang](#kontrol-10) · [Lab Boolean · Peta Karnaugh](#kontrol-11) · [Percobaan](#kontrol-12) · [Inspektor Matematika dan kontrol bersama](#kontrol-13)

<a id="kontrol-1"></a>

### Navigasi dan beranda

| Tombol atau tautan | Apa yang terjadi saat dipilih |
|---|---|
| **CITRASATELIT**, **Beranda**, **Kembali ke Beranda** | Membuka halaman awal. Logo bisa dipilih di bagian atas dan bawah. **Kembali ke Beranda** tersedia jika alamat halaman tidak ditemukan. |
| **Lewati ke konten** | Melompat ke isi utama halaman, terutama berguna saat menggunakan papan ketik. |
| **CBIR**, **Buka CBIR**, **Mulai dari CBIR**, **Buka katalog citra** | Membuka ruang pencarian gambar. Di sana pengguna memilih gambar contoh dan cara membandingkannya. |
| **Berbagi Rahasia**, **Uji pembagian rahasia** | Membuka ruang untuk memecah dan menggabungkan bagian data citra. |
| **Lab Boolean** | Membuka alat untuk menguji dan menyederhanakan rumus logika. |
| **Percobaan**, **Baca hasil percobaan**, **Hasil percobaan** | Membuka hasil pengujian C1 sampai C4c. |
| **Inspektor Matematika**, **Inspektor matematika** | Membuka halaman langkah perhitungan. |
| **Jelajahi citra**, **Jelajahi citra EuroSAT**, **Gulir untuk menjelajah** pada isi Beranda | Menggulir ke Penjelajah Citra pada halaman yang sama. **Jelajahi citra** di bagian bawah situs membuka halaman CBIR. |
| Kartu **Temukan citra serupa.**, **Bagi citra, satukan kembali.**, **Uji logika di balik citra.** | Berturut-turut membuka CBIR, Berbagi Rahasia, dan Lab Boolean. Seluruh kartu dapat dipilih. |
| Langkah **Pilih citra**, **Pilih metode**, **Periksa hasil** | Berturut-turut membuka CBIR, Berbagi Rahasia, dan Inspektor Matematika. |
| **Buka Google Colab** | Membuka notebook proyek di tab baru. Di Colab, **Runtime → Jalankan semua** menjalankan sel notebook secara berurutan. |

<a id="kontrol-2"></a>

### Penjelajah Citra di Beranda

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Cari ID atau kelas citra** | Ketik sebagian ID atau nama kelas, misalnya **Forest**. Daftar **Citra galeri** menyaring kecocokan dari galeri yang dimuat. Pencarian juga menerima label kelas bahasa Indonesia. |
| **Jalur eksplorasi** | Pilih **Pencarian citra** atau **Berbagi rahasia**. Pilihan ini mengatur keterangan dan tujuan **Buka ruang kerja**. |
| **Citra galeri** | Pilih ID hasil saringan, atau **Citra referensi** untuk gambar contoh. Untuk kembali ke referensi, kosongkan pencarian, pilih referensi, lalu tekan **Tampilkan**. |
| **Tampilan spektral** | Pilih **Warna alami** untuk RGB, **NDVI** untuk vegetasi, atau **NDWI** untuk air permukaan. Peta indeks memerlukan data multispektral pada citra galeri. |
| **Tampilkan** | Terapkan ID dan tampilan yang dipilih, lalu kembalikan pembesaran ke 1×. Jika hanya mengetik kata pencarian, aplikasi memakai hasil pertama yang cocok. Jika tak ada kecocokan, aplikasi menampilkan pesan. |
| **Buka ruang kerja** | Pindah ke halaman sesuai **Jalur eksplorasi**. Pilih citra kerja di halaman tujuan. |
| **Perbesar citra** (+), **Perkecil citra** (−) | Ubah pembesaran pratinjau sebesar 0,25× per klik, dari 1× sampai 2,5×. |
| **Buka citra penuh**, **Tutup dialog** (×) | Buka gambar dalam jendela yang lebih besar, lalu tutup untuk kembali ke Beranda. |

<a id="kontrol-3"></a>

### Pemilih citra bersama

Kotak pemilih yang sama muncul di **CBIR**, **Berbagi Rahasia**, dan tab **XOR piksel** di Inspektor. Di Beranda, gunakan kotak pencarian pada tabel sebelumnya.

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Filter kelas** | Pilih **Semua kelas** atau satu kategori. Galeri kembali ke halaman pertama untuk pilihan itu. |
| **Unggah citra** | Pilih satu JPG/JPEG/PNG hingga 2 MiB, atau TIF/TIFF 13 lapisan berisi bilangan bulat 16 bit tanpa tanda hingga 5 MiB. Berkas yang diterima menjadi citra terpilih. Unggahan tidak memiliki label kelas EuroSAT untuk penilaian Precision@k. |
| Gambar kecil dengan **ID citra** | Klik gambar untuk menjadikannya kueri atau sumber operasi. Tanda **MS** pada kartu menunjukkan tersedianya data multispektral (beberapa lapisan pengukuran cahaya). |
| **Halaman galeri sebelumnya** (‹), **Halaman galeri berikutnya** (›) | Berpindah satu halaman, maksimal 25 gambar per halaman. Panah dinonaktifkan ketika batas awal atau akhir tercapai. |

<a id="kontrol-4"></a>

### CBIR | Pencarian

Tautan **Pencarian**, **Evaluasi**, **Percobaan langsung**, dan **Bayes** di bagian atas melompat ke panel terkait. Untuk mencoba pencarian, pilih citra, gunakan **RGB**, **32** bin, **Chi-square**, **5** hasil, lalu klik **Cari citra serupa**.

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Mode fitur** | Pilih ciri yang mewakili gambar. Pilihan yang membutuhkan data multispektral dinonaktifkan untuk citra tanpa data tersebut. Arti kesepuluh pilihan ada di tabel berikut. |
| **Jumlah bin** | Pilih 8, 16, 32, 64, 128, atau 256 kelompok intensitas per lapisan. Lebih banyak bin berarti lebih banyak rentang warna yang dibedakan. Kontrol aktif pada mode histogram. |
| **Metrik** | Pilih **Euclidean** (jarak dari selisih komponen), **Chi-square** (selisih kuadrat yang dibobot dengan jumlah kedua komponen), atau **Irisan histogram** (banyaknya distribusi yang bertumpang tindih). Mode momen memakai Euclidean secara otomatis. |
| **Jumlah hasil (k)** | Isi bilangan bulat mulai 1, misalnya 5 untuk lima gambar teratas. Jika kandidat lebih sedikit, hasil yang tersedia saja ditampilkan. |
| **Basis data** | **Semua citra** memakai seluruh koleksi pembanding. **Data latih** membatasi pencarian ke bagian data latih. Citra kueri dalam koleksi dikeluarkan dari kandidat. |
| **Cari citra serupa** | Setelah citra dan mode yang sesuai dipilih, hitung ciri dan urutkan kandidat. Hasil memuat ID, kelas, jarak, dan Precision@k jika kelas kueri diketahui. |
| **Kanal fitur** | Setelah hasil ekstraksi histogram tersedia, pilih lapisan yang ingin dilihat. Grafik histogram, tabel momen dan MLE, serta pemeriksaan MGF beralih ke lapisan itu. |

| Pilihan Mode fitur | Yang dibandingkan |
|---|---|
| **Keabuan** | Sebaran terang-gelap gambar. |
| **RGB** | Sebaran nilai merah, hijau, dan biru. |
| **HSV** | Sebaran jenis warna, kejenuhan, dan kecerahan. |
| **13 band** | Histogram pada 13 lapisan pengukuran satelit. |
| **NDVI dan NDWI** | Histogram indeks vegetasi dan indeks air. |
| **13 band dan indeks** | Gabungan histogram 13 lapisan satelit dengan dua indeks tadi. |
| **Grid 2 × 2** | Membagi gambar menjadi 4 petak, lalu merangkum warna pada tiap petak. |
| **Grid 4 × 4** | Membagi gambar menjadi 16 petak, lalu merangkum warna pada tiap petak. |
| **MLE RGB** | Rata-rata dan simpangan baku setiap lapisan RGB. |
| **MLE multispektral** | Rata-rata dan simpangan baku pada setiap lapisan multispektral. |

<a id="kontrol-5"></a>

### CBIR | Evaluasi dan percobaan langsung

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Tampilkan evaluasi** | Ambil hasil yang sudah tersimpan untuk kombinasi mode, metrik, dan jumlah bin yang aktif. Jumlah kueri dan k pada hasil mengikuti pengujian tersimpan. |
| **Lihat kombinasi yang tersedia** | Jika konfigurasi belum dihitung dan server menyediakan daftar alternatif, buka atau tutup daftar itu. Gunakan pengaturan pencarian untuk memilih kombinasi yang dituju. |
| **Citra latih per kelas** | Geser untuk menentukan banyak gambar pembanding tiap kelas pada pengujian langsung. Bawaan 30, rentang 5 sampai maksimum yang diizinkan server (paling banyak 60). |
| **Citra uji per kelas** | Geser untuk menentukan banyak kueri tiap kelas. Bawaan 5, dari 1 sampai maksimum server (paling banyak 10). |
| **Uji CBIR langsung** | Jalankan pencarian pada sampel latih dan uji. Lihat presisi per kelas, presisi makro, akurasi k-NN, serta matriks kelas asli dan prediksi. Setelah aktif, perubahan parameter memperbarui hasil setelah jeda singkat. |
| **Bandingkan jumlah bin** | Jalankan pengujian pada semua ukuran bin yang didukung dan tampilkan grafik beserta dimensi, presisi makro, serta waktu pencarian per kueri. Tersedia untuk mode histogram. |

<a id="kontrol-6"></a>

### CBIR | Klasifikasi Bayes

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| Tab **Bayes diskret** | Buka prediksi berdasarkan satu ciri yang dibagi menjadi kelompok nilai. |
| **Bukti** | Pilih **Rata-rata keabuan**, **Rata-rata NDVI**, atau **Rata-rata NDWI** sebagai dasar prediksi. Pilihan indeks memerlukan data multispektral. |
| **Tingkat kuantisasi** | Masukkan banyak kelompok nilai bukti, 4–16. Bawaan 8. |
| **Alpha Laplace** | Isi angka positif, bawaan 1. Tambahan hitungan ini memberi peluang pada kelompok yang belum muncul dalam kelas tertentu pada data latih. |
| **Hitung Bayes diskret** | Setelah memilih citra, tampilkan kelas prediksi dan tabel peluang awal, peluang bukti dalam kelas, peluang gabungan, serta peluang akhir tiap kelas. |
| Tab **Gaussian Naive Bayes** | Buka prediksi dari beberapa ciri numerik sekaligus. |
| **Fitur Gaussian** | Pilih **MLE RGB**, **Grid 2 × 2**, **Grid 4 × 4**, atau **MLE multispektral**. Pilihan terakhir memerlukan citra multispektral. |
| **Hitung Gaussian Naive Bayes** | Jalankan metode dengan ciri terpilih. Hasil memuat prediksi dan peluang tiap kelas. |

<a id="kontrol-7"></a>

### Berbagi Rahasia | Pembagian, rekonstruksi, dan berkas

Tautan **Pembagian**, **Unduh dan unggah**, dan **Demo XOR** menuju panel masing-masing. Tautan **Galeri share**, **Rekonstruksi**, **Perubahan share**, **Keamanan**, dan **Bit-flip** muncul setelah ada sesi pembagian aktif. Share adalah bagian data citra, sedangkan sesi adalah satu kegiatan pembagian beserta hasilnya.

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Jumlah share** | Isi banyak bagian yang ingin dibuat, 2–8. Bawaan 3. Untuk contoh (3,3), gunakan 3 bagian. |
| **Mode band** | Pilih **Keabuan** (terang-gelap), **RGB** (tiga warna), **Satu band** (satu lapisan pengukuran), atau **13 band multispektral** (seluruh lapisan). Dua pilihan terakhir memerlukan citra multispektral. |
| **Indeks band** | Muncul pada **Satu band**. Pilih nomor dan nama lapisan, misalnya **3 · B04**. Nomor dimulai dari 0. |
| **Seed** | Angka awal pembangkit bilangan acak untuk mengulang contoh dengan pengaturan yang sama. Nilai awal formulir 42. Kosongkan untuk memakai bawaan server. |
| **Bagi citra** | Pilih citra sumber lebih dulu. Tombol membuat sesi baru dan menampilkan bagian-bagiannya, statistik, serta pemeriksaan pemulihan lengkap. |
| **Buat ulang sesi** | Saat sesi kedaluwarsa, buat sesi baru memakai citra dan parameter terakhir. |
| **Lihat histogram**, **Tutup histogram** | Buka atau sembunyikan grafik sebaran intensitas pada kartu share yang dipilih. |
| Kotak **Share 1**, **Share 2**, dan seterusnya pada **Pilih subset share** | Centang bagian yang ingin digabungkan. Awalnya semua dicentang. Coba hilangkan satu centang untuk melihat gabungan parsial. |
| **Rekonstruksi dari pilihan** | Gabungkan bagian yang dicentang dengan XOR dan tampilkan hasil serta ukurannya. Minimal satu bagian harus dipilih. |
| **PNG** / **Unduh PNG Share …** | Unduh bagian pada baris itu sebagai gambar jika tautan PNG tersedia. |
| **NPY** / **Unduh NPY Share …** | Unduh bagian pada baris itu sebagai berkas data NumPy. Untuk 13 lapisan gunakan NPY agar semua lapisan tersimpan. |
| **Berkas share PNG atau NPY (2–8)** | Pilih sekaligus 2–8 berkas bagian yang ingin digabungkan, dengan bentuk dan tipe data yang sesuai. Untuk memulihkan gambar asli, gunakan seluruh bagian utuh dari pembagian yang sama. |
| **Bandingkan dengan citra sumber sesi** | Centang untuk membandingkan hasil unggahan dengan citra sumber dan menampilkan ukuran seperti MSE. Tersedia saat referensi sumber sesi ada pada mode keabuan, RGB, atau 13 band. |
| **Rekonstruksi unggahan** | Gabungkan berkas yang dipilih. Tombol aktif setelah jumlah dan ekstensi berkas memenuhi syarat. Bisa digunakan tanpa membuat sesi pembagian baru. |

<a id="kontrol-8"></a>

### Berbagi Rahasia | Perubahan share, keamanan, dan bit-flip

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Share yang diubah** | Pilih satu bagian sesi sebagai sasaran perubahan simulasi. |
| **Jenis perubahan** | **Satu piksel** membalik satu posisi bit pada piksel pilihan. **Blok piksel** mengubah area persegi. **Bit-flip acak** membalik bit secara acak pada share yang dipilih. Pilihan menentukan kolom berikutnya yang muncul. |
| **Koordinat x** | Untuk satu piksel atau blok, isi posisi mendatar (kolom), dari 0 sampai lebar citra dikurangi 1. Untuk blok, ini kolom awal. |
| **Koordinat y** | Isi posisi vertikal (baris), dari 0 sampai tinggi citra dikurangi 1. Untuk blok, ini baris awal. |
| **Indeks bit** | Pada **Satu piksel**, isi posisi bit mulai 0 (bobot 1). Untuk data 8 bit, pilih 0–7. Kosongkan untuk membalik bit tertinggi. |
| **Lebar blok (piksel)** | Pada **Blok piksel**, isi panjang sisi area, minimal 1, bawaan 4. Blok mulai dari koordinat pilihan dan dibatasi tepi citra. |
| **Peluang bit dibalik** | Pada **Bit-flip acak**, isi peluang 0–1. Contohnya 0,01 berarti tiap bit punya peluang 1% untuk dibalik. |
| **Simulasikan perubahan** | Terapkan perubahan pada salinan share lalu gabungkan. Bandingkan pratinjau bagian yang diubah, citra hasil, dan gambar selisih. |
| **Sertakan CBIR pada subset** | Centang untuk ikut mencari gambar serupa dari gabungan bagian dan menghitung presisinya terhadap kelas asli. Tersedia untuk citra dengan label kelas. |
| **Uji keamanan** | Bandingkan bagian awal dan akhir dalam beberapa ukuran gabungan hingga gabungan lengkap. Hasil mencakup ukuran sebaran, keseragaman, korelasi, MSE, dan, jika dicentang, CBIR. |
| **Peluang fokus** | Pada panel Bit-flip, geser peluang yang akan diperiksa lebih rinci, dari 0,0005 sampai 0,5. Bawaan 0,01. Ini peluang per bit. |
| **Share rusak** | Geser untuk memilih berapa bagian yang terkena gangguan pada tiap ulangan, dari 1 sampai jumlah share sesi. |
| **Ulangan** | Geser untuk menentukan banyak pengulangan setiap kondisi, 1–30. Bawaan 30. |
| **Jalankan percobaan bit-flip** | Bandingkan simulasi dengan teori melalui grafik galat, posisi piksel salah pertama, dan batas Chebyshev. Setelah diaktifkan, perubahan penggeser memperbarui pengujian setelah jeda singkat. |

<a id="kontrol-9"></a>

### Berbagi Rahasia | Demo XOR

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Citra pertama** | Pilih gambar pertama untuk demo kunci atau blok pertama untuk demo paritas. |
| **Citra kedua** | Pilih gambar berbeda dengan ukuran yang sama. Jika pasangan belum tersedia, ganti citra pertama. |
| Tab **Penggunaan ulang kunci** | Buka contoh dua gambar yang disamarkan dengan kunci yang sama. |
| **Jalankan demo kunci** | Dengan pasangan gambar terpilih, tampilkan contoh biner serta perbandingan XOR dari dua hasil penyamaran dengan XOR dari dua gambar sumber. |
| Tab **Paritas RAID-5** | Buka contoh pemulihan satu blok data dengan paritas (blok cadangan yang dihitung memakai XOR). |
| **Citra ketiga (opsional)** | Pilih **Dua blok data** untuk memakai dua gambar, atau tambahkan gambar ketiga yang memenuhi syarat bila tersedia. |
| **Blok hilang** | Tentukan blok mana yang dianggap hilang. Pilihan mengikuti dua atau tiga gambar yang dipakai. |
| **Pulihkan blok** | Hitung paritas, pulihkan blok terpilih dari blok tersisa, lalu lihat hasil dan pemeriksaan kesamaannya dengan sumber. |

<a id="kontrol-10"></a>

### Lab Boolean | Editor, pembuktian, dan gerbang

Tautan **Ekspresi dan pembuktian**, **Peta Karnaugh**, **Bukti aljabar**, dan **Gerbang XOR** menggulir ke panel masing-masing. Tombol contoh mengisi kedua ruas. Setelah memilih contoh, gunakan tombol hitung atau uji untuk melihat hasilnya.

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Ekspresi kiri** | Ketik rumus dengan variabel satu huruf, misalnya `ab'+a'b`. Ini rumus yang dibuat tabel kebenarannya. Huruf berdampingan seperti `ab` berarti AND. |
| **Ekspresi kanan** | Ketik pembanding, misalnya `a^b`. Kedua ruas diperlukan untuk uji ekuivalensi. |
| Contoh **XOR** | Isi kiri `ab'+a'b` dan kanan `a^b` untuk membandingkan dua penulisan XOR. |
| **Penyerapan** | Isi `a+a'b` dan `a+b` untuk mencoba penyederhanaan. |
| **De Morgan (OR)** | Isi `(a+b)'` dan `a'b'` untuk menguji negasi OR. |
| **De Morgan (AND)** | Isi `(ab)'` dan `a'+b'` untuk menguji negasi AND. |
| **Dualitas** | Isi `a(a'+b)` dan `ab` untuk mencoba identitas dan bentuk dualnya. |
| **' NOT** / **Sisipkan NOT** | Sisipkan tanda prima pada kolom terakhir yang aktif. Contoh `a'` berarti kebalikan dari a. |
| **+ OR** / **Sisipkan OR** | Sisipkan tanda tambah pada posisi kursor. Contoh `a+b` bernilai 1 jika minimal satu masukan bernilai 1. |
| **^ XOR** / **Sisipkan XOR** | Sisipkan simbol `^`. Contoh `a^b` bernilai 1 jika kedua masukan berbeda. |
| **Hitung tabel kebenaran** | Hitung ekspresi kiri untuk semua kombinasi masukan. Hasil mencakup tabel, minterm (baris bernilai 1), SOP kanonis (OR dari suku AND), dan rangkaian. |
| **Uji ekuivalensi dan dualitas** | Bandingkan kedua ruas di semua baris, tampilkan bentuk dual, dan berikan contoh masukan penyangkal jika hasilnya berbeda. Bukti aljabar ditampilkan bila tersedia di katalog. |
| **Identitas (… bukti)** | Pada panel bukti aljabar, pilih persamaan dari katalog untuk membaca langkah dan alasan setiap langkah. |
| **Gunakan di editor** | Salin kedua ruas identitas terpilih ke editor dan pindah ke bagian ekspresi. |
| **Tampilkan gerbang XOR** | Tampilkan definisi XOR, rangkaian penyusunnya, tabel kebenaran, dan hasil verifikasi. |

<a id="kontrol-11"></a>

### Lab Boolean | Peta Karnaugh

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Jumlah variabel** | Pilih 2, 3, atau 4 variabel. Mengganti jumlah variabel membuat peta baru dengan pilihan minterm kosong. |
| **Minterm …** (setiap sel bernomor m) | Klik satu sel untuk menukar nilainya dari 0 ke 1 atau sebaliknya. Kelompok dan rumus sederhana dihitung ulang otomatis. |
| **Preset mayoritas** | Isi contoh 3 variabel dengan minterm 3, 5, 6, dan 7. Keluaran 1 ketika minimal dua masukan bernilai 1. |
| **Preset lipatan tepi** | Isi contoh 4 variabel dengan minterm 0, 2, 8, dan 10. Sel di tepi berlawanan peta dapat masuk ke kelompok yang sama. |
| **Kosongkan minterm** | Matikan semua sel terpilih dengan tetap memakai jumlah variabel saat ini. |
| **Lihat semua implikan prima (…)** | Buka atau tutup daftar kelompok maksimal yang sah beserta minterm anggotanya dan informasi lipatan tepi. Daftar ini mencakup kandidat untuk penyederhanaan. |
| **Coba lagi** | Muncul jika perhitungan peta gagal. Jalankan ulang dengan pilihan saat ini. |

<a id="kontrol-12"></a>

### Percobaan

| Tab atau kontrol | Hasil yang dibuka |
|---|---|
| **C1** | Pengaruh jumlah bin terhadap presisi, dimensi ciri, dan waktu pencarian. |
| **C2** | Perbandingan ukuran kemiripan dan metode klasifikasi. |
| **C3** | Perbandingan galat bit dari simulasi dan teori. |
| **C4a** | Perbandingan jenis ciri pada kelas vegetasi. |
| **C4b** | Statistik dan hasil pencarian pada gabungan share parsial serta lengkap. |
| **C4c** | Waktu pencarian gambar dan jumlah perbandingan saat mencari ID. |
| **Parameter percobaan** | Buka atau tutup rincian konfigurasi jika tersedia. Tab menampilkan hasil tersimpan, sehingga membuka parameter cukup untuk membaca pengaturan pengujian tersebut. |

<a id="kontrol-13"></a>

### Inspektor Matematika dan kontrol bersama

| Tombol atau input | Cara memakai dan hasilnya |
|---|---|
| **Buka Math Inspector** | Pada CBIR, Berbagi Rahasia, atau Lab Boolean, buka panel samping berisi langkah hitung terakhir dari ruang kerja tersebut. Jalankan perhitungan lebih dahulu untuk mengisi panel. |
| **Buka halaman penuh** | Dari panel samping, buka halaman Inspektor dengan sumber yang sama. |
| **Tutup dialog** (×) | Tutup panel samping dan kembali ke ruang kerja. Tombol serupa juga menutup citra penuh di Beranda. |
| Tab **CBIR**, **Berbagi Rahasia**, **Lab Boolean** | Beralih ke langkah terakhir yang dikirim ruang kerja terpilih dalam sesi saat ini. |
| **Buka CBIR**, **Buka Berbagi Rahasia**, **Buka Lab Boolean** pada panel kosong | Buka ruang kerja terkait agar pengguna dapat menjalankan perhitungan. |
| Judul langkah pada **Langkah perhitungan terakhir** | Klik judul untuk membuka atau menutup penjelasan, rumus, substitusi angka, tabel, atau grafik yang tersedia pada langkah itu. Langkah pertama terbuka secara awal. |
| Tab **XOR piksel** | Buka pemilih citra dan formulir untuk memeriksa nilai satu titik gambar. |
| **Koordinat x** | Pilih kolom piksel, mulai 0 sampai lebar gambar dikurangi 1. |
| **Koordinat y** | Pilih baris piksel, mulai 0 sampai tinggi gambar dikurangi 1. |
| **Kanal piksel** | Pilih **Keabuan**, **Merah (R)**, **Hijau (G)**, atau **Biru (B)**. Jika citra punya data multispektral, tersedia pula nama lapisan satelit. |
| **Jumlah share** | Tentukan jumlah bagian untuk nilai piksel itu. Pilih 2–8, bawaan 3. |
| **Seed** | Isi bilangan bulat nonnegatif untuk mengulangi contoh dengan pilihan sama. Kosongkan untuk memakai bawaan server. |
| **Hitung XOR piksel** | Pilih gambar terlebih dahulu. Tampilkan nilai piksel, nilai setiap share dalam desimal dan biner, hasil XOR, dan pemeriksaan apakah nilainya kembali sama. |
| Panah atas/bawah pada daftar pilihan panjang | Gulir daftar untuk menemukan opsi, lalu klik nama opsi untuk memilihnya. |
| **Gulir diagram rangkaian** / **Gulir matriks** | Geser area diagram atau matriks saat isinya lebih lebar dari layar. Arahkan penunjuk ke batang atau titik grafik untuk membaca nilainya. |

<a id="matematika"></a>

## Rumus dan notasi per fitur

### Peta fitur

| Menu | Yang dapat dilakukan |
|---|---|
| Beranda dan Penjelajah Citra | Cari gambar berdasarkan ID atau kelas. Pilih tampilan warna alami, vegetasi, atau air permukaan. |
| CBIR (pencarian berdasarkan isi gambar) | Pilih gambar dari galeri atau unggah berkas, pilih ciri dan ukuran kemiripan, lihat peringkat serta rincian ciri, klasifikasikan dengan Bayes, buka hasil evaluasi, atau jalankan percobaan langsung dan bandingkan jumlah bin. |
| Berbagi Rahasia | Buat share, lihat statistiknya, gabungkan bagian yang dipilih, unduh atau unggah kembali berkas, ubah satu piksel atau blok, simulasikan galat bit, uji gabungan parsial, serta buka demo kunci berulang dan paritas RAID 5. |
| Lab Boolean | Susun tabel kebenaran dan SOP, bandingkan ekspresi, periksa bukti aljabar dan bentuk dual, lihat rangkaian XOR, serta sederhanakan fungsi dengan peta Karnaugh. |
| Percobaan | Lihat parameter, tabel, grafik, dan hasil pengujian C1, C2, C3, C4a, C4b, dan C4c. |
| Inspektor Matematika | Lihat langkah perhitungan terakhir dari CBIR, Berbagi Rahasia, atau Lab Boolean. Pilih satu posisi piksel untuk mengikuti proses XOR dalam bilangan biner. |

### Cara membaca rumus

Huruf yang sama dapat dipakai kembali pada fitur lain. Setiap tabel di bawah memberi arti sesuai rumus yang berada tepat di atasnya.

| Notasi | Cara membaca |
|---|---|
| $\sum$ | Jumlahkan semua suku pada rentang yang ditunjukkan. |
| $\prod$ | Kalikan semua faktor pada rentang yang ditunjukkan. |
| $x_i$ | Nilai pada urutan atau posisi ke-$i$. |
| $\hat x$ | Taksiran atau hasil pemulihan, sesuai konteks. |
| $\bar x$ | Rata-rata dari kumpulan nilai $x$. |
| $\sqrt{x}$ | Akar kuadrat dari $x$. |
| $\lfloor x\rfloor$ | Bulatkan $x$ ke bawah ke bilangan bulat. |
| $\lvert x\rvert$ | Nilai mutlak (besar nilai tanpa memperhatikan tandanya). |
| $P(A\mid B)$ | Peluang kejadian $A$ jika $B$ diketahui terjadi. |
| $E(X)$ | Nilai harapan (rata-rata teoretis) dari besaran acak $X$. |
| $\approx$, $\le$, $\ge$ | Berturut-turut berarti mendekati, kurang dari atau sama dengan, dan lebih dari atau sama dengan. |

### 1. Penjelajah Citra | NDVI dan NDWI

RGB menampilkan warna merah, hijau, dan biru. Jika data multispektral tersedia (beberapa lapisan pengukuran cahaya pada lokasi yang sama), pengguna juga dapat menampilkan vegetasi atau air. Kedua rumus dihitung per piksel.

$$
\mathrm{NDVI}=\frac{B08-B04}{B08+B04},\qquad
\mathrm{NDWI}=\frac{B03-B08}{B03+B08}.
$$

| Notasi | Arti |
|---|---|
| $\mathrm{NDVI}$ | Indeks vegetasi untuk menonjolkan tumbuhan. |
| $\mathrm{NDWI}$ | Indeks air versi McFeeters untuk menonjolkan air permukaan. |
| $B03$ | Nilai pantulan cahaya hijau. |
| $B04$ | Nilai pantulan cahaya merah. |
| $B08$ | Nilai pantulan inframerah dekat (cahaya di luar jangkauan mata manusia). |
| $[-1,1]$ | Rentang hasil indeks. Program menetapkan hasil 0 jika penyebutnya 0. |

### 2. CBIR | Dari piksel menjadi daftar gambar serupa

#### 2.1 Histogram dan PMF

Histogram menghitung banyak piksel dalam setiap *bin* (kelompok intensitas). PMF (fungsi massa probabilitas) menyatakan proporsi piksel dalam setiap kelompok. Rumus pertama berlaku untuk nilai yang sudah berada pada skala 8 bit.

$$
j=\left\lfloor\frac{vB}{256}\right\rfloor,\qquad
p_j=\frac{h_j}{N},\qquad \sum_{j=0}^{B-1}p_j=1.
$$

| Notasi | Arti |
|---|---|
| $v$ | Nilai intensitas satu piksel dalam satu lapisan data, dari 0 sampai 255. |
| $256$ | Banyak nilai yang mungkin pada skala 8 bit. |
| $B$ | Jumlah bin yang dipilih. |
| $j$ | Nomor bin, mulai dari 0 sampai $B-1$. |
| $h_j$ | Banyak piksel di bin ke-$j$. |
| $N$ | Banyak piksel dalam satu lapisan. Pada gambar 64 × 64 ada 4.096 piksel. |
| $p_j$ | Peluang bahwa satu piksel yang dipilih acak berada pada bin ke-$j$. |
| $1$ | Total peluang dari seluruh bin. |
| $3B$ | Banyak komponen ciri untuk RGB. Dengan 32 bin ada 96 komponen. Aplikasi menggabungkan tiga PMF lalu membagi komponennya dengan 3 agar jumlah akhirnya 1. |

Pilihan histogram mencakup keabuan, RGB, HSV (jenis warna, kejenuhan, dan kecerahan), 13 lapisan multispektral, pasangan NDVI–NDWI, dan gabungan 13 lapisan dengan kedua indeks. Pilihan momen mencakup kisi 2 × 2 atau 4 × 4 serta MLE untuk RGB atau data multispektral.

#### 2.2 Momen dan MLE Normal

Mode kisi membagi gambar menjadi petak. Setiap petak diringkas dengan rata-rata, simpangan baku, dan kemencengan pada setiap lapisan warna. Ringkasan statistik histogram juga memuat kurtosis (ukuran yang peka terhadap nilai yang jauh dari rata-rata).

$$
\mu=\sum_j x_jp_j,\qquad \sigma^2=\sum_j(x_j-\mu)^2p_j,\qquad \sigma=\sqrt{\sigma^2}.
$$

$$
\gamma_1=\frac{\sum_j(x_j-\mu)^3p_j}{\sigma^3},\qquad
\beta_2=\frac{\sum_j(x_j-\mu)^4p_j}{\sigma^4}.
$$

| Notasi | Arti |
|---|---|
| $j$ | Indeks nilai intensitas. |
| $x_j$ | Nilai intensitas ke-$j$. |
| $p_j$ | Peluang nilai tersebut pada histogram. |
| $\mu=E(X)$ | Rata-rata intensitas ketika $X$ adalah intensitas piksel yang dipilih acak. |
| $\sigma^2$ | Variansi (ukuran penyebaran intensitas dari rata-rata). |
| $\sigma$ | Simpangan baku (penyebaran dalam satuan intensitas). |
| $\gamma_1$ | Skewness atau kemencengan distribusi. |
| $\beta_2$ | Kurtosis yang dihitung dari pangkat empat. Pada intensitas konstan, program menyimpan kemencengan dan kurtosis sebagai 0. |

MLE Normal (metode untuk menaksir parameter distribusi normal dari data) menghasilkan ciri rata-rata dan simpangan baku per lapisan.

$$
\widehat\mu=\frac{1}{n}\sum_{i=1}^n x_i,\qquad
\widehat{\sigma}^{\,2}=\frac{1}{n}\sum_{i=1}^n(x_i-\widehat\mu)^2.
$$

| Notasi | Arti |
|---|---|
| $n$ | Banyak nilai piksel yang diamati dalam lapisan. |
| $i$ | Nomor pengamatan. |
| $x_i$ | Nilai intensitas piksel ke-$i$. |
| $\widehat\mu$ | Rata-rata taksiran dari data. |
| $\widehat{\sigma}^{\,2}$ | Variansi taksiran dengan pembagi $n$. |
| $\widehat\sigma$ | Simpangan baku taksiran, yaitu akar dari variansi taksiran. |

Sebelum membandingkan ciri momen, program menyamakan skala tiap komponen dengan $z=(x-\mu_{\mathrm{latih}})/s_{\mathrm{latih}}$.

| Notasi | Arti |
|---|---|
| $x$ | Nilai komponen ciri pada satu gambar. |
| $\mu_{\mathrm{latih}}$ | Rata-rata komponen itu pada gambar latih. |
| $s_{\mathrm{latih}}$ | Simpangan baku komponen pada gambar latih, dengan batas bawah kecil untuk pembagian. |
| $z$ | Nilai komponen setelah penyamaan skala. |

#### 2.3 Ukuran kemiripan

$$
d_E(p,q)=\sqrt{\sum_{i=1}^m(p_i-q_i)^2},\qquad
d_{\chi^2}(p,q)=\sum_{i:\,p_i+q_i>0}\frac{(p_i-q_i)^2}{p_i+q_i}.
$$

$$
J(p,q)=\sum_{i=1}^m\min(p_i,q_i),\qquad d_J=1-J(p,q).
$$

| Notasi | Arti |
|---|---|
| $p$ | Deretan angka ciri kueri (gambar contoh). |
| $q$ | Deretan angka ciri gambar pembanding. |
| $i$ | Nomor komponen yang sedang dibandingkan. |
| $m$ | Banyak komponen ciri. |
| $p_i$ | Nilai komponen ke-$i$ pada kueri. |
| $q_i$ | Nilai komponen ke-$i$ pada pembanding. |
| $d_E$ | Jarak Euclidean. Dipakai untuk histogram maupun ciri momen. |
| $d_{\chi^2}$ | Jarak Chi-square antara dua histogram. Bin yang sama-sama kosong dilewati. |
| $\min(p_i,q_i)$ | Nilai yang lebih kecil dari dua komponen pada posisi yang sama. |
| $J$ | Irisan histogram (total bagian yang tumpang tindih). Nilai 1 berarti dua histogram ternormalisasi sama. |
| $d_J$ | Jarak berdasarkan irisan. Semua pilihan jarak diurutkan dari nilai terkecil. |

#### 2.4 Evaluasi, k-NN, dan percobaan langsung

$$
\mathrm{Precision@}k=\frac{h}{k},\qquad
P_{\mathrm{makro}}=\frac{1}{C}\sum_{c=1}^{C}\overline P_c,\qquad
\mathrm{Akurasi}=\frac{a}{Q}.
$$

| Notasi | Arti |
|---|---|
| $k$ | Banyak hasil teratas yang dinilai. |
| $h$ | Banyak hasil teratas yang sekelas dengan kueri. |
| $\mathrm{Precision@}k$ | Proporsi hasil sekelas pada $k$ posisi teratas. Untuk kueri berlabel Forest_1272 pada contoh laporan, 5 dari 5 hasil sekelas. |
| $c$ | Nomor kelas. |
| $C$ | Jumlah kelas yang diuji. |
| $\overline P_c$ | Rata-rata Precision@k untuk semua kueri dalam kelas $c$. |
| $P_{\mathrm{makro}}$ | Rata-rata presisi seluruh kelas dengan bobot yang sama. |
| $a$ | Jumlah kueri yang kelas prediksinya benar. |
| $Q$ | Jumlah kueri yang diuji. |
| $\mathrm{Akurasi}$ | Proporsi kueri yang kelas prediksinya benar. |
| k-NN | Metode yang memprediksi kelas melalui suara dari $k$ gambar terdekat. |

Panel evaluasi juga menampilkan matriks kebingungan (tabel jumlah prediksi dengan baris kelas asli dan kolom kelas prediksi). Panel percobaan langsung menjalankan pengujian pada sampel terpilih dan dapat membandingkan beberapa jumlah bin. Unggahan tanpa label dapat dicari kemiripannya. Precision@k memerlukan label kelas acuan.

### 3. Klasifikasi Bayes

Bayes diskret memakai kelompok nilai rata-rata keabuan, NDVI, atau NDWI sebagai bukti untuk memprediksi kelas. Aplikasi memilih kelas dengan peluang akhir terbesar.

$$
P(A)=\sum_{i=1}^{C}P(B_i)P(A\mid B_i),\qquad
P(B_j\mid A)=\frac{P(B_j)P(A\mid B_j)}{P(A)}.
$$

| Notasi | Arti |
|---|---|
| $A$ | Kejadian bahwa ciri citra berada pada kelompok nilai yang diamati. |
| $B_i$ | Kejadian bahwa citra termasuk kelas ke-$i$. |
| $B_j$ | Kelas yang sedang dihitung peluangnya. |
| $i$ | Indeks untuk menjumlahkan seluruh kelas. |
| $j$ | Indeks kelas yang sedang dinilai. |
| $C$ | Banyak kelas. |
| $P(B_j)$ | Prior (peluang awal kelas dari data latih). |
| $P(A\mid B_j)$ | Likelihood (peluang mendapatkan bukti tersebut jika kelasnya diketahui). |
| $P(B_j)P(A\mid B_j)$ | Peluang gabungan kelas dan bukti. |
| $P(A)$ | Peluang bukti dari seluruh kelas, dihitung dengan hukum probabilitas total. |
| $P(B_j\mid A)$ | Posterior (peluang kelas setelah bukti diamati). |

Pilihan **Alpha Laplace** menambahkan hitungan kecil ke setiap kelompok supaya kelompok yang belum muncul di data latih tetap mendapat peluang.

$$
P(A\mid B_j)=\frac{n_{jA}+\alpha}{n_j+\alpha L}.
$$

| Notasi | Arti |
|---|---|
| $n_{jA}$ | Jumlah citra latih kelas $j$ dengan bukti pada kelompok $A$. |
| $n_j$ | Jumlah seluruh citra latih kelas $j$. |
| $\alpha$ | Besar tambahan hitungan. Nilai bawaan 1. |
| $L$ | Banyak kelompok nilai bukti. |

Gaussian Naive Bayes memakai beberapa ciri numerik sekaligus. Model memakai sebaran normal untuk tiap ciri dalam tiap kelas dan menganggap ciri-ciri saling bebas setelah kelas diketahui.

$$
w_j=P(B_j)\prod_{i=1}^{m}f_{ij}(x_i),\qquad P(B_j\mid\mathbf{x})=\frac{w_j}{\sum_{\ell=1}^{C}w_\ell}.
$$

| Notasi | Arti |
|---|---|
| $\mathbf{x}$ | Deretan nilai ciri gambar. |
| $x_i$ | Nilai ciri ke-$i$. |
| $m$ | Jumlah ciri dalam deretan tersebut. |
| $f_{ij}(x_i)$ | Kepadatan normal untuk ciri $i$ pada kelas $j$, dinilai di $x_i$. Ini menunjukkan seberapa sesuai nilai ciri dengan sebaran dalam kelas itu. |
| $w_j$ | Bobot kelas $j$ sebelum dinormalisasi. |
| $\ell$ | Indeks yang berjalan melalui semua kelas pada penyebut. |
| $w_\ell$ | Bobot kelas ke-$\ell$. |
| $P(B_j\mid\mathbf{x})$ | Peluang akhir kelas $j$ setelah semua ciri diperhitungkan. |

### 4. Berbagi Rahasia | Membagi, memulihkan, dan menguji citra

#### 4.1 Operasi XOR dan pembagian citra

$$
a\oplus b=ab'+a'b,\qquad a\oplus a=0,\qquad a\oplus0=a.
$$

| Notasi | Arti |
|---|---|
| $a$, $b$ | Masing-masing adalah satu bit (nilai 0 atau 1). |
| $\oplus$ | XOR, bernilai 1 jika kedua bit berbeda. |
| $a'$, $b'$ | Negasi atau NOT (balikkan 0 menjadi 1 atau sebaliknya). |
| $ab'$ | AND antara $a$ dan kebalikan $b$. Huruf berdampingan berarti AND. |
| $a'b$ | AND antara kebalikan $a$ dan $b$. |
| $+$ | OR pada aljabar Boolean (minimal satu masukan bernilai 1). |
| $0$ | Nilai identitas XOR. Dua nilai yang sama juga menghasilkan 0 jika di-XOR. |

$$
S_n=I\oplus S_1\oplus\cdots\oplus S_{n-1},\qquad
\widehat I=S_1\oplus S_2\oplus\cdots\oplus S_n.
$$

| Notasi | Arti |
|---|---|
| $I$ | Citra asli. Operasi diterapkan pada posisi bit yang bersesuaian. |
| $\widehat I$ | Citra hasil penggabungan. |
| $n$ | Jumlah share yang dibuat. |
| $(n,n)$ | Semua $n$ bagian yang utuh dari pembagian yang sama diperlukan untuk pemulihan. |
| $S_j$ | Bagian ke-$j$. |
| $S_1,\ldots,S_{n-1}$ | Bagian yang dibuat secara acak. |
| $S_n$ | Bagian terakhir yang dihitung dari sumber dan semua bagian acak. |
| $\cdots$ | Ulangi operasi yang sama untuk bagian-bagian di antaranya. |

Pada tiga bagian, substitusi $S_3=I\oplus S_1\oplus S_2$ ke rumus pemulihan. Sifat komutatif (urutan bisa ditukar) dan asosiatif (pengelompokan bisa diubah) membuat kedua salinan setiap bagian acak berpasangan. Hasil akhirnya $I\oplus0\oplus0=I$. Pengguna dapat mencoba gabungan pilihan dari sesi atau mengunggah kembali berkas share.

#### 4.2 Mengukur hasil pemulihan

$$
\mathrm{MSE}=\frac1L\sum_{i=1}^{L}(u_i-v_i)^2,\qquad
\mathrm{PSNR}=10\log_{10}\left(\frac{M_{\max}^2}{\mathrm{MSE}}\right).
$$

| Notasi | Arti |
|---|---|
| $L$ | Banyak nilai yang dibandingkan. Pada RGB setiap piksel menyumbang tiga nilai. |
| $i$ | Posisi nilai yang dibandingkan. |
| $u_i$ | Nilai asli di posisi itu. |
| $v_i$ | Nilai hasil pemulihan pada posisi yang sama. |
| $\mathrm{MSE}$ | Rata-rata kuadrat selisih. Nilai 0 berarti seluruh nilai sama. |
| $M_{\max}$ | Intensitas maksimum tipe data, misalnya 255 untuk 8 bit. |
| $\log_{10}$ | Logaritma basis 10. Faktor 10 memberikan hasil dalam desibel. |
| $\mathrm{PSNR}$ | Perbandingan intensitas maksimum terhadap galat dalam desibel. Jika MSE = 0, aplikasi menampilkan tak hingga. |

Panel juga menampilkan jumlah piksel berbeda dan selisih terbesar. Pada RGB, satu lapisan warna yang berubah sudah membuat piksel itu dihitung sebagai piksel berbeda.

#### 4.3 Simulasi perubahan share dan peluang galat bit

Pengguna bisa mengubah satu piksel, mengubah satu blok, atau membalik bit secara acak. Satu bit yang berubah pada satu bagian memengaruhi posisi bit yang sama pada hasil.

$$
S_j^{\mathrm{ubah}}=S_j\oplus E,\qquad \widehat I=I\oplus E.
$$

| Notasi | Arti |
|---|---|
| $j$ | Nomor bagian yang diubah. |
| $S_j$ | Bagian sebelum perubahan. |
| $S_j^{\mathrm{ubah}}$ | Bagian sesudah perubahan. |
| $E$ | Pola perubahan. Nilai 1 menandai bit yang dibalik. |
| $I$, $\widehat I$ | Berturut-turut citra asli dan citra hasil setelah satu bagian diubah. |

Pada percobaan C3, satu piksel berisi satu nilai keabuan 8 bit atau satu nilai pengukuran 16 bit. Pembalikan bit dianggap saling bebas.

$$
q_1=1-(1-p)^b,\qquad p_{\mathrm{ef}}=2p(1-p),\qquad q_2=1-(1-p_{\mathrm{ef}})^b.
$$

| Notasi | Arti |
|---|---|
| $p$ | Peluang satu bit pada satu share terganggu dibalik. |
| $1-p$ | Peluang bit itu tetap. |
| $b$ | Banyak bit pada satu piksel yang diamati di C3. |
| $q_1$ | Peluang piksel hasil salah jika satu share terganggu. |
| $p_{\mathrm{ef}}$ | Peluang bit hasil salah jika dua share terganggu. Tepat satu dari keduanya harus berubah, karena dua pembalikan saling membatalkan. |
| $q_2$ | Peluang piksel hasil salah jika dua share terganggu. |

Pada simulasi langsung, bentuk umumnya adalah $p_{\mathrm{ef}}=[1-(1-2p)^d]/2$ dan $q=1-(1-p_{\mathrm{ef}})^{bc}$.

| Notasi | Arti |
|---|---|
| $d$ | Banyak share yang terkena gangguan independen. |
| $b$ | Banyak bit per nilai pada satu lapisan. |
| $c$ | Banyak lapisan per piksel, misalnya 3 untuk RGB. |
| $q$ | Peluang sedikitnya satu bit pada piksel hasil salah. |

$$
P(Y=y)=\binom Ny q^y(1-q)^{N-y},\qquad
P(K=k)=(1-q)^{k-1}q,\qquad
P(\lvert Y-\mu\rvert\ge r)\le\frac{\sigma^2}{r^2}.
$$

| Notasi | Arti |
|---|---|
| $Y$ | Jumlah piksel salah dalam satu gambar (distribusi binomial). |
| $y$ | Jumlah salah tertentu yang peluangnya dihitung. |
| $N$ | Banyak piksel dalam satu gambar. |
| $\binom Ny$ | Banyak cara memilih $y$ posisi dari $N$ posisi. |
| $q^y$ | Faktor peluang bagi $y$ piksel yang salah. |
| $(1-q)^{N-y}$ | Faktor peluang bagi piksel lainnya yang benar. |
| $K$ | Posisi piksel salah pertama (distribusi geometrik). |
| $k$ | Nomor posisi, dimulai dari 1. |
| $(1-q)^{k-1}q$ | Peluang bahwa $k-1$ piksel pertama benar lalu piksel berikutnya salah. |
| $\mu=Nq$ | Rata-rata teoretis jumlah piksel salah. |
| $\sigma^2=Nq(1-q)$ | Variansi jumlah piksel salah. |
| $r$ | Jarak simpangan positif dari rata-rata yang sedang diperiksa. |
| $\sigma^2/r^2$ | Batas atas peluang simpangan mencapai $r$ menurut ketaksamaan Chebyshev. |

#### 4.4 Uji gabungan parsial

Program memakai gabungan sebagian share sebagai kueri CBIR. Hasilnya juga dibandingkan dengan citra asli memakai MSE, korelasi, dan statistik histogram. Pada model 8 bit dengan bagian acak seragam, saling bebas, dan dibangkitkan baru, peluang setiap nilai gabungan parsial yang tidak kosong adalah sama.

$$
P(Z=t\mid I=s)=\frac1{256}.
$$

| Notasi | Arti |
|---|---|
| $Z$ | Nilai pada satu posisi gabungan parsial. |
| $t$ | Salah satu dari 256 kemungkinan nilai gabungan. |
| $I$ | Nilai citra sumber pada posisi yang sama. |
| $s$ | Nilai asli tertentu. |
| $1/256$ | Peluang memperoleh $t$ untuk setiap nilai sumber $s$ pada model tersebut. |

$$
H=-\sum_{j:p_j>0}p_j\log_2 p_j,\qquad
\chi^2=\sum_j\frac{(O_j-E_j)^2}{E_j}.
$$

$$
r=\frac{\sum_i(u_i-\bar u)(v_i-\bar v)}
{\sqrt{\sum_i(u_i-\bar u)^2}\sqrt{\sum_i(v_i-\bar v)^2}}.
$$

| Notasi | Arti |
|---|---|
| $H$ | Entropi Shannon (ukuran sebaran nilai). Maksimumnya 8 bit untuk histogram seragam dengan 256 kelompok. |
| $j$ | Nomor kelompok pada histogram. |
| $p_j$ | Proporsi nilai pada kelompok ke-$j$. Hanya nilai positif dimasukkan ke logaritma. |
| $\log_2$ | Logaritma basis 2. |
| $\chi^2$ | Statistik uji keseragaman, membandingkan jumlah teramati dengan jumlah yang diharapkan. Pada pencarian CBIR, jarak Chi-square membandingkan dua histogram citra. |
| $O_j$ | Jumlah nilai teramati pada kelompok ke-$j$. |
| $E_j$ | Jumlah harapan pada kelompok itu jika sebarannya seragam (jumlah semua nilai dibagi banyak kelompok). |
| p-value | Peluang mendapat statistik uji setidaknya sebesar yang teramati dengan asumsi sebaran seragam. Aplikasi memperkirakan nilai ini. |
| $r$ | Korelasi Pearson. Nilai mendekati 0 berarti hubungan linear lemah. |
| $i$ | Posisi nilai yang dibandingkan. |
| $u_i$ | Nilai citra asli. |
| $v_i$ | Nilai gabungan share. |
| $\bar u$ | Rata-rata nilai asli. |
| $\bar v$ | Rata-rata nilai gabungan. |

#### 4.5 Dua penerapan sifat pembatalan XOR

$$
C_1=I_1\oplus K,\quad C_2=I_2\oplus K,\quad C_1\oplus C_2=I_1\oplus I_2.
$$

$$
P=D_1\oplus D_2\oplus D_3,\qquad D_2=P\oplus D_1\oplus D_3.
$$

| Notasi | Arti |
|---|---|
| $I_1,I_2$ | Dua citra asli pada demo penggunaan ulang kunci. |
| $K$ | Kunci yang sama pada kedua citra. |
| $C_1,C_2$ | Hasil penyamaran masing-masing citra. Saat keduanya di-XOR, dua salinan kunci saling membatalkan. |
| $D_1,D_2,D_3$ | Tiga blok data pada contoh RAID 5. |
| $P$ | Blok paritas (data cadangan yang memungkinkan satu blok hilang dipulihkan). |

### 5. Lab Boolean

Tabel kebenaran mengevaluasi fungsi untuk semua kombinasi masukan. SOP kanonis (OR dari suku-suku AND) dibentuk dari baris yang keluarannya 1. Pemeriksaan ekuivalensi membandingkan dua ekspresi untuk setiap kombinasi. Jika berbeda, aplikasi menunjukkan satu contoh penyangkal. Lab juga menampilkan rangkaian XOR serta langkah bukti untuk identitas dalam katalog.

$$
F(a,b)=ab'+a'b=a\oplus b,\qquad (a+b)'=a'b'.
$$

Peta Karnaugh mengelompokkan sel bernilai 1 yang bersebelahan untuk menyederhanakan rumus. Contoh dua variabel berikut dapat dimasukkan dengan minterm 1 dan 3 (nomor baris yang menghasilkan 1).

$$
F(A,B)=A'B+AB=(A'+A)B=B.
$$

| Notasi | Arti |
|---|---|
| $n$ | Banyak variabel masukan. |
| $2^n$ | Banyak baris pada tabel kebenaran karena setiap variabel memiliki dua pilihan. |
| $a,b$ atau $A,B$ | Variabel yang masing-masing bernilai 0 atau 1. |
| $F$ | Fungsi yang menghasilkan keluaran dari nilai masukan. |
| $'$ | NOT (negasi). |
| $+$ | OR (salah satu atau kedua masukan bernilai 1). |
| $AB$ | AND (kedua masukan bernilai 1). |
| $\oplus$ | XOR (kedua masukan berbeda). |
| $=$ | Kedua ekspresi memberi hasil yang sama pada semua masukan. |
| $00,01,10,11$ | Empat kombinasi dua masukan dalam urutan biner biasa. |
| $00,01,11,10$ | Contoh urutan Gray pada label peta Karnaugh. Label yang bersebelahan berbeda satu bit. |
| SOP | Sum of products (OR dari suku-suku AND). |
| Dual | Bentuk pasangan suatu ekspresi yang diperoleh dengan menukar AND dengan OR dan 0 dengan 1 pada ekspresi dasar. |

### 6. Inspektor Matematika

Pilih langkah perhitungan dari CBIR, Berbagi Rahasia, atau Lab Boolean. Pada demo XOR, pilih posisi piksel dan lapisan warna untuk melihat nilai dalam bentuk biner. Laporan memberikan contoh berikut untuk satu nilai piksel.

$$
00011001\oplus01001101\oplus00110000=01100100.
$$

| Notasi | Arti |
|---|---|
| $00011001$ | Nilai bagian pertama, yaitu 25. |
| $01001101$ | Nilai bagian kedua, yaitu 77. |
| $00110000$ | Nilai bagian ketiga, yaitu 48. |
| $01100100$ | Hasil XOR, yaitu 100, sama dengan nilai sumber. |

Pada ekstraksi histogram, aplikasi juga memeriksa momen dengan fungsi pembangkit momen (MGF).

$$
M_X(t)=\sum_j p_j e^{tx_j},\qquad M_X'(0)=E(X),\qquad M_X''(0)=E(X^2).
$$

| Notasi | Arti |
|---|---|
| $X$ | Intensitas yang sudah dibagi 255 pada pemeriksaan MGF. |
| $j$ | Indeks nilai intensitas. |
| $x_j$ | Nilai intensitas berskala pada indeks itu. |
| $p_j$ | Peluang mendapatkan nilai tersebut. |
| $t$ | Nilai masukan fungsi. |
| $e$ | Bilangan Euler, dasar fungsi eksponensial. |
| $M_X(t)$ | Fungsi pembangkit momen dari $X$. |
| $M_X'(0)$ | Turunan pertama pada $t=0$, yaitu rata-rata $E(X)$. |
| $M_X''(0)$ | Turunan kedua pada $t=0$, yaitu rata-rata kuadrat intensitas $E(X^2)$. Tanda prima di sini berarti turunan. |

### 7. Percobaan C1 sampai C4c

Halaman Percobaan menampilkan hasil pengujian yang sudah tersimpan. Fitur percobaan langsung di ruang CBIR menjalankan pengujian baru dengan pilihan pengguna.

| Percobaan | Apa yang diuji | Rumus dan contoh hasil |
|---|---|---|
| C1 | Pengaruh jumlah bin pada pencarian. | Dengan RGB dan Chi-square, 32 bin memberi presisi makro tertinggi pada pengujian ini, 74,32%. |
| C2 | Perbandingan ukuran kemiripan dan metode prediksi kelas. | Precision@5 RGB Chi-square 74,32%. Akurasi k-NN dengan konfigurasi itu 79,60%. |
| C3 | Pengaruh pembalikan bit pada satu atau dua share. | $q_1=1-(1-p)^b$. Untuk $p=0{,}01$ dan $b=8$, sekitar 7,73% piksel hasil salah. |
| C4a | Perbandingan jenis ciri pada empat kelas vegetasi. | Precision@5 untuk keabuan 75,5%, RGB 89,9%, dan 13 lapisan 95,1% pada Chi-square. |
| C4b | Apakah gabungan sebagian share masih mengarahkan CBIR ke kelas sumber. | Untuk 20 kueri uji, Precision@5 rata-rata 10% pada konfigurasi parsial dan 75% pada gabungan lengkap. MSE gabungan lengkap 0. |
| C4c | Pengaruh ukuran koleksi pada waktu pencarian gambar serta jumlah perbandingan saat mencari ID persis. | Rumus di bawah berlaku untuk pencarian ID berurutan saat target selalu ada dan setiap posisi sama mungkin. |

$$
E(T)=\frac1N\sum_{i=1}^{N}i=\frac{N+1}{2}.
$$

| Notasi | Arti |
|---|---|
| $T$ | Banyak perbandingan sampai ID target ditemukan. |
| $N$ | Jumlah ID dalam koleksi. |
| $i$ | Posisi target, sekaligus jumlah perbandingan sampai menemukannya. |
| $1/N$ | Peluang target berada di masing-masing posisi. |
| $E(T)$ | Rata-rata teoretis jumlah perbandingan. Saat $N=27\,000$, nilainya 13.500,5. |

### Rujukan presentasi

| Konsep | Halaman PDF materi Matdis (dihitung dari halaman pertama berkas) |
|---|---|
| Probabilitas bersyarat, probabilitas total, dan Bayes | 4, 23, 28 |
| Komplemen, nilai harapan, Bernoulli, geometrik, variansi, dan Chebyshev | 47, 59, 62, 74, 82, 86 |
| Nilai harapan untuk biaya pencarian | 69–70 |
| MGF dan MLE Normal | 94–95, 104–110, 121 |
| Histogram, momen citra, dan pencarian CBIR | 112–120, 237–238 |
| Ekspresi Boolean, ekuivalensi, dan peta Karnaugh | 162–185 |
| XOR, pembagian rahasia, paritas, dan kunci berulang | 202–219, 222–225, 239–240 |

[Kode aplikasi dan panduan menjalankan proyek](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/tree/d4e4022) · [Modul perhitungan](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/tree/d4e4022/src/core) · [Data hasil percobaan](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/tree/d4e4022/results)

<a id="materi"></a>

## Penerapan materi Matematika Diskrit

Nomor halaman mengikuti posisi halaman di **Matdis.pdf** gabungan, mulai dari 1.

| Materi | Halaman PDF | Penerapan | Lokasi kode di GitHub |
| --- | --- | --- | --- |
| Probabilitas diskrit dan PMF | 43–47, 112–114, 237 | Jumlah piksel tiap bin dibagi total piksel untuk membentuk distribusi empiris. | [Hitung histogram (4–15)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/stats.py#L4-L15)<br>[Normalisasi menjadi PMF (27–32)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/stats.py#L27-L32)<br>[Gabungkan PMF kanal untuk CBIR (82–91)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/cbir.py#L82-L91) |
| Nilai harapan, variansi, dan momen | 59, 82, 114–115, 143–145, 237 | Ringkasan kanal memakai mean, variansi, skewness, dan kurtosis. Mode grid memakai mean, simpangan baku, dan skewness per sel. | [Hitung momen dari PMF (35–58)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/stats.py#L35-L58)<br>[Ekstrak momen per sel (110–120)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/cbir.py#L110-L120) |
| MGF dan MLE Normal | 94–95, 104–110, 121 | Inspektor membandingkan turunan numerik MGF dengan momen mentah. MLE dipakai untuk estimasi mean dan variansi per kanal, serta parameter Gaussian per kelas. | [Hitung MGF dan cek momen mentah (61–90)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/stats.py#L61-L90)<br>[Kirim hasil MGF dan MLE ke Inspektor (98–111)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/cbir.py#L98-L111)<br>[Estimasi MLE per kanal (100–104)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/stats.py#L100-L104)<br>[Ekstrak fitur MLE untuk CBIR (99–108)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/cbir.py#L99-L108)<br>[Estimasi Gaussian per kelas (73–82)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/probability.py#L73-L82) |
| Ukuran kemiripan dan presisi | 116–117, 120, 122, 238, 241, 243 | Urutan top-k memakai jarak kecil sebagai hasil terdekat. Skor irisan `I` diubah menjadi jarak `1 − I`. Evaluasi mengukur proporsi hasil yang sekelas. | [Hitung metrik jarak (138–150)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/cbir.py#L138-L150)<br>[Urutkan kandidat top-k (174–186)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/cbir.py#L174-L186)<br>[Hitung Precision@k di ruang kerja (72–80)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/cbir.py#L72-L80)<br>[Hitung presisi per kelas dan macro (91–112)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/common.py#L91-L112) |
| Probabilitas bersyarat, total, dan Bayes | 4, 23, 28, 51–52 | Prior kelas dan likelihood bin dari data latih menghasilkan posterior. Gaussian Naive Bayes memakai fitur kontinu dan asumsi independensi bersyarat yang berkaitan dengan konsep independensi pada hlm. 78. | [Peluang bersyarat, total, dan posterior (8–31)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/probability.py#L8-L31)<br>[Estimasi prior dan likelihood diskret (52–63)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/probability.py#L52-L63)<br>[Klasifikasi Bayes diskret (167–190)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/cbir.py#L167-L190)<br>[Posterior Gaussian Naive Bayes (85–99)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/probability.py#L85-L99)<br>[Prediksi kelas Gaussian Naive Bayes (193–206)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/cbir.py#L193-L206) |
| NDVI dan NDWI sebagai fitur | 112–117, 237–238 | Halaman tersebut menjelaskan alur piksel → histogram → ukuran kemiripan. Proyek menerapkannya pada level indeks spektral. Rumus spektralnya berasal dari penginderaan jauh. | [Hitung NDVI, NDWI, dan level 8-bit (4–30)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/spectral.py#L4-L30)<br>[Bentuk histogram indeks untuk CBIR (68–79)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/cbir.py#L68-L79)<br>[Tampilkan pratinjau indeks (45–59)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/images.py#L45-L59) |
| Aljabar Boolean, gerbang, dan pembuktian | 156–157, 162, 164–176, 202–205 | Evaluasi ekspresi menghasilkan tabel kebenaran dan rangkaian. Lab memeriksa identitas, seperti De Morgan, dan menampilkan bentuk dual. | [Evaluasi ekspresi dan buat tabel kebenaran (107–149)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/boolean_lab.py#L107-L149)<br>[Bentuk rangkaian gerbang (195–214)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/boolean_lab.py#L195-L214)<br>[Buktikan ekuivalensi dan bentuk dual (42–68)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/boolean.py#L42-L68)<br>[Verifikasi rangkaian XOR (71–77)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/boolean.py#L71-L77) |
| Peta Karnaugh | 178–189, 191 | Sel minterm diurutkan dengan Gray code dan dihimpun dalam grup berpangkat dua untuk memperoleh SOP minimal. Materi memberi contoh 2–3 variabel. Lab mendukung hingga 4. | [Bentuk dan pilih grup minterm (217–271)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/boolean_lab.py#L217-L271)<br>[Susun urutan Gray dan bentuk SOP (274–318)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/boolean_lab.py#L274-L318) |
| XOR, rekonstruksi, dan distribusi seragam | 202–206, 212–214, 222–225, 229, 239–241 | Pembatalan XOR memulihkan citra. Distribusi seragam menjelaskan mengapa gabungan parsial terlihat seperti derau ketika share acak dan independen. MSE dan PSNR mengukur kualitas rekonstruksi. | [Bagi citra menjadi share acak (11–25)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/secret_sharing.py#L11-L25)<br>[Gabungkan share dengan XOR (28–41)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/secret_sharing.py#L28-L41)<br>[Uji statistik share parsial (242–263)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/sharing.py#L242-L263)<br>[Rumus MSE dan PSNR (44–60)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/secret_sharing.py#L44-L60)<br>[Metrik rekonstruksi pada API (45–54)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/sharing.py#L45-L54) |
| Pemakaian ulang kunci dan paritas | 215–219 | XOR membatalkan kunci yang sama di dua ciphertext. Di demo RAID 5, paritas dan blok yang tersisa memulihkan satu blok. | [Demo XOR dengan kunci yang sama (6–21)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/security_demos.py#L6-L21)<br>[Hitung paritas dan pulihkan blok RAID 5 (24–35)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/core/security_demos.py#L24-L35) |
| Binomial, geometrik, dan Chebyshev | 62, 74–75, 86, 97, 240 | C3 dan simulasi Bit-flip membandingkan jumlah piksel salah dengan teori, posisi salah pertama dengan distribusi geometrik, dan frekuensi ekor dengan batas Chebyshev. | [Bandingkan frekuensi galat dengan teori C3 (34–54)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c3_bitflip.py#L34-L54)<br>[Simulasikan galat bit di web (285–313)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/sharing.py#L285-L313)<br>[Bandingkan peluang dan batas di web (314–335)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/api/routers/sharing.py#L314-L335) |
| Nilai harapan pada kompleksitas | 59, 69–70 | C4c menghitung rata-rata perbandingan ID eksak sebesar `(N+1)/2` jika target selalu ada dan posisinya seragam. Slide hlm. 70 memakai model biaya perbandingan yang berbeda. | [Bandingkan rata-rata scan dengan (N+1)/2 (22–25)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/c4c_complexity.py#L22-L25) |
| Protokol proyek | 235–241, 243 | C1 dan C2 menguji pencarian citra, C3 menguji galat, C4a membandingkan modalitas, C4b menghubungkan CBIR dengan share parsial, dan C4c menguji skala pencarian. | [Jalankan C1–C4c (45–60)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/run_all.py#L45-L60)<br>[Simpan hasil percobaan dan cache evaluasi (62–75)](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/blob/228eae95ad7f51f4d90d15ca57ac22d947f106ad/src/experiments/run_all.py#L62-L75) |

NDVI (*Normalized Difference Vegetation Index*) menonjolkan vegetasi. NDWI (*Normalized Difference Water Index*) versi McFeeters menonjolkan air permukaan. Pada Sentinel-2, **B08** adalah inframerah dekat, **B04** adalah merah, dan **B03** adalah hijau. [Band Sentinel-2](https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/UserGuides/Sentinel2BandsComposites.html) · [NDVI USGS](https://www.usgs.gov/landsat-missions/landsat-normalized-difference-vegetation-index) · [NDWI McFeeters](https://doi.org/10.1080/01431169608948714)

$$
\mathrm{NDVI}=\frac{B08-B04}{B08+B04}
\qquad
\mathrm{NDWI}=\frac{B03-B08}{B03+B08}
$$

Untuk demo di web, skema mendukung 2–8 share. Ketentuan proyek di hlm. 241 meminta **n ≥ 3**, sehingga contoh presentasi dapat memakai skema **(3,3)**.

<a id="lokal"></a>

## Build dan deploy lokal

```mermaid
flowchart TD
    data["Siapkan EuroSAT RGB dan TIFF"] --> index["Buat manifest dan indeks fitur"]
    index --> mode{"Pilih cara menjalankan"}
    mode -->|Pengembangan| dev["Jalankan FastAPI dan Vite di dua terminal"]
    mode -->|Build lokal| build["Build React dan sajikan melalui FastAPI"]
```

Gunakan Python 3.12 dan Node.js 24. Siapkan EuroSAT RGB dan EuroSAT multispektral 13 band yang sudah diekstrak. Jalankan perintah dari akar repositori.

```sh
python -m venv .venv
```

Aktifkan lingkungan virtual dengan `source .venv/bin/activate` pada shell POSIX atau `.venv\Scripts\Activate.ps1` pada PowerShell. Salin [.env.example](.env.example) menjadi `.env`. Isi `EUROSAT_RGB_DIR` dan `EUROSAT_ALLBANDS_DIR` dengan direktori dataset masing-masing. Gunakan `APP_MODE=dev`, `ARTIFACTS_DIR=artifacts`, dan `SEED=42` untuk konfigurasi lokal bawaan.

```sh
python -m pip install -r requirements-dev.txt
python -m src.data.manifest
python -m tools.build_index
npm --prefix frontend ci
```

Jalankan backend dan frontend di dua terminal. Vite meneruskan permintaan `/api` ke FastAPI pada port `8000`. Buka [localhost:5173](http://localhost:5173).

```sh
python -m uvicorn src.api.main:app --reload --port 8000
```

```sh
npm --prefix frontend run dev
```

Jalankan suite pengujian dan build frontend. Build menghasilkan `frontend/dist`, yang dapat disajikan oleh FastAPI bersama API pada port `7860`.

```sh
pytest -q -W error
npm --prefix frontend test
npm --prefix frontend run build
python -m uvicorn src.api.main:app --host 0.0.0.0 --port 7860
```

Untuk membuat galeri deployment dan menghitung ulang hasil dari EuroSAT penuh, jalankan `python -m tools.make_gallery` dan `python -m src.experiments.run_all --config full` setelah indeks tersedia.

<a id="cloud"></a>

## Deployment Cloud & Reproduksi Colab

```mermaid
flowchart TD
    repo["Aset rilis CitraSatelit"] --> route{"Pilih lingkungan"}
    route -->|Azure| image["Build image Docker dan terbitkan ke GHCR"]
    image --> web["Azure menyajikan aplikasi web"]
    route -->|Colab| run["Jalankan notebook dengan subset EuroSAT"]
    run --> results["Lihat hasil demo dan simpan JSON percobaan"]
```

**Rilis aset.** GitHub Releases `v1.0` menyediakan `eurosat_subset_v1.zip` beserta `eurosat_subset_v1.zip.sha256`, serta `space_assets_v1.tar.gz` yang berisi indeks, paket thumbnail, dan galeri. [GitHub Releases v1.0](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/releases/tag/v1.0)

**Build dan deployment.** GitHub Actions membangun image Docker saat ada push ke `main` atau saat workflow dijalankan manual. Build mengambil aset rilis dan menerbitkan `ghcr.io/aryalaniriyongganinurdian/citrasatelit:latest`. Azure Container Apps menjalankan image di region **Indonesia Central** dengan port target `7860`. [Workflow penerbitan](.github/workflows/publish-image.yml) · [Dockerfile](Dockerfile) · [Aplikasi Web Azure](https://citrasatelit.blueisland-248683e9.indonesiacentral.azurecontainerapps.io)

**Colab satu klik.** Buka notebook dan pilih **Runtime → Jalankan semua**. Mode bawaan `colab_instant` mengunduh dan memverifikasi ZIP terhadap `.sha256`, memeriksa checksum berkas di dalam ZIP, lalu menjalankan demo dan percobaan dengan 1.600 citra latih dan 400 citra uji. Hasil JSON tersimpan di `/content/data/results/colab_instant`. [Buka notebook di Google Colab](https://colab.research.google.com/github/AryaLaniRiyongganiNurdian/CitraSatelit/blob/main/notebooks/citrasatelit.ipynb)
