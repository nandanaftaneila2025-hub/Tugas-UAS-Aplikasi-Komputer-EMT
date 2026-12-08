# EMT untuk Statistika
### Tugas Aplikom 8 — Input dan Output Berkas (Membaca dan Menulis Data)
**Nanda — 25030630013**

Di notebook ini, kita akan menunjukkan plot, tes, dan distribusi statistik utama di Euler.

Mari kita mulai dengan beberapa statistik deskriptif. Ini bukan pengantar untuk statistik, jadi kamu mungkin butuh sedikit latar belakang untuk memahami detailnya.

---

## 1. Statistik Deskriptif

Misalkan kita punya pengukuran berikut. Kita ingin menghitung nilai rata-rata dan deviasi standar yang terukur.

```emt
>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...
median(M), mean(M), dev(M),
% 999
% 999.9
% 2.72641400622
```

Kita dapat membuat diagram kotak-garis (box-and-whiskers plot) untuk data tersebut. Dalam kasus ini, tidak terdapat pencilan (outlier).

```emt
>aspect(1.75); boxplot(M):
```

Kami menghitung probabilitas bahwa suatu nilai lebih besar dari 1005, dengan asumsi nilai-nilai yang terukur berasal dari distribusi normal.

Semua fungsi untuk distribusi di Euler diakhiri dengan `...dis` dan menghitung fungsi distribusi kumulatif (CDF).

Kami mencetak hasilnya dalam persentase (%) dengan tingkat akurasi 2 digit menggunakan fungsi `print`.

```emt
>print((1-normaldis(1005,mean(M),dev(M)))*100,2,unit=" %")
% 3.07 %
```

Untuk contoh berikutnya, kita mengasumsikan jumlah pria dalam rentang ukuran tertentu sebagai berikut.

```emt
>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];
```

Berikut adalah plot distribusinya.

```emt
>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\/"):
```

Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel.

Tabel merupakan metode untuk menyimpan data statistik. Tabel kita harus memuat tiga kolom: awal rentang, akhir rentang, dan jumlah pria dalam rentang tersebut.

Tabel dapat dicetak dengan menyertakan judul kolom (header). Kita menggunakan vektor berisi string untuk menetapkan judul-judul kolom tersebut.

```emt
>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])
```

| BB | BA | Frek |
| --- | --- | --- |
| 155.5 | 159.5 | 22 |
| 159.5 | 163.5 | 71 |
| 163.5 | 167.5 | 136 |
| 167.5 | 171.5 | 169 |
| 171.5 | 175.5 | 139 |
| 175.5 | 179.5 | 71 |
| 179.5 | 183.5 | 32 |
| 183.5 | 187.5 | 8 |

Jika kita memerlukan nilai rata-rata dan statistik lainnya dari ukuran-ukuran tersebut, kita perlu menghitung titik tengah dari rentang-rentang yang ada. Kita dapat menggunakan dua kolom pertama dalam tabel kita untuk keperluan ini.

Simbol `|` digunakan untuk memisahkan kolom, sedangkan fungsi `writetable` digunakan untuk menulis tabel tersebut, dengan opsi `labc` untuk menentukan judul kolom.

```emt
>(T[,1]+T[,2])/2 // the midpoint of each interval
% 157.5, 161.5, 165.5, 169.5, 173.5, 177.5, 181.5, 185.5
```

Namun, lebih mudah untuk melipat rentang-rentang tersebut dengan vektor $[1/2, 1/2]$.

```emt
>M=fold(r,[0.5,0.5])
% [157.5, 161.5, 165.5, 169.5, 173.5, 177.5, 181.5, 185.5]
```

Sekarang kita dapat menghitung rerata dan simpangan sampel dengan frekuensi yang telah diberikan.

```emt
>{m,d}=meandev(M,v); m, d,
% 169.901234568
% 5.98912964449
```

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke dalam diagram batang di atas. Rumus untuk distribusi normal dengan nilai rata-rata $m$ dan simpangan baku $d$ adalah:

$$ f(x) = \frac{1}{d\sqrt{2\pi}} e^{-\frac{(x-m)^2}{2d^2}} $$

Karena nilai-nilainya berada di antara 0 dan 1, maka untuk memplotnya pada diagram batang, nilai tersebut harus dikalikan dengan 4 kali jumlah total data.

```emt
>plot2d("qnormal(x,m,d)*sum(v)*4", ...
xmin=min(r),xmax=max(r),>add,color=red):
```

---

## 2. Distribusi

### Distribusi Normal dan Eksponensial

Distribusi eksponensial jika fungsi kepadatan peluangnya (PDF) dinyatakan sebagai:

$$ f(x) = \lambda e^{-\lambda x}, \quad x \ge 0 $$

dengan parameter $\lambda$.

```emt
>plot2d(randexponential(1,1000,2),>distribution):
```

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi beserta kebalikannya.

```emt
>plot2d("normaldis",-4,4):
```

Berikut adalah salah satu cara untuk memplot kuantil.

```emt
>plot2d("qnormal(x,1,1.5)",-4,6); ...
plot2d("qnormal(x,1,1.5)",a=2,b=5,>add,>filled):
```

Probabilitas untuk berada di area berwarna hijau adalah sebagai berikut.

```emt
>normaldis(5,1,1.5)-normaldis(2,1,1.5)
% 0.248662156979
```

