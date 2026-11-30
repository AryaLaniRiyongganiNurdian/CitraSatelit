<p align="center"><img width="640" alt="Banner CitraSatelit" src="https://github.com/user-attachments/assets/ae69e584-e9ae-40be-922c-e0b16324f7a2"></p>
<h1 align="center">CitraSatelit</h1>
<p align="center">Laboratorium interaktif EuroSAT untuk pencarian citra berbasis konten, analisis multispektral, dan berbagi rahasia XOR.</p>
<p align="center"><a href="https://citrasatelit.blueisland-248683e9.indonesiacentral.azurecontainerapps.io">Aplikasi Web Azure</a> · <a href="https://colab.research.google.com/github/AryaLaniRiyongganiNurdian/CitraSatelit/blob/main/notebooks/citrasatelit.ipynb">Google Colab</a></p>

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
