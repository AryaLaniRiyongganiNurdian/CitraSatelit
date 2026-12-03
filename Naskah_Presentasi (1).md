# CitraSatelit | Materi presentasi

## Pengenalan program

CitraSatelit membantu pengguna mencari gambar satelit yang mirip dan membagi sebuah gambar menjadi beberapa *share* (bagian data). Misalnya, satu gambar hutan dapat digunakan untuk mencari gambar lain dengan sebaran warna serupa. Gambar hutan itu juga dapat dibagi, lalu dipulihkan dengan menggabungkan seluruh bagiannya. Kedua fitur ini digunakan bersama untuk menguji apakah pencarian masih bisa mengenali kelas hutan ketika hanya sebagian *share* yang tersedia.

## 1. Beranda dan Penjelajah Citra

Pengguna mencari gambar berdasarkan ID (kode pengenal gambar) atau kategori, misalnya Forest (hutan). Tampilan RGB (Red, Green, Blue atau merah, hijau, dan biru) memperlihatkan warna alami. Dua tampilan lain memakai NDVI (Normalized Difference Vegetation Index, indeks untuk menonjolkan tumbuhan) dan NDWI (Normalized Difference Water Index, indeks untuk menonjolkan air permukaan).

**Rumus indeks vegetasi NDVI dan indeks air NDWI**

$$
\mathrm{NDVI}=\frac{B08-B04}{B08+B04},\qquad \mathrm{NDWI}=\frac{B03-B08}{B03+B08}.
$$

B03, B04, dan B08 adalah pengukuran pantulan cahaya hijau, merah, dan inframerah dekat pada piksel yang sama (satu titik pada gambar).

## 2. Pencarian gambar serupa

CBIR (Content-Based Image Retrieval, pencarian gambar berdasarkan isinya) menggunakan gambar dari galeri atau unggahan sebagai contoh. Histogram merangkum jumlah piksel di setiap kelompok nilai warna. Pada mode kisi, gambar dibagi menjadi beberapa petak agar ciri warna tiap petak dapat dibandingkan.

**Rumus frekuensi relatif, nilai harapan, dan variansi**

$$
p_j=\frac{h_j}{N},\qquad \mu=\sum_j x_jp_j,\qquad \sigma^2=\sum_j(x_j-\mu)^2p_j.
$$

Mode MLE (Maximum Likelihood Estimation, metode untuk menaksir parameter yang paling sesuai dengan data) merangkum tiap lapisan warna menggunakan rata-rata dan simpangan baku. Simpangan baku diperoleh dari akar variansi taksiran.

**Rumus MLE untuk rata-rata dan variansi distribusi normal**

$$
\widehat\mu=\frac{1}{n}\sum_{i=1}^n x_i,\qquad
\widehat{\sigma}^{\,2}=\frac{1}{n}\sum_{i=1}^n(x_i-\widehat\mu)^2.
$$

Hasil pencarian diurutkan dari jarak terkecil. Contoh pencarian menggunakan Forest_1272, histogram RGB dengan 32 bin (kelompok intensitas), dan lima hasil teratas. Pilihan ukuran kemiripannya adalah jarak Euclidean, jarak Chi-square, dan irisan histogram.

**Rumus jarak Chi-square antara dua histogram**

$$
d_{\chi^2}(p,q)=\sum_{i:\,p_i+q_i>0}\frac{(p_i-q_i)^2}{p_i+q_i}.
$$

## 3. Evaluasi dan klasifikasi

Precision@k (proporsi gambar sekelas di antara k hasil teratas) menunjukkan seberapa sesuai hasil pencarian dengan kelas gambar contoh. Panel Percobaan Langsung juga dapat membandingkan pengaruh jumlah bin.

**Rumus presisi pada k hasil teratas**

$$
\mathrm{Precision@}k=\frac{\text{jumlah hasil sekelas}}{k}
$$

Untuk memprediksi kelas, k-NN (k-Nearest Neighbors, pemilihan kelas berdasarkan suara dari k gambar terdekat) menggunakan label gambar pembanding. Bayes diskret menghitung peluang kelas dari satu ciri yang dikelompokkan. Gaussian Naive Bayes menggabungkan beberapa ciri numerik dan memakai distribusi normal untuk tiap ciri dalam kelasnya. Kelas dengan peluang akhir terbesar menjadi prediksi.

**Teorema Bayes**

$$
P(B_j\mid A)=\frac{P(B_j)P(A\mid B_j)}{P(A)}.
$$

## 4. Berbagi Rahasia dan Rekonstruksi

Citra dibagi menggunakan XOR (Exclusive OR, operasi logika yang menghasilkan 1 jika dua bit berbeda). Untuk tiga share, program membuat dua bagian acak dan menghitung bagian ketiga. Pengguna dapat melihat statistik tiap bagian, mengunduhnya, dan mengunggahnya kembali untuk pemulihan.

**Rumus pembentukan dan rekonstruksi tiga share dengan XOR**

$$
S_3=I\oplus S_1\oplus S_2,\qquad S_1\oplus S_2\oplus S_3=I.
$$

Panel Rekonstruksi membandingkan setiap nilai hasil dengan nilai aslinya. Pada Forest_1272, penggabungan ketiga share menghasilkan MSE (Mean Squared Error, rata-rata kuadrat selisih) sebesar nol dan tidak ada piksel yang berbeda.

**Rumus rata-rata kuadrat galat**

$$
\mathrm{MSE}=\frac1L\sum_{i=1}^L(u_i-v_i)^2.
$$

## 5. Perubahan share dan uji gabungan parsial