Hal ini dapat dihitung secara numerik dengan integral berikut.

```emt
>gauss("qnormal(x,1,1.5)",2,5)
% 0.248662156979
```

Mari kita bandingkan distribusi binomial dengan distribusi normal yang memiliki nilai rata-rata dan simpangan yang sama. Fungsi `invbindis()` melakukan interpolasi linear di antara nilai-nilai bilangan bulat.

```emt
>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5*sqrt(1000))
% 525.516721219
% 526.007419394
```

Fungsi `qdis()` merupakan kepadatan dari distribusi chi-square. Seperti biasa, Euler memetakan vektor ke fungsi ini. Dengan demikian, kita dapat dengan mudah membuat plot seluruh distribusi chi-square dengan derajat 5 hingga 30 melalui cara berikut.

```emt
>plot2d("qchidis(x,(5:5:50)')",0,50):
```

Euler memiliki fungsi-fungsi yang akurat untuk mengevaluasi distribusi. Mari kita periksa `chidis()` dengan menggunakan integral.

Penamaan fungsi-fungsi tersebut diupayakan agar konsisten. Contohnya:

- distribusi chi-kuadrat adalah `chidis()`,
- fungsi inversnya adalah `invchidis()`,
- fungsi kepadatan (densitas)-nya adalah `qchidis()`.

Komplemen dari distribusi tersebut (ekor atas/upper tail) adalah `chicdis()`.

```emt
>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)
% 0.527633447259
% 0.527633447259
```

### Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat menggunakan metode berikut. Pertama, kita tetapkan fungsi distribusinya.

```emt
>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6
% [0, 0.165, 0.335, 0.5, 0.666667, 0.833333, 1]
```

Artinya, dengan probabilitas sebesar $wd[i+1]-wd[i]$, kita menghasilkan nilai acak $i$.

Ini hampir merupakan distribusi seragam. Mari kita definisikan pembangkit bilangan acak untuk keperluan ini. Fungsi `find(v,x)` mencari nilai $x$ di dalam vektor $v$. Fungsi ini juga dapat digunakan untuk vektor $x$.

```emt
>function wrongdice (n,m) := find(wd,random(n,m))
```

Kesalahan tersebut begitu halus sehingga kita baru bisa melihatnya setelah melalui sangat banyak iterasi.

```emt
>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):
```

Berikut adalah fungsi sederhana untuk memeriksa apakah nilai-nilai $1 \dots K$ dalam $v$ terdistribusi secara seragam. Kita menerima hasilnya jika untuk semua frekuensi berlaku:

```emt
>function checkrandom (v, delta=1) ...
K=max(v); n=cols(v); fr=getfrequencies(v,1:K);
return max(fr/n-1/K)<delta/sqrt(n); endfunction
```

Memang, fungsi tersebut menolak distribusi seragam.

```emt
>checkrandom(wrongdice(1,1000000))
% 0
```

Dan ini menerima generator acak bawaan.

```emt
>checkrandom(intrandom(1,1000000,6))
% 1
```

Kita dapat menghitung distribusi binomial:

```emt
>bindis(410,1000,0.4)
% 0.751401349654
```

Fungsi Beta invers digunakan untuk menghitung selang kepercayaan Clopper-Pearson bagi parameter $p$. Tingkat yang digunakan secara baku adalah alfa.

Makna dari selang ini adalah jika $p$ berada di luar selang tersebut, maka hasil pengamatan berupa 410 dari 1000 kejadian merupakan peristiwa yang jarang terjadi.

```emt
>clopperpearson(410,1000)
% [0.37932, 0.441212]
```

Perintah-perintah berikut merupakan cara langsung untuk memperoleh hasil di atas. Namun, untuk nilai $n$ yang besar, penjumlahan langsung menjadi tidak akurat dan lambat.

```emt
>p=0.4; i=0:410; n=1000; sum(bin(n,i)*p^i*(1-p)^(n-i))
% 0.751401349655
```

Omong-omong, `invbindis()` menghitung kebalikan dari `binomialsum()`.

```emt
>invbindis(0.75,1000,0.4)
% 409.932733047
```

Dalam permainan Bridge, kita mengasumsikan terdapat 5 kartu yang belum diketahui (dari total 52 kartu) yang tersebar di dua tangan (masing-masing 26 kartu). Mari kita hitung probabilitas munculnya distribusi yang lebih buruk daripada 3:2 (seperti 0:5, 1:4, 4:1, atau 5:0).

```emt
>2*hypergeosum(1,5,13,26)
% 0.321739130435
```

Terdapat pula simulasi distribusi multinomial.

---

## 3. Memplot Data

### Data Pemilu Jerman (Contoh)

| Tahun | CDU/CSU | SPD | FDP | Gr | Li |
| --- | --- | --- | --- | --- | --- |
| 1990 | 48 | 36 | 12 | 1 | 3 |
| 1994 | 44 | 38 | 7 | 7 | 4 |
| 1998 | 37 | 45 | 6 | 7 | 5 |
| 2002 | 41 | 42 | 8 | 9 | 0 |
| 2005 | 37 | 36 | 10 | 8 | 9 |
| 2009 | 38 | 23 | 15 | 11 | 12 |
| 2013 | 49 | 31 | 0 | 10 | 10 |

Tentukan beberapa warna untuk setiap pihak.

