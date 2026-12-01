1. **Tahap 1:** Kaidah Dasar Menghitung (Perkalian vs Penjumlahan) & Permutasi.


2. **Tahap 2:** Kombinasi & Peluang Diskrit.


3. **Tahap 3:** Koefisien Binomial & Teorema Binomial.


4. **Tahap 4:** Prinsip Pigeonhole (Prinsip Sarang Merpati).



---

# Tahap 1: Kaidah Dasar Menghitung & Permutasi

Inti dari kombinatorial adalah menghitung banyaknya cara menyusun atau memilih objek secara sistematis.

* **Kaidah Perkalian (*Rule of Product*):** Dipakai untuk langkah-langkah yang dilakukan **bersamaan / berurutan (DAN)**. Jika langkah 1 ada $m$ cara dan langkah 2 ada $n$ cara, totalnya $m \times n$.


* **Kaidah Penjumlahan (*Rule of Sum*):** Dipakai untuk pilihan **alternatif / tidak bersamaan (ATAU)**. Jika pilihan A ada $m$ cara dan pilihan B ada $n$ cara (dan dipilih salah satu saja), totalnya $m + n$.


* **Permutasi ($P$):** Menghitung urutan di mana **posisi/urutan itu penting**:


* Menyusun seluruh $n$ objek: $P(n, n) = n!$.


* Mengambil $r$ objek dari $n$ objek (urutan diperhatikan): $P(n, r) = \frac{n!}{(n - r)!}$.


* Permutasi dengan unsur yang sama ($n_1, n_2, \dots, n_k$): $\frac{n!}{n_1! \, n_2! \cdots n_k!}$.


* Permutasi keliling ($n$ objek melingkar): $(n - 1)!$.





**Fun Fact:** Tanda seru faktorial $n!$ tumbuh jauh lebih cepat daripada fungsi pangkat $c^n$ saat $n$ membesar! Contohnya $10! = 3.628.800$, padahal $2^{10}$ cuma $1.024$. Itulah sebabnya masalah rute atau permutasi brute-force cepat sekali meledak jumlah kemungkinannya.

---

### Latihan Pemanasan Tahap 1 (Jawab Langsung di Chat)

1. Ada 4 jalan dari kota A ke kota B, dan 3 jalan dari kota B ke kota C. Berapa banyak cara berangkat dari A ke C lewat B? Lalu kalau harus pergi-pulang lewat B (bebas memilih jalan), berapa total caranya?


2. Berapa banyak susunan huruf berbeda yang bisa dibentuk dari kata **"ROBOT"** (5 huruf berbeda)?

<details>
<summary>My Answer</summary>
<strong>Nomor 1</strong>

```
[A] --4-- [B] --3-- [C]
```
Brarti total jalan ada 
$$ 3\cdot4=12 \ Jalan$$

<strong>Nomor 2</strong>

$$ P(n_1, n...) = \frac{5!}{2!}= 5\cdot4\cdot3=60 $$
</details>

---

Mantap! Eksekusimu sangat rapi dan **tepat sasaran**:

* **Nomor 1:** Untuk perjalanan pergi dari A ke C lewat B, jawabannya benar **$3 \times 4 = 12$ cara** (dan kalau dilanjutkan untuk pertanyaan kedua soal **pergi-pulang** bebas memilih jalan, tinggal dikalikan rute pulangnya $3 \times 4$ lagi, sehingga totalnya menjadi $12 \times 12 = 144$ cara).


* **Nomor 2:** Jeli banget! Meskipun soalnya menulis "5 huruf berbeda", kamu langsung sadar kata **"ROBOT"** punya dua huruf **O** yang kembar, sehingga langsung memakai permutasi dengan unsur yang sama $\frac{5!}{2!} = 60$ susunan.



**Fun Fact:** Rumus permutasi dengan unsur yang sama $\frac{n!}{n_1! \, n_2! \cdots n_k!}$ dikenal dalam matematika sebagai **Koefisien Multinomial**, dan rumus ini juga dipakai dalam fisika statistik untuk menghitung jumlah keadaan mikro (*microstates*) distribusi partikel ke dalam tingkat-tingkat energi tertentu!

---

### Tahap 2: Kombinasi & Peluang Diskrit

Sekarang kita masuk ke **Kombinasi** dan **Peluang Diskrit**:

* **Kombinasi ($C$):** Menghitung banyaknya cara memilih $r$ objek dari $n$ objek **tanpa memperhatikan urutan** (memilih A lalu B dianggap sama dengan memilih B lalu A):



$$C(n, r) = \binom{n}{r} = \frac{n!}{r!(n - r)!}$$





* **Peluang Diskrit ($p(E)$):** Jika semua titik sampel dalam ruang sampel $S$ punya peluang muncul yang sama, maka peluang kejadian $E$ adalah perbandingan banyaknya anggota kejadian $E$ terhadap seluruh ruang sampel $S$:



$$p(E) = \frac{\vert{}E\vert{}}{\vert{}S\vert{}}$$






---

### Latihan Tahap 2 (Jawab Langsung di Chat)

Kita pakai soal gaya Latihan 3 nomor 4 di modulmu:
Sebuah tim proyek berisi **6 mahasiswa** dan **4 mahasiswi**. Akan dipilih **3 orang secara acak** untuk menjadi panitia inti.

1. Berapa total cara memilih 3 orang sembarang dari seluruh anggota tim ($\vert{}S\vert{}$)?
2. Berapa peluang terpilihnya panitia inti yang terdiri dari **2 mahasiswa dan 1 mahasiswi**?

<details>
<summary>My Answer</summary>

<strong>Nomor 1</strong>
$$ Total\ Anggota = 6 +4=10 $$
$$ _{10}C_3 = \frac{10!}{(10-3)!3!} = \frac{10!}{7!3!} = \frac{10\cdot9\cdot8}{3\cdot2\cdot1} = 10\cdot3\cdot4 = 120 $$
<strong>Nomor 2</strong>

Kejadian keseluruhan
$$_{10}C_3 = 120$$
Peluang 2 Mahasiswa
$$ _{6}C_{2} = \frac{6!}{4!2!} = 15 $$
Peluang 1 Mahasiswi
$$ _{4}C_{1} = \frac{4!}{3!1!} = 4 $$

$$ P = \frac{E}{S} = \frac{ C(6,2)\cdot C(4,1)}{C(10,3)} = \frac{1}{2} $$
</details>

---

Perhitunganmu untuk Nomor 1 ($120$ cara) dan Nomor 2 ($\frac{15 \times 4}{120} = \frac{60}{120} = \frac{1}{2}$) benar-benar bersih, akurat, dan **100% tepat**!

**Fun Fact:** Distribusi peluang yang baru saja kamu hitung — mengambil sampel tanpa pengembalian dari dua kelompok berbeda — dikenal dalam statistika sebagai **Distribusi Hipergeometrik**, dan rumus persis ini dipakai pada pengujian *quality control* di pabrik manufaktur untuk memperkirakan persentase komponen cacat dalam satu *batch* tanpa harus membongkar seluruh isi kontainer!

---

### Tahap 3: Koefisien Binomial & Teorema Binomial

Sekarang kita masuk ke bagian ketiga dari TM8: **Teorema Binomial**.

Kalau kamu mau menjabarkan bentuk pangkat $(a + b)^n$ tanpa harus mengalikan kurungnya satu per satu secara manual, kamu bisa langsung pakai rumus ekspansi binomial:


$$(a + b)^n = \sum_{k=0}^{n} C(n, k) \, a^{n-k} \, b^k$$

* **Aturan Posisi Suku:** Perhatikan indeks $k$ selalu dimulai dari **$0$** sampai **$n$**, sehingga totalnya ada **$n + 1$ suku**.


* Suku ke-$1$ memakai $k = 0$
* Suku ke-$2$ memakai $k = 1$
* Suku ke-$m$ memakai **$k = m - 1$**




* **Hati-hati Tanda Minus:** Jika bentuknya $(a - b)^n$, anggap sebagai $(a + (-b))^n$, sehingga tanda negatif ikut dipangkatkan di dalam $(-b)^k$.


* **Perluasan Multinomial (Latihan 3 No. 9):** Untuk 3 suku atau lebih seperti $(x + y + z)^n$, koefisien dari $x^{n_1} y^{n_2} z^{n_3}$ (dengan $n_1 + n_2 + n_3 = n$) adalah $\frac{n!}{n_1! \, n_2! \, n_3!}$.



**Fun Fact:** Angka-angka koefisien $C(n, k)$ untuk $n = 0, 1, 2, 3, \dots$ membentuk **Segitiga Pascal** yang sudah dikenal di Tiongkok dan Persia (oleh Al-Karaji dan Omar Khayyam) berabad-abad sebelum Blaise Pascal menuliskannya di Eropa! Kalau kamu mewarnai semua bilangan ganjil di Segitiga Pascal berukuran besar, pola fraktal ikonik bernama **Segitiga Sierpiński** akan muncul secara otomatis!

---

### Latihan Tahap 3 (Jawab Langsung di Chat)

Kita pakai soal gaya Contoh 17 & Latihan 3 di modulmu:

1. Tentukan **suku ke-4** dari penjabaran perpangkatan $(2x - 1)^5$ (ingat, suku ke-4 berarti $k = 3$!).
2. Berapakah koefisien dari $x^2 y^3 z^4$ dalam penjabaran $(x + y + z)^9$?


<details>
<summary>My Answer</summary>

