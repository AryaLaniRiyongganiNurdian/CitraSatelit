<p align="center"><img width="640" alt="Banner CitraSatelit" src="https://github.com/user-attachments/assets/ae69e584-e9ae-40be-922c-e0b16324f7a2"></p>
<h1 align="center">CitraSatelit</h1>
<p align="center">Laboratorium interaktif EuroSAT untuk pencarian citra berbasis konten, analisis multispektral, dan berbagi rahasia XOR.</p>
<p align="center"><a href="https://citrasatelit.blueisland-248683e9.indonesiacentral.azurecontainerapps.io">Aplikasi Web Azure</a> · <a href="https://colab.research.google.com/github/AryaLaniRiyongganiNurdian/CitraSatelit/blob/main/notebooks/citrasatelit.ipynb">Google Colab</a></p>

## Alur kerja aplikasi

CitraSatelit memakai EuroSAT sebagai koleksi citra berlabel. React menyediakan halaman interaktif, sedangkan FastAPI memuat indeks, menerima unggahan, menghitung hasil, dan membaca artefak percobaan.

```mermaid
flowchart TD
    user["Pengguna"] --> home["Beranda dan penjelajah citra"]
    home --> cbir["CBIR dan Bayes"]
    home --> sharing["Berbagi rahasia"]
    home --> boolean["Lab Boolean"]
    home --> exp["Percobaan"]
    home --> math["Inspektor Matematika"]
```

### Galeri, unggahan, dan pratinjau

Beranda memuat daftar galeri dan memungkinkan pencarian berdasarkan ID atau kelas. Setelah citra galeri dipilih, pilihan **Warna alami** memakai thumbnail, sedangkan pilihan **NDVI** dan **NDWI** meminta peta indeks ke API. Pemilih citra di ruang kerja juga menerima JPG/PNG hingga 2 MiB dan TIFF 13 band `uint16` hingga 5 MiB. Unggahan bersifat sementara dan tidak memiliki label EuroSAT. [Penjelajah citra](frontend/src/components/hero-two-tracks.tsx) · [Pemilih citra](frontend/src/components/image-picker.tsx) · [API citra](src/api/routers/images.py) · [Penyimpanan sementara](src/api/state.py)

```mermaid
flowchart TD
    source{"Sumber citra?"}
    source -->|Galeri| gallery["GET /api/images dan thumbnail"]
    gallery --> filter["Pilih citra berdasarkan ID atau kelas"]
    filter --> selected["Citra siap dipakai"]
    source -->|Unggahan| upload["POST /api/images/upload"]
    upload --> valid{"Format, ukuran, dan dimensi valid?"}
    valid -->|Tidak| error["Tampilkan pesan validasi"]
    valid -->|Ya| add["Simpan sementara dan beri ID unggahan"]
    add --> selected
    selected --> start["Gunakan sebagai masukan ruang kerja"]
    filter --> view{"Tampilan penjelajah galeri?"}
    view -->|Warna alami| rgb["Tampilkan thumbnail RGB"]
    view -->|NDVI atau NDWI| preview["Minta peta indeks ke API pratinjau"]
```

### Analisis multispektral NDVI dan NDWI

- **NDVI** (*Normalized Difference Vegetation Index*) menonjolkan vegetasi. Indeks menghitung selisih ternormalisasi antara inframerah dekat (NIR) dan merah. Vegetasi hijau umumnya menghasilkan nilai positif yang relatif tinggi.
- **NDWI** (*Normalized Difference Water Index*) yang dipakai proyek mengikuti McFeeters. Indeks menghitung selisih ternormalisasi antara hijau dan NIR untuk menonjolkan air permukaan terbuka, seperti danau dan sungai.

$$
\mathrm{NDVI}=\frac{B08-B04}{B08+B04}
\qquad
\mathrm{NDWI}=\frac{B03-B08}{B03+B08}
$$