```emt
>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];
```

Kini kita dapat memetakan hasil pemilihan umum tahun 2009 beserta perubahan-perubahannya ke dalam satu grafik. Kita dapat menambahkan vektor kolom ke masing-masing grafik tersebut.

```emt
>figure(2,1); ...
figure(1); columnsplot(BW[6,3:7],P,color=CP); ...
figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP); ...
figure(0):
```

Plot data menggabungkan baris-baris data statistik ke dalam satu plot.

```emt
>J:=BW[,1]'; DP:=BW[,3:7]'; ...
dataplot(YT,BT',color=CP); ...
labelbox(P,colors=CP,styles="[]",>points,w=0.2,x=0.3,y=0.4):
```

Plot kolom 3D menampilkan baris-baris data statistik dalam bentuk kolom. Kami menyediakan label untuk baris maupun kolom tersebut. "Angle" (sudut) merupakan sudut pandang tampilan.

```emt
>columnsplot3d(BT,P,YT,angle=30°):
```

Tabel berikut menampilkan data dalam bentuk yang lebih padat. Jika diperlukan, lebar kolom akan diperluas untuk menyesuaikan dengan label kolom tersebut.

```emt
>writetable(BT*100,wc=6,dc=0,>fixed,labc=P,labr=YT)
```

Perkalian matriks berikut menghasilkan jumlah persentase dari dua partai besar, yang menunjukkan bahwa partai-partai kecil telah memperoleh pijakan di parlemen hingga tahun 2009.

```emt
>BT1:=(BT.[1;1;0;0;0])'*100
% [84.29, 81.25, 81.1659, 82.7529, 72.9642, 61.8971, 79.8732]
```

Terdapat pula plot statistik sederhana. Kita menggunakannya untuk menampilkan garis dan titik secara bersamaan. Alternatif lainnya adalah dengan memanggil `plot2d` dua kali menggunakan opsi `>add`.

```emt
>statplot(YT,BT1,"b"):
```

### Contoh Data Lain

```emt
>x | y
% 1 | 2
% 2 | 3
% 3 | 1
% 4 | 5
% 5 | 6
% 6 | 3
% 7 | 7
% 8 | 8
% 9 | 9
% 10 | 8
```

```emt
>X[,2:3]
% 2 | 3
% 7 | 8
% 12 | 13
% 17 | 18
```

```emt
>(1:5)*(1:5)'
% 1 | 2 | 3 | 4 | 5
% 2 | 4 | 6 | 8 | 10
% 3 | 6 | 9 | 12 | 15
% 4 | 8 | 12 | 16 | 20
% 5 | 10 | 15 | 20 | 25
```

---

## 4. Pengantar bagi Pengguna R Project

Jelas bahwa EMT tidak bersaing dengan R sebagai perangkat lunak statistik. Akan tetapi, EMT juga menyediakan berbagai prosedur dan fungsi statistik, sehingga dapat memenuhi kebutuhan-kebutuhan dasar. Terlebih lagi, EMT dilengkapi dengan paket-paket komputasi numerik serta sistem aljabar komputer.

Catatan ini ditujukan bagi Anda yang sudah familier dengan R, namun perlu memahami perbedaan sintaks antara EMT dan R. Kami berupaya memberikan gambaran mengenai berbagai hal — baik yang tampak jelas maupun yang tidak — yang perlu Anda ketahui.

Selain itu, kami juga akan membahas cara untuk melakukan pertukaran data di antara kedua sistem tersebut.

Note that this is a work in progress.

### Sintaks Dasar

Hal pertama yang dipelajari dalam R adalah cara membuat vektor. Dalam EMT, perbedaan utamanya adalah operator `:` dapat menerima nilai langkah (step size). Selain itu, operator ini memiliki tingkat prioritas (binding power) yang rendah.

```emt
>n=10; 0:n/20:n-1
% [0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5, 5.5, 6, 6.5, 7, 7.5, 8, 8.5, 9]
```

Fungsi `c()` tidak ada. Anda dapat menggunakan vektor untuk menggabungkan berbagai elemen.

Contoh berikut — seperti banyak contoh lainnya — diambil dari dokumen "Introduction to R" yang disertakan dalam proyek R. Jika Anda membaca dokumen PDF tersebut, Anda akan mendapati bahwa tutorial ini mengikuti alur yang disajikan di dalamnya.

```emt
>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]
% [10.4, 5.6, 3.1, 6.4, 21.7, 0, 10.4, 5.6, 3.1, 6.4, 21.7]
```

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi `seq()` di R. Kita dapat menuliskan fungsi ini di EMT.

```emt
>function seq(a,b,c) := a:b:c; ... seq(0,-0.1,-1)
% [0, -0.1, -0.2, -0.3, -0.4, -0.5, -0.6, -0.7, -0.8, -0.9, -1]
```

Fungsi `rep()` dalam R tidak tersedia di EMT. Untuk input berupa vektor, fungsi tersebut dapat ditulis sebagai berikut.

```emt
>function rep(x:vector,n:index) := flatten(dup(x,n)); ... rep(x,2)
% [10.4, 5.6, 3.1, 6.4, 21.7, 10.4, 5.6, 3.1, 6.4, 21.7]
```

Perhatikan bahwa `=` atau `:=` digunakan untuk penugasan. Operator `->` digunakan untuk satuan dalam EMT.

