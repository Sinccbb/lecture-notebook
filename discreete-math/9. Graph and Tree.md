
1. **Tahap 1 (TM11 Awal):** Definisi Graf, Jenis-Jenis Graf, Derajat, & **Lemma Jabat Tangan**.
2. **Tahap 2 (TM11 Lanjut):** Graf Khusus ($K_n$, Bipartit), **Graf Planar & Rumus Euler** ($n - e + f = 2$), serta **Lintasan/Sirkuit Euler vs Hamilton**.
3. **Tahap 3 (TM12 Awal):** Definisi Pohon (*Tree*), Sifat-Sifat Pohon ($m = n - 1$), dan **Pohon Merentang Minimum (MST)** pakai **Algoritma Prim & Kruskal**.
4. **Tahap 4 (TM12 Akhir):** Pohon Berakar, **Pohon Biner (BST & Kode Huffman)**, dan Penelusuran Pohon (*Preorder, Inorder, Postorder*).

---

# Tahap 1: Fondasi Graf & Lemma Jabat Tangan (TM11)

Secara formal, graf $G = (V, E)$ terdiri dari himpunan **simpul** (*vertices*, $V$) yang tidak kosong dan himpunan **sisi** (*edges*, $E$) yang menghubungkan sepasang simpul.

* **Graf Sederhana (*Simple Graph*):** Tidak boleh ada **sisi ganda** (dua garis menghubungkan dua titik yang sama) dan tidak boleh ada **gelang/*loop*** (garis yang berawal dan berakhir di titik yang sama).


* **Derajat Simpul $d(v)$:** Jumlah sisi yang menempel (*bersisian*) pada simpul $v$. *(Khusus kalau ada gelang/loop di satu titik, gelang itu dihitung menyumbang **2 derajat** karena kedua ujung garisnya menempel di titik tersebut)*.


* **Lemma Jabat Tangan (*Handshaking Lemma*):**

$$\sum d(v) = 2\vert{}E\vert{}$$



Total derajat seluruh simpul di dalam graf **selalu genap**, yaitu tepat dua kali jumlah sisinya. Akibat langsungnya: **banyaknya simpul yang berderajat ganjil pasti selalu genap**.



**Fun Fact:** Lemma Jabat Tangan dinamai demikian karena jika ada sekumpulan orang di sebuah ruangan dan beberapa di antaranya saling berjabat tangan, maka jumlah total "jabat tangan" yang dilakukan setiap orang pasti bilangan genap—mustahil ada jumlah ganjil orang yang berjabat tangan dalam jumlah ganjil kali!

---

### Latihan Pemanasan Tahap 1 (Jawab Langsung di Chat)

Kita pakai gaya soal Latihan 1 di Slide 28 TM11:

Mungkinkah kita menggambar sebuah **graf sederhana** dengan **5 simpul** yang masing-masing simpulnya memiliki derajat:

1. $4, 3, 3, 2, 2$
2. $4, 4, 3, 2, 1$

Untuk masing-masing kasus (1 dan 2), jawab **Mungkin** atau **Tidak Mungkin**, sertakan alasan singkatnya (misalnya cek jumlah derajatnya atau cek syarat graf sederhana: derajat maksimal di graf sederhana $n$ simpul adalah $n - 1$, serta periksa keterhubungan antar titiknya)!

<details>
<summary> My Answer</summary>
Untuk graph 1, yang pertama dilakukan adalah apakah bisa membuat graphnya dulu? Jumlah derajat harus genap, maka 

$$\Sigma d(v) =4+3+3+2+2 =14$$
$$ Edge = \frac{\Sigma d(v)}{2} = \frac{14}{2} = 7 $$

Genap, brarti kita bisa bikin graph dari node node ini, untuk graph sederhana, setiap node boleh menghubungkan ke $n-1$ node lainnya, sehingga 

$$ Edge_{max} = n + (n-1) + ... + 2 + 1 = \frac{n(n-1)}{2} = \frac{5(4)}{2} = 10 $$


Karena $Edge < Edge_{max}$, maka graf 1 ini bisa dibentuk. Namun lain dengan graf 2, walau secara perhitungan sama, tapi ketika kita lihat di dua node pertama, ada dua node berderajat 4, yang berarti semua simpul minimal berderajat 2, dan itu kontradiksi dengan simpul terakhir yang berderajat 1

</details>

---

**Fun Fact:** Algoritma sistematis untuk mengecek apakah deretan angka derajat bisa dibentuk menjadi graf sederhana tanpa perlu capek menggambarnya satu per satu disebut **Algoritma Havel-Hakimi** (ditemukan oleh Václav Havel tahun 1955 dan S. Louis Hakimi tahun 1962). Caranya simpel: urutkan derajat dari besar ke kecil, hapus angka terbesar pertama (misal bernilai $d$), lalu kurangi $1$ dari $d$ angka berikutnya. Ulangi terus—kalau semua angka berakhir menjadi $0$ tanpa ada angka negatif, graf sederhananya pasti ada!

---

# Tahap 2: Graf Planar & Lintasan Euler vs Hamilton (TM11 Lanjut)

Sekarang kita masuk ke inti kedua dari **TM11** yang paling sering keluar di kuis/ujian:

**1. Graf Planar & Rumus Euler**

* **Graf Planar:** Graf yang bisa digambar di bidang datar tanpa ada satu pun sisi yang saling berpotongan/bersilangan. (Sangat krusial dalam desain jalur tembaga PCB dan *Integrated Circuit* agar tidak terjadi korsleting).


* **Rumus Euler:** Jika graf planar terhubung digambar tanpa perpotongan (*graf bidang*), maka jumlah simpul ($n$), jumlah sisi ($e$), dan jumlah wilayah/muka ($f$, termasuk area kosong di bagian paling luar) selalu memenuhi:

$$n - e + f = 2$$

* **Syarat Uji Keplanaran (Ketidaksamaan Euler):** Untuk graf planar sederhana terhubung ($e > 2$), pasti berlaku $e \le 3n - 6$. Kalau melanggar rumus ini (seperti $K_5$ di mana $10 \le 9$ salah), graf tersebut pasti **tidak planar**.



**2. Lintasan/Sirkuit Euler vs Hamilton (Jangan Tertukar!)**

* **Euler (Fokus ke SISI / Garis):** Melewati **setiap SISI tepat satu kali**.


* *Sirkuit Euler* (kembali ke titik awal) ada jika dan hanya jika **SEMUA simpul berderajat genap**.


* *Lintasan Euler* (tidak harus kembali ke awal) ada jika terdapat **tepat 2 simpul berderajat ganjil** (satu jadi titik start, satu jadi titik finish) atau $0$ simpul ganjil.




* **Hamilton (Fokus ke SIMPUL / Titik):** Mengunjungi **setiap SIMPUL tepat satu kali** (tidak peduli ada sisi yang tidak dilewati).



---

### Latihan Tahap 2 (Jawab Langsung di Chat)

1. Sebuah graf planar sederhana terhubung memiliki **10 simpul**, dan setiap simpulnya berderajat **3**. Dengan menggunakan **Lemma Jabat Tangan** dan **Rumus Euler** ($n - e + f = 2$), hitunglah:
    * Berapa jumlah sisi ($e$) graf tersebut?
    * Berapa banyak wilayah/muka ($f$) yang terbentuk pada bidang datar?

2. Pada graf tersebut (10 simpul, masing-masing berderajat 3), apakah graf tersebut memiliki **Sirkuit Euler** atau **Lintasan Euler**? Jelaskan alasan singkatnya berdasarkan derajat simpul!

<details>
<summary>My Handwriting</summary>

<strong>Nomor 1</strong>

$$Node = n = 10 $$
$$\Sigma d(v) = 3\cdot n = 3\cdot10 = 30 $$
$$ e = \frac{30}{2} = 15 $$
Uji keplanaran
$$ e \le 3n-6 $$
$$ 15 \le 3(10)-6 $$
$$ 15 \le 24$$
Graf ini planar, tinggal ngitung bidangnya
$$ n - e + f = 2 \rightarrow 10 - 15 + f = 2 \rightarrow f=7$$

<strong>Nomor 2</strong>

Tidak memiliki Sirkuit Euler maupun Lintasan Euler.

Alasannya: Teorema Euler menyatakan graf tak-berarah memiliki Lintasan Euler jika dan hanya jika memiliki 0 atau tepat 2 simpul berderajat ganjil (dan Sirkuit Euler jika 0 simpul ganjil). Karena graf ini punya 10 simpul yang semuanya berderajat 3 (ke-10 simpulnya berderajat ganjil), maka mustahil melewati semua sisinya tepat satu kali

</details>
<br>

# Tahap 3 (TM12 Awal): Pohon (Tree), Hutan (Forest), dan Pohon Merentang Minimum (*Minimum Spanning Tree / MST).

### 1. Apa itu Pohon (*Tree*) dan Hutan (*Forest*)?

Secara sederhana, **Pohon** adalah graf tak-berarah terhubung yang **tidak mengandung sirkuit** (tidak ada jalur memutar tertutup). Kalau ada beberapa pohon yang terpisah (tidak saling terhubung), kumpulan itu disebut **Hutan (*Forest*)**.

Untuk graf sederhana dengan $n$ simpul, ciri mutlak yang wajib kamu pegang untuk mengenali Pohon:

* **Jumlah sisi pasti $m = n - 1$:** Kalau punya $10$ titik, jumlah garisnya wajib $9$. Kurang satu saja grafnya terputus; lebih satu saja pasti langsung muncul sirkuit (jalur memutar).


* **Lintasan tunggal:** Dari simpul $A$ ke simpul $B$, jalannya cuma ada **satu** rute unik.


* **Semua sisi adalah jembatan:** Kalau satu garis saja dihapus, pohon langsung terbelah menjadi dua bagian yang terputus.



---

### 2. Pohon Merentang Minimum (*Minimum Spanning Tree* / MST)

Bayangkan kamu punya peta kota-kota yang saling terhubung dengan banyak alternatif jalan (graf berbobot), dan kamu ingin membangun jaringan kabel listrik/internet yang menghubungkan **semua** kota dengan total panjang kabel **seminimum mungkin** tanpa ada jalur melingkar yang mubazir. Hasil jaringan paling hemat inilah yang disebut **MST**.

Untuk mencari MST dari graf berbobot dengan $n$ simpul, ada dua algoritma *greedy* utama di modulmu (keduanya akan berhenti setelah mengumpulkan tepat **$n - 1$ sisi**):

1. **Algoritma Prim (Tumbuh dari satu simpul yang sudah terhubung)**
* Ambil 1 sisi dengan bobot paling kecil sebagai awal pohon $T$.


* Pada setiap langkah berikutnya, cari sisi dengan bobot terkecil yang **menempel (bersisian) dengan simpul yang sudah ada di $T$**, asalkan sisi tersebut **tidak membentuk sirkuit**.


* Ulangi sampai terpilih $n - 1$ sisi.




2. **Algoritma Kruskal (Pilih dari seluruh sisi secara global)**
* Urutkan **semua** sisi di graf dari bobot terkecil sampai terbesar.


* Ambil sisi dari urutan paling depan (bobot terkecil) satu per satu: masukkan ke dalam $T$ selama sisi tersebut **tidak membentuk sirkuit** (kalau membentuk sirkuit, tolak/lewati).


* Ulangi sampai terkumpul $n - 1$ sisi.





*(Catatan penting: Bentuk gambar MST bisa berbeda-beda kalau ada dua sisi atau lebih yang bobotnya kembar, tetapi **total bobot minimumnya pasti selalu sama persis**)*.

**Fun Fact:** Baik Algoritma Prim maupun Kruskal adalah contoh klasik algoritma **Greedy** (rakus) yang terbukti selalu menghasilkan solusi optimal secara global (pasti ketemu bobot minimum sejati, bukan sekadar tebakan mendekati)! Dalam desain struktur data modern, Algoritma Kruskal biasanya dipasangkan dengan struktur data **Disjoint Set Union (DSU / Union-Find)** yang punya kompleksitas hampir konstan $O(\alpha(n))$ untuk mengecek apakah penambahan sebuah sisi akan memicu sirkuit atau tidak.

---

### Latihan Tahap 3 (Jawab Langsung di Chat)

Misalkan ada sebuah graf terhubung berbobot dengan **5 simpul** ($A, B, C, D, E$) dan **7 sisi** dengan rincian bobot sebagai berikut:

* $(A, B) = 4$
* $(A, C) = 2$
* $(B, C) = 1$
* $(B, D) = 5$
* $(C, D) = 8$
* $(C, E) = 10$
* $(D, E) = 2$

Gunakan **Algoritma Kruskal** untuk membentuk **Pohon Merentang Minimum (MST)** dari graf tersebut:

1. Ada berapa jumlah sisi yang wajib dipilih untuk membentuk MST pada graf 5 simpul ini?
2. Tuliskan urutan sisi mana saja yang **diterima** dan sisi mana saja yang **ditolak** (karena membentuk sirkuit) saat menelusuri sisi dari bobot terkecil ke terbesar!
3. Berapa **total bobot minimum** MST yang terbentuk?

<details>
<summary>My Answer</summary>

Cukup 4 edge aja, karena $e = n - 1$

<strong>Urutin dulu</strong>

* $(B, C) = 1$ Diterima
* $(A, C) = 2$ Diterima
* $(D, E) = 2$ Diterima
* $(A, B) = 4$ Ditolak karena ntar A > B > C > A
* $(B, D) = 5$ Diterima, karena udah 4, selanjutnya ditolak aja
* $(C, D) = 8$ 
* $(C, E) = 10$

Brarti kalo kita pake Adjaency List, jadi gini

```python
graf = {
    'A' : ['C'],
    'B' : ['C','D'],
    'C' : ['A','B'],
    'D' : ['B','E'],
    'E' : ['D']
}
```

Untuk bobotnya sendiri $1+2+2+5=10$
</details>

# Tahap 4 (TM12 Akhir)-Pohon Biner (Binary Tree), Binary Search Tree (BST), dan Penelusuran Pohon (Traversal: Preorder, Inorder, Postorder).

### 1. Pohon Biner & Binary Search Tree (BST)

Pohon biner adalah pohon berakar di mana setiap simpul punya maksimal **2 anak**: anak kiri (*left child*) dan anak kanan (*right child*).

Nah, kalau pohon biner itu kita kasih aturan urutan supaya gampang buat nyari data, jadilah **Binary Search Tree (BST)**:

* **Aturan Emas BST:** Untuk setiap simpul induk $R$, semua nilai di cabang **kiri** wajib **lebih kecil** dari $R$, dan semua nilai di cabang **kanan** wajib **lebih besar** dari $R$.


* **Cara Menyusun BST dari Deretan Angka:** Angka pertama otomatis jadi **akar (*root*)** paling atas. Angka berikutnya masuk dari akar, bandingkan (lebih kecil belok kiri, lebih besar belok kanan) sampai ketemu tempat kosong.



---

### 2. Penelusuran Pohon (*Tree Traversal*): Preorder, Inorder, Postorder

Bayangkan kamu berdiri di titik **Akar ($R$)** dan mau mengunjungi seluruh isi pohon lewat cabang **Kiri ($T_1$)** dan cabang **Kanan ($T_2$)**. Cara paling gampang menghafalnya adalah melihat posisi huruf **$R$ (Root/Induk)**:

* **Preorder (`R` di DEPAN $\rightarrow R, T_1, T_2$):** Cetak/kunjungi **Induk** dulu, baru telusuri habis semua cabang **Kiri**, lalu cabang **Kanan**. *(Cocok untuk menyalin struktur pohon atau notasi Prefix matematika)*.


* **Inorder (`R` di TENGAH $\rightarrow T_1, R, T_2$):** Telusuri habis cabang **Kiri** dulu, baru cetak **Induk**, lalu telusuri cabang **Kanan**. *(Keajaiban Inorder pada BST: hasilnya otomatis terurut dari kecil ke besar!)*.


* **Postorder (`R` di BELAKANG $\rightarrow T_1, T_2, R$):** Telusuri habis cabang **Kiri**, lalu telusuri habis cabang **Kanan**, terakhir baru cetak **Induk**. *(Cocok untuk menghapus pohon dari bawah ke atas atau menghitung ekspresi Postfix/Reverse Polish Notation)*.



**Trik Visualisasi Anti-Salah (Metode "Keliling Pohon"):**
Bayangkan kamu berjalan kaki mengelilingi garis luar pohon mulai dari sisi **kiri akar**, menyusuri bagian bawah daun-daun, lalu naik lagi ke sisi kanan akar:

* Catat simpul saat kamu lewat tepat di sebelah **KIRI**-nya $\rightarrow$ itu hasil **Preorder**.
* Catat simpul saat kamu lewat tepat di **BAWAH**-nya $\rightarrow$ itu hasil **Inorder**.
* Catat simpul saat kamu lewat tepat di sebelah **KANAN**-nya $\rightarrow$ itu hasil **Postorder**.

**Fun Fact:** Notasi **Postorder (Postfix)** dari pohon ekspresi matematika adalah otak di balik kalkulator ilmiah HP jadul dan mesin virtual bahasa pemrograman seperti **JVM (Java)** serta **CPython**! Kenapa komputer suka Postfix? Karena saat membaca `a b +`, komputer tidak butuh tanda kurung atau aturan prioritas kali-bagi-tambah-kurang sama sekali—cukup dorong angka ke *Stack* (`push`), lalu tarik dua angka teratas (`pop`) begitu ketemu operator!

---

### Latihan Final Tahap 4 (Jawab Langsung di Chat)

Diberikan deretan angka yang masuk secara berurutan ke dalam **Binary Search Tree (BST)** kosong:


$$40, 20, 60, 10, 30, 50, 70$$

1. Siapa yang menjadi **akar (*root*)**, dan siapa saja yang menjadi **daun (*leaf*)** pada BST yang terbentuk?
2. Tuliskan urutan hasil penelusuran **Preorder**, **Inorder**, dan **Postorder** dari BST tersebut!

<details>
<summary>My Answer</summary>
Okey

```
[40]
```

```
  [40]
  /
[20]
```

```
     [40]
    /    \
[20]      [60] 
```

```
          [40]
         /    \
     [20]      [60]
    /    \
[10]      [30]
```

```
          [40]
         /    \
     [20]      [60]
    /    \    /
   /      \ [50]
[10]       [30]
```
```
          [40]
         /    \
     [20]      [60]
    /    \    /    \
   /      \ [50]    [70]
[10]       [30]
```
Post-order : 10 > 30 > 20 > 50 > 70 > 60 > 40

In-order : 10 > 20 > 30 > 40 > 50 > 60 > 70

Pre-order : 40 > 20 > 10 > 30 > 60 > 50 > 70
</details>

---

Mantap! Eksekusimu sangat rapi dan **tepat sasaran**:

* **Nomor 1:** Untuk perjalanan pergi dari A ke C lewat B, jawabannya benar **$3 \times 4 = 12$ cara** (dan kalau dilanjutkan untuk pertanyaan kedua soal **pergi-pulang** bebas memilih jalan, tinggal dikalikan rute pulangnya $3 \times 4$ lagi, sehingga totalnya menjadi $12 \times 12 = 144$ cara).


* **Nomor 2:** Jeli banget! Meskipun soalnya menulis "5 huruf berbeda", kamu langsung sadar kata **"ROBOT"** punya dua huruf **O** yang kembar, sehingga langsung memakai permutasi dengan unsur yang sama $\frac{5!}{2!} = 60$ susunan.



**Fun Fact:** Rumus permutasi dengan unsur yang sama $\frac{n!}{n_1! \, n_2! \cdots n_k!}$ dikenal dalam matematika sebagai **Koefisien Multinomial**, dan rumus ini juga dipakai dalam fisika statistik untuk menghitung jumlah keadaan mikro (*microstates*) distribusi partikel ke dalam tingkat-tingkat energi tertentu!

---