Pada Sentinel-2, **B08** adalah NIR, **B04** merah, dan **B03** hijau. Kode menetapkan indeks 0 jika penyebut nol. Untuk pratinjau dan histogram, kode memetakan rentang indeks dari −1 sampai 1 ke level 0 sampai 255. Di deployment, API membutuhkan piksel TIFF dari galeri atau unggahan untuk membuat peta, sementara pencarian dapat memakai histogram yang sudah dihitung untuk seluruh koleksi EuroSAT. [Fungsi spektral](src/core/spectral.py) · [API pratinjau](src/api/routers/images.py#L45) · [Ekstraksi fitur](src/core/cbir.py#L55) · [Band Sentinel-2](https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/UserGuides/Sentinel2BandsComposites.html) · [NDVI USGS](https://www.usgs.gov/landsat-missions/landsat-normalized-difference-vegetation-index) · [NDWI McFeeters](https://doi.org/10.1080/01431169608948714)

```mermaid
flowchart TD
    tif["Baca TIFF 13 band"] --> bands["Ambil B03, B04, dan B08 per piksel"]
    bands --> ratio["Hitung NDVI dan NDWI"]
    ratio --> scale["Petakan indeks ke level 8 bit"]
    scale --> image["Buat peta pratinjau"]
    scale --> hist["Hitung histogram setiap indeks"]
    hist --> vector["Bentuk fitur CBIR"]
    hist --> evidence["Rata-rata level menjadi bukti Bayes"]
```

### CBIR dan urutan hasil

CBIR (*Content-Based Image Retrieval*) mencari citra berdasarkan fitur piksel. Mode PMF menggabungkan histogram ternormalisasi dengan bobot sama per kanal dan mendukung Euclidean, chi-square, serta irisan histogram. Mode momen atau MLE memakai standardisasi dari data latih dan jarak Euclidean. Basis pencarian dapat berupa seluruh indeks atau split latih. Citra kueri yang ada di basis pencarian dikeluarkan dari kandidat. [Ruang kerja CBIR](frontend/src/pages/cbir.tsx) · [Inti CBIR](src/core/cbir.py) · [API CBIR](src/api/routers/cbir.py)

```mermaid
flowchart TD
    image["Pilih citra kueri"] --> settings["Atur mode fitur, bin, metrik, dan k"]
    settings --> source{"Kueri ada di indeks?"}
    source -->|Ya| saved["Ambil fitur prahitung"]
    source -->|Tidak| calc["Ekstrak fitur dari piksel unggahan"]
    saved --> mode{"Jenis fitur?"}
    calc --> mode
    mode -->|Histogram| pmf["Gabungkan bin dan normalisasi PMF"]
    mode -->|Panel fitur| inspect["Tampilkan histogram, momen, MGF, MLE, atau ringkasan vektor"]
    mode -->|Momen atau MLE| z["Standardisasi vektor fitur"]
    pmf --> rank["Hitung jarak ke kandidat dan ambil top-k"]
    z --> rank
    rank --> output["Tampilkan urutan, jarak, dan Inspektor"]
    rank --> known{"Label kueri tersedia?"}
    known -->|Ya| precision["Tampilkan Precision@k"]
    known -->|Tidak| unlabeled["Tampilkan hasil tanpa Precision@k"]
```

### Evaluasi CBIR dan percobaan langsung

Evaluasi prahitung membaca `results/eval_cache.json`. Percobaan langsung mengambil sampel dari split latih dan uji untuk konfigurasi yang dipilih. Evaluasi satu konfigurasi menghasilkan Precision@k per kelas, macro Precision@k, akurasi k-NN, dan matriks kebingungan. Uji beberapa ukuran bin menampilkan dimensi fitur, presisi, dan waktu per kueri. [Panel evaluasi](frontend/src/pages/cbir/evaluation-panels.tsx) · [API evaluasi](src/api/routers/cbir.py#L209) · [API percobaan langsung](src/api/routers/live.py) · [Protokol evaluasi](src/experiments/common.py#L80)

```mermaid
flowchart TD
    panel{"Pilih jenis evaluasi"}
    panel -->|Prahitung| cache["Cari kombinasi mode, metrik, dan bin di eval_cache.json"]
    cache --> available{"Kombinasi tersedia?"}
    available -->|Ya| metrics["Tampilkan presisi, akurasi, dan matriks kebingungan"]
    available -->|Tidak| miss["Tampilkan pesan evaluasi belum tersedia"]
    panel -->|Langsung| sample["Ambil sampel kandidat latih dan kueri uji"]
    sample --> variant{"Satu konfigurasi atau beberapa ukuran bin?"}
    variant -->|Satu konfigurasi| single["Hitung top-k dan klasifikasi k-NN"]
    single --> metrics
    variant -->|Beberapa ukuran bin| many["Ulangi evaluasi untuk setiap ukuran bin"]
    many --> plot["Tampilkan kurva presisi dan waktu per kueri"]
```

### Klasifikasi Bayes

Bayes diskret memakai rata-rata level keabuan, NDVI, atau NDWI sebagai bukti. Gaussian Naive Bayes memakai vektor fitur momen atau MLE. Kedua metode mempelajari parameter dari split latih dan memilih kelas dengan posterior tertinggi. [Panel Bayes](frontend/src/pages/cbir/bayes-panel.tsx) · [API Bayes](src/api/routers/cbir.py#L159) · [Inti probabilitas](src/core/probability.py)

```mermaid
flowchart TD
    query["Pilih citra kueri"] --> method{"Metode Bayes?"}
    method -->|Diskret| bin["Masukkan rata-rata level ke bin bukti"]
    bin --> discrete["Hitung prior dan likelihood dengan perataan Laplace"]
    method -->|Gaussian| vec["Ambil vektor momen atau MLE kueri"]
    vec --> model["Estimasi mean dan variansi fitur per kelas"]
    model --> likelihood["Hitung log-likelihood dengan asumsi independensi bersyarat"]
    discrete --> norm["Normalisasi posterior antar kelas"]
    likelihood --> norm
    norm --> result["Tampilkan posterior dan prediksi kelas"]
```

### Pembagian dan rekonstruksi citra dengan XOR

Pilih keabuan, RGB, satu band, atau 13 band, lalu tentukan 2–8 share. Server menyimpan sesi sementara dan menampilkan pratinjau, histogram, entropi, serta uji chi-square. Seluruh share dari sesi yang sama memulihkan citra persis jika nilainya utuh. Pengguna juga bisa melihat hasil XOR dari sebagian share. [Ruang kerja Berbagi Rahasia](frontend/src/pages/sharing.tsx) · [API pembagian dan rekonstruksi](src/api/routers/sharing.py#L57) · [Inti XOR](src/core/secret_sharing.py)

```mermaid
flowchart TD
    source["Pilih citra, mode kanal, jumlah share, dan seed"] --> gen["Buat n−1 share acak semu"]
    gen --> last["XOR citra dengan share acak untuk membentuk share terakhir"]
    last --> session["Simpan sesi dan tampilkan statistik share"]
    session --> choose["Pilih indeks share yang akan digabung"]
    choose --> xor["XOR share terpilih per elemen"]
    xor --> complete{"Semua share utuh dari sesi dipilih?"}
    complete -->|Ya| original["Piksel asli kembali dan MSE bernilai 0"]
    complete -->|Sebagian share| partial["Tampilkan hasil parsial dan metrik perbandingan"]
```

### Unduh share dan rekonstruksi dari berkas

Share dapat diunduh sebagai NPY. PNG tersedia untuk keabuan, RGB, dan satu band. Rekonstruksi dari berkas menerima 2–8 share dengan bentuk serta tipe data yang sama. Pemilihan citra pembanding dapat menghasilkan metrik jika mode referensinya didukung. Gunakan semua share dari pembagian yang sama untuk memulihkan citra asli. [Panel berkas share](frontend/src/pages/sharing/reconstruction.tsx) · [API unduh](src/api/routers/sharing.py#L92) · [API rekonstruksi dari unggahan](src/api/routers/sharing.py#L145)

```mermaid
flowchart TD
    share["Pilih share dari sesi"] --> download["Unduh PNG atau NPY sesuai mode"]
    download --> files["Unggah berkas share untuk digabung"]
    files --> valid{"Jumlah, format, bentuk, dan tipe data sesuai?"}
    valid -->|Tidak| invalid["Tampilkan alasan penolakan"]
    valid -->|Ya| xor["XOR seluruh berkas yang diterima"]
    xor --> preview["Tampilkan pratinjau hasil"]
    preview --> reference{"Referensi tersedia untuk perbandingan?"}
    reference -->|Ya| metrics["Tampilkan MSE, PSNR, dan verifikasi identik"]
    reference -->|Tidak| only["Sajikan pratinjau dan entropi"]
```

### Perubahan share, uji statistik, dan simulasi bit-flip

Bagian ini memakai sesi pembagian yang aktif. Perubahan share menguji dampak mengubah satu piksel, satu blok, atau bit acak. Uji statistik memeriksa kombinasi share dari awal dan akhir daftar, termasuk gabungan lengkap. CBIR pada hasil gabungan dapat diaktifkan jika label citra diketahui dan fitur yang dipilih tersedia. Simulasi bit-flip mengulang pembalikan bit untuk sejumlah peluang dan membandingkan galat empiris dengan teori. [Panel simulasi](frontend/src/pages/sharing/simulations.tsx) · [API simulasi](src/api/routers/sharing.py#L192) · [Inti probabilitas](src/core/probability.py)

```mermaid
flowchart TD
    session["Buka sesi pembagian"] --> test{"Pilih simulasi"}
    test -->|Perubahan share| tamper["Ubah salinan satu share"]
    tamper --> recon["Rekonstruksi dengan share yang diubah"]
    recon --> diff["Tampilkan peta selisih dan galat"]
    test -->|Uji statistik| subsets["Gabungkan kelompok share awal atau akhir"]
    subsets --> stats["Hitung entropi, chi-square, korelasi, dan MSE"]
    stats --> cbir["Opsional: cari citra serupa dengan CBIR"]
    test -->|Bit-flip| repeat["Ulangi simulasi untuk setiap probabilitas p"]
    repeat --> errors["Catat proporsi galat dan posisi galat pertama"]
    errors --> curves["Bandingkan dengan teori binomial, geometrik, dan Chebyshev"]
```

### Demo pemakaian ulang kunci dan paritas RAID 5

Kedua demo menggunakan citra sebagai contoh. Demo pertama memperlihatkan pembatalan kunci XOR yang digunakan dua kali. Demo kedua memakai satu blok paritas untuk memulihkan satu blok data yang dipilih. [Panel demo XOR](frontend/src/pages/sharing/attack-tabs.tsx) · [Kode demo](src/core/security_demos.py) · [API demo](src/api/routers/sharing.py#L338)

```mermaid
flowchart TD
    demo{"Pilih demo XOR"}
    demo -->|Kunci dipakai ulang| pair["Pilih dua citra dengan bentuk sama"]
    pair --> encrypt["XOR kedua citra dengan kunci yang sama"]
    encrypt --> leak["Bandingkan XOR kedua ciphertext dengan XOR citra asli"]
    demo -->|RAID 5| blocks["Pilih blok data dengan bentuk sama"]
    blocks --> parity["Hitung paritas dari seluruh blok"]
    parity --> recover["XOR paritas dengan blok yang tersisa"]
    recover --> verify["Bandingkan blok hasil dengan blok asli"]
```

### Lab Boolean, pembuktian, dan K-Map

Lab menerima ekspresi Boolean, membandingkan dua ekspresi, mendemonstrasikan gerbang XOR, dan menyederhanakan SOP (*sum of products*) dari minterm pada peta Karnaugh 2–4 variabel. [Halaman Lab Boolean](frontend/src/pages/boolean.tsx) · [API Boolean](src/api/routers/boolean.py) · [Inti Boolean](src/core/boolean_lab.py)

```mermaid
flowchart TD
    menu{"Pilih alat Boolean"}
    menu -->|Ekspresi| parse["Urai ekspresi dan evaluasi setiap kombinasi"]
    parse --> truth["Tampilkan tabel kebenaran, SOP kanonis, dan rangkaian"]
    menu -->|Pembuktian| eq["Bandingkan keluaran dua ekspresi per baris"]
    eq --> proof["Tampilkan ekuivalensi atau contoh penyangkal, dual, dan hukum yang tersedia"]
    menu -->|Gerbang XOR| gate["Bandingkan XOR dengan rangkaian AND, OR, dan NOT"]
    gate --> verify["Tampilkan rangkaian dan verifikasi tabel"]
    menu -->|K-Map| terms["Pilih 2 sampai 4 variabel dan minterm"]
    terms --> group["Susun sel dalam urutan Gray dan pilih grup pencakup"]
    group --> sop["Tampilkan SOP minimal"]
```

### Inspektor Matematika dan XOR satu piksel

Inspektor menyajikan langkah perhitungan yang dikirim ruang kerja CBIR, Berbagi Rahasia, dan Boolean. Di halaman Inspektor, pengguna juga dapat menguji langsung satu koordinat dan satu kanal citra. [Halaman Inspektor](frontend/src/pages/inspector.tsx) · [Komponen tampilan](frontend/src/components/inspector-view.tsx) · [API XOR piksel](src/api/routers/inspector.py)

```mermaid
flowchart TD
    inspect{"Sumber langkah perhitungan?"}
    inspect -->|Ruang kerja| action["Jalankan operasi di CBIR, Berbagi Rahasia, atau Boolean"]
    action --> steps["Ambil langkah terakhir yang dikirim ruang kerja"]
    steps --> viewer["Tampilkan rumus, nilai, atau tabel"]
    inspect -->|XOR piksel| pos["Pilih citra, koordinat, kanal, dan jumlah share"]
    pos --> value["Baca nilai piksel dan tulis dalam biner"]
    value --> recon["Bentuk share dan XOR kembali"]
    recon --> compare["Bandingkan hasil dengan nilai piksel asli"]
    compare --> viewer
```

### Percobaan C1–C4c

Runner menghitung hasil dan menyimpannya sebagai JSON. Halaman **Percobaan** mengambil daftar melalui `GET /api/experiments`, lalu mengambil detail percobaan yang dipilih. [Runner percobaan](src/experiments/run_all.py) · [API percobaan](src/api/routers/experiments.py) · [Tampilan hasil](frontend/src/pages/experiments.tsx)

```mermaid
flowchart TD
    index["Manifest, indeks, dan citra EuroSAT"] --> runner["Jalankan enam percobaan"]
    runner --> results["Tulis C1–C4c.json"]
    runner --> cache["Tulis eval_cache.json"]
    results --> list["Muat daftar percobaan"]
    list --> select["Pilih ID percobaan"]
    select --> ready{"JSON tersedia?"}
    ready -->|Ya| render["Tampilkan parameter, grafik, tabel, dan temuan"]
    ready -->|Tidak| missing["Tampilkan pesan hasil belum tersedia"]
    cache --> cbir["Sediakan evaluasi prahitung untuk CBIR"]
```

| Percobaan | Masukan dan proses | Hasil |
| --- | --- | --- |
| [C1 · Jumlah bin](src/experiments/c1_bins.py) | Ubah jumlah bin dan jalankan CBIR. | Presisi, dimensi fitur, dan waktu. |
| [C2 · Metode pencarian dan klasifikasi](src/experiments/c2_metrics.py) | Uji tiga metrik histogram RGB dan Euclidean pada MLE. Bandingkan juga klasifikasi k-NN, GNB, dan Bayes diskret. | Presisi untuk pencarian, akurasi klasifikasi, serta matriks kebingungan terpilih. |
| [C3 · Galat bit](src/experiments/c3_bitflip.py) | Balik bit pada satu atau dua share untuk citra 8 dan 16 bit. | Selisih empiris terhadap teori, distribusi galat pertama, dan batas Chebyshev. |
| [C4a · Modalitas](src/experiments/c4a_modalities.py) | Bandingkan fitur warna, spasial, MLE, dan multispektral pada kelas tutupan vegetasi yang mirip. | Presisi dan akurasi per konfigurasi serta matriks kebingungan terbaik. |
| [C4b · Share parsial](src/experiments/c4b_partial_shares.py) | Bentuk 2, 3, 4, atau 8 share. Uji gabungan parsial dan lengkap dengan CBIR serta ubah satu piksel share. | Presisi, statistik share, dan dampak perubahan piksel. |
| [C4c · Kompleksitas](src/experiments/c4c_complexity.py) | Ubah ukuran koleksi. Ukur waktu top-k CBIR dan jumlah perbandingan pencarian ID eksak. | Waktu per kueri dan rata-rata perbandingan empiris serta teoretis. |

**Percobaan pencarian dan klasifikasi**

```mermaid
flowchart TD
    input["Indeks latih dan kueri uji"] --> c1["C1: Ubah jumlah bin RGB"]
    input --> c2["C2: Ubah metrik atau metode klasifikasi"]
    input --> c4a["C4a: Ubah modalitas pada kelas vegetasi"]
    c1 --> out1["Bandingkan dimensi, presisi, dan waktu"]
    c2 --> out2["Bandingkan presisi dan akurasi"]
    c4a --> out3["Bandingkan hasil per fitur dan metrik"]
```

**Percobaan XOR dan skala pencarian**

```mermaid
flowchart TD
    c3["C3: Bentuk share 8 dan 16 bit"] --> noise["Balik bit lalu rekonstruksi"]
    noise --> theory["Bandingkan galat dengan teori"]
    c4b["C4b: Bentuk 2, 3, 4, atau 8 share"] --> xor["Uji XOR parsial, lengkap, dan perubahan piksel"]
    xor --> test["Ukur kemiripan dengan CBIR dan statistik"]
    c4c["C4c: Ubah ukuran koleksi"] --> timing["Ukur waktu top-k CBIR dan hitung langkah scan ID"]
    timing --> avg["Bandingkan rata-rata langkah dengan nilai harapan"]
```

### Persiapan dataset dan artefak

Manifest memasangkan JPG dengan TIFF berdasarkan ID, mencatat kelas, menetapkan split latih/uji, dan menandai galeri. Indeks menyimpan hitungan histogram, vektor momen, dan parameter standardisasi. Galeri deployment menyertakan TIFF untuk pratinjau dan pengolahan piksel multispektral. [Manifest](src/data/manifest.py) · [Pembuat indeks](tools/build_index.py) · [Pembuat galeri](tools/make_gallery.py) · [Pembuat subset](tools/make_colab_subset.py)

```mermaid
flowchart TD
    dataset["EuroSAT RGB dan TIFF 13 band"] --> manifest["Pasangkan ID dan susun manifest latih atau uji"]
    manifest --> prepare["Hitung skala band dari sampel latih"]
    prepare --> index["Ekstrak fitur dan buat paket thumbnail"]
    index --> assets["Simpan index.npz, scale.json, dan thumbs.pack"]
    manifest --> gallery["Siapkan TIFF galeri deployment"]
    assets --> api["FastAPI memuat indeks dan memakai galeri"]
    gallery --> api
    dataset --> subset["Kemas ZIP subset untuk Colab"]
```

### Build, deployment, dan Colab

```mermaid
flowchart TD
    push["Push ke main atau jalankan workflow"] --> docker["Build Docker dengan frontend, API, dan hasil JSON"]
    release["Arsip aset dari GitHub Releases"] --> docker
    docker --> ghcr["Publikasikan image ke GHCR"]
    ghcr --> azure["Azure Container Apps menjalankan image"]
    azure --> browser["FastAPI menyajikan React dan API"]
    colab["Jalankan semua sel notebook Colab"] --> zip["Unduh subset dan periksa SHA-256"]
    zip --> prepare["Siapkan manifest dan indeks subset"]
    prepare --> demo["Jalankan demo dan runner C1 sampai C4c"]
    demo --> outputs["Tampilkan hasil dan simpan JSON subset"]
```

## Penerapan materi Matematika Diskrit

Nomor halaman mengikuti posisi halaman di **Matdis.pdf** gabungan, mulai dari 1.

| Materi | Halaman PDF | Penerapan dan lokasi kode |
| --- | --- | --- |
| Probabilitas diskrit dan PMF | 43–47, 112–114, 237 | Jumlah piksel tiap bin dibagi total piksel untuk membentuk distribusi empiris. [Histogram dan PMF](src/core/stats.py#L4) |
| Nilai harapan, variansi, dan momen | 59, 82, 114–115, 143–145, 237 | Ringkasan kanal memakai mean, variansi, skewness, dan kurtosis. Mode grid memakai mean, simpangan baku, dan skewness per sel. [Statistik kanal](src/core/stats.py#L35) · [Fitur grid](src/core/cbir.py#L94) |
| MGF dan MLE Normal | 94–95, 104–110, 121 | Inspektor membandingkan turunan numerik MGF dengan momen mentah. MLE dipakai untuk estimasi mean dan variansi per kanal, serta parameter Gaussian per kelas. [MGF dan MLE](src/core/stats.py#L61) · [Gaussian per kelas](src/core/probability.py#L66) |
| Ukuran kemiripan dan presisi | 116–117, 120, 122, 238, 241, 243 | Urutan top-k memakai jarak kecil sebagai hasil terdekat. Skor irisan `I` diubah menjadi jarak `1 − I`. Evaluasi mengukur proporsi hasil yang sekelas. [Metrik dan top-k](src/core/cbir.py#L138) · [Evaluasi](src/experiments/common.py#L80) |
| Probabilitas bersyarat, total, dan Bayes | 4, 23, 28, 51–52 | Prior kelas dan likelihood bin dari data latih menghasilkan posterior. Gaussian Naive Bayes memakai fitur kontinu dan asumsi independensi bersyarat yang berkaitan dengan konsep independensi pada hlm. 78. [Probabilitas](src/core/probability.py) · [API Bayes](src/api/routers/cbir.py#L159) |
| NDVI dan NDWI sebagai fitur | 112–117, 237–238 | Halaman tersebut menjelaskan alur piksel → histogram → ukuran kemiripan. Proyek menerapkannya pada level indeks spektral. Rumus spektralnya berasal dari penginderaan jauh. [Spektral](src/core/spectral.py) · [Histogram NDVI/NDWI](src/core/cbir.py#L55) |
| Aljabar Boolean, gerbang, dan pembuktian | 156–157, 162, 164–176, 202–205 | Evaluasi ekspresi menghasilkan tabel kebenaran dan rangkaian. Lab memeriksa identitas, seperti De Morgan, dan menampilkan bentuk dual. [Inti Boolean](src/core/boolean_lab.py) · [API pembuktian](src/api/routers/boolean.py#L42) |
| Peta Karnaugh | 178–189, 191 | Sel minterm diurutkan dengan Gray code dan dihimpun dalam grup berpangkat dua untuk memperoleh SOP minimal. Materi memberi contoh 2–3 variabel. Lab mendukung hingga 4. [K-Map](src/core/boolean_lab.py#L278) |
| XOR, rekonstruksi, dan distribusi seragam | 202–206, 212–214, 222–225, 229, 239–241 | Pembatalan XOR memulihkan citra. Distribusi seragam menjelaskan mengapa gabungan parsial terlihat seperti derau ketika share acak dan independen. MSE dan PSNR mengukur kualitas rekonstruksi. [Pembagian XOR](src/core/secret_sharing.py) · [Metrik rekonstruksi](src/api/routers/sharing.py#L45) |
| Pemakaian ulang kunci dan paritas | 215–219 | XOR membatalkan kunci yang sama di dua ciphertext. Di demo RAID 5, paritas dan blok yang tersisa memulihkan satu blok. [Demo XOR](src/core/security_demos.py) |
| Binomial, geometrik, dan Chebyshev | 62, 74–75, 86, 97, 240 | C3 dan simulasi Bit-flip membandingkan jumlah piksel salah dengan teori, posisi salah pertama dengan distribusi geometrik, dan frekuensi ekor dengan batas Chebyshev. [C3](src/experiments/c3_bitflip.py) · [Simulasi interaktif](src/api/routers/sharing.py#L266) |
| Nilai harapan pada kompleksitas | 59, 69–70 | C4c menghitung rata-rata perbandingan ID eksak sebesar `(N+1)/2` jika target selalu ada dan posisinya seragam. Slide hlm. 70 memakai model biaya perbandingan yang berbeda. [C4c](src/experiments/c4c_complexity.py) |
| Protokol proyek | 235–241, 243 | C1 dan C2 menguji pencarian citra, C3 menguji galat, C4a membandingkan modalitas, C4b menghubungkan CBIR dengan share parsial, dan C4c menguji skala pencarian. [Runner percobaan](src/experiments/run_all.py) |

Untuk demo di web, skema mendukung 2–8 share. Ketentuan proyek di hlm. 241 meminta **n ≥ 3**, sehingga contoh presentasi dapat memakai skema **(3,3)**.

## Build dan deploy lokal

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

## Deployment Cloud & Reproduksi Colab

**Rilis aset.** GitHub Releases `v1.0` menyediakan `eurosat_subset_v1.zip` beserta `eurosat_subset_v1.zip.sha256`, serta `space_assets_v1.tar.gz` yang berisi indeks, paket thumbnail, dan galeri. [GitHub Releases v1.0](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/releases/tag/v1.0)

**Build dan deployment.** GitHub Actions membangun image Docker saat ada push ke `main` atau saat workflow dijalankan manual. Build mengambil aset rilis dan menerbitkan `ghcr.io/aryalaniriyongganinurdian/citrasatelit:latest`. Azure Container Apps menjalankan image di region **Indonesia Central** dengan port target `7860`. [Workflow penerbitan](.github/workflows/publish-image.yml) · [Dockerfile](Dockerfile) · [Aplikasi Web Azure](https://citrasatelit.blueisland-248683e9.indonesiacentral.azurecontainerapps.io)

**Colab satu klik.** Buka notebook dan pilih **Runtime → Jalankan semua**. Mode bawaan `colab_instant` mengunduh dan memverifikasi ZIP terhadap `.sha256`, memeriksa checksum berkas di dalam ZIP, lalu menjalankan demo dan percobaan dengan 1.600 citra latih dan 400 citra uji. Hasil JSON tersimpan di `/content/data/results/colab_instant`. [Buka notebook di Google Colab](https://colab.research.google.com/github/AryaLaniRiyongganiNurdian/CitraSatelit/blob/main/notebooks/citrasatelit.ipynb)