```emt
>125km -> " miles"
% 77.6713990297 miles
```

Operator `<-` untuk penugasan sebenarnya menyesatkan dan bukan ide yang baik dalam R. Berikut ini akan membandingkan $a$ dan $-4$ di EMT.

```emt
>a=2; a<-4
% 0
```

EMT maupun R memiliki vektor bertipe boolean. Akan tetapi, di EMT, angka 0 dan 1 digunakan untuk merepresentasikan nilai false (salah) dan true (benar). Sementara itu, di R, nilai true dan false tetap dapat digunakan dalam operasi aritmetika biasa, sama seperti di EMT.

```emt
>x<5, %*x
% [0, 0, 1, 0, 0]
% [0, 0, 3.1, 0, 0]
```

EMT memunculkan galat atau menghasilkan NAN, bergantung pada flag "errors".

```emt
>errors off; 0/0, isNAN(sqrt(-1)), errors on;
% NAN 1
```

String dalam R dan EMT bersifat serupa. Keduanya menggunakan penyandian lokal (locale), bukan Unicode.

Dalam R, tersedia paket-paket untuk menangani Unicode. Di EMT, sebuah string dapat berupa string Unicode. String Unicode dapat dikonversi ke penyandian lokal, dan sebaliknya. Selain itu, `u"..."` dapat memuat entitas HTML.

```emt
>u"&#169; Ren&eacut; Grothmann"
% © René Grothmann
```

Penggabungan string dilakukan dengan menggunakan `+` atau `|`. Penggabungan ini dapat menyertakan angka, yang akan ditampilkan sesuai format saat ini.

```emt
>"pi = "+pi
% pi = 3.14159265359
```

### Pengindeksan

Dalam banyak kasus, cara kerjanya akan sama seperti di R.

Namun, EMT akan menafsirkan indeks negatif sebagai posisi yang dihitung dari bagian belakang vektor, sedangkan di R, `x[n]` ditafsirkan sebagai `x` tanpa elemen ke-$n$.

```emt
>x, x[1:3], x[-2]
% [10.4, 5.6, 3.1, 6.4, 21.7]
% [10.4, 5.6, 3.1]
% 6.4
```

Perilaku seperti di R dapat dicapai dalam EMT dengan menggunakan `drop()`.

```emt
>drop(x,2)
% [10.4, 3.1, 6.4, 21.7]
```

Dalam EMT, vektor logika tidak diperlakukan secara berbeda saat digunakan sebagai indeks, berbeda dengan di R. Di EMT, Anda perlu mengekstrak elemen-elemen yang bukan nol terlebih dahulu.

```emt
>x, x>5, x[nonzeros(x>5)]
% [10.4, 5.6, 3.1, 6.4, 21.7]
% [1, 1, 0, 1, 1]
% [10.4, 5.6, 6.4, 21.7]
```

Sama seperti di R, vektor indeks dapat memuat pengulangan.

```emt
>x[[1,2,2,1]]
% [10.4, 5.6, 5.6, 10.4]
```

Namun, pemberian nama untuk indeks tidak dimungkinkan dalam EMT. Bagi sebuah paket statistik, hal ini sering kali diperlukan untuk mempermudah akses ke elemen-elemen vektor.

Untuk meniru perilaku tersebut, kita dapat mendefinisikan suatu fungsi seperti berikut ini.

```emt
>function sel (v,i,s) := v[indexof(s,i)]; ...
s=["first","second","third","fourth"]; sel(x,["first","third"],s)
% [10.4, 3.1]
```

### Tipe Data

EMT memiliki lebih banyak tipe data tetap dibandingkan R. Di R, terdapat vektor yang dapat bertambah ukurannya (dinamis). Anda bisa membuat vektor numerik kosong $v$ lalu memberikan nilai pada elemen $v[17]$. Hal ini tidak dimungkinkan dalam EMT. Cara berikut ini agak kurang efisien.

```emt
>v=[]; for i=1 to 10000; v=v|i; end;
```

EMT kini akan menyusun sebuah vektor dengan menambahkan $v$ dan $i$ ke dalam stack, lalu menyalin vektor tersebut kembali ke variabel global $v$.

Cara yang lebih efisien adalah dengan mendefinisikan vektor tersebut terlebih dahulu.

```emt
>v=zeros(10000); for i=1 to 10000; v[i]=i; end;
```

Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti `complex()`.

```emt
>complex(1:4)
% [1+0i, 2+0i, 3+0i, 4+0i]
```

### Faktor, Tabel, dan Array

Untuk EMT, kita menambahkan indeks yang telah dihitung sebelumnya.

```emt
>function makef (t) ... ## Factor data
## Returns a collection with data t, unique data, indices. ## See: tapply
u=sort(unique(t));
return {{t,u,indexofsorted(u,t)}}; endfunction
>statef=makef(austates);
```

Kini, elemen ketiga dari koleksi tersebut akan berisi indeks-indeks.

```emt
>statef[3]
% [6, 5, 4, 2, 2, 3, 8, 8, 4, 7, 2, 7, 4, 4, 5, 6, 5, 3, 8, 7, 4, 2, 2, 8, 5, 1, 2, 7, 7, 1]
```

Kini kita dapat meniru `tapply()` dengan cara berikut. Fungsi ini akan mengembalikan tabel berupa kumpulan data tabel dan judul kolom.

