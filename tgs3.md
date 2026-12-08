# Bahasa Pemrograman Euler

> Sumber: file:///C:/Users/acer/Downloads/EMT4aljabar%20(1).html (1 dari 68 hingga 68 dari 68)

# EMT untuk Perhitungan Aljabar

> Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah sebagai berikut:

- Membaca secara cermat dan teliti notebook ini;

- Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

- Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris perintah)

- Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan keterangan/penjelasan tambahan terkait hasilnya.

- Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file PDF yang saya berikan;

- Memberi catatan hasilnya.

- Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX).

- Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format LaTeX.

> (Seperti contoh-contoh pada notebook ini.)

## Contoh pertama

> Menyederhanakan bentuk aljabar:
>
> \>\$&6\*x^( - 3) \*y^5\*- 7\*x^2\*y^( - 9)
>
> Menjabarkan:
>
> \>\$&showev( ' expand \$( ( 6^{\*}x^{\wedge}( - 3) +y^{\wedge}5) ^{\*}( - 7^{\*}x^{\wedge}2-y^{\wedge}( - 9) ) ) ) \$

## Uraian Materi: Bentuk Aljabar, Eksponen, Penjabaran, dan Pemfaktoran

> Bentuk aljabar tersusun atas konstanta, variabel, dan koefisien yang dihubungkan oleh operasi penjumlahan, pengurangan, perkalian, pembagian, perpangkatan, dan akar. Sifat utama eksponen untuk a, b !=0 dan bilangan bulat m, n:

- a^m\*a^n=a^(m+n)

- a^m / a^n = a^(m-n)

- (a^m)^n=a^(m\*n)

- a^(-n)=1/a^n

> Penjabaran (expand) mengubah bentuk perkalian faktor menjadi bentuk suku banyak, sedangkan pemfaktoran (factor) menyatakan bentuk aljabar menjadi hasil kali faktor-faktor.
>
> Contoh soal latihan (5 soal bentuk aljabar & penyederhanaan):
>
> Soal 1 (LaTeX): \text{Sederhanakan } \\ \$frac\\12a^{\wedge}4b^{\wedge}\\-2\\\\\\3a^{\wedge}\\
>
> {-1\\b^{\wedge}3\\\>\\\\aratsimp((12^{\*}a^{\wedge}4^{\*}b^{\wedge}(-2))l\$ \$(3^{\*}a^{\wedge}
>
> (-1)^{\*}b^{\wedge}3))\$ Penjelasan hasil: Pangkat variabel disederhanakan dengan aturan pembagian eksponen, menghasilkan bentuk eksak positif dalam format LaTeX.
>
> Soal 2 (LaTeX): \text{Jabarkan } \$(2x-3y)^{\wedge}3\$
>
> \>\$8expand( ( 2^{\*}x- 3^{\*}y) ^{\wedge}3)
>
> Penjelasan hasil: Hasil penjabaran pangkat tiga menghasilkan empat suku polinomial secara eksak.
>
> Soal 3 (LaTeX): \text{Faktorkan } x^4 - 16
>
> \>\$8factor( x^{\wedge}4- 16)
>
> Penjelasan hasil: Selisih kuadrat difaktorkan secara penuh hingga ke faktor linear dan kuadrat tak-tereduksi di atas bilangan rasional.
>
> Soal 4 (LaTeX): \text{Sederhanakan } \$lfrac\\x^{\wedge}2-5x+6\\\\x^{\wedge}2-9\\\$\$
>
> \$8factor( ( x^{\wedge}2- 5^{\*}x+6) /( x^{\wedge}2- 9) )
>
> Penjelasan hasil: Pembilang dan penyebut difaktorkan terlebih dahulu lalu faktor yang sama disederhanakan.
>
> Soal 5 (LaTeX): \text{Rasionalkan dan sederhanakan } \$\backslash frac\\1\\\\\backslash sqrt\\x+1\\-
>
> \backslash sqrt\\x\\\\\$
>
> \$8ratsimp( 1/( sqrt( x+1) - sqrt( x) ) )
>
> Penjelasan hasil: Perkalian dengan bentuk sekawan menyederhanakan penyebut akar menjadi bentuk yang lebih ringkas.

# Baris Perintah

> Suatu baris perintah Euler terdiri atas satu atau beberapa perintah Euler yang diikuti oleh titik koma ";" atau koma ",". Titik koma mencegah pencetakan hasil. Koma setelah perintah terakhir dapat dihilangkan.
>
> Baris perintah berikut hanya akan mencetak hasil dari ekspresi, bukan penugasan atau perintah format.
>
> \>r: =2; \$h: =4\$; \$pi^{\*}r\wedge2^{\*}h/3\$
>
> 16\. 7551608191
>
> Perintah-perintah harus dipisahkan dengan spasi. Baris perintah berikut mencetak dua hasilnya.
>
> \>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir
>
> sebelumnya
>
> 50\. 2654824574
>
> 100\. 530964915
>
> Baris perintah dieksekusi sesuai urutan saat pengguna menekan return. Jadi Anda mendapatkan nilai baru setiap kali mengeksekusi baris kedua.
>
> \>x: =1\$;
>
> \>x: =cos( x) \$ // nilai cosinus ( x dalam radian)
>
> 0\. 540302305868
>
> \>x: =cos( x) \$
>
> 0\. 857553215846
>
> Jika dua baris dihubungkan dengan "..." maka kedua baris akan selalu dieksekusi secara bersamaan.
>
> \>x: =1. 5; . . . \$
>
> x: =( x+2/x) /2\$, \$x: =( x+2/x) /2\$, \$x: =( x+2/x) /2\$,
>
> 1\. 41666666667
>
> 1\. 41421568627
>
> 1\. 41421356237
>
> Ini juga merupakan cara yang baik untuk menyebarkan perintah yang panjang ke dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk membagi satu baris menjadi dua pada posisi kursor saat ini, atau Ctlr+Back untuk menggabungkan baris-baris tersebut.
>
> Untuk melipat semua multi-baris tekan Ctrl+L. Maka baris-baris berikutnya hanya akan terlihat jika salah satunya memiliki fokus. Untuk melipat satu multi-baris awali baris pertama dengan "%+ ".
>
> \>%+ \$x=4+5\$;
>
> // Baris ini tidak akan terlihat begitu kursor meninggalkan baris tersebut
>
> Baris yang diawali dengan %% akan sepenuhnya tidak terlihat.
>
> 81
>
> Euler mendukung perulangan di dalam baris perintah, selama muat ke dalam satu baris tunggal atau multi-baris. Di dalam program, pembatasan ini tentu saja tidak berlaku. Untuk informasi lebih lanjut lihat pengantar berikut.
>
> \>x=1\$; for \$i=1\$ to 5; \$x: =( x+2/x) /2\$, end; // menghitung akar 2
>
> 1\. 5
>
> 1\. 41666666667
>
> 1\. 41421568627
>
> 1\. 41421356237
>
> 1\. 41421356237
>
> Penggunaan multi-baris diperbolehkan. Pastikan baris diakhiri dengan " ...".
>
> \>x : = 1. 5; // komentar diletakkan di sini sebelum
>
> repeat xnew: \$=( x+2/x) /2\$; until xnew~=x;
>
> \$x: =\$ xnew;
>
> end;
>
> ,
>
> 1\. 41421356237
>
> Struktur bersyarat juga berfungsi.
>
> \>if E^pi\>pi^E; then " Thought so! ", endif;
>
> Thought so!
>
> Saat Anda mengeksekusi suatu perintah, kursor dapat berada di posisi mana pun pada baris perintah. Anda dapat kembali ke perintah sebelumnya atau melompat ke perintah berikutnya dengan tombol panah. Atau Anda dapat mengklik ke bagian komentar di atas perintah untuk menuju ke perintah tersebut.
>
> Saat Anda menggerakkan kursor di sepanjang baris, pasangan tanda kurung buka dan tutup atau tanda kurung biasa akan tersorot. Juga, perhatikan baris status. Setelah tanda kurung buka pada fungsi sqrt(), baris status akan menampilkan teks bantuan untuk fungsi tersebut. Eksekusi perintah dengan tombol return.
>
> \>sqrt( sin( 10°) /cos ( 20°) )
>
> 0\. 429875017772
>
> Untuk melihat bantuan bagi perintah yang paling baru, buka jendela bantuan dengan F1. Di sana, Anda dapat memasukkan teks untuk dicari. Pada baris kosong, bantuan untuk jendela bantuan akan ditampilkan. Anda dapat menekan escape untuk mengosongkan baris, atau untuk menutup jendela bantuan.
>
> Anda dapat mengklik ganda pada perintah mana pun untuk membuka bantuan bagi perintah ini.
>
> Coba klik ganda perintah exp di bawah ini pada baris perintah.
>
> \>exp ( log ( 2. 5) )
>
> 2\. 5
>
> Anda juga dapat menyalin dan menempel di Euler. Gunakan Ctrl-C dan Ctrl-V untuk ini. Untuk menandai teks, seret tetikus atau gunakan shift bersama tombol kursor mana pun. Selain itu, Anda dapat menyalin tanda kurung yang tersorot.

# Sintaks Dasar

> Euler mengenal fungsi-fungsi matematika yang umum. Seperti yang telah Anda lihat di atas, fungsi trigonometri bekerja dalam radian atau derajat. Untuk mengonversi ke derajat, tambahkan simbol derajat (dengan tombol F7) ke nilainya, atau gunakan fungsi rad(x). Fungsi akar kuadrat disebut sqrt di Euler. Tentu saja, \$x^{\wedge}(1/2)\$ juga dimungkinkan.
>
> Untuk menetapkan variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini menggunakan bentuk yang terakhir. Spasi tidak berpengaruh. Namun spasi di antara perintah diharapkan ada.
>
> Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";". Titik koma menekan keluaran perintah. Pada akhir baris perintah diasumsikan ada ",", jika ";" tidak ada.
>
> \>g: =9. 81\$; \$t: =2. 5\$; \$1/2^{\*}g^{\*}t^{\wedge}2\$
>
> 30\. 65625
>
> EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan
>
> Anda harus memasang tanda kurung yang tepat dan menggunakan / untuk pecahan. Perhatikan tanda kurung yang tersorot sebagai bantuan. Catat bahwa konstanta Euler e dinamai E di EMT.
>
> \>E^2\*( 1/( 3+4\*log( 0. 6) ) +1/7)
>
> 8\. 77908249441
>
> Untuk menghitung ekspresi yang rumit seperti
>
> Anda perlu memasukkannya dalam bentuk satu baris.
>
> \>( ( 1/7+1/8+2) /( 1/3+1/2) ) ^{\wedge}2^{\*}pi
>
> 23\. 2671801626
>
> Berikan tanda kurung dengan hati-hati di sekitar sub-ekspresi yang perlu dihitung terlebih dahulu. EMT membantu Anda dengan menyoroti ekspresi yang diakhiri oleh tanda kurung tutup. Anda juga harus memasukkan nama "pi" untuk huruf Yunani pi.
>
> Hasil dari perhitungan ini adalah bilangan titik-mengambang (floating point). Secara baku hasil dicetak dengan ketelitian sekitar 12 digit. Pada baris perintah berikut, kita juga mempelajari bagaimana kita dapat merujuk pada hasil sebelumnya di dalam baris yang sama.
>
> \>1/3+1/7\$, fraction%
>
> 0\. 47619047619
>
> 10/21
>
> Perintah Euler dapat berupa ekspresi atau perintah primitif. Suatu ekspresi tersusun atas operator dan fungsi. Jika perlu, ekspresi harus memuat tanda kurung untuk memaksa urutan eksekusi yang benar. Jika ragu, memasang tanda kurung adalah ide yang bagus. Perhatikan bahwa EMT menampilkan tanda kurung buka dan tutup saat menyunting baris perintah.
>
> \>( cos( pi/4) +1) ^{\wedge}3^{\*}( sin( pi/4) +1) ^{\wedge}2
>
> 14\. 4978445072
>
> Operator numerik Euler meliputi:

- \+ plus uner atau operator plus

- minus uner atau operator minus

- \*, /

- hasil kali matriks

- a^b pangkat untuk a positif atau b bilangan bulat (a\*\*b juga berfungsi)

- n! operator faktorial

> dan masih banyak lagi.
>
> Berikut adalah beberapa fungsi yang mungkin Anda perlukan. Masih ada banyak lagi.
>
> sin,cos,tan, atan, asin,acos, rad, deg log, exp, log10,sqrt, logbase
>
> bin, logbin, logfac, mod, floor, ceil, round, abs,sign conj,re,im,arg,conj,real, complex
>
> beta, betai, gamma,complexgamma, ellrf, ellf, ellrd, elle bitand, bitor, bitxor, bitnot
>
> Beberapa perintah memiliki alias, misalnya In untuk log.
>
> \>ln ( E^2) , arctan( tan( 0. 5) )
>
> 2
>
> 0\. 5
>
> \>sin \$( 30^{\circ}) \$
>
> 0\. 5
>
> Pastikan untuk menggunakan tanda kurung (tanda kurung bulat), kapan pun ada keraguan mengenai urutan eksekusi! Berikut ini tidak sama dengan \$(2^{\wedge}3)^{\wedge}4\$, yang merupakan bawaan untuk 2^3^4 di EMT (beberapa sistem numerik melakukannya dengan cara lain).
>
> \>2^3^4, ( 2^3) ^4, 2^( 3^4)
>
> 2\. 41785163923e+24
>
> 4096
>
> 2\. 41785163923e+24

# Bilangan Riil

> Tipe data utama di Euler adalah bilangan riil. Bilangan riil direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit desimal.
>
> \>longest \$1/3\$
>
> 0\. 3333333333333333
>
> Representasi ganda (dual) internal memakan ruang 8 bita.

# String

> \>printdual \$( 1/3) \$
>
> 1\. 0101010101010101010101010101010101010101010101010101\*2^- 2
>
> \>printhex \$( 1/3) \$
>
> 5\. 5555555555554\*16^- 1
>
> String di Euler didefinisikan dengan "...".
>
> \>" A string can contain anything. " A string can contain anything.
>
> String dapat digabungkan dengan \| atau dengan +. Ini juga berlaku dengan angka, yang akan dikonversi menjadi string dalam kasus tersebut.
>
> \>" The area of the circle with radius
>
> \+ 2 + "
>
> " cm is + pi\*4 + cm^2. "
>
> The area of the circle with radius 2 cm is 12. 5663706144 cm^2.
>
> Fungsi print juga mengonversi angka menjadi string. Fungsi ini dapat menerima jumlah digit dan jumlah tempat desimal (0 untuk keluaran rapat), dan secara opsional sebuah satuan.
>
> \>" Golden Ratio : + print( ( 1+sqrt( 5) ) /2, 5, 0)
>
> Golden Ratio : 1. 61803
>
> Terdapat string khusus none, yang tidak tercetak. String ini dikembalikan oleh beberapa fungsi, ketika hasilnya tidak penting. (String ini dikembalikan secara otomatis, jika fungsi tidak memiliki pernyataan return.)
>
> \>none
>
> Untuk mengonversi string menjadi angka cukup evaluasi string tersebut. Ini juga berlaku untuk ekspresi (lihat di bawah).
>
> \>" 1234. 5"( )
>
> 1234\. 5
>
> Untuk mendefinisikan vektor string, gunakan notasi vektor \[...\].
>
> \>v: =\[" affe", " charlie", " bravo"\]
>
> affe charlie bravo
>
> Vektor string kosong dinyatakan dengan \[none\]. Vektor string dapat digabungkan.
>
> String dapat memuat karakter Unicode. Secara internal, string ini memuat kode UTF-8. Untuk menghasilkan string seperti itu, gunakan u"..." dan salah satu entitas HTML.
>
> \>w: = \[ none\] ; w v\| v
>
> affe charlie bravo affe charlie bravo
>
> String Unicode dapat digabungkan seperti string lainnya.
>
> \>u"&alpha;
>
> "
>
> = + 45+ u"&deg; " // pdfLaTeX mungkin gagal menampilkan secara benar
>
> \$\hat{I}\pm=45\hat{A}^{\circ}\$
>
> Di dalam komentar, entitas yang sama seperti a, ẞ, dan sebagainya dapat digunakan. Ini dapat menjadi alternatif cepat selain Latex. (Rincian lebih lanjut tentang komentar ada di bawah).
>
> Terdapat beberapa fungsi untuk membuat atau menganalisis string unicode. Fungsi strtochar() akan mengenali string Unicode, dan menerjemahkannya dengan benar.
>
> \>v=strtochar ( u" &Auml; is a German letter")
>
> \[ 196, 32,
>
> 105,
>
> 115,
>
> 32,
>
> 32, 108, 101,
>
> 116,
>
> 116,
>
> 97,
>
> 101,
>
> 32, 71, 101, 114, 109, 97, 110,
>
> 114\]
>
> Hasilnya adalah vektor angka Unicode. Fungsi kebalikannya adalah chartoutf().
>
> \>v\[ 1\] =strtochar ( u"&Uuml; ") ( 1) ; chartoutf ( v)
>
> Ãœ is a German letter
>
> Fungsi utf() dapat menerjemahkan string yang memuat entitas di dalam variabel menjadi string Unicode.
>
> \>s=" We have &alpha; =&beta; . "; utf( s) // pdfLaTeX mungkin gagal menampilkan
>
> secara benar
>
> We have \$\hat{I}\pm=\hat{I}^{2}\$.
>
> Entitas numerik juga dimungkinkan untuk digunakan.
>
> \>u"&#196; hnliches"
>
> Ã, , hnliches

# Nilai Boolean

> Nilai boolean direpresentasikan dengan 1=true atau 0=false di Euler. String dapat dibandingkan, sama seperti angka.
>
> \>2\<1, " apel" \<" banana"
>
> 0
>
> 1
>
> "and" adalah operator "&&" dan "or" adalah operator "\|\|", seperti pada bahasa C. (Kata "and" dan "or" hanya dapat digunakan di dalam kondisi untuk "if".)
>
> \>2\<E && E\<3 1
>
> Operator boolean mengikuti aturan bahasa matriks.
>
> \>( 1: 10) \>5, nonzeros( %)
>
> \[ 0,
>
> 0,
>
> 0,
>
> 0,
>
> 0,
>
> 1,
>
> 1,
>
> 1, 1, 1\]
>
> \[ 6,
>
> 7,
>
> 8,
>
> 9,
>
> 10\]
>
> Anda dapat menggunakan fungsi nonzeros() untuk mengekstrak elemen tertentu dari suatu vektor.
>
> Pada contoh ini, kita menggunakan kondisi isprime(n).
>
> \>N=2/3: 2: 99~//\Lambda\$ berisi elemen 2 dan bilangan2 ganj il dari 3 s. d. 99
>
> \[ 2,
>
> 3, 5, 7, 9,
>
> 11,
>
> 13, 15, 17, 19, 21, 23, 25, 27,
>
> 29,
>
> 31,
>
> 33,
>
> 35,
>
> 37,
>
> 39,
>
> 41,
>
> 43,
>
> 45,
>
> 47,
>
> 49,
>
> 51,
>
> 53,
>
> 55,
>
> 57,
>
> 59,
>
> 61,
>
> 63,
>
> 65,
>
> 67,
>
> 69,
>
> 71,
>
> 73,
>
> 75,
>
> 77,
>
> 79,
>
> 81,
>
> 83,
>
> 85,
>
> 87,
>
> 89,
>
> 91,
>
> 93,
>
> 95,
>
> 97,
>
> 99\]
>
> \>N \[ nonzeros( isprime ( N) ) )
>
> //pilih anggota2 N yang prima \[ 2,
>
> 3,
>
> 5,
>
> 7,
>
> 11,
>
> 53,
>
> 59, 61,
>
> 67,
>
> 71,
>
> 73

# Format Keluaran

> Format keluaran baku dari EMT mencetak 12 digit. Untuk memastikan bahwa kita melihat format bawaan, kita mengatur ulang format tersebut.
>
> \>defformat; pi
>
> 3\. 14159265359
>
> Secara internal, EMT menggunakan standar IEEE untuk bilangan ganda dengan sekitar 16 digit desimal. Untuk melihat jumlah digit secara penuh, gunakan perintah "longestformat", atau kita gunakan operator "longest" untuk menampilkan hasil dalam format terpanjang.
>
> \>longest pi
>
> 3\. 141592653589793
>
> Berikut adalah representasi heksadesimal internal dari bilangan ganda.
>
> \>printhex ( pi)
>
> 3\. 243F6A8885A30\*16^0
>
> Format keluaran dapat diubah secara permanen dengan perintah format.
>
> \>format ( 12, 5) ; \$1/3\$, pi, sin ( 1)
>
> 0\. 33333
>
> 3\. 14159
>
> 0\. 84147
>
> Bawaannya adalah format(12).
>
> \>format ( 12) ; \$1/3\$
>
> 0\. 333333333333
>
> Fungsi seperti "shortestformat", "shortformat", "longformat" bekerja untuk vektor dengan cara berikut.
>
> \>shortestformat; random ( 3, 8)

<table>
<colgroup>
<col style="width: 2%" />
<col style="width: 8%" />
<col style="width: 3%" />
<col style="width: 7%" />
<col style="width: 12%" />
<col style="width: 11%" />
<col style="width: 12%" />
<col style="width: 12%" />
<col style="width: 12%" />
<col style="width: 11%" />
<col style="width: 1%" />
<col style="width: 1%" />
<col style="width: 1%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>0. 66</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>0. 2</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 89</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 28</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 53</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 31</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 44</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 3</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th></th>
<th rowspan="2"></th>
</tr>
<tr class="odd">
<th>|</th>
<th><blockquote>
<p>0. 28</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>0. 88</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 27</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 7</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 22</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 45</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 31</p>
</blockquote></th>
<th><blockquote>
<p>| 0. 91</p>
</blockquote></th>
<th></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>0. 19</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0. 46</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 095</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 6</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 43</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 73</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 47</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 32</p>
</blockquote></td>
<td></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
</tbody>
</table>

> Format baku untuk skalar adalah format(12). Namun hal ini dapat diubah.
>
> \>setscalarformat( 5) ; pi
>
> 3\. 1416
>
> Fungsi "longestformat" mengatur format skalar juga.
>
> \>longestformat; pi
>
> 3\. 141592653589793
>
> Sebagai referensi, berikut adalah daftar format keluaran yang paling penting.
>
> shortestformat shortformat longformat, longestformat format (length, digits) goodformat (length)
>
> fracformat (length)
>
> defformat
>
> Ketelitian internal EMT adalah sekitar 16 tempat desimal, yang merupakan standar IEEE. Angka disimpan dalam format internal ini.
>
> Tetapi format keluaran EMT dapat diatur secara fleksibel.
>
> \>longestformat; pi,
>
> 3\. 141592653589793
>
> \>format( 10, 5) ; pi
>
> 3\. 14159
>
> Bawaannya adalah defformat().
>
> \>defformat; // default
>
> Terdapat operator singkat yang mencetak hanya satu nilai. Operator "longest" akan mencetak semua digit valid dari suatu bilangan.
>
> \>longest pi^2/2
>
> 4\. 934802200544679
>
> Terdapat juga operator singkat untuk mencetak hasil dalam format pecahan. Kita telah menggunakannya di atas.
>
> \>fraction 1+1/2+1/3+1/4
>
> 25/12
>
> Karena format internal menggunakan cara biner untuk menyimpan bilangan, nilai 0.1 tidak akan direpresentasikan secara eksak. Galat (error) sedikit menumpuk, seperti yang Anda lihat pada perhitungan berikut.
>
> \>longest 0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1- 1
>
> \- 1. 110223024625157e- 16
>
> Tetapi dengan "longformat" baku Anda tidak akan menyadari hal ini. Demi kepraktisan, keluaran untuk bilangan yang sangat kecil adalah 0.
>
> \>0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1+0. 1- 1
>
> 0

# Ekspresi

> String atau nama dapat digunakan untuk menyimpan ekspresi matematika, yang dapat dievaluasi oleh EMT. Untuk melakukannya, gunakan tanda kurung setelah ekspresi. Jika Anda bermaksud menggunakan string sebagai ekspresi, gunakan konvensi untuk menamainya "fx" atau "fxy" dan seterusnya. Ekspresi didahulukan daripada fungsi.
>
> Variabel global dapat digunakan dalam evaluasi.
>
> \>r: =2; \$fx: =" pi^{\*}r^{\wedge}2" \$; longest fx ( )
>
> 12\. 56637061435917
>
> Parameter diberikan kepada x, y, dan z dalam urutan tersebut. Parameter tambahan dapat ditambahkan menggunakan parameter yang ditetapkan.
>
> \>fx: =" a\*sin( x) ^2"; \$fx( 5, a=- 1) \$
>
> \- 0. 919535764538
>
> Perhatikan bahwa ekspresi akan selalu menggunakan variabel global, bahkan jika ada variabel di dalam fungsi dengan nama yang sama. (Jika tidak, evaluasi ekspresi di dalam fungsi dapat memberikan hasil yang sangat membingungkan bagi pengguna yang memanggil fungsi tersebut.)
>
> \>at: =4; function f ( expr, x, at) : = expr( x) ;
>
> f( " at\*x^2", 3, 5) // computes \$4\*3^{\wedge}2\$ not \$5^{\*}3^{\wedge}2\$ 36
>
> Jika Anda ingin menggunakan nilai lain untuk "at" selain nilai global, Anda perlu menambahkan "at=value".
>
> \>at: =4; function f( expr, x, a) : = expr( x, at=a) ;
>
> f \$( " at^{\*}\times2", 3, b) \$ 45
>
> Sebagai referensi, kami catat bahwa koleksi panggilan (call collections, dibahas di tempat lain) dapat memuat ekspresi. Jadi kita dapat membuat contoh di atas sebagai berikut.
>
> \>at: =4; function \$f( expr, x) : =expr( x) ; . . . \$
>
> f( {{" at\*x^2", at=5}}, 3)
>
> 45
>
> Ekspresi dalam x sering digunakan layaknya fungsi.
>
> Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama seperti ekspresi simbolik global akan menghapus variabel ini untuk menghindari kerancuan antara ekspresi simbolik dan fungsi.
>
> \>f &= 5\*x;
>
> \>function \$f( x) : =6^{\*}x\$;
>
> \>f ( 2)
>
> 12
>
> Berdasarkan konvensi, ekspresi simbolik atau numerik sebaiknya dinamai fx, fxy, dan sebagainya.
>
> Skema penamaan ini tidak boleh digunakan untuk fungsi.
>
> \>fx &= diff ( x^x, x) ; \\&fx
>
> Bentuk khusus dari suatu ekspresi memungkinkan variabel apa pun sebagai parameter tak-bernama pada evaluasi ekspresi tersebut, bukan hanya "x", "y", dan sebagainya. Untuk itu, awali ekspresi dengan "@(variables) ...".
>
> \>"@( a, b) a^2+b^2", %( 4, 5)
>
> @( a, b) a^2+b^2 41
>
> Hal ini memungkinkan memanipulasi ekspresi dalam variabel lain bagi fungsi-fungsi EMT yang membutuhkan ekspresi dalam "x".
>
> Cara paling mendasar untuk mendefinisikan fungsi sederhana adalah dengan menyimpan rumusnya di dalam ekspresi simbolik atau numerik. Jika variabel utamanya adalah x, ekspresi tersebut dapat dievaluasi persis seperti fungsi.
>
> Seperti yang Anda lihat pada contoh berikut, variabel global terlihat selama evaluasi.
>
> \>fx \$\delta=x^{\wedge}3- a\*x. \$;
>
> \$a=1. 2\$; \$fx( 0. 5) \$
>
> \- 0. 475
>
> Semua variabel lain di dalam ekspresi dapat ditentukan pada evaluasi menggunakan parameter yang ditetapkan.
>
> \>fx( 0. 5, a=1. 1)
>
> \- 0. 425
>
> Suatu ekspresi tidak harus simbolik. Hal ini diperlukan jika ekspresi memuat fungsi-fungsi yang hanya dikenal di kernel numerik, bukan di Maxima.

# Matematika Simbolik

> EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk rinciannya, mulailah dengan tutorial berikut, atau jelajahi referensi untuk Maxima. Pakar Maxima perlu memperhatikan bahwa terdapat perbedaan sintaks antara sintaks asli Maxima dan sintaks baku ekspresi simbolik di EMT.
>
> Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan &. Setiap ekspresi yang diawali dengan & adalah ekspresi simbolik. Ekspresi tersebut dievaluasi dan dicetak oleh Maxima.
>
> Pertama-tama, Maxima memiliki aritmetika "tak-terhingga" yang dapat menangani bilangan yang sangat besar.
>
> \>\$&44!
>
> Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak. Mari kita hitung
>
> \>\$& 44! /( 34! \*10! ) // nilai C ( 44, 10)
>
> Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk hal ini (sebagaimana juga bagian numerik dari EMT).
>
> \>\$binomial ( 44, 10) //menghitung C ( 44, 10) menggunakan fungsi binomial ( )
>
> Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik ganda pada fungsi tersebut. Misalnya, coba klik ganda pada "&binomial" pada baris perintah sebelumnya. Ini membuka dokumentasi Maxima sebagaimana disediakan oleh para pembuat program tersebut.
>
> Anda akan mengetahui bahwa perintah berikut juga berfungsi.
>
> \>\$binomial ( x, 3) // C ( x, 3)
>
> Jika Anda ingin mengganti x dengan nilai tertentu gunakan "with".
>
> \>\$&binomial ( x, 3) with \$x=10\$ // substitusi \$x=10\$ ke C( x, 3)
>
> Dengan cara itu Anda dapat menggunakan penyelesaian dari suatu persamaan ke dalam persamaan lain.
>
> Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya adalah adanya tanda simbolik khusus di dalam string.
>
> Seperti yang telah Anda lihat pada contoh-contoh sebelumnya dan berikutnya, jika Anda telah menginstal LaTeX, Anda dapat mencetak ekspresi simbolik dengan Latex. Jika tidak, perintah berikut akan memunculkan pesan galat.
>
> Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan \\ di depan & (atau Anda boleh menghilangkan &) sebelum perintah. Jangan jalankan perintah Maxima dengan \\, jika Anda belum menginstal LaTeX.
>
> \>\$( 3+x) /( x\wedge2+1) \$
>
> Ekspresi simbolik diuraikan oleh Euler. Jika Anda memerlukan sintaks yang kompleks dalam satu ekspresi, Anda dapat mengapit ekspresi tersebut di dalam "...". Menggunakan lebih dari satu ekspresi sederhana memang dimungkinkan, tetapi sangat tidak disarankan.
>
> \>&" v: =5; v^2"
>
> 25
>
> Demi kelengkapan, kami catat bahwa ekspresi simbolik dapat digunakan di dalam program, tetapi perlu diapit tanda kutip. Selain itu, jauh lebih efektif untuk memanggil Maxima pada waktu kompilasi jika memungkinkan.
>
> Sekali lagi, % merujuk pada hasil sebelumnya.
>
> \>\$&expand( ( 1+x) ^4) , \$& factor ( diff( %, x) ) // diff: turunan, factor: faktor
>
> Untuk mempermudah, kita menyimpan penyelesaian ke dalam variabel simbolik. Variabel simbolik didefinisikan dengan "&=".
>
> \>fx~\$\delta=( x+1) /( x^{\wedge}4+1) ; \zeta\<fx\$
>
> Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lainnya.
>
> \>\$&factor ( diff( fx, x) )
>
> Masukan langsung perintah Maxima juga tersedia. Awali baris perintah dengan "::". Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "mode kompatibilitas").
>
> \> &factor ( 20! )
>
> \>: : : factor ( 10! )
>
> \>: : factor ( 20! )
>
> 2432902008176640000
>
> 8
>
> 4
>
> 2
>
> 2
>
> 3
>
> 5
>
> 7
>
> 18
>
> 8
>
> 4
>
> 2
>
> 2
>
> 3 5 7
>
> 11 13 17 19
>
> Jika Anda adalah pakar Maxima, Anda mungkin ingin menggunakan sintaks asli Maxima. Anda dapat melakukannya dengan "..."
>
> \>fx &= x^3\*exp( x) , \\fx
>
> 3
>
> X X E
>
> \>: : : av: g\\ av^2;
>
> g
>
> 2
>
> Variabel-variabel seperti itu dapat digunakan di dalam ekspresi simbolik lainnya. Perhatikan bahwa pada perintah berikut ruas kanan dari \$8=\$ dievaluasi sebelum penugasan ke Fx.
>
> \>&( fx with \$x=5\$) , \\%, &float( %)
>
> \>fx ( 5)
>
> 18551\. 6448878
>
> 125 E
>
> 5
>
> 18551\. 64488782208
>
> Untuk mengevaluasi suatu ekspresi dengan nilai-nilai tertentu dari variabel, Anda dapat menggunakan operator "with". Baris perintah berikut juga menunjukkan bahwa Maxima dapat mengevaluasi suatu ekspresi secara numerik dengan float().
>
> \>\\factor ( diff( fx, x, 2) )
>
> \>& ( fx with x=10) - ( fx with \$x=5\$) , &float ( %)
>
> 10
>
> 5
>
> 1000 E
>
> 125 E
>
> 2\. 20079141499189e+7
>
> Untuk mendapatkan kode Latex dari suatu ekspresi, Anda dapat menggunakan perintah tex.
>
> \>tex ( fx)
>
> \$x^{\wedge}31, e^{\wedge}\\x\\\$\$
>
> Ekspresi simbolik dapat dievaluasi persis seperti ekspresi numerik.
>
> \>fx( 0. 5)
>
> 0\. 206090158838
>
> Pada ekspresi simbolik, hal ini tidak berfungsi karena Maxima tidak mendukungnya. Sebagai gantinya, gunakan sintaks "with" (bentuk yang lebih rapi dari perintah \$at(...)\$ pada Maxima).
>
> \>\$&fx with \$x=1/2\$
>
> Penugasan juga dapat bersifat simbolik.
>
> \>\$&fx with \$x=1+t\$
>
> Perintah solve menyelesaikan ekspresi simbolik terhadap suatu variabel di Maxima. Hasilnya adalah vektor penyelesaian.
>
> \>\$&solve \$( x^{\wedge}2+x=4, x) \$
>
> Bandingkan dengan perintah "solve" numerik di Euler, yang memerlukan nilai awal, dan secara opsional nilai target.
>
> Nilai numerik dari penyelesaian simbolik dapat dihitung dengan mengevaluasi hasil simbolik tersebut. Euler akan membaca penetapan x= dan sebagainya. Jika Anda tidak memerlukan hasil numerik untuk perhitungan lanjutan, Anda juga dapat membiarkan Maxima menemukan nilai numeriknya.
>
> \>solve \$( ^{\prime\prime}x^{\wedge}2+x^{\prime\prime}, 1, y=4) \$
>
> 1\. 56155281281
>
> \>sol &= solve ( x^2+2\*x=4, x) ; \\&sol, sol( ) , \\&float ( sol)
>
> \[- 3. 23607, 1. 23607\]
>
> Untuk mendapatkan penyelesaian simbolik tertentu, seseorang dapat menggunakan "with" dan sebuah indeks.
>
> \>\$&solve ( x^2+x=1, x) , x2 &= x with % \[ 2\] ; \\&x2
>
> Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya adalah vektor penyelesaian.
>
> \>sol &= solve ( \[ x+y=3, x^2+y^2=5\] , \[ x, y\] ) ; \\&sol, \\&x\*y with sol \[ 1\]
>
> Ekspresi simbolik dapat memiliki tanda (flags), yang menunjukkan perlakuan khusus di Maxima. Beberapa tanda dapat digunakan sebagai perintah juga, sedangkan yang lain tidak. Tanda ditambahkan dengan " " (bentuk yang lebih rapi dari "ev(...,flags)")
>
> \>\$& diff \$( ( x^{\wedge}3- 1) /( x+1) , x) \$ //turunan bentuk pecahan
>
> \>\$& diff( ( x^3- 1) /( x+1) , x) \| ratsimp //menyederhanakan pecahan
>
> \>\$&factor( %)

# Fungsi

> Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi dapat berupa fungsi satu baris atau fungsi multibaris.
>
> Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi satu baris numerik didefinisikan dengan ":=".
>
> \>function \$f( x) : =x^{\*}s~qrt( x^{\wedge}2+1) \$
>
> Sebagai gambaran umum, kami menampilkan semua kemungkinan definisi untuk fungsi satu baris.
>
> Suatu fungsi dapat dievaluasi persis seperti fungsi bawaan Euler mana pun.
>
> \>f ( 2)
>
> 4\. 472135955
>
> Fungsi ini akan bekerja untuk vektor juga, mengikuti bahasa matriks Euler, karena ekspresi yang digunakan di dalam fungsi telah ter-vektorisasi.
>
> Fungsi dapat diplot. Alih-alih ekspresi, kita cukup memberikan nama fungsinya. Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus diberikan dalam bentuk string.
>
> \>f( 0: 0. 1: 1)
>
> \[ 0,
>
> 0\. 100499, 0. 203961, 0. 313209,
>
> 0\. 854459, 1. 0245,
>
> 1\. 21083, 1. 41421\]
>
> 0\. 430813, 0. 559017, 0. 699714,
>
> \>solve( " f", 1, y=1)
>
> 0\. 786151377757
>
> Secara baku, jika Anda perlu menimpa fungsi bawaan, Anda harus menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya dan dapat menimbulkan masalah bagi fungsi lain yang bergantung padanya.
>
> Anda tetap dapat memanggil fungsi bawaan sebagai "...", jika fungsi tersebut merupakan fungsi di inti Euler.
>
> \>function overwrite sin ( x) : = sin( x°) // redine sine in degrees
>
> \>sin ( 45)
>
> 0\. 707106781187
>
> Sebaiknya kita menghapus pendefinisian ulang sin ini.
>
> \>forget sin sin \$( pi/4) \$
>
> 0\. 707106781187

## Parameter Baku

> Fungsi numerik dapat memiliki parameter baku.
>
> \>function \$f( x, a=1) : =a^{\*}x^{\wedge}2\$
>
> Mengabaikan parameter ini akan menggunakan nilai bakunya.
>
> \>f( 4)
>
> 16
>
> Menetapkannya akan menimpa nilai baku.
>
> \>f( 4, 5)
>
> 80
>
> Parameter yang ditetapkan juga menimpanya. Hal ini digunakan oleh banyak fungsi Euler seperti plot2d, plot3d.
>
> Jika suatu variabel bukan merupakan parameter, variabel tersebut harus bersifat global. Fungsi satu baris dapat melihat variabel global.
>
> \>f( 4, a=1)
>
> 16
>
> \>function \$f( x) : =a^{\*}x^{\wedge2}\$
>
> \>a=6\$; \$f( 2) \$
>
> 24
>
> Namun parameter yang ditetapkan menimpa nilai global.
>
> Jika argumen tidak ada dalam daftar parameter yang telah didefinisikan sebelumnya, argumen tersebut harus dideklarasikan dengan \$":="!\$
>
> \>f( 2, a: =5)
>
> 20
>
> Fungsi simbolik didefinisikan dengan "&=". Fungsi tersebut didefinisikan di Euler dan Maxima, serta bekerja di kedua lingkungan. Ekspresi pendefinisian dijalankan melalui Maxima sebelum didefinisikan.
>
> \>function g( x) &= x^3- x\*exp( - x) ; \\&g( x)
>
> Fungsi simbolik dapat digunakan di dalam ekspresi simbolik.
>
> \>\$&diff( g( x) , x) , \$&% with \$x=4/3\$
>
> Fungsi tersebut juga dapat digunakan di dalam ekspresi numerik. Tentu saja, ini hanya akan berhasil jika EMT dapat menafsirkan segala sesuatu di dalam fungsi.
>
> \>g( 5+g( 1) )
>
> 178\. 635099908
>
> Fungsi tersebut dapat digunakan untuk mendefinisikan fungsi simbolik atau ekspresi lain.
>
> \>function G( x) &= factor ( integrate ( g( x) , x) ) ; \\&G( c) // integrate:
>
> mengintegralkan
>
> \>solve ( &g( x) , 0. 5)
>
> 0\. 703467422498
>
> Perintah berikut juga berfungsi, karena Euler menggunakan ekspresi simbolik di dalam fungsi g, jika tidak menemukan variabel simbolik g, dan jika terdapat fungsi simbolik g.
>
> \>solve( &g, 0. 5)
>
> 0\. 703467422498
>
> Dengan \$8=\$ fungsinya bersifat simbolik, dan dapat digunakan di dalam ekspresi simbolik lainnya.
>
> \>\$&P( x, 4) +Q( x, 3) \$, \$&expand( %)
>
> \>\$&\mathcal{P}( x, 4) - Q( x, 3) \$, \$&expand( %) ,
>
> \>\$&\mathcal{P}( x, 4) ^{\*}Q( x, 3) \$, \$&expand( %) ,
>
> \\&factor( %)
>
> \\&factor( %)
>
> \>\$\notin\mathcal{P}( x, 4) /Q( x, 1) \$, \$&expand( %) ,
>
> \\&factor( %)
>
> \>function f( x) &= x^3- x; \\&f( x)
>
> \>function P( x, n) &= ( 2\*x- 1) ^n; \\&P( x, n)
>
> \>function \$Q( x, n) \\=( x+2) \wedge n\$; \\&Q( x, n)
>
> \>\$&P( x, 4) , \$&expand( %)
>
> \>P( 3, 4)
>
> 625
>
> \>\$&integrate ( f( x) , x)
>
> Dengan := fungsinya bersifat numerik. Contoh yang baik adalah integral tentu seperti
>
> yang tidak dapat dievaluasi secara simbolik.
>
> Jika kita mendefinisikan ulang fungsi dengan kata kunci "map", fungsi tersebut dapat digunakan untuk vektor x. Secara internal, fungsi dipanggil untuk semua nilai x sekaligus, dan hasilnya disimpan dalam sebuah vektor.
>
> \>function map \$f( x) : =\$ integrate
>
> \$( ^{\prime\prime}x^{\wedge}x^{\prime\prime}, 1, x) \$
>
> \>f( 0: 0. 5: 2)
>
> \[- 0. 783431, - 0. 410816, 0, 0. 676863, 2. 05045\]
>
> Fungsi dapat memiliki nilai baku untuk parameter.
>
> \>function mylog ( x, base=10) : = ln( x) /ln( base) ;
>
> Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".
>
> \>mylog ( 100) , mylog( 2^6. 7, 2)
>
> 2
>
> 6\. 7
>
> Selain itu, dimungkinkan untuk menggunakan parameter yang ditetapkan.
>
> \>mylog ( E^2, base=E) 2
>
> Sering kali, kita ingin menggunakan fungsi untuk vektor di satu tempat, dan untuk elemen individual di tempat lain. Hal ini dimungkinkan dengan parameter vektor.
>
> Fungsi simbolik seperti itu dapat digunakan untuk variabel simbolik.
>
> \>function f( \[ a, b\] ) &= a^2+b^2- a\*b+b; \\&f( a, b) , \\&f( x, y)
>
> Tetapi fungsi tersebut juga dapat digunakan untuk vektor numerik.
>
> \>v=\[ 3, 4\] ; f( v)
>
> 17
>
> Terdapat juga fungsi yang murni simbolik, yang tidak dapat digunakan secara numerik.
>
> \>function lapl ( expr, x, y) && diff ( expr, x, 2) +diff ( expr, y, 2) //turunan parsial
>
> kedua
>
> \$diff( expr, y, 2) +diff( expr, x, 2) \$
>
> \>\$&realpart( ( x+1\*y) ^4) , \$&lapl( %, x, y)
>
> Namun tentu saja, fungsi-fungsi tersebut dapat digunakan di dalam ekspresi simbolik atau dalam pendefinisian fungsi simbolik.
>
> \>function f( x, y) &= factor ( lapl( ( x+y^2) ^5, x, y) ) ; \\&f( x, y)
>
> Sebagai ringkasan:

- &= mendefinisikan fungsi simbolik,

- \$:=\$ mendefinisikan fungsi numerik,

- &&= mendefinisikan fungsi murni simbolik.

# Menyelesaikan Ekspresi

> Ekspresi dapat diselesaikan secara numerik maupun simbolik.
>
> Untuk menyelesaikan ekspresi sederhana satu variabel, kita dapat menggunakan fungsi solve(). Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara internal, solve() menggunakan metode secant.
>
> \>solve ( " x^2- 2", 1)
>
> 1\. 41421356237
>
> Ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.
>
> \>px \$\delta=4\*x\wedge8+x\wedge7- x\wedge4- x. \$; \\&px
>
> \>\$&solve \$( x^{\wedge}2=2, x) \$
>
> \>\$&solve \$( x^{\wedge}2- 2, x) \$
>
> \>\$&solve \$( a^{\*}x^{\wedge}2+b^{\*}x+c=0, x) \$
>
> \>\$&solve ( \[ a\*x+b\*y=c, d\*x+e\*y=f\] , \[ x, y\] )
>
> Sekarang kita mencari titik di mana polinomial bernilai 2. Pada solve(), nilai target baku \$y=0\$ dapat diubah dengan variabel yang ditetapkan.
>
> Kita menggunakan \$y=2\$ dan memeriksa dengan mengevaluasi polinomial pada hasil sebelumnya.
>
> \>solve ( px, 1, y=2) , px( %)
>
> 0\. 966715594851
>
> 2
>
> Menyelesaikan ekspresi simbolik dalam bentuk simbolik mengembalikan daftar penyelesaian. Kita menggunakan penyelesai simbolik solve() yang disediakan oleh Maxima.
>
> \>sol &= solve ( x^2- x- 1, x) ; \\&sol
>
> Cara paling mudah untuk mendapatkan nilai numerik adalah dengan mengevaluasi penyelesaian tersebut secara numerik persis seperti ekspresi.
>
> \>longest sol( )
>
> \- 0. 6180339887498949
>
> 1\. 618033988749895
>
> Untuk menggunakan penyelesaian secara simbolik di dalam ekspresi lain, cara paling mudah adalah "with".
>
> \>\$&x^2 with sol \[ 1\] , \\ &expand( x^2- x- 1 with sol \[ 2\] )
>
> Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan vektor persamaan dan penyelesai simbolik solve(). Jawabannya berupa daftar dari daftar persamaan.
>
> \>\$&solve ( \[ x+y=2, x^3+2\*y+x=4\] , \[ x, y\] )
>
> Fungsi f() dapat melihat variabel global. Namun sering kali kita ingin menggunakan parameter lokal.
>
> dengan \$a=3\$.
>
> \>function f( x, a) : = x^a- a^x;
>
> Salah satu cara meneruskan parameter tambahan ke f() adalah menggunakan daftar berisi nama fungsi dan parameter-parameternya (cara lainnya adalah parameter titik koma).
>
> \>solve( {{" f", 3}}, 2, \$y=0. 1) \$
>
> 2\. 54116291558
>
> Hal ini juga berlaku pada ekspresi. Namun saat itu, elemen daftar bernama harus digunakan. (Lebih lanjut tentang daftar ada pada tutorial tentang sintaks EMT).
>
> \>solve( {{" x^a- a^x", a=3}}, 2, \$y=0. 1) \$
>
> 2\. 54116291558

# Menyelesaikan Pertidaksamaan

> Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya, melainkan dengan bantuan Maxima, artinya secara eksak (simbolik). Perintah Maxima yang digunakan adalah fourier_elim(), yang harus dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.
>
> \>&load( fourier elim)
>
> C: /Program Files/Euler x64/maxima/share/maxima/5. 35. 1/share/f\\ ourier_elim/fourier_elim. lisp
>
> \>\$&fourier_elim( \[ x^2
>
> 1\>0\] , \[
>
> x\] )
>
> //
>
> x^2- 1 \> 0
>
> \>
>
> \\&fourier elim ( \[ x^2 1
>
> \<0\] , \[
>
> x\] )
>
> //
>
> x^2- 1 \< 0
>
> \>\$&fourier elim( \[ x^2
>
> 1 \# 0\] , \[ x\] )
>
> // x^- 1 \<\> 0
>
> \>\$&fourier elim( \[ x \# 6\]
>
> , \[ x\] )
>
> \>\$&fourier_elim( ( x \<
>
> 1,
>
> x
>
> \> 1\] , ( x) )
>
> // tidak memiliki penyelesaian
>
> \>
>
> \\&fourier_elim( \[ minf
>
> \<
>
> x,
>
> x \< inf\] , \[ x ) // solusinya R
>
> \>
>
> \\&fourier elim( \[ x^3 1 \>
>
> 0\] , \[
>
> x\] )
>
> \>\$&fourier_elim( \$\[ cos( x) \<1/2\] \$
>
> , \[ x\] ) // ??? gagal
>
> \>\$&fourier_elim( \[ y- x
>
> \<
>
> 5
>
> ,
>
> x y \< 7,
>
> 10 \< y , \[ x, y\] ) // sistem pertidaksamaan
>
> \>\$&fourier_elim( \[ y- x
>
> \<
>
> 5,
>
> xy \< 7,
>
> 10 \< y\] , \[ y, x\] )
>
> \>\$&fourier elim( ( x + y
>
> \< 5) and \$( x- y\>8\$ ) , \[ x, y\] )
>
> \>
>
> \\&fourier elim( \$( ( x+y\<5) \$ and \$x\<1) \$ or ( x

# Bahasa Matriks

> Dokumentasi inti EMT memuat pembahasan rinci mengenai bahasa matriks Euler.
>
> Vektor dan matriks dimasukkan dengan tanda kurung siku, elemen-elemen dipisahkan dengan koma, dan baris-baris dipisahkan dengan titik koma.
>
> \>A=\[ 1, 2; 3, 4\] \$
>
> 1
>
> 2
>
> 3
>
> 4
>
> Hasil kali matriks dinyatakan dengan sebuah titik.
>
> \>b=\[ 3; 4\] \$
>
> 3
>
> 4
>
> \>b' // transpose b
>
> \[ 3, 4\]
>
> \>inv ( A) //inverse A
>
> \- 2
>
> 1\. 5
>
> 1
>
> \- 0. 5
>
> \>A. b//perkalian matriks
>
> \>A. inv ( A) 11
>
> 25
>
> 1
>
> 0
>
> 0
>
> 1
>
> Inti utama dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja elemen demi elemen.
>
> \>A. A

<table>
<colgroup>
<col style="width: 67%" />
<col style="width: 32%" />
</colgroup>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Keluaran / Perintah Matriks</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Nilai</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>A.A</p>
</blockquote></td>
<td><blockquote>
<p>| 10 7 |</p>
<p>| 15 22 |</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>&gt;A^2 //perpangkatan elemen2 A</p>
</blockquote></td>
<td><blockquote>
<p>| 1 4 |</p>
<p>| 16 9 |</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 78%" />
<col style="width: 21%" />
</colgroup>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Keluaran / Perintah Matriks</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Nilai</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>&gt;Α.Α.Α</p>
</blockquote></td>
<td><blockquote>
<p>| 37 54 |</p>
<p>| 118 81 |</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>&gt;power (A, 3) //perpangkatan matriks</p>
</blockquote></td>
<td><blockquote>
<p>| 54 37 |</p>
<p>| 118 81 |</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>&gt;$A/A$//pembagian elemen-elemen matriks yang seletak</p>
</blockquote></td>
<td><blockquote>
<p>| 1 1 |</p>
<p>| 1 1 |</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>//pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)</p>
<p>&gt;$A/b$</p>
</blockquote></td>
<td><blockquote>
<p>| 0.333333 0.666667</p>
<p>|</p>
<p>| 1 0.75 |</p>
</blockquote></td>
</tr>
<tr class="odd">
<td colspan="2"><blockquote>
<p>&gt;A\b // hasilkali invers A dan b, A^( - 1) b</p>
<p>&gt;inv ( A) . b</p>
<p>- 2</p>
<p>2. 5</p>
<p>- 2</p>
<p>2. 5</p>
<p>&gt;A\A</p>
<p>//A^( - 1) A</p>
<p>&gt;inv ( A) . A 1</p>
<p>0</p>
<p>0</p>
<p>1</p>
<p>1</p>
<p>0</p>
<p>0</p>
<p>1</p>
<p>&gt;A*A//perkalin elemen- elemen matriks seletak 1</p>
<p>9</p>
<p>4</p>
<p>16</p>
</blockquote></td>
</tr>
</tbody>
</table>

> Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen. Hal yang sama berlaku untuk vektor.
>
> \>b^2 // perpangkatan elemen- elemen matriks/vektor 9
>
> 16
>
> Jika salah satu operan adalah vektor atau skalar, operan tersebut diperluas secara wajar.
>
> \>2\*A
>
> 2
>
> 6
>
> 4
>
> 8
>
> Misalnya, jika operannya adalah vektor kolom maka elemen-elemennya diterapkan ke semua baris A.
>
> \>\$\[ 1, 2\] ^{\*}A\$
>
> 1
>
> 3
>
> 4
>
> 8
>
> Jika operannya adalah vektor baris maka diterapkan ke semua kolom A.
>
> \>\$A^{\*}\[ 2, 3\] \$
>
> 2
>
> 6
>
> 6
>
> 12
>
> Seseorang dapat membayangkan perkalian ini seolah-olah vektor baris v telah digandakan untuk membentuk matriks berukuran sama dengan A.
>
> \>dup( \[ 1, 2\] , 2) // dup: menduplikasi/menggandakan vektor \[ 1, 2\] sebanyak 2 kali
>
> ( baris)
>
> \>\$A^{\*}dup( \[ 1, 2\] , 2) \$ 1
>
> 1
>
> 2
>
> 2
>
> 1
>
> 3
>
> 4
>
> 8
>
> Hal ini juga berlaku bagi dua vektor di mana yang satu adalah vektor baris dan yang lain adalah vektor kolom. Kita menghitung i\*j untuk i,j dari 1 sampai 5. Triknya adalah mengalikan 1:5 dengan transposnya. Bahasa matriks Euler secara otomatis menghasilkan tabel nilai.
>
> \>( 1: 5) \*( 1: 5) ' // hasilkali elemen- elemen vektor baris dan vektor kolom

<table>
<colgroup>
<col style="width: 19%" />
<col style="width: 20%" />
<col style="width: 19%" />
<col style="width: 19%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Kolom 1</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Kolom 2</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Kolom 3</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Kolom 4</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Kolom 5</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>2</p>
</blockquote></td>
<td><blockquote>
<p>3</p>
</blockquote></td>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td><blockquote>
<p>5</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>234</p>
</blockquote></td>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td><blockquote>
<p>6</p>
</blockquote></td>
<td><blockquote>
<p>8</p>
</blockquote></td>
<td><blockquote>
<p>10</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>4</p>
</blockquote></td>
<td><blockquote>
<p>6</p>
</blockquote></td>
<td><blockquote>
<p>9</p>
</blockquote></td>
<td><blockquote>
<p>12</p>
</blockquote></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>5</p>
</blockquote></td>
<td><blockquote>
<p>8</p>
</blockquote></td>
<td><blockquote>
<p>12</p>
</blockquote></td>
<td><blockquote>
<p>16</p>
</blockquote></td>
<td><blockquote>
<p>20</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>10</p>
</blockquote></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>20</p>
</blockquote></td>
<td><blockquote>
<p>25</p>
</blockquote></td>
</tr>
</tbody>
</table>

> Sekali lagi, ingatlah bahwa ini bukan perkalian matriks!
>
> \>( 1: 5) . ( 1: 5) ' // hasilkali vektor baris dan vektor kolom
>
> 55
>
> \>sum( ( 1: 5) \*( 1: 5) ) // sama hasilnya 55
>
> Bahkan operator seperti \< atau == bekerja dengan cara yang sama.
>
> \>( 1: 10) \<6 // menguj i elemen- elemen yang kurang dari 6 \[ 1,
>
> 1,
>
> 1, 1,
>
> 1,
>
> 0, 0, 0, 0, 0\]
>
> Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi syarat tertentu dengan fungsi sum().
>
> \>sum( ( 1: 10) \<6) // banyak elemen yang kurang dari 6 5
>
> Euler memiliki operator pembanding, seperti "==", yang memeriksa kesamaan.
>
> Kita memperoleh vektor berisi 0 dan 1, di mana 1 menyatakan benar (true).
>
> \>t=( 1: 10) ^{\wedge}2\$; t==25 //menguj i elemen2 t yang sama dengan 25 ( hanya ada
>
> 1\)
>
> \[ 0, 0, 0, 0,
>
> 1,
>
> 0, 0, 0, 0, 0\]
>
> Dari vektor semacam itu, "nonzeros" memilih elemen-elemen yang bukan nol.
>
> Dalam kasus ini, kita mendapatkan indeks dari semua elemen yang lebih besar daripada 50.
>
> \>nonzeros ( t\>50) //indeks elemen2 t yang lebih besar daripada 50
>
> \[ 8, 9, 10\]
>
> Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan nilai-nilai yang bersesuaian di dalam t.
>
> \>t \[ nonzeros( t\>50) ) //elemen2 t yang lebih besar daripada 50
>
> \[ 64, 81, 100\]
>
> Sebagai contoh, mari kita temukan semua kuadrat dari bilangan 1 sampai 1000, yang kongruen 5 modulo 11 dan 3 modulo 13.
>
> \>t=1: 1000\$; nonzeros ( mod \$d( t^{\wedge}2, 11) ==5\$ && mod \$( t^{\wedge}2, 13) ==3) \$
>
> \[ 4,
>
> 48, 95, 139, 147, 191, 238, 282, 290,
>
> 433,
>
> 477,
>
> 862,
>
> 906,
>
> 997\]

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 88%" />
</colgroup>
<thead>
<tr class="header">
<th><blockquote>
<p>334,</p>
</blockquote></th>
<th><blockquote>
<p>381, 425,</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>810,</p>
</blockquote></td>
<td><blockquote>
<p>854,</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>524,</p>
</blockquote></td>
<td><blockquote>
<p>568, 576, 620, 667, 711, 719, 763,</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>953,</p>
</blockquote></td>
<td></td>
</tr>
</tbody>
</table>

> EMT tidak sepenuhnya efisien untuk perhitungan bilangan bulat. EMT menggunakan titik-mengambang presisi ganda secara internal. Namun demikian, fitur ini sering kali sangat berguna.
>
> Kita dapat memeriksa keprimaan. Mari kita cari tahu, berapa banyak bilangan kuadrat ditambah 1 yang merupakan bilangan prima.
>
> \>t=1: 1000\$; length ( nonzeros ( isprime ( t^2+1) ) )
>
> 112
>
> Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, terdapat mnonzeros().

\>seed ( 2) ;

\| 0. 765761

\| 0. 13673

\| 0. 548138

A=random ( 3, 4)

> \| 0. 401188 \| 0. 406347
>
> \| 0. 390567 \| 0. 495975
>
> \| 0. 006085 \| 0. 444255
>
> \| 0. 267829

\| 0. 952814

> \| 0. 539246

\|

\|

\|

> Fungsi tersebut mengembalikan indeks elemen-elemen yang bukan nol.

\>k=mnonzeros( A\<0. 4) // indeks elemen2 A yang kurang dari 0, 4

\|

\|

\|

\|

1

\|

22

3

> \| 4 \|

1 \|

> \| 2 \|

\| 2

\|

> Indeks-indeks ini dapat digunakan untuk menetapkan elemen-elemen ke nilai tertentu.
>
> Fungsi mset() juga dapat menetapkan elemen-elemen pada indeks tersebut ke entri-entri matriks lain.

\|

\| 0. 539246

\| 0. 444255

\| 0

0\. 548138

\|

\| 0. 952814

\| 0. 495975

\| 0

0

\| 0. 401188 \| 0. 406347 \| 0 \|

0\. 765761

\|

\|

\|

\>mset ( A, k, 0) //mengganti elemen2 suatu matriks pada indeks tertentu

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 24%" />
<col style="width: 22%" />
<col style="width: 24%" />
<col style="width: 5%" />
</colgroup>
<thead>
<tr class="header">
<th>&gt;mset ( A, k,</th>
<th><blockquote>
<p>random ( size(</p>
</blockquote></th>
<th><blockquote>
<p>A) ) )</p>
</blockquote></th>
<th colspan="2"></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>| 0. 765761</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 401188</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 406347</p>
</blockquote></td>
<td><blockquote>
<p>| - 0. 126917</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
<tr class="even">
<td>| - 0. 122404</td>
<td><blockquote>
<p>| - 0. 691673</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 495975</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 952814</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
<tr class="odd">
<td>| 0. 548138</td>
<td><blockquote>
<p>| - 0. 483902</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 444255</p>
</blockquote></td>
<td><blockquote>
<p>| 0. 539246</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
</tbody>
</table>

> Dan dimungkinkan untuk mengambil elemen-elemen tersebut ke dalam sebuah vektor.
>
> \>mget ( A, k)
>
> \[ 0. 267829, 0. 13673, 0. 390567, 0. 006085\]
>
> Fungsi berguna lainnya adalah extrema, yang mengembalikan nilai minimum dan maksimum pada setiap baris matriks beserta posisinya.

\>ex=extrema ( A)

\| 0. 267829 \| 0. 765761 4

\| 0. 13673 \| 0. 952814 1

\| 0. 006085 \| 0. 548138 2

> \| 1

\| 4

> \| 1

\|

\|

\|

> Kita dapat menggunakan ini untuk mengekstrak nilai maksimum pada setiap baris.
>
> \>ex \[, 3\] '
>
> \[ 0. 765761, 0. 952814, 0. 548138\]
>
> Hal ini, tentu saja, sama dengan fungsi max().
>
> \>max ( A) '
>
> \[ 0. 765761,
>
> 0\. 952814,
>
> 0\. 548138\]
>
> Tetapi dengan mget(), kita dapat mengekstrak indeks dan menggunakan informasi ini untuk mengambil elemen pada posisi yang sama dari matriks lain.

\>j =( 1: rows ( A) ) ' ex , 4\] , mget( - A, j )

\| \[- 0. 765761, \| - 0. 952814, \| - 0. 548138 \] \|

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 15%" />
<col style="width: 19%" />
<col style="width: 17%" />
<col style="width: 19%" />
<col style="width: 15%" />
</colgroup>
<thead>
<tr class="header">
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>1</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>1</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td>2</td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>3</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
</tbody>
</table>

## Fungsi Matriks Lainnya (Membangun Matriks)

> Untuk membangun matriks, kita dapat menumpuk satu matriks di atas matriks lainnya. Jika keduanya tidak memiliki jumlah kolom yang sama, bagian yang lebih pendek akan diisi dengan 0.
>
> \>v=1: 3, \$; V V
>
> 1
>
> 1
>
> 2
>
> 2
>
> 3
>
> 3
>
> Demikian pula, kita dapat menyambungkan suatu matriks ke matriks lain secara berdampingan, jika keduanya memiliki jumlah baris yang sama.

\>A=random ( 3, 4) ; Alv'

\| 0. 032444 \| 0. 0534171 \| 0. 595713

\| 0. 83916 \| 0. 175552 \| 0. 396988

\| 0. 0257573 \| 0. 658585 \| 0. 629832

> \| 0. 564454

\| 0. 83514

> \| 0. 770895

\|

1

\|

3

\|

\| 2

\|

\|

> Jika keduanya tidak memiliki jumlah baris yang sama, matriks yang lebih pendek diisi dengan 0.
>
> Ada pengecualian terhadap aturan ini. Bilangan riil yang disambungkan ke suatu matriks akan digunakan sebagai kolom yang berisi bilangan riil tersebut.

\>A 1

\| 0. 032444 \| 0. 0534171 \| 0. 595713 \| 0. 564454 \|

\| 0. 83916 \| 0. 175552 \| 0. 396988 \| 0. 83514 1

\| 0. 0257573 \| 0. 658585 \| 0. 629832 \| 0. 770895 \|

1

\|

1

\|

\|

\|

> Dimungkinkan untuk membuat matriks dari vektor baris dan vektor kolom.
>
> \> \[ v; v\]
>
> \>\$\[ v^{\prime}, v^{\prime}\] \$ 1
>
> 2
>
> 3
>
> 1
>
> 2
>
> 3
>
> 1
>
> 1
>
> 2
>
> 2
>
> 3
>
> 3
>
> Tujuan utamanya adalah untuk menafsirkan vektor ekspresi menjadi vektor kolom.
>
> Untuk mendapatkan ukuran A, kita dapat menggunakan fungsi-fungsi berikut.
>
> \>\$"\[ x, x^{\wedge}2\] "( v^{\prime}) \$ 1
>
> 1
>
> 2
>
> 4
>
> 3
>
> 9
>
> \>C=zeros ( 2, 4) ; rows( C) , cols ( C) , size ( C) , length ( C)
>
> 2
>
> 4
>
> \[ 2, 4\]
>
> 4
>
> Untuk vektor, terdapat length().
>
> \>length ( 2: 10)
>
> 9
>
> Terdapat banyak fungsi lain yang menghasilkan matriks.
>
> \>ones ( 2, 2)
>
> 1
>
> 1
>
> 1
>
> 1
>
> Fungsi ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan vektor dengan angka selain 1, gunakan perintah berikut.
>
> \>ones ( 5) \*6
>
> \[ 6,
>
> 6,
>
> 6,
>
> 6,
>
> 6\]
>
> Matriks bilangan acak juga dapat dibangkitkan dengan random (distribusi seragam) atau normal (distribusi Gauß).
>
> \>random( 2, 2)
>
> 0\. 66566
>
> 0\. 977
>
> 0\. 831835
>
> 0\. 544258
>
> Berikut adalah fungsi berguna lainnya, yang menyusun ulang elemen-elemen suatu matriks menjadi matriks lain.
>
> Dengan fungsi berikut, kita dapat menggunakan fungsi ini dan fungsi dup untuk menulis fungsi rep(), yang mengulang suatu vektor sebanyak n kali.
>
> \>redim ( 1: 9, 3, 3) // menyusun elemen2 1, 2, 3,
>
> 9 ke bentuk matriks \$3\times3\$ 1
>
> 4
>
> 7
>
> 2
>
> 3
>
> 5
>
> 6
>
> 8
>
> 9
>
> \>function rep ( v, n) : = redim ( dup ( v, n) , 1, n\*cols( v) )
>
> Mari kita uji.
>
> \>\$rep( 1: 3, 5) \$
>
> \[ 1, 2,
>
> 3,
>
> 1, 2,
>
> 3,
>
> 1, 2, 3, 1, 2,
>
> 3,
>
> 1,
>
> 2,
>
> 3\]
>
> Fungsi multdup() menggandakan elemen-elemen suatu vektor.
>
> \>multdup ( 1: 3, 5) , multdup ( 1: 3, \[ 2, 3, 2\] )
>
> \[ 1,
>
> 1, 1, 1, 1,
>
> 2,
>
> \[ 1,
>
> 1,
>
> 2,
>
> 2,
>
> 2,
>
> 3,
>
> 2, 2, 2, 2,
>
> 3\]
>
> 3,
>
> 3,
>
> 3,
>
> 3,
>
> 3\]
>
> Fungsi flipx() dan flipy() membalikkan urutan baris atau kolom suatu matriks. Yakni, fungsi flipx() membalikkan secara horizontal.
>
> \>flipx ( 1: 5) //membalik elemen2 vektor baris \[ 5,
>
> 4,
>
> 3,
>
> 2, 1\]
>
> Untuk rotasi, Euler memiliki rotleft() dan rotright().
>
> \>rotleft( 1: 5) // memutar elemen2 vektor baris \[ 2,
>
> 3,
>
> 4,
>
> 5, 1\]
>
> Fungsi khusus adalah drop(v,i), yang menghapus elemen-elemen dengan indeks pada i dari vektor v.
>
> \>drop ( 10: 20, 3)
>
> \[ 10,
>
> 11, 13, 14, 15, 16, 17, 18, 19, 20\]
>
> Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen di dalam v, bukan nilai elemen tersebut. Jika Anda ingin menghapus elemen tertentu, Anda perlu menemukan elemen-elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan untuk mencari elemen x di dalam vektor terurut v.

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 17%" />
<col style="width: 43%" />
<col style="width: 21%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="2"><blockquote>
<p>&gt;v=primes ( 50) ,</p>
<p>[ 2,</p>
</blockquote></th>
<th><blockquote>
<p>i=indexof( v, 10: 20) ,</p>
</blockquote></th>
<th><blockquote>
<p>drop( v, i)</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2"><blockquote>
<p>3,</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td colspan="2"><blockquote>
<p>5,</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td colspan="2"><blockquote>
<p>7,</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>11, 13,</p>
</blockquote></td>
<td colspan="3"><blockquote>
<p>17,</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>19,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>23,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>29,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>31,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>37,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>41,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>43,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>47]</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>[ 0,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>5,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>0,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>6,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>0, 0, 0,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>7,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>0,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>8,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>0]</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>[ 2,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>3,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>5,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>7,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>23, 29,</p>
</blockquote></td>
<td colspan="3"><blockquote>
<p>31,</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>37,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>41,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>43,</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td><blockquote>
<p>47]</p>
</blockquote></td>
<td colspan="3"></td>
</tr>
</tbody>
</table>

> Seperti yang Anda lihat, tidak menjadi masalah jika menyertakan indeks di luar jangkauan (seperti 0), indeks ganda, atau indeks yang tidak terurut.
>
> \>drop ( 1: 10, shuffle( \[ 0, 0, 5, 5, 7, 12, 12\] ) )
>
> \[ 1, 2,
>
> 3,
>
> 4,
>
> 6,
>
> 8,
>
> 9, 10\]
>
> Terdapat beberapa fungsi khusus untuk mengatur diagonal atau menghasilkan matriks diagonal.
>
> Kita mulai dengan matriks identitas.
>
> Kemudian kita mengatur diagonal bawah (-1) menjadi 1:4.

\>A=id( 5) // matriks identitas 5x5 00010

00100

\| 10000 \| 0 01000

\| 0 \| 0 \| 0001 1

\| 0 \|

> \|
>
> \>setdiag ( A, - 1, 1: 4) //mengganti diagonal di bawah diagonal utama

<table>
<colgroup>
<col style="width: 5%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 11%" />
<col style="width: 2%" />
<col style="width: 4%" />
<col style="width: 10%" />
<col style="width: 2%" />
<col style="width: 4%" />
<col style="width: 12%" />
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>1</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>0</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>001</p>
</blockquote></th>
<th></th>
<th></th>
<th><blockquote>
<p>| 0</p>
</blockquote></th>
<th></th>
<th></th>
<th><blockquote>
<p>| 0</p>
</blockquote></th>
<th></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td></td>
<td>|</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>2</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td></td>
<td>|</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>3</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td></td>
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td></td>
<td>|</td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
</tr>
</tbody>
</table>

> Perhatikan bahwa kita tidak mengubah matriks A. Kita mendapatkan matriks baru sebagai hasil dari setdiag().
>
> Berikut adalah fungsi yang mengembalikan matriks tri-diagonal.

\>function tridiag ( n, a, b, c) : = setdiag ( setdiag ( b\*id( n) , 1, c) , - 1, a) ;

tridiag ( 5, 1, 2, 3)

. . .

03210

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 12%" />
<col style="width: 11%" />
<col style="width: 14%" />
<col style="width: 20%" />
<col style="width: 14%" />
<col style="width: 8%" />
<col style="width: 5%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>2</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>3</p>
</blockquote></th>
<th><blockquote>
<p>| |</p>
</blockquote></th>
<th><blockquote>
<p>0</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th></th>
<th rowspan="2"></th>
</tr>
<tr class="odd">
<th>|</th>
<th><blockquote>
<p>1</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>210</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>| 0</p>
</blockquote></th>
<th></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0032</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td></td>
<td>|</td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>| 2</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>3</p>
</blockquote></td>
<td></td>
<td>|</td>
</tr>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>| 1</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>2</p>
</blockquote></td>
<td></td>
<td>|</td>
</tr>
</tbody>
</table>

> Diagonal suatu matriks juga dapat diekstrak dari matriks tersebut. Untuk menunjukkan hal ini, kita menyusun ulang vektor 1:9 menjadi matriks 3x3.
>
> \>A=redim ( 1: 9, 3, 3)
>
> 1
>
> 2
>
> 3
>
> 4
>
> 5
>
> 6
>
> 7
>
> 8
>
> 9
>
> Sekarang kita dapat mengekstrak diagonalnya.
>
> \>d=getdiag ( A, 0)
>
> \[ 1,
>
> 5,
>
> 9\]
>
> Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa matriks akan memastikan vektor kolom d diterapkan ke matriks baris demi baris.
>
> \>fraction A/d'
>
> 1
>
> 4/5
>
> \$7/9\$
>
> 2
>
> 1
>
> 8/9
>
> 3
>
> 6/5
>
> 1

# Vektorisasi

> Hampir semua fungsi di Euler bekerja untuk masukan matriks dan vektor juga, kapan pun hal ini masuk akal.
>
> Misalnya, fungsi sqrt() menghitung akar kuadrat dari semua elemen vektor atau matriks.
>
> \>sqrt( 1: 3)
>
> \[ 1, 1. 41421, 1. 73205\]
>
> Sehingga Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah satu cara untuk memplot suatu fungsi (cara alternatif menggunakan ekspresi).
>
> \>x=1: 0. 01: 5\$; \$y=log( x) /x\wedge2\$; // terlalu panj ang untuk ditampikan
>
> Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat dibangkitkan dengan mudah.
>
> Pada contoh berikut, kita membangkitkan vektor nilai t\[i\] dengan jarak 0.1 dari 1 sampai 1. Kemudian kita membangkitkan vektor nilai fungsi
>
> \>t=- 1: 0. 1: 1\$ \$s=t\hat{\wedge}3- t\$
>
> \[ 0, 0. 171, 0. 288,
>
> 0\. 357,
>
> 0\. 099, 0,
>
> \- 0. 099,
>
> \- 0. 192,
>
> \- 0. 357, - 0. 288,
>
> \- 0. 171, 0\]
>
> 0\. 384, 0. 375, 0. 336, 0. 273, 0. 192,
>
> \- 0. 273, - 0. 336,
>
> \- 0. 384,
>
> \- 0. 375,
>
> EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara yang jelas.
>
> Misalnya, vektor kolom dikali vektor baris meluas menjadi matriks, jika suatu operator diterapkan.
>
> Pada perintah berikut, v' adalah vektor yang ditransposkan (vektor kolom).

\>shortest \$( 1: 5) ^{\*}( 1: 5) \$

\|

<table style="width:100%;">
<colgroup>
<col style="width: 4%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 10%" />
<col style="width: 5%" />
<col style="width: 13%" />
<col style="width: 3%" />
<col style="width: 14%" />
<col style="width: 16%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 3%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>1</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th>2</th>
<th>|</th>
<th><blockquote>
<p>3</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>4</p>
</blockquote></th>
<th><blockquote>
<p>| 5</p>
</blockquote></th>
<th>|</th>
<th></th>
<th></th>
<th colspan="2" rowspan="3"></th>
</tr>
<tr class="odd">
<th>|</th>
<th><blockquote>
<p>2</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>4</p>
</blockquote></th>
<th>|</th>
<th><blockquote>
<p>6</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>8</p>
</blockquote></th>
<th><blockquote>
<p>| 10</p>
</blockquote></th>
<th></th>
<th></th>
<th></th>
</tr>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>3</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>6</p>
</blockquote></th>
<th>|</th>
<th><blockquote>
<p>9</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>12</p>
</blockquote></th>
<th><blockquote>
<p>| 15</p>
</blockquote></th>
<th></th>
<th></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>8</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>12</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>| 16</p>
</blockquote></td>
<td>| 20</td>
<td></td>
<td></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>5</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td>10</td>
<td></td>
<td><blockquote>
<p>| 15</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>| 20</p>
</blockquote></td>
<td>| 2</td>
<td><blockquote>
<p>5</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
</tbody>
</table>

> Perhatikan bahwa hal ini sangat berbeda dari perkalian matriks. Perkalian matriks dinyatakan dengan tanda titik "." di EMT.
>
> \>( 1: 5) . ( 1: 5) '
>
> 55
>
> Secara baku, vektor baris dicetak dalam format ringkas.
>
> \>\[ 1, 2, 3, 4\]
>
> \[ 1,
>
> 2,
>
> 3,
>
> 4\]
>
> Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A' menyatakan transpos.
>
> Matriks 1x1 dapat digunakan persis seperti bilangan riil.
>
> \>v: =\[ 1, 2\] \$; v. v' , %^2
>
> 5
>
> 25
>
> Untuk mentransposkan matriks kita menggunakan tanda petik tunggal (apostrof).
>
> \>v=1: 4\$; v'
>
> 123
>
> 3
>
> 4
>
> Sehingga kita dapat menghitung matriks A dikali vektor b.
>
> \>A=\[ 1, 2, 3, 4; 5, 6, 7, 8\] ; A. v^{\prime}\$
>
> 30
>
> 70
>
> Perhatikan bahwa v masih merupakan vektor baris. Jadi v'.v berbeda dari v.v'.

\>v' . v

\|

\|

\|

1

23

4

\| 2 4 \| 3

> \| 6 \| 9
>
> 6

\| 12

\| 16

\|

4 8

\|

\|

\|

\| 8 \| 12

> v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya adalah vektor 1x1, yang bekerja persis seperti bilangan riil.
>
> \>v. v'
>
> 30
>
> Terdapat juga fungsi norm (bersama banyak fungsi lain dari Aljabar Linear).
>
> \>norm ( v) ^2
>
> 30
>
> Operator dan fungsi mengikuti bahasa matriks Euler.
>
> Berikut adalah ringkasan aturannya.

- Fungsi yang diterapkan pada vektor atau matriks diterapkan pada setiap elemen.

- Operator yang beroperasi pada dua matriks berukuran sama diterapkan secara berpasangan pada elemen-elemen matriks tersebut.

- Jika kedua matriks memiliki dimensi yang berbeda, keduanya diperluas dengan cara yang sesuai, sehingga memiliki ukuran yang sama.

> Misalnya, nilai skalar dikali vektor mengalikan nilai tersebut dengan setiap elemen vektor. Atau matriks dikali vektor (dengan \*, bukan .) memperluas vektor menjadi seukuran matriks dengan menggandakannya.
>
> Berikut ini adalah kasus sederhana dengan operator ^.
>
> \> \[ 1, 2, 3\] ^2
>
> \[ 1,
>
> 4,
>
> 9\]
>
> Berikut ini adalah kasus yang lebih rumit. Vektor baris dikali vektor kolom memperluas keduanya dengan penggandaan.
>
> \>v: =\[ 1, 2, 3\] \$; v\*v'
>
> 1
>
> 2
>
> 3
>
> 23
>
> 2
>
> 4
>
> 6
>
> 3
>
> 6
>
> 9
>
> Perhatikan bahwa hasil kali skalar menggunakan perkalian matriks, bukan \*!
>
> Terdapat banyak fungsi untuk matriks. Kami memberikan daftar singkat. Anda sebaiknya melihat dokumentasi untuk informasi lebih lanjut tentang perintah-perintah ini.
>
> \>v. v'
>
> 14
>
> sum, prod menghitung jumlah dan hasil kali baris
>
> cumsum, cumprod melakukan hal yang sama secara kumulatif menghitung nilai ekstrem setiap baris
>
> extrema mengembalikan vektor dengan informasi ekstrem diag (A,i) mengembalikan diagonal ke-i
>
> setdiag (A,i,v) mengatur diagonal ke-i id(n) matriks identitas
>
> det (A) determinan
>
> charpoly (A) polinomial karakteristik eigenvalues (A) nilai eigen
>
> \>v\*v, sum ( vv) , cumsum ( v\*v)
>
> \[ 1,
>
> 14
>
> 4,
>
> 9\]
>
> \[ 1,
>
> 5,
>
> 14\]
>
> Operator : membangkitkan vektor baris berjarak sama, secara opsional dengan ukuran langkah.
>
> \>1: 4, 1: 2: 10
>
> \[ 1,
>
> 2,
>
> 3,
>
> 4\]
>
> \[ 1,
>
> 3,
>
> 5,
>
> 7,
>
> 9\]
>
> Untuk menggabungkan matriks dan vektor terdapat operator "\|" dan "\_".
>
> Elemen-elemen suatu matriks dirujuk dengan "A\[i,j\]".
>
> \>\[ 1, 2, 3\] \| \[ 4, 5\] , \[ 1, 2, 3\] \_1
>
> \[ 1, 2,
>
> 3,
>
> 4,
>
> 5\]
>
> 1
>
> 1
>
> 2
>
> 1
>
> 3
>
> 1
>
> \>A: =\[ 1, 2, 3; 4, 5, 6; 7, 8, 9\] \$; A \[ 2, 3\]
>
> 6
>
> Untuk vektor baris atau kolom, \$v\[i\]\$ adalah elemen ke-i dari vektor. Untuk matriks, ini mengembalikan seluruh baris ke-i dari matriks.
>
> \>v: =\[ 2, 4, 6, 8\] \$; v \[ 3\] , A\[ 3\]
>
> 6
>
> \[ 7,
>
> 8,
>
> 9\]
>
> Indeks juga dapat berupa vektor indeks. menyatakan semua indeks.
>
> \>v \[ 1: 2\] , A\[: , 2\]
>
> \[ 2, 4\]
>
> 2
>
> 5
>
> 8
>
> Bentuk singkat untuk adalah mengosongkan indeks sepenuhnya.
>
> \>A\[, 2: 3\]
>
> 2
>
> 3
>
> 5
>
> 6
>
> 8
>
> 9
>
> Untuk keperluan vektorisasi, elemen-elemen suatu matriks dapat diakses seolah-olah berupa vektor.
>
> \>A{4}
>
> 4
>
> Suatu matriks juga dapat diratakan (flattened), menggunakan fungsi redim(). Hal ini diimplementasikan dalam fungsi flatten().
>
> \>redim ( A, 1, prod( size( A) ) ) , flatten ( A)
>
> \[ 1, 2,
>
> 3,
>
> \[ 1,
>
> 2,
>
> 3,

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr class="header">
<th>4,</th>
<th><blockquote>
<p>5,</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>4,</td>
<td></td>
</tr>
<tr class="even">
<td>5,</td>
<td></td>
</tr>
<tr class="odd">
<td>6,</td>
<td><blockquote>
<p>7,</p>
</blockquote></td>
</tr>
<tr class="even">
<td>8,</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>9]</p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td>6,</td>
<td><blockquote>
<p>7,</p>
</blockquote></td>
</tr>
<tr class="odd">
<td>8,</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>9]</p>
</blockquote></td>
<td></td>
</tr>
</tbody>
</table>

> Untuk menggunakan matriks bagi tabel, mari kita atur ulang ke format baku, dan hitung tabel nilai sinus dan kosinus. Perhatikan bahwa sudut dinyatakan dalam radian secara baku.
>
> \>defformat; w=0°: 45°: 360°; \$w=w^{\prime}\$; deg ( w)
>
> 0
>
> 45
>
> 90
>
> 135
>
> 180
>
> 225
>
> 270
>
> 315
>
> 360
>
> Sekarang kita menambahkan kolom ke suatu matriks.

\>M = deg ( W) \| w cos( w) sin( w)

<table>
<colgroup>
<col style="width: 3%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 16%" />
<col style="width: 3%" />
<col style="width: 4%" />
<col style="width: 17%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 23%" />
<col style="width: 4%" />
<col style="width: 2%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>0</p>
</blockquote></th>
<th>| 0</th>
<th><blockquote>
<p>| 1</p>
</blockquote></th>
<th>|</th>
<th><blockquote>
<p>0</p>
</blockquote></th>
<th colspan="7"><blockquote>
<p>|</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>45</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>| 0. 785398</p>
</blockquote></td>
<td></td>
<td>|</td>
<td><blockquote>
<p>0. 707107</p>
</blockquote></td>
<td></td>
<td colspan="3"><blockquote>
<p>| 0. 707107</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>|</p>
</blockquote></td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>90</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>| 1. 5708</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td>| 1</td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td colspan="3"></td>
<td colspan="2"></td>
</tr>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>135</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>2. 35619</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>|</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>- 0. 707107</p>
</blockquote></td>
<td></td>
<td></td>
<td><blockquote>
<p>| 0. 707107</p>
</blockquote></td>
<td>|</td>
<td></td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>180</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>3. 14159</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>|</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>- 1 | 0</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>225</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>3. 92699</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>|</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>- 0. 707107</p>
</blockquote></td>
<td></td>
<td></td>
<td><blockquote>
<p>| - 0. 707107</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>270</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>4. 71239</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>|</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>0 | - 1</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>315</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>5. 49779</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>|</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>0. 707107</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>- 0. 707107</p>
</blockquote></td>
<td>|</td>
<td></td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>360</p>
</blockquote></td>
<td>|</td>
<td><blockquote>
<p>6. 28319</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>|</p>
</blockquote></td>
<td colspan="2"><blockquote>
<p>1 | 0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

> Dengan menggunakan bahasa matriks, kita dapat membangkitkan beberapa tabel dari beberapa fungsi sekaligus.
>
> Pada contoh berikut, kita menghitung \$t\[j\]^{\wedge}i\$ untuk i dari 1 sampai n. Kita mendapatkan matriks, di mana setiap baris adalah tabel dari t^i untuk satu nilai i. Yakni, matriks tersebut memiliki elemen-elemen
>
> Fungsi yang tidak bekerja untuk masukan vektor harus "divetorisasi". Hal ini dapat dicapai dengan kata kunci "map" dalam pendefinisian fungsi. Maka fungsi akan dievaluasi untuk setiap elemen parameter vektor.
>
> Integrasi numerik integrate() hanya bekerja untuk batas interval skalar. Jadi kita perlu memvektorisasikannya.
>
> \>function map \$f( x) : =\$ integrate
>
> \$( ^{\prime\prime}x^{\wedge}x^{\prime\prime}, 1, x) \$
>
> Kata kunci "map" memvektorisasi fungsi. Fungsi kini akan bekerja untuk vektor bilangan.
>
> \>f( \[ 1: 5\] )
>
> \[ 0, 2. 05045, 13. 7251, 113. 336, 1241. 03\]

## Sub-Matriks dan Elemen-Matriks

> Untuk mengakses elemen matriks, gunakan notasi tanda kurung siku.
>
> \>A=\[ 1, 2, 3; 4, 5, 6; 7, 8, 9\] \$, \$A\[ 2, 2\] \$
>
> 5
>
> 1
>
> 2
>
> 3
>
> 4
>
> 5
>
> 6
>
> 7
>
> 8
>
> 9
>
> Kita dapat mengakses satu baris penuh dari suatu matriks.
>
> \>A \[ 2\]
>
> \[ 4,
>
> 5,
>
> 6\]
>
> Dalam kasus vektor baris atau kolom, ini mengembalikan suatu elemen dari vektor tersebut.
>
> \>v=1: 3\$; \$v\[ 2\] \$
>
> 2
>
> Untuk memastikan Anda mendapatkan baris pertama bagi matriks 1xn dan mxn, tentukan semua kolom menggunakan indeks kedua yang kosong.
>
> Jika indeksnya berupa vektor indeks, Euler akan mengembalikan baris-baris matriks yang bersesuaian.
>
> \>A\[ 2, \]
>
> \[ 4,
>
> 5,
>
> 6\]
>
> Di sini kita menginginkan baris pertama dan kedua dari A.
>
> \>A\[\[ 1, 2\] \]
>
> 1
>
> 4
>
> 2
>
> 5
>
> 3
>
> 6
>
> Kita bahkan dapat menyusun ulang A menggunakan vektor indeks. Tepatnya, di sini kita tidak mengubah A, melainkan menghitung versi A yang telah disusun ulang.

\>A\[\[ 3, 2, 1\] \]

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 16%" />
<col style="width: 14%" />
<col style="width: 16%" />
<col style="width: 14%" />
<col style="width: 16%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th>7</th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>8</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th>9</th>
<th>|</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>5</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>6</p>
</blockquote></td>
<td>|</td>
</tr>
<tr class="even">
<td>|</td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>2</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>3</p>
</blockquote></td>
<td>|</td>
</tr>
</tbody>
</table>

> Trik indeks juga berlaku untuk kolom.
>
> Contoh ini memilih semua baris dari A serta kolom kedua dan ketiga.
>
> \>A\[ 1: 3, 2: 3\]
>
> 2
>
> 3
>
> 5
>
> 6
>
> 8
>
> 9
>
> Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.
>
> \>A\[: , 3\]
>
> 3
>
> 6
>
> 9
>
> Atau, biarkan indeks pertama kosong.
>
> Kita juga dapat mengambil baris terakhir dari A.
>
> \>A\[, 2: 3\]
>
> 25
>
> 8
>
> 3
>
> 6
>
> 9
>
> \>A\[- 1\]
>
> \[ 7,
>
> 8,
>
> 9\]
>
> Sekarang mari kita ubah elemen-elemen A dengan menetapkan submatriks dari A ke suatu nilai. Hal ini benar-benar mengubah matriks A yang tersimpan.

\>A\[ 1, 1\] =4\$

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 16%" />
<col style="width: 14%" />
<col style="width: 16%" />
<col style="width: 14%" />
<col style="width: 16%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>4</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>2</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>3</p>
</blockquote></th>
<th>|</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>5</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>6</p>
</blockquote></td>
<td>|</td>
</tr>
<tr class="even">
<td>|</td>
<td>7</td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>8</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td>9</td>
<td>|</td>
</tr>
</tbody>
</table>

> Kita juga dapat menetapkan suatu nilai ke satu baris dari A.
>
> \>A\[ 1\] =\[- 1, - 1, - 1\] \$
>
> \- 1
>
> \- 1
>
> \- 1
>
> \| 4 \| 5 \| 6 \|
>
> \| 7 \| 8 \| 9 \|
>
> Kita bahkan dapat menetapkan nilai ke sub-matriks jika ukurannya sesuai.
>
> \>A\[ 1: 2, 1: 2\] =\[ 5, 6; 7, 8\] \$
>
> 5
>
> 7
>
> 6
>
> 8
>
> \- 1
>
> 6
>
> 7
>
> 8
>
> 9
>
> Selain itu, beberapa penulisan singkat diperbolehkan.
>
> \>A\[ 1: 2, 1: 2\] =0\$

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 15%" />
<col style="width: 13%" />
<col style="width: 15%" />
<col style="width: 13%" />
<col style="width: 17%" />
<col style="width: 8%" />
<col style="width: 6%" />
</colgroup>
<thead>
<tr class="header">
<th>|</th>
<th><blockquote>
<p>0</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>0</p>
</blockquote></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
<th><blockquote>
<p>- 1</p>
</blockquote></th>
<th></th>
<th><blockquote>
<p>|</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>|</td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>0</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>6</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td>|</td>
<td>7</td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>8</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td><blockquote>
<p>9</p>
</blockquote></td>
<td><blockquote>
<p>|</p>
</blockquote></td>
<td></td>
</tr>
</tbody>
</table>

> Peringatan: Indeks di luar batas mengembalikan matriks kosong, atau pesan galat, bergantung pada pengaturan sistem. Bawaannya adalah pesan galat. Namun ingatlah bahwa indeks negatif dapat digunakan untuk mengakses elemen-elemen matriks dengan menghitung dari akhir.
>
> \>A\[ 4\]
>
> Row index 4 out of bounds!
>
> Error in:
>
> A \[ 4\]

# Pengurutan dan Pengacakan

> Fungsi sort() mengurutkan vektor baris.
>
> \>sort( \[ 5, 6, 4, 8, 1, 9\] )
>
> \[ 1,
>
> 4,
>
> 5,
>
> 6,
>
> 8,
>
> 9\]
>
> Sering kali perlu mengetahui indeks dari vektor terurut di dalam vektor asalnya. Ini dapat digunakan untuk menyusun ulang vektor lain dengan cara yang sama.
>
> Mari kita acak sebuah vektor.
>
> \>v=shuffle ( 1: 10)
>
> \[ 4, 5, 10,
>
> 6,
>
> 8,
>
> 9,
>
> 1,
>
> 7,
>
> 2,
>
> 3\]
>
> Indeks-indeks tersebut memuat urutan yang tepat dari v.
>
> \>{vs, ind}=sort( v) ; v\[ ind\]
>
> \[ 1, 2,
>
> 3,
>
> 4,
>
> 5,
>
> 6,
>
> 7,
>
> 8,
>
> 9, 10\]
>
> Ini juga berlaku untuk vektor string.
>
> Seperti yang Anda lihat, posisi entri ganda agak acak.
>
> \>s=\[" a", " d", " e", " a", " aa", " e"\]
>
> a d e a aa e
>
> \>\\ss, ind\\=sort( s) \$; ss
>
> a a aa d e e
>
> \>ind
>
> \[ 4,
>
> 1,
>
> 5,
>
> 2,
>
> 6,
>
> 3\]
>
> Fungsi unique mengembalikan daftar terurut berisi elemen-elemen unik dari suatu vektor.
>
> \>intrandom ( 1, 10, 10) , unique( %)
>
> \[ 4,
>
> 4,
>
> \[ 1,
>
> 2,
>
> 9, 2,
>
> 4,
>
> 5,
>
> 6,
>
> 5,
>
> 10, 6,
>
> 5,
>
> 1\]
>
> 6,
>
> 9,
>
> 10\]
>
> Ini juga berlaku untuk vektor string.
>
> \>unique ( s)
>
> a aa d e

# Aljabar Linear

> EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem jarang (sparse), atau masalah regresi.
>
> Untuk sistem linear \$Ax=b\$, Anda dapat menggunakan algoritma Gauss, matriks balikan (invers), atau kecocokan linear (linear fit). Operator Alb menggunakan suatu versi algoritma Gauss.
>
> \>A=\[ 1, 2; 3, 4\] \$; \$b=\[ 5; 6\] \$; \$A\backslash b\$
>
> \- 4
>
> 4\. 5
>
> Sebagai contoh lain, kita membangkitkan matriks \$200\times200\$ dan jumlah baris-barisnya. Kemudian kita menyelesaikan \$Ax=b\$ menggunakan matriks balikan. Kita mengukur galat sebagai penyimpangan maksimal seluruh elemen dari 1, yang tentu saja merupakan penyelesaian yang benar.
>
> \>A=normal ( 200, 200)
>
> 200\) \$; \$b=sum( A) \$; longest totalmax ( abs ( inv( A) . b- 1) )
>
> 8\. 790745908981989e- 13
>
> Jika sistem tidak memiliki penyelesaian, kecocokan linear meminimalkan norma dari galat Ax-b.
>
> \>A=\[ 1, 2, 3; 4, 5, 6; 7, 8, 9\] \$
>
> 1
>
> 2
>
> 3
>
> 4
>
> 5
>
> 6
>
> 7
>
> 8
>
> 9
>
> Determinan dari matriks ini adalah 0.
>
> \>det ( A)
>
> 0

# Matriks Simbolik

> Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan untuk masalah-masalah aljabar linear sederhana seperti itu. Kita dapat mendefinisikan matriks untuk Euler dan Maxima dengan \$8:=\$ lalu menggunakannya di dalam ekspresi simbolik. Bentuk \[...\] yang biasa untuk mendefinisikan matriks dapat digunakan di Euler untuk mendefinisikan matriks simbolik.
>
> \>A &= \[ a, 1, 1, 1, a, 1, 1, 1, a) ; \\A
>
> \>\$&det( A) , \$&factor( %)
>
> \>\$&invert( A) with \$a=0\$
>
> \>A \$\delta=\[ 1, a; b, 2\] \$; \\A
>
> Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan di dalam ekspresi simbolik lainnya.
>
> \>\$&det ( A- x\*ident( 2) ) , \$&solve( %, x)
>
> Nilai eigen juga dapat dihitung secara otomatis. Hasilnya adalah vektor berisi dua vektor nilai eigen dan multiplisitasnya.
>
> \>\$&eigenvalues ( \[ a, 1; 1, a\] )
>
> Untuk mengekstrak vektor eigen tertentu diperlukan pengindeksan yang cermat.
>
> \>\$&eigenvectors( \[ a, 1; 1, a\] ) , &% \[ 2\] \[ 1\] \[ 1\]
>
> \[ 1,
>
> 1\]
>
> Matriks simbolik dapat dievaluasi di Euler secara numerik persis seperti ekspresi simbolik lainnya.
>
> \>A \$( a=4, b=5) \$ 1
>
> 5
>
> 4
>
> 2
>
> Di dalam ekspresi simbolik, gunakan with.
>
> \>\$&A with \$\[ a=4, b=5\] \$
>
> Akses ke baris matriks simbolik bekerja persis seperti pada matriks numerik.
>
> \>\\&A \[ 1\]
>
> Ekspresi simbolik dapat memuat suatu penugasan. Dan hal itu mengubah matriks A.
>
> \>&A\[ 1, 1\] : =t+1; \\&A
>
> Terdapat fungsi simbolik di Maxima untuk membuat vektor dan matriks. Untuk ini, lihat dokumentasi Maxima atau tutorial tentang Maxima di EMT.
>
> \>v &= makelist( 1/( i+j ) , i, 1, 3) ; \\v
>
> \>B \$\delta: =\[ 1, 2; 3, 4\] \$; \\B, \\&invert ( B)
>
> Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut tentang Maxima, lihat pengantar ke Maxima.
>
> \>\$&invert ( B) ( )
>
> \- 2
>
> 1\. 5
>
> 1
>
> \- 0. 5
>
> Euler juga memiliki fungsi xinv() yang andal, yang melakukan upaya lebih besar dan memperoleh hasil yang lebih eksak.
>
> Perhatikan bahwa dengan \$8:=\$ matriks B telah didefinisikan sebagai simbolik di dalam ekspresi simbolik dan sebagai numerik di dalam ekspresi numerik. Jadi kita dapat menggunakannya di sini.
>
> \>longest B. xinv ( B) 1
>
> 0
>
> Misalnya nilai eigen dari A dapat dihitung secara numerik.
>
> \>A=\[ 1, 2, 3; 4, 5, 6; 7, 8, 9\] \$; real ( eigenvalues ( A) )
>
> \[ 16. 1168, - 1. 11684, 0\]
>
> Atau secara simbolik. Lihat tutorial tentang Maxima untuk rincian mengenai hal ini.
>
> \>\$&eigenvalues ( @A)
>
> 0
>
> 1

# Nilai Numerik dalam Ekspresi Simbolik

> Ekspresi simbolik hanyalah string yang memuat suatu ekspresi. Jika kita ingin mendefinisikan nilai baik untuk ekspresi simbolik maupun untuk ekspresi numerik, kita harus menggunakan "&:=".
>
> \>A \$\delta: =\[ 1, pi; 4, 5\] \$
>
> 1
>
> 4
>
> 3\. 14159
>
> 5
>
> Masih terdapat perbedaan antara bentuk numerik dan bentuk simbolik. Ketika mentransfer matriks ke bentuk simbolik, hampiran pecahan untuk bilangan riil akan digunakan.
>
> \>\\&A
>
> Untuk menghindari hal ini, terdapat fungsi "mxmset(variable)".
>
> \>mxmset( A) ; \\&A
>
> Maxima juga dapat menghitung dengan bilangan titik-mengambang, dan bahkan dengan bilangan titik-mengambang besar (big floating numbers) berketelitian 32 digit. Namun evaluasinya jauh lebih lambat.
>
> \>\$&bfloat( sqrt( 2) ) , \$&float( sqrt( 2) )
>
> Presisi dari bilangan titik-mengambang besar dapat diubah.
>
> Variabel numerik dapat digunakan di dalam ekspresi simbolik mana pun menggunakan "@var".
>
> \>&fpprec: \$=100\$; &bfloat ( pi)
>
> 3\. 14159265358979323846264338327950288419716939937510582097494\\
>
> 4592307816406286208998628034825342117068b0
>
> Perhatikan bahwa ini hanya diperlukan jika variabel telah didefinisikan dengan ":=" atau "=" sebagai variabel numerik.
>
> \>B: =\[ 1, pi; 3, 4\] \$; \\&det ( @B)

# Demo - Tingkat Bunga

> Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk perhitungan tingkat bunga. Kita melakukannya secara numerik dan simbolik untuk menunjukkan kepada Anda bagaimana Euler dapat digunakan untuk menyelesaikan masalah kehidupan nyata.
>
> Misalkan Anda memiliki modal awal sebesar 5000 (misalnya dalam dolar).
>
> \>K=5000\$
>
> 5000
>
> Sekarang kita misalkan tingkat bunga sebesar 3% per tahun. Mari kita tambahkan satu bunga sederhana dan hitung hasilnya.
>
> \>K^{\*}1. 03\$
>
> 5150
>
> Euler juga akan memahami sintaks berikut.
>
> \>K+K^{\*}3\frac{\theta}{0}\$
>
> 5150
>
> Namun lebih mudah menggunakan faktor
>
> \>q=1+3\frac{9}{6}\$,
>
> \$K^{\*}q\$
>
> 1\. 03
>
> 5150
>
> Selama 10 tahun, kita cukup mengalikan faktor-faktor tersebut dan mendapatkan nilai akhir dengan bunga majemuk.
>
> \>K^{\*}q\wedge10\$
>
> 6719\. 58189672
>
> Untuk keperluan kita, kita dapat mengatur format menjadi 2 digit setelah titik desimal.
>
> Mari kita cetak hasil pembulatan 2 digit tersebut dalam kalimat lengkap.
>
> \>format( 12, 2) ; K\*q^10
>
> 6719\. 58
>
> \>" Starting from + K + "\\ you get + round ( K\*q^10, 2) + "\\. " Starting from 5000\\ you get 6719. 58\\.
>
> Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 sampai tahun ke-9? Untuk ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis perulangan, cukup masukkan
>
> \>K\*q^( 0: 10)
>
> Real 1 x 11 matrix
>
> 5000\. 00
>
> 5150\. 00
>
> 5304\. 50
>
> 5463\. 64
>
> Bagaimana keajaiban ini bekerja? Pertama ekspresi 0:10 mengembalikan vektor bilangan bulat.
>
> \>short 0: 10
>
> \[ 0,
>
> 1,
>
> 2,
>
> 3,
>
> 4,
>
> 5,
>
> 6,
>
> 7,
>
> 8,
>
> 9, 10\]
>
> Kemudian semua operator dan fungsi di Euler dapat diterapkan pada vektor elemen demi elemen.
>
> Jadi
>
> \>short q^( 0: 10)
>
> \[ 1, 1. 03,
>
> 1\. 2668,
>
> 1\. 0609, 1. 0927, 1. 1255, 1. 1593, 1. 1941, 1. 2299,
>
> 1\. 3048, 1. 3439\]
>
> adalah vektor faktor dari \$q^{\wedge}0\$ sampai \$q^{\wedge}10\$. Ini dikalikan dengan K, dan kita memperoleh vektor nilai.
>
> \>VK=K\*q^ ( 0: 10) ;
>
> Tentu saja, cara realistis untuk menghitung tingkat bunga ini adalah dengan membulatkan ke sen terdekat setelah setiap tahun. Mari kita tambahkan fungsi untuk hal ini.
>
> Mari kita bandingkan kedua hasil tersebut, dengan dan tanpa pembulatan.
>
> \>function oneyear ( ) : = round( K\*q, 2)
>
> \>longest oneyear ( 1234. 57) , longest 1234. 57\*q
>
> 1271\. 61
>
> 1271\. 6071
>
> Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus melakukan perulangan sepanjang tahun-tahun tersebut. Euler menyediakan banyak solusi untuk ini.
>
> Cara paling mudah adalah fungsi iterate, yang mengiterasi suatu fungsi yang diberikan sebanyak beberapa kali.
>
> \>VKr=iterate ( " oneyear", 5000, 10)
>
> Real 1 x 11 matrix
>
> 5000\. 00
>
> 5150\. 00
>
> 5304\. 50
>
> 5463\. 64
>
> Kita dapat mencetaknya dengan cara yang mudah dibaca, menggunakan format kita dengan tempat desimal tetap.
>
> \>VKr'
>
> 5000\. 00
>
> 5150\. 00
>
> 5304\. 50
>
> 5463\. 64
>
> 5627\. 55
>
> 5796\. 38
>
> 5970\. 27
>
> 6149\. 38
>
> 6333\. 86
>
> 6523\. 88
>
> 6719\. 60
>
> Untuk mengambil elemen tertentu dari vektor, kita menggunakan indeks di dalam tanda kurung siku.
>
> \>VKr\[ 2\] , VKr \[ 1: 3\]
>
> 5150\. 00
>
> 5000\. 00
>
> 5150\. 00
>
> 5304\. 50
>
> Menariknya, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3 menghasilkan vektor \[1,2,3\].
>
> Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuh.
>
> Perbedaannya sangat kecil.
>
> \>VKr\[- 1\] , VK \[- 1\]
>
> 6719\. 60
>
> 6719\. 58

## Menyelesaikan Persamaan

> Sekarang kita mengambil fungsi yang lebih lanjut, yang menambahkan sejumlah uang tertentu setiap tahun.
>
> \>function onepay ( K) \$: =K^{\*}q+R\$
>
> Kita tidak perlu menentukan q atau R pada pendefinisian fungsi. Hanya jika kita menjalankan perintah tersebut, kita harus mendefinisikan nilai-nilai ini. Kita memilih \$R=200\$.
>
> \>R=200\$; iterate ( " onepay", 5000, 10)
>
> Real \$1\times11\$ matrix 5000. 00
>
> 5350\. 00
>
> 5710\. 50
>
> 6081\. 82
>
> Bagaimana jika kita menarik jumlah yang sama setiap tahun?
>
> \>R=- 200\$; iterate ( " onepay", 5000, 10)
>
> Real \$1\times11\$ matrix 5000. 00
>
> 4950\. 00
>
> 4898\. 50
>
> 4845\. 45
>
> Kita melihat bahwa uangnya berkurang. Jelaslah, jika kita hanya mendapat bunga 150 pada tahun pertama, tetapi menarik 200, kita kehilangan uang setiap tahun.
>
> Bagaimana kita dapat menentukan berapa tahun uang tersebut akan bertahan? Kita harus menulis perulangan untuk ini. Cara paling mudah adalah mengiterasi cukup lama.
>
> \>VKR=iterate ( " onepay", 5000, 50)
>
> Real 1 x 51 matrix
>
> 5000\. 00
>
> 4950\. 00
>
> 4898\. 50
>
> 4845\. 45
>
> Dengan menggunakan bahasa matriks, kita dapat menentukan nilai negatif pertama dengan cara berikut.
>
> Alasannya adalah bahwa nonzeros(VKR\<0) mengembalikan vektor indeks i, di mana \$VKR\[i\]\<0,\$ dan min menghitung indeks minimalnya.
>
> \>min ( nonzeros ( VKR\<0) )
>
> 48\. 00
>
> Karena vektor selalu dimulai dari indeks 1, jawabannya adalah 47 tahun.
>
> Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat menerima syarat akhir sebagai argumen.
>
> Kemudian ia akan mengembalikan nilai dan jumlah iterasinya.
>
> \>\\x, n\\=i\$ iterate ( " onepay", 5000, \$till=^{\prime\prime}x\<0^{\prime\prime}) \$;
>
> x, n,
>
> \- 19. 83
>
> 47\. 00
>
> Mari kita coba menjawab pertanyaan yang lebih ambigu. Misalkan kita tahu bahwa nilainya adalah 0 setelah 50 tahun. Berapakah tingkat bunganya?
>
> Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di bawah ini, kita akan menurunkan rumus-rumus yang diperlukan. Kemudian Anda akan melihat bahwa tidak ada rumus yang mudah untuk tingkat bunga tersebut. Namun untuk saat ini, kita mengupayakan penyelesaian numerik.
>
> Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali. Kita menambahkan semua parameter ke fungsi ini.
>
> \>function \$f( K, R, p, n) : =\$ iterate( " x\*( 1+P/100) +R", K, n; P, R) \[- 1\]
>
> Iterasinya persis seperti di atas
>
> Tetapi kita tidak lagi menggunakan nilai global R pada ekspresi kita. Fungsi seperti iterate() memiliki trik khusus di Euler. Anda dapat meneruskan nilai variabel di dalam ekspresi sebagai parameter titik koma. Dalam hal ini P dan R.
>
> Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita mengambil indeks \[-1\].
>
> Mari kita coba uji.
>
> \>f( 5000, - 200, 3, 47)
>
> \- 19. 83
>
> Sekarang kita dapat menyelesaikan permasalahan kita.
>
> \>solve( " f( 5000, - 200, x, 50) ", 3)
>
> 3\. 15
>
> Rutinitas solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya adalah 3.15% per tahun.
>
> Kita mengambil nilai awal 3% untuk algoritma tersebut. Fungsi solve() selalu memerlukan nilai awal.
>
> Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan berikut: Berapa banyak yang dapat kita tarik per tahun agar modal awal habis setelah 20 tahun dengan asumsi tingkat bunga 3% per tahun.
>
> \>solve( " f ( 5000, x, 3, 20) ", - 200)
>
> \- 336. 08
>
> Perhatikan bahwa Anda tidak dapat menyelesaikan untuk jumlah tahun, karena fungsi kita mengasumsikan n sebagai nilai bilangan bulat.

## Penyelesaian Simbolik untuk Masalah Tingkat Bunga

> Kita dapat menggunakan bagian simbolik dari Euler untuk mempelajari permasalahan tersebut.
>
> Pertama kita mendefinisikan fungsi onepay() kita secara simbolik.
>
> \>function op ( K) & K\*q+R; \\&op ( K)
>
> Kita sekarang dapat mengiterasi ini.
>
> \>\$&op ( op ( op( op( K) ) ) ) , \$&expand ( %)
>
> Kita melihat suatu pola. Setelah n periode kita memiliki
>
> Rumus tersebut adalah rumus untuk deret geometri, yang dikenal oleh Maxima.
>
> \>&sum ( q^k, k, 0, - 1) ; \\& % = ev ( %, simpsum)
>
> Ini agak rumit. Jumlah tersebut dievaluasi dengan tanda "simpsum" untuk mereduksinya menjadi hasil bagi.
>
> Mari kita buat fungsi untuk ini.
>
> \>function fs ( K, R, P, n) &= ( 1+P/100) ^n\*K + ( ( 1+P/100) ^n- 1) /( P/100)
>
> ) ^n- 1) /( P/100) \*R; \\&fs ( K, R, P, n)
>
> Fungsi tersebut melakukan hal yang sama seperti fungsi f kita sebelumnya. Namun fungsi ini lebih efektif.
>
> \>longest f ( 5000, - 200, 3, 47) , longest fs ( 5000, - 200, 3, 47)
>
> \- 19. 82504734650985
>
> \- 19. 82504734652684
>
> Kita sekarang dapat menggunakannya untuk menanyakan waktu n. Kapan modal kita habis?
>
> Tebakan awal kita adalah 30 tahun.
>
> Jawaban ini menyatakan bahwa nilainya akan menjadi negatif setelah 21 tahun.
>
> \>solve ( " fs ( 5000, - 330, 3, x) ", 30)
>
> 20\. 51
>
> Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung rumus-rumus pembayaran.
>
> Misalkan kita memperoleh pinjaman sebesar K, dan membayar n angsuran sebesar R (dimulai setelah tahun pertama) sehingga menyisakan sisa utang sebesar Kn (pada saat pembayaran terakhir). Rumus untuk ini jelas adalah
>
> \>equ &= fs ( K, R, P, n) =Kn; \\&equ
>
> Biasanya rumus ini dinyatakan dalam bentuk
>
> \>equ &= ( equ with P=100\*i) ; \\&equ
>
> Kita dapat menyelesaikan untuk angsuran R secara simbolik.
>
> \>\$&solve ( equ, R)
>
> Seperti yang dapat Anda lihat dari rumus tersebut, fungsi ini mengembalikan galat titik-mengambang untuk \$i=0\$. Meskipun demikian, Euler tetap memplotnya.
>
> Tentu saja, kita memiliki limit berikut.
>
> \>\$&limit ( R( 5000, 0, x, 10) , x, 0)
>
> Jelaslah, tanpa bunga kita harus membayar kembali 10 angsuran sebesar 500.
>
> Persamaan tersebut juga dapat diselesaikan untuk n. Tampilannya menjadi lebih rapi jika kita menerapkan penyederhanaan padanya.
>
> \>fn \$\delta=\$ solve ( equ, n) ratsimp; \\&fn
>
> 03/12/2026, 09:20