Simulasi dapat mengubah satu piksel, satu blok piksel, atau membalik bit secara acak. Jika satu share terganggu dan setiap bit dibalik secara independen dengan peluang p, piksel yang menyimpan b bit tetap benar jika seluruh bitnya tetap. Peluang piksel salah diperoleh dari komplemennya.

**Aturan komplemen untuk peluang sedikitnya satu bit salah**

$$
q=1-(1-p)^b.
$$

Uji Keamanan memeriksa gabungan parsial (gabungan sebagian share) melalui keseragaman histogram, korelasi dengan gambar asli, dan pencarian gambar sekelas. Entropi mengukur seberapa tersebar nilai intensitas pada histogram.

**Rumus entropi Shannon**

$$
H=-\sum_{j:p_j>0}p_j\log_2 p_j.
$$

## 6. Demo XOR dan Lab Boolean

Demo penggunaan ulang kunci menunjukkan bahwa kunci yang sama saling membatalkan ketika dua hasil penyamaran digabung dengan XOR. Demo RAID 5 (Redundant Array of Independent Disks tingkat 5, sistem penyimpanan dengan data paritas) memperlihatkan cara memulihkan satu blok yang hilang dari paritas dan blok yang tersisa.

**Identitas pembatalan XOR dan rumus pemulihan blok dengan paritas**

$$
C_1\oplus C_2=I_1\oplus I_2,\qquad D_2=P\oplus D_1\oplus D_3.
$$

Lab Boolean menyediakan tabel kebenaran, pemeriksaan kesetaraan dan bentuk dual, langkah pembuktian, rangkaian XOR, serta peta Karnaugh (kisi untuk menyederhanakan rumus logika). Hasil fungsi dapat ditulis dalam bentuk SOP (Sum of Products, gabungan OR dari beberapa suku AND). OR berarti minimal satu masukan bernilai 1, sedangkan AND berarti kedua masukan bernilai 1.

**Bentuk aljabar XOR dan contoh penyederhanaan dengan hukum distributif serta komplemen**

$$
a\oplus b=ab'+a'b,\qquad F(A,B)=A'B+AB=B.
$$

## 7. Inspektor Matematika

Inspektor menampilkan langkah hitung dari fitur yang baru digunakan. Pada demo satu piksel, pengguna dapat melihat nilai tiap share dalam bentuk biner, lalu memeriksa hasil penggabungannya.

**Contoh rekonstruksi satu nilai piksel dengan XOR**

$$
25\oplus77\oplus48=100.
$$

## 8. Hasil percobaan

| Percobaan | Rumus atau ukuran | Hasil dan arti |
|---|---|---|
| **C1. Jumlah kelompok warna** | Precision@5 | Pada 500 gambar uji, presisi mencapai 65,04% dengan 8 bin, naik menjadi **74,32% dengan 32 bin**, lalu menjadi 73,48% dengan 256 bin. Dari pilihan yang diuji, 32 bin memberi hasil tertinggi. |
| **C2. Ukuran kemiripan** | Jarak Euclidean, irisan histogram, jarak Chi-square, dan akurasi k-NN | Pada RGB 32 bin, presisi lima hasil teratas mencapai 69,36% dengan Euclidean, 71,20% dengan irisan histogram, dan **74,32% dengan Chi-square**. Ketika lima tetangga dipakai untuk memilih satu kelas, prediksi k-NN dengan Chi-square benar pada **79,60%** gambar uji. |
| **C3. Galat bit** | Aturan komplemen | Untuk satu share terganggu dengan peluang pembalikan **1% per bit**, teori dan simulasi sama-sama menghasilkan sekitar **7,73% piksel salah** pada citra keabuan 8 bit. Perubahan satu dari delapan bit sudah mengubah nilai piksel. |
| **C4a. Jenis ciri citra** | Jarak Chi-square dan Precision@5 | Pada 200 gambar uji dari empat kelas vegetasi, presisi mencapai **75,5%** untuk keabuan, **89,9%** untuk RGB, dan **95,1%** untuk 13 lapisan pengukuran satelit. Tambahan lapisan membantu membedakan kelas pada pengujian ini. |
| **C4b. Gabungan share** | Precision@5 dan MSE | Pada 20 gambar uji, gabungan sebagian share menghasilkan presisi **10%**, setara acuan acak untuk sepuluh kelas. Setelah semua bagian digabung, gambar pulih identik (**MSE = 0**) dan presisi pencarian mencapai **75%**. |
| **C4c. Ukuran koleksi** | Waktu pencarian dan nilai harapan jumlah perbandingan | Waktu mencari lima gambar serupa naik dari **0,05 milidetik** pada 100 gambar menjadi **9,59 milidetik** pada 27.000 gambar. Dalam uji pencarian ID satu per satu pada 27.000 gambar, hasilnya sekitar **13.292 perbandingan**, dekat dengan nilai harapan **13.500,5**. |

**Rumus nilai harapan pada pencarian berurutan (C4c)**

$$
E(T)=\frac{N+1}{2}.
$$

Jika target selalu ada dan setiap posisi sama mungkin, jumlah perbandingan rata-rata untuk menemukan satu ID adalah sekitar separuh dari jumlah ID dalam koleksi.

## Kesimpulan

Pada pengujian 500 gambar, histogram RGB 32 bin dengan jarak Chi-square menghasilkan Precision@5 sebesar 74,32%. Pengujian pada 20 gambar menunjukkan hubungan antara pencarian dan pembagian citra. Ketika seluruh share tersedia, XOR memulihkan gambar hingga setiap piksel sama dengan sumbernya. Ketika hanya sebagian share tersedia, pencarian gambar sekelas mencapai tingkat acak pada pengujian tersebut.

[Data hasil percobaan C1 sampai C4c](https://github.com/AryaLaniRiyongganiNurdian/CitraSatelit/tree/d4e4022/results)