```emt
>function tapply (t:vector,tf,f$:call) ... ## Makes a table of data and factors
## tf : output of makef() ## See: makef
uf=tf[2]; f=tf[3]; x=zeros(length(uf)); for i=1 to length(uf);
ind=nonzeros(f==i);
if length(ind)==0 then x[i]=NAN; else x[i]=f$(t[ind]);
endif; end;
return {{x,uf}}; endfunction
```

Kami tidak banyak menambahkan pemeriksaan tipe di sini. Satu-satunya tindakan pencegahan berkaitan dengan kategori (faktor) yang tidak memiliki data. Namun, sebaiknya periksa apakah panjang $t$ sudah tepat dan apakah koleksi $tf$ sudah benar.

Tabel ini dapat dicetak sebagai tabel menggunakan `writetable()`.

```emt
>writetable(tapply(incomes,statef,"mean"),wc=7)
```

**Array:** EMT hanya memiliki array dua dimensi. Tipe data ini disebut sebagai matriks. Meskipun demikian, fungsi untuk dimensi yang lebih tinggi — atau pustaka C untuk keperluan tersebut — dapat dibuat dengan mudah.

R mendukung lebih dari dua dimensi. Dalam R, array merupakan vektor yang dilengkapi dengan kolom dimensi.

Di EMT, vektor adalah matriks yang terdiri dari satu baris. Vektor tersebut dapat diubah menjadi matriks menggunakan fungsi `redim()`.

```emt
>shortformat; X=redim(1:20,4,5)
```

Ekstraksi baris dan kolom, atau submatriks, sangat mirip dengan yang ada di R.

Akan tetapi, di R, kita dapat menetapkan suatu nilai pada daftar indeks tertentu dari sebuah vektor. Hal yang sama di EMT hanya dapat dilakukan dengan menggunakan perulangan (loop).

```emt
>function setmatrixvalue (M, i, j, v) ...
loop 1 to max(length(i),length(j),length(v))
M[i{#},j{#}] = v{#};
end; endfunction
```

Kami menunjukkan hal ini untuk memperlihatkan bahwa matriks diteruskan melalui referensi (passed by reference) di dalam EMT. Jika Anda tidak ingin mengubah matriks asli $M$, Anda perlu menyalinnya di dalam fungsi tersebut.

```emt
>setmatrixvalue(X,1:3,3:-1:1,0); X,
```

Dalam EMT, perkalian luar (outer product) hanya dapat dilakukan antarvektor. Hal ini terjadi secara otomatis karena penggunaan bahasa matriks. Salah satu vektor harus berupa vektor kolom, sedangkan vektor lainnya harus berupa vektor baris.

Dalam dokumen PDF pengantar untuk R, terdapat sebuah contoh yang menghitung distribusi dari $ab-cd$, dengan $a$, $b$, $c$, dan $d$ dipilih secara acak dari rentang 0 hingga $n$. Solusi dalam R adalah dengan membentuk matriks berdimensi 4, lalu menerapkan fungsi `table()` pada matriks tersebut.

Tentu saja, hal ini bisa dicapai dengan menggunakan perulangan (loop). Namun, perulangan tidak efisien, baik dalam EMT maupun R. Dalam EMT, kita bisa menulis perulangan tersebut dalam bahasa C, yang akan menjadi solusi tercepat.

Akan tetapi, kita ingin meniru cara kerja R. Untuk itu, kita perlu meratakan (flatten) hasil perkalian $ab$ dan menyusunnya ke dalam sebuah matriks yang merepresentasikan $ab-cd$.

```emt
>a=0:6; b=a'; p=flatten(a*b); q=flatten(p-p'); ...
u=sort(unique(q)); f=getmultiplicities(u,q); ... statplot(u,f,"h"):
```

Selain multiplisitas eksak, EMT dapat menghitung frekuensi dalam vektor.

```emt
>getfrequencies(q,-50:10:50)
% [0, 23, 132, 316, 602, 801, 333, 141, 53, 0]
```

Cara termudah untuk memplot ini sebagai suatu distribusi adalah sebagai berikut.

```emt
>plot2d(q,distribution=11):
```

Namun, kita juga bisa menghitung jumlahnya terlebih dahulu untuk interval-interval tertentu. Tentu saja, proses ini secara internal menggunakan fungsi `getfrequencies()`.

Karena fungsi `histo()` menghasilkan frekuensi, kita perlu melakukan penskalaan agar integral di bawah grafik batang tersebut bernilai 1.

```emt
>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ... plot2d(x,y,>bar,style="/"):
```

### Daftar (Collection)

EMT memiliki dua jenis daftar. Salah satunya adalah daftar global yang bersifat dapat diubah (mutable), sedangkan jenis lainnya adalah tipe daftar yang bersifat tidak dapat diubah (immutable). Dalam konteks ini, kita tidak akan membahas daftar global.

Tipe daftar yang tidak dapat diubah ini disebut sebagai *collection* (koleksi) dalam EMT. Koleksi ini berperan layaknya sebuah struktur (structure) dalam bahasa C, namun elemen-elemen di dalamnya hanya diberi nomor, bukan nama.

```emt
>L={{"Fred","Flintstone",40,[1990,1992]}}
% Fred Flintstone 40
% [1990, 1992]
```