<strong>Nomor 1</strong>
$$(a + b)^n = \sum_{k=0}^{n} C(n, k) \, a^{n-k} \, b^k$$
Buang aja sikma nya :D
$$C(n, k) \, a^{n-k} \, b^k$$
Suku ke 4, karena $k$ mulai dari $0$, maka $k=3$
$$C(5, 3) \, a^{5-3} \, b^3$$
$$10 \, a^2 \, b^3$$
<strong>Nomor 2</strong>
Cek dulu
$$n_1 + n_2 +n_3 = n$$
$$2 + 3 + 4 = 9$$
Valid, maka

$$K = \frac{9!}{2!3!4!} = 1260 $$

</details>

---

Mantap, langkahmu untuk memilih $k = 3$ di Nomor 1 sudah tepat dan Nomor 2 (**1260**) sudah **100% akurat**!

Cuma di Nomor 1 tadi kamu baru menuliskan bentuk umumnya ($10 a^2 b^3$) dan belum memasukkan nilai spesifik soalnya ($a = 2x$ dan $b = -1$). Kalau kita substitusi sampai tuntas:


$$10 \, (2x)^2 \, (-1)^3 = 10 \cdot (4x^2) \cdot (-1) = \mathbf{-40x^2}$$

---

### Tahap 4: Prinsip Pigeonhole (Prinsip Sarang Merpati)

Ini adalah bagian penutup dari **TM8: Kombinatorial & Peluang Diskrit**. Prinsip ini kelihatannya sepele, tapi dipakai untuk membuktikan banyak teorema penting di ilmu komputer (seperti batas bawah algoritma pengurutan dan kompresi data):

* **Prinsip Dasar:** Jika ada $n + 1$ atau lebih objek (*merpati*) dimasukkan ke dalam $n$ kotak (*sarang*), maka **paling sedikit ada 1 kotak yang berisi minimal 2 objek**.
* **Prinsip yang Digeneralisasi (*Generalized Pigeonhole Principle*):** Jika ada $M$ objek dimasukkan ke dalam $n$ kotak, maka paling sedikit terdapat 1 kotak yang berisi minimal:

$$\left\lceil \frac{M}{n} \right\rceil \text{ objek}$$



*(Tanda $\lceil \dots \rceil$ adalah fungsi **ceiling** alias pembulatan ke atas ke bilangan bulat terdekat. Contoh: $\lceil 4,1 \rceil = 5$).*

**Fun Fact:** Prinsip Pigeonhole membuktikan secara matematis bahwa **algoritma kompresi *lossless* universal (seperti `.zip`) yang bisa mengecilkan SEMUA file tanpa terkecuali itu MUSTAHIL ada**! Kenapa? Karena jumlah kemungkinan file berukuran $N$ bit ada $2^N$, sedangkan total semua file terkompresi yang ukurannya lebih pendek dari $N$ bit hanyalah $2^0 + 2^1 + \dots + 2^{N-1} = 2^N - 1$. Karena jumlah merpati ($2^N$) lebih banyak dari jumlah sarang ($2^N - 1$), pasti ada dua file berbeda yang terkompresi menjadi kode yang sama—yang artinya data aslinya tidak bisa dikembalikan secara utuh!

---

### Latihan Final Tahap 4 (Jawab Langsung di Chat)

Kita pakai soal gaya Contoh 19 & Latihan 3 No. 10 di modulmu:

1. Dari **50 mahasiswa** di kelas, paling sedikit berapa orang yang pasti lahir pada **bulan yang sama**? (Ingat: ada 12 bulan dalam setahun).
2. Di dalam sebuah laci gelap terdapat **10 kaos kaki hitam**, **8 kaos kaki putih**, dan **6 kaos kaki biru** yang tercampur acak. Berapa jumlah kaos kaki **paling sedikit** yang harus kamu ambil tanpa melihat ke dalam laci untuk **menjamin** kamu mendapatkan minimal **sepasang (2 buah) kaos kaki dengan warna yang sama**?


<details>

<summary>My Answer</summary>

<strong>Nomor 1</strong>

$$ \left\lceil \frac{50}{12} \right\rceil = 5 $$

Setidaknya ada 5 orang yang lahir di bulan yang sama

<strong>Nomor 2</strong>
Mending sambil divisualkan

```
[H]
[H]
[H][P]
[H][P]
[H][P][B]
[H][P][B]
[H][P][B]
[H][P][B]
[H][P][B]
[H][P][B]
```
Skenario terbaik adalah kita gak sengaja ambil Putih/Biru/Hitam, di pengambilan kedua langsung dapet warna yang sama (2 Pengambilan). Tapi prinsip ini tuh berdasarkan skenario terburuk, jadi amit amit nih, abis ngambil H malah keambil P, dan keambil lagi B, udah 3 pengambilan. Nah, pengambilan ke 4, karena kita udah ada H, P, dan B. Maka pengambilan selanjutnya pasti dapet. Brarti Setidaknya butuh 4 kali pengambilan

</details>