Saat ini elemen-elemen tersebut tidak memiliki nama, meskipun nama dapat ditetapkan untuk tujuan khusus. Elemen-elemen ini diakses menggunakan angka.

```emt
>(L[4])[2]
% 1992
```

Terakhir, kita memplot jumlah kemunculan setiap jarak dan membandingkannya dengan nilai yang diharapkan.

```emt
>a:=0.05; d:=differences(nonzeros(r<a));
>m=getmultiplicities(1:100,d); plot2d(m); ...
plot2d("n*(1-a)^(x-1)*a^2",color=red,>add):
>remvalue n;
```

---

## 5. Input dan Output Berkas (Membaca dan Menulis Data)

Sering kali Anda perlu mengimpor matriks data dari sumber lain ke dalam EMT. Tutorial ini menjelaskan berbagai cara untuk melakukannya. Fungsi sederhana yang dapat digunakan adalah `writematrix()` dan `readmatrix()`.

Mari kita peragakan cara membaca dan menulis vektor bilangan riil ke dalam sebuah berkas.

```emt
>a=random(1,100); mean(a), dev(a),
% 0.49815
% 0.28037
```

Untuk menulis data ke dalam sebuah berkas, kita menggunakan fungsi `writematrix()`.

Karena materi pengantar ini kemungkinan besar berada di direktori yang tidak memberikan hak akses tulis kepada pengguna, kita akan menulis data tersebut ke direktori utama (home directory) pengguna. Untuk buku catatan (notebook) milik Anda sendiri, langkah ini tidak diperlukan karena berkas data akan ditulis ke dalam direktori yang sama.

```emt
>filename="test.dat";
```

Sekarang kita menulis vektor kolom $a'$ ke dalam berkas tersebut. Hal ini menghasilkan satu angka pada setiap baris di dalam berkas tersebut.

```emt
>writematrix(a',filename);
```

Untuk membaca data, kita menggunakan `readmatrix()`.

```emt
>a=readmatrix(filename)';
```

Dan hapus berkas tersebut.

```emt
>fileremove(filename);
>mean(a), dev(a),
% 0.49815
% 0.28037
```

Fungsi `writematrix()` atau `writetable()` dapat dikonfigurasi untuk bahasa lain.

Sebagai contoh, jika Anda menggunakan sistem bahasa Indonesia (di mana tanda desimal berupa koma), maka file CSV yang diperlukan oleh Excel Anda harus menggunakan koma sebagai pemisah desimal dan titik koma (semicolon) sebagai pemisah antar-nilai (sebagai catatan, format standar CSV biasanya menggunakan koma sebagai pemisah antar-nilai). File bernama "test.csv" akan muncul di folder Anda saat ini.

```emt
>filename="test.csv"; ... writematrix(random(5,3),file=filename,separator=",");
```

Sekarang Anda dapat membuka file ini secara langsung menggunakan Excel versi bahasa Indonesia.

```emt
>fileremove(filename);
```

Terkadang kita memiliki string yang berisi token seperti berikut ini.

```emt
>s1:="f m m f m m m f f f m m f"; ... s2:="f f f m m f f";
```

Untuk melakukan tokenisasi ini, kita mendefinisikan sebuah vektor token.

```emt
>tok:=["f","m"]
% f m
```

Kemudian, kita dapat menghitung berapa kali setiap token muncul dalam string tersebut, lalu memasukkan hasilnya ke dalam sebuah tabel.

```emt
>M:=getmultiplicities(tok,strtokens(s1))_ ... getmultiplicities(tok,strtokens(s2));
```

Buatlah tabel dengan tajuk-tajuk token.

```emt
>writetable(M,labc=tok,labr=1:2,wc=8)
```

Untuk data statis, EMT dapat membaca dan menulis tabel.

```emt
>file="test.dat"; open(file,"w"); ...
writeln("A,B,C"); writematrix(random(3,3)); ... close();
```

Berkas tersebut tampak seperti ini.

```emt
>printfile(file)
% A,B,C 0.7003664386138074,0.1875530821001213,0.3262339279660414
% 0.5926249243193858,0.1522927283984059,0.368140583062521
% 0.8065535209872989,0.7265910840408142,0.7332619844597152
```

Dalam bentuknya yang paling sederhana, fungsi `readtable()` dapat membaca data ini dan mengembalikan kumpulan nilai serta baris-baris judul.

```emt
>L=readtable(file,>list);
```

Koleksi ini dapat dicetak ke dalam buku catatan atau ke sebuah berkas menggunakan `writetable()`.

```emt
>writetable(L,wc=10,dc=5)
```

Matriks nilai merupakan elemen pertama dari $L$. Perlu dicatat bahwa `mean()` dalam EMT menghitung nilai rata-rata dari baris-baris suatu matriks.

```emt
>mean(L[1])
% 0.40472
% 0.37102
% 0.75547
```

### Berkas CSV

Pertama, mari kita tulis sebuah matriks ke dalam suatu berkas. Untuk keluarannya, kita membuat sebuah berkas di direktori kerja saat ini.

```emt
>file="test.csv"; ... M=random(3,3); writematrix(M,file);
```

Berikut adalah isi dari berkas ini.

```emt
>printfile(file)
% 0.8221197733097619,0.821531098722547,0.7771240608094004
% 0.8482947121863489,0.3237767724883862,0.6501422353377985
% 0.1482301827518109,0.3297459716109594,0.6261901074210923
```

File CSV ini dapat dibuka di Excel pada sistem berbahasa Inggris dengan cara mengeklik ganda. Jika Anda menerima file semacam ini pada sistem berbahasa Jerman, Anda perlu mengimpor datanya ke dalam Excel dengan memperhatikan penggunaan titik sebagai pemisah desimal.

Namun, titik desimal juga merupakan format standar untuk EMT. Anda dapat membaca matriks tersebut dengan `readmatrix()`.

```emt
>a=readmatrix(filename)';
>mean(a), dev(a),
% 0.49815
% 0.28037
>mean(readmatrix(file)')
% 0.50303
```

### Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai contoh, kita menulis tabel yang dilengkapi dengan judul baris dan kolom ke dalam sebuah berkas.

```emt
>file="test.tab"; M=random(3,3); ...
open(file,"w"); ... writetable(M,separator=",",labc=["one","two","three"]); ... close(); ...
printfile(file)
% one,two,three
```

Ini dapat diimpor ke dalam Excel.

Untuk membaca file tersebut di EMT, kita menggunakan `readtable()`.

```emt
>{M,headings}=readtable(file,>clabs); ... writetable(M,labc=headings)
```

### Menganalisis Baris

Anda bahkan bisa mengevaluasi setiap baris secara manual. Misalkan kita memiliki baris dengan format seperti berikut.

```emt
>line="2020-11-03,Tue,1'114.05"
% 2020-11-03,Tue,1'114.05
```

Pertama, kita bisa melakukan tokenisasi pada baris tersebut.

```emt
>vt=strtokens(line)
% 2020-11-03
% Tue 1'114.05
```

Kemudian kita dapat mengevaluasi setiap elemen dari baris tersebut menggunakan evaluasi yang tepat.

```emt
>day(vt[1]), ... indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), ... strrepl(vt[3],"'","")()
% 7.3816e+05
% 2
% 1114
```

Dengan menggunakan ekspresi reguler (regular expression), kita dapat mengekstrak hampir semua informasi dari suatu baris data.

Misalkan kita memiliki baris berikut dari sebuah dokumen HTML.

```emt
>line="<tr><td>1145.45</td><td>5.6</td><td>-4.5</td><tr>"
% <tr><td>1145.45</td><td>5.6</td><td>-4.5</td><tr>
```

Untuk mengekstrak ini, kita menggunakan ekspresi reguler (regular expression) yang mencari:

- kurung penutup $>$,
- rangkaian karakter apa pun yang tidak memuat kurung, dengan sub-pencocokan "(...)",
- kurung pembuka dan kurung penutup menggunakan solusi terpendek,
- sekali lagi, rangkaian karakter apa pun yang tidak memuat kurung,
- serta kurung pembuka $<$.

Ekspresi reguler memang agak sulit dipelajari, tetapi sangat ampuh.

```emt
>{pos,s,vt}=strxfind(line,">([^<>]+)<.+?>([^<>]+)<");
```

Hasilnya adalah posisi kecocokan, untaian teks yang cocok, serta vektor untaian teks untuk kecocokan bagian (sub-match).

```emt
>for k=1:length(vt); vt[k](), end;
% 1145.5
% 5.6
```

Berikut adalah sebuah fungsi yang membaca semua item numerik di antara `<td>` dan `</td>`.

```emt
>function readtd (line) ... v=[]; cp=0;
repeat
{pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp); until pos==0;
if length(vt)>0 then v=v|vt[1]; endif; cp=pos+strlen(s);
end; return v;
endfunction
>readtd(line+"<td>non-numerical</td>")
% 1145.45
% 5.6
% -4.5
% non-numerical
```

### Membaca dari Web

Situs web atau berkas dengan URL tertentu dapat dibuka di EMT dan dibaca baris demi baris.

Dalam contoh ini, kita membaca versi terkini dari situs EMT. Kita menggunakan ekspresi reguler (regular expression) untuk mencari teks "Version ..." di dalam sebuah judul.

```emt
>function readversion () ...
urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html"); repeat
until urleof(); s=urlgetline(); k=strfind(s,"Version ",1);
if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif; end;
urlclose(); endfunction
>readversion
% Version 2024-01-12
```

### Input dan Output Variabel

Anda dapat menulis variabel dalam bentuk definisi Euler ke dalam sebuah berkas atau ke baris perintah.

```emt
>writevar(pi,"mypi");
% mypi = 3.141592653589793;
```

Untuk keperluan pengujian, kami membuat berkas Euler di direktori kerja EMT.

```emt
>file="test.e"; ... writevar(random(2,2),"M",file); ... printfile(file,3)
% M = [ ..
% 0.5991820585590205, 0.7960280262224293;
% 0.5167243983231363, 0.2996684599070898];
```

Sekarang kita dapat memuat berkas tersebut. Berkas ini akan mendefinisikan matriks $M$.

```emt
>load(file); show M,
% M =
% 0.59918  0.79603
% 0.51672  0.29967
```

Omong-omong, jika `writevar()` digunakan pada suatu variabel, fungsi tersebut akan mencetak definisi variabel beserta nama variabel tersebut.

```emt
>writevar(M); writevar(inch$)
% M = [ ..
% 0.5991820585590205, 0.7960280262224293;
% 0.5167243983231363, 0.2996684599070898];
% inch$ = 0.0254;
```

Kita juga dapat membuka berkas baru atau menambahkan data ke berkas yang sudah ada. Dalam contoh ini, kita menambahkan data ke berkas yang telah dibuat sebelumnya.

```emt
>open(file,"a"); ...
writevar(random(2,2),"M1"); ...
writevar(random(3,1),"M2"); ... close();
>load(file); show M1; show M2;
% M1 =
% 0.30287  0.15372
% 0.7504   0.75401
% M2 =
% 0.27213
% 0.053211
% 0.70249
```

Untuk menghapus berkas apa pun, gunakan `fileremove()`.

```emt
>fileremove(file);
```

Vektor baris di dalam sebuah berkas tidak memerlukan koma jika setiap angka diletakkan pada baris baru. Mari kita buat berkas semacam itu dengan menuliskan setiap baris satu per satu menggunakan `writeln()`.

```emt
>open(file,"w"); writeln("M = ["); ...
for i=1 to 5; writeln(""+random()); end; ...
writeln("];"); close(); ... printfile(file)
% M = [ 0.344851384551
% 0.0807510017715
% 0.876519562911
% 0.754157709472
% 0.688392638934
% ];
>load(file); M
% [0.34485, 0.080751, 0.87652, 0.75416, 0.68839]
```

---

## 6. Contoh Soal dan Penyelesaiannya

### Soal 1

Seorang dosen melakukan evaluasi terhadap hasil ujian 10 mahasiswa pada mata kuliah Statistika. Nilai yang diperoleh adalah:

$$ 65,\ 70,\ 72,\ 75,\ 78,\ 80,\ 82,\ 85,\ 88,\ 90. $$

Berdasarkan data tersebut, tentukan:

1. Nilai rata-rata ujian mahasiswa.
2. Simpangan baku nilai ujian.
3. Gambarkan distribusi nilai menggunakan diagram boxplot.
4. Berikan kesimpulan berdasarkan hasil analisis.

```emt
>N=[65,70,72,75,78,80,82,85,88,90];
>mean(N), dev(N),
% 78.5
% 8.0863
>aspect(1.75); boxplot(N):
```

Berdasarkan hasil perhitungan menggunakan Euler Math Toolbox (EMT), diperoleh: Rata-rata nilai ujian sebesar 78,5. Simpangan baku sebesar 8,0863.

Nilai rata-rata 78,5 menunjukkan bahwa secara keseluruhan mahasiswa memperoleh nilai yang cukup baik.

Simpangan baku sebesar 8,0863 menunjukkan bahwa nilai mahasiswa memiliki variasi atau penyebaran sekitar 8 poin dari rata-ratanya.

Diagram boxplot dapat digunakan untuk melihat penyebaran nilai mahasiswa, posisi median, serta kemungkinan adanya nilai pencilan (outlier).

**Kesimpulan:** Berdasarkan analisis statistika deskriptif, diperoleh rata-rata nilai ujian sebesar 78,5 dengan simpangan baku 8,0863. Hal ini menunjukkan bahwa nilai mahasiswa memiliki tingkat penyebaran yang relatif sedang. Penggunaan EMT mempermudah proses perhitungan dan penyajian data dalam bentuk grafik.

### Soal 2

Seorang peneliti ingin mengetahui hubungan antara lama waktu belajar mahasiswa dengan nilai ujian Statistika yang diperoleh.

Diperoleh data dari 8 mahasiswa sebagai berikut:

| Mahasiswa | Jam belajar (X) | Nilai ujian (Y) |
| --- | --- | --- |
| 1 | 1 | 50 |
| 2 | 2 | 55 |
| 3 | 3 | 60 |
| 4 | 4 | 65 |
| 5 | 5 | 70 |
| 6 | 6 | 72 |
| 7 | 7 | 80 |
| 8 | 8 | 85 |

Tentukan:

1. Persamaan regresi linear.
2. Gambarkan hubungan antara jam belajar dan nilai ujian.
3. Jelaskan hubungan kedua variabel tersebut.

```emt
>x=[1,2,3,4,5,6,7,8];
>y=[50,55,60,65,70,72,80,85];
>p=polyfit(x,y,1);
>p
% [45.107, 4.8929]
>plot2d(x,y,>points,style=".."):
>plot2d("evalpoly(x,p)",1,8,>add,color=blue,style="--"):
```

Persamaan regresi linear:

$$ \hat{Y} = 45.107 + 4.8929 X $$

Artinya, setiap penambahan satu jam waktu belajar diperkirakan meningkatkan nilai ujian sebesar 4,89 poin berdasarkan model linear tersebut.

Grafik scatter plot menunjukkan pola titik yang cenderung naik dari kiri bawah ke kanan atas. Hal ini menunjukkan adanya hubungan positif antara lama waktu belajar dengan nilai ujian.

**Kesimpulan:** Berdasarkan analisis regresi linear menggunakan EMT, terdapat kecenderungan hubungan positif antara lama waktu belajar dengan nilai ujian mahasiswa. Semakin lama waktu belajar, nilai ujian cenderung semakin tinggi. Namun, hubungan ini tidak berarti bahwa lama belajar merupakan satu-satunya faktor yang menentukan nilai ujian.