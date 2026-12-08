# Kalkulus dengan EMT
### Tugas Aplikom 6
**Nanda — 25030630013**

Materi Kalkulus mencakup di antaranya:

- Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)
- Limit Fungsi,
- Turunan Fungsi,
- Integral Tak Tentu,
- Integral Tentu dan Aplikasinya,
- Barisan dan Deret (kekonvergenan barisan dan deret).

EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik (eksak).

---

## 1. Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:

- Menggunakan format `nama_fungsi := rumus fungsi` (untuk fungsi numerik),
- Menggunakan format `nama_fungsi &= rumus fungsi` (untuk fungsi simbolik, namun dapat dihitung secara numerik),
- Menggunakan format `nama_fungsi &&= rumus fungsi` (untuk fungsi simbolik murni, tidak dapat dihitung langsung),
- Fungsi sebagai program EMT.

Setiap format harus diawali dengan perintah `function` (bukan sebagai ekspresi). Berikut adalah beberapa contoh cara mendefinisikan fungsi:

$$ f(x) = 2x^2 + e^{\sin(x)} $$

```emt
>function f(x) := 2*x^2+exp(sin(x)) // fungsi numerik
>f(0), f(1), f(pi)
% 1
% 4.31977682472
% 20.7392088022
>f(a) // tidak dapat dihitung nilainya
% 1.12498683033
```

Silakan Anda plot kurva fungsi di atas! Berikutnya kita definisikan fungsi:

$$ g(x) = \frac{\sqrt{x^2-3x}}{x+1} $$

```emt
>function g(x) := sqrt(x^2-3*x)/(x+1)
>g(3)
% 0
>g(0)
% 0
>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik
% Floating point error! Error in sqrt
```

Silakan Anda plot kurva fungsi di atas!

```emt
>f(g(5)) // komposisi fungsi
% 2.20920171961
>g(f(5))
% 0.950898070639
>function h(x) := f(g(x)) // definisi komposisi fungsi
>h(5) // sama dengan f(g(5))
% 2.20920171961
```

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:

$$ h(x) = f(g(x)) \quad \text{dan} \quad u(x) = g(f(x)) $$

bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.

```emt
>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)
% [1, 4.31978, 10.4826, 19.1516, 32.4692, 50.3833, 72.7562,
%  99.929, 130.69, 163.51, 200.58]
>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi
>gmap(200:210)
% [0.987534, 0.987596, 0.987657, 0.987718, 0.987778, 0.987837,
%  0.987896, 0.987954, 0.988012, 0.988069, 0.988126]
```

Misalkan kita akan mendefinisikan fungsi:

$$ f(x) = \begin{cases} x^3 & x > 0 \\ x^2 & x \le 0 \end{cases} $$

Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan format `:=`, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya hanya dapat menerima input satu nilai.

```emt
>function map f(x) ... if x>0 then return x^3 else return x^2 endif;
endfunction
>f(1)
% 1
>f(-2)
% 4
>f(-5:5)
% [25, 16, 9, 4, 1, 0, 1, 8, 27, 64, 125]
>aspect(1.5); plot2d("f(x)",-5,5):
```

```emt
>function f(x) &= 2*E^x // fungsi simbolik
>$f(a) // nilai fungsi secara simbolik
>f(E) // nilai fungsi berupa bilangan desimal
% 30.308524483
>$f(E), $float(%)
>function g(x) &= 3*x+1
>function h(x) &= f(g(x)) // komposisi fungsi
>plot2d("h(x)",-1,1):
```

### Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.

Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.

---

## 2. Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit". Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind" (tak tentu namun terbatas), "infinity" (kompleks tak hingga).

Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap, tidak hanya menampilkan hasilnya saja.

```emt
>$showev('limit(sqrt(x^2-3*x)/(x+1),x,inf))
>$limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)
% maxima: 'limit(...)=limit(...)
```

Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.

```emt
>aspect(1.5); plot2d("(x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18)",0,4); plot2d(3,-4/5,>points,style="ow",>add):
>$limit(2*x*sin(x)/(1-cos(x)),x,0)
```

Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.

```emt
>plot2d("2*x*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,>points,style="ow",>add):
>$limit(cot(7*h)/cot(5*h),h,0)
```

Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.

```emt
>plot2d("cot(7*x)/cot(5*x)",-0.001,0.001); plot2d(0,5/7,>points,style="ow",>add):
>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))
% Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.
>$showev('limit(1/(2*x-1),x,0))
>$showev('limit((x^2-3*x-10)/(x-5),x,5))
>$showev('limit(sqrt(x^2+x)-x,x,inf))
>$showev('limit(abs(x-1)/(x-1),x,1,minus))
% Hitung limit di atas untuk x menuju 1 dari kanan.
% Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.
```

```emt
>$showev('limit(sin(x)/x,x,0))
>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,>points,style="ow",>add):
>$showev('limit(sin(x^3)/x,x,0))
>$showev('limit(log(x), x, minf))
>$showev('limit((-2)^x,x, inf))
>$showev('limit(t-sqrt(2-t),t,2,minus))
>$showev('limit(t-sqrt(2-t),t,2,plus))
>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya
>plot2d("x-sqrt(2-x)",0,2):
>$showev('limit((x^2-9)/(2*x^2-5*x-3),x,3))
>$showev('limit((1-cos(x))/x,x,0))
>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))
>$showev('limit((1+1/x)^x,x,inf))
>plot2d("(1+1/x)^x",0,1000):
>$showev('limit((1+k/x)^x,x,inf))
>$showev('limit((1+x)^(1/x),x,0))
>$showev('limit((x/(x+k))^x,x,inf))
>$showev('limit((E^x-E^2)/(x-2),x,2))
>$showev('limit(sin(1/x),x,0))
>$showev('limit(sin(1/x),x,inf))
>plot2d("sin(1/x)",-0.001,0.001):
```

### Latihan Limit

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung nilai limit fungsi tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.

**FUNGSI POLINOMIAL:** $f(x)=x^2-4x+3$. Nilai fungsi $f(0), f(1), f(2), f(3)$. Limit mendekati titik tertentu $\lim_{x\to 2} f(x)$, $\lim_{x\to 3} f(x)$. Limit menuju tak hingga $\lim_{x\to \infty} f(x)$.

**FUNGSI RASIONAL:** $g(x)=\dfrac{x^2-1}{x-1}$. Nilai fungsi $g(0), g(2), g(3)$. Limit $\lim_{x\to 1} g(x)$, $\lim_{x\to 2} g(x)$, $\lim_{x\to \infty} g(x)$.

```emt
>plot2d("(x^2-1)/(x-1)",-5,5):
```

**FUNGSI AKAR:** $h(x)=\sqrt{x+4}$. Nilai fungsi $h(0), h(1), h(5), h(10)$. Limit $\lim_{x\to 0} h(x)$, $\lim_{x\to 5} h(x)$, $\lim_{x\to \infty} h(x)$.

```emt
>plot2d("sqrt(x+4)",-4,10):
```

**FUNGSI EKSPONENSIAL:** $p(x)=e^{-x}$. Nilai fungsi $p(0), p(1), p(2), p(5)$. Limit $\lim_{x\to 0} p(x)$, $\lim_{x\to 2} p(x)$, $\lim_{x\to \infty} p(x)$.

```emt
>plot2d("exp(-x)",-5,10):
```

**FUNGSI TRIGONOMETRI:** $q(x)=\dfrac{\sin(x)}{x}$. Nilai fungsi $q(0.1), q(0.01), q(1), q(2)$. Limit $\lim_{x\to 0} q(x)$, $\lim_{x\to 1} q(x)$, $\lim_{x\to \infty} q(x)$.

```emt
>plot2d("sin(x)/x",-20,20):
```

---

## 3. Turunan Fungsi

Definisi turunan:

$$ f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h} $$

Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan (limit).

```emt
>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2
>p &= expand((x+h)^2-x^2)|simplify; $p // pembilang dijabarkan dan disederhanakan
>q &= ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan
>$limit(q,h,0) // nilai limit sebagai turunan
>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n
% Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar,
% sehingga benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.
% Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema binomial.
>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)
% Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah dua sudut.
>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)
% Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada bagian sebelumnya di atas.
>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x
>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x
```

Maxima bermasalah dengan limit:

$$ \lim_{h \to 0} \frac{e^{x+h}-e^x}{h} $$

Oleh karena itu diperlukan trik khusus agar hasilnya benar.

```emt
>$showev('limit((E^h-1)/h,h,0))
>$showev('factor(E^(x+h)-E^x))
>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x
```

```emt
>function f(x) &= x^x
>$showev('limit(f(x),x,0))
% Silakan Anda gambar kurva y = x^x.
>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
% Di sini Maxima juga bermasalah terkait limit.
% Dalam hal ini diperlukan asumsi nilai x.
>&assume(x>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
% Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar.
>&forget(x>0) // jangan lupa, lupakan asumsi untuk kembali ke semula
>&forget(x<0)
>&facts()
>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)
>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)
```

```emt
>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)
>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)
% Hasilnya adalah cosh(x), karena (e^x+e^{-x})/2 = cosh(x).
>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):
```

```emt
>function f(x) &= sin(3*x^5+7)^2
>diff(f,3), diffc(f,3)
% 1198.32948904
% 1198.72863721
% Apakah perbedaan diff dan diffc?
>$showev('diff(f(x),x))
>$% with x=3
>$float(%)
>plot2d(f,0,3.1):
```

```emt
>function f(x) &= 5*cos(2*x)-2*x*sin(2*x) // mendefinisikan fungsi f
>function df(x) &= diff(f(x),x) // df(x) = f'(x)
% -12*sin(2*x) - 4*x*cos(2*x)
>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)
>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1,2]
% 1.35822987384
>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut
% 0
% -5.67530133759
>plot2d(["f(x)","df(x)"],0,2*pi,color=[blue,red]): // grafik fungsi dan turunannya
```

Perhatikan titik-titik "puncak" grafik $y=f(x)$ dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.

### Latihan Turunan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, tentukan turunannya dengan menggunakan definisi turunan (limit), menggunakan perintah diff, dan secara manual (langkah demi langkah yang dihitung dengan Maxima) seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi turunannya pada sumbu koordinat yang sama.

**FUNGSI 1: POLINOMIAL** $f(x)=x^3-4x^2+5x-2$

- Turunan menggunakan definisi limit $h=0.001$: $(f(2+h)-f(2))/h$
- Limit definisi turunan: $\lim_{h\to 0} (f(x+h)-f(x))/h$
- Turunan menggunakan diff: $\text{diff}(f(x),x)$
- Turunan manual menggunakan Maxima: $\& \text{diff}(x^3-4x^2+5x-2,x)$
- Grafik fungsi asli: $\text{plot2d}("x^3-4x^2+5x-2",-3,5)$
- Grafik fungsi turunan: $\text{plot2d}("3x^2-8x+5",-3,5)$

```emt
>function f(x) := x^3-4*x^2+5*x-2;
>h=0.001
% 0.001
>(f(2+h)-f(2))/h
% 1.002001
>&limit((f(x+h)-f(x))/h,h,0)
>&diff(x^3-4*x^2+5*x-2,x)
% 3*x^2 - 8*x + 5
>plot2d("x^3-4*x^2+5*x-2",-3,5):
>plot2d("3*x^2-8*x+5",-3,5):
```

**FUNGSI 2: RASIONAL** $g(x)=\dfrac{x+1}{x-2}$

- Turunan menggunakan definisi limit $h=0.001$: $(g(3+h)-g(3))/h$, $\lim_{h\to 0} (g(x+h)-g(x))/h$
- Turunan menggunakan diff: $\text{diff}(g(x),x)$
- Turunan manual menggunakan Maxima: $\& \text{diff}((x+1)/(x-2),x)$
- Grafik fungsi asli: $\text{plot2d}("(x+1)/(x-2)",-5,5)$
- Grafik fungsi turunan: $\text{plot2d}("-3/(x-2)^2",-5,5)$

---

## 4. Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu menggunakan metode numerik).

Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan Teorema Dasar Kalkulus:

$$ \int_a^b f(x)\,dx = F(b)-F(a), \quad \text{dengan } F'(x)=f(x). $$

Fungsi untuk menentukan integral adalah `integrate`. Fungsi ini dapat digunakan untuk menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki antiderivatif). Untuk perhitungan integral tentu fungsi `integrate` menggunakan metode numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).

```emt
>$showev('integrate(x^n,x))
% Answering "Is n equal to -1?" with "no"
>$showev('integrate(1/(1+x),x))
>$showev('integrate(1/(1+x^2),x))
>$showev('integrate(1/sqrt(1-x^2),x))
>$showev('integrate(sin(x),x,0,pi))
>plot2d("sin(x)",0,2*pi):
>$showev('integrate(sin(x),x,a,b))
>$showev('integrate(x^n,x,a,b))
% Answering "Is n positive, negative or zero?" with "positive"
>$showev('integrate(x^2*sqrt(2*x+1),x))
>$showev('integrate(x^2*sqrt(2*x+1),x,0,2))
>$ratsimp(%)
>$showev('integrate((sin(sqrt(x)+a)*E^sqrt(x))/sqrt(x),x,0,pi^2))
>$factor(%)
```

```emt
>function map f(x) &= E^(-x^2)
>$showev('integrate(f(x),x))
% Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.
% erf(x) = (2/sqrt(pi)) * integral_0^x e^{-t^2} dt.
```

Kita tidak dapat menggunakan Teorema Dasar Kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga. Dalam hal ini dapat digunakan metode numerik (rumus kuadratur). Misalkan kita akan menghitung:

$$ \int_0^{\pi} f(x)\,dx $$

```emt
>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),>bar); plot2d("f(x)",0,pi,>add):
```

Integral tentu dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva $y=f(x)$ tersebut. Langkah-langkahnya adalah sebagai berikut.

```emt
>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x
>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)
% Hasilnya adalah:
% maxima: 'integrate(f(x),x,0,pi) = 0.1*sum(fx[i],i,1,length(fx))
% Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1)
% dan jumlah nilai-nilai f(x) untuk x = 0.1, 0.2, 0.3, ..., 3.2.
>0.1*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT
% 0.836219610253
```

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)

Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat dihitung secara eksak.

```emt
>$showev('integrate(f(x),x,0,inf))
% Tunjukkan kebenaran hasil di atas!
```

Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya dapat dihitung dengan metode numerik.

```emt
>function f(x) &= x^x
>$showev('integrate(f(x),x,0,1))
>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),>bar); plot2d("f(x)",0,1,>add):
% Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah integrate.
% Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau pendekatan nilai integral tentu tersebut.
>t &= makelist(a,a,0,1-0.01,0.01);
>fx &= makelist(f(t[i]+0.01),i,1,length(t));
% maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))
% Apakah hasil tersebut cukup baik? Perhatikan gambarnya.
```

```emt
>function f(x) &= sin(3*x^5+7)^2
>integrate(f,0,1)
% 0.542581176074
>&showev('integrate(f(x),x,0,1))
% Hasil eksak memuat fungsi gamma_incomplete.
>&float(%)
>$showev('integrate(x*exp(-x),x,0,1)) // Integral tentu (eksak)
```

### Latihan Integral

- Hitunglah integral tentu dengan batas-batas yang menarik (Anda tentukan sendiri), seperti contoh-contoh tersebut.
- Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat diintegralkan (cari sedikitnya 3 fungsi).
- Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat yang sama.

---

## 5. Aplikasi Integral Tentu

### Luas Daerah antara Dua Kurva

```emt
>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",>add); ...
b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...
plot2d(x|xi,x^3-x|-xi^2,>filled,style="|",fillcolor=1,>add): // Plot daerah antara 2 kurva
>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva
% 0
% 0.61803398875
>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir
% 0.0758191713542
```

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.

```emt
>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak
>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak
>$float(%)
```

**Latihan:** Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh dua kurva yang berpotongan di dua titik. (Cari dan gambar kedua kurva dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

### Volume Benda Putar

Gunakan integral tentu untuk menghitung volume benda putar kurva $y=f(x)$ yang diputar mengelilingi sumbu $x$ dari $x=a$ sampai $x=b$, yakni:

$$ V = \pi \int_a^b (f(x))^2\,dx. $$

(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan. Anda dapat mencari contoh-contoh bagaimana cara menggambar benda hasil perputaran suatu kurva.)

### Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.

$$ \gamma(t) = (r(t)\cos(t), r(t)\sin(t)) $$

dengan

$$ r(t) = 1 + \frac{\sin(3t)}{2}, \quad 0 \le t \le 2\pi. $$

```emt
>t=linspace(0,2*pi,1000); r=1+sin(3*t)/2; x=r*cos(t); y=r*sin(t); ...
plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu
>function r(t) &= 1+sin(3*t)/2; $'r(t)=r(t)
>function fx(t) &= r(t)*cos(t); $'fx(t)=fx(t)
>function fy(t) &= r(t)*sin(t); $'fy(t)=fy(t)
>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)
>$integrate(ds(x),x,0,2*pi) // panjang (keliling) kurva
% Maxima gagal melakukan perhitungan eksak integral tersebut.
% Berikut kita hitung integralnya secara numerik dengan perintah EMT.
>integrate("ds(x)",0,2*pi)
```

Gunakan integral tentu untuk menghitung panjang kurva $y=f(x)$ dari $x=a$ sampai $x=b$ dengan menggunakan rumus:

$$ S = \int_a^b \sqrt{1+(f'(x))^2}\,dx. $$

(Pilih fungsi dan gambar kurvanya.)

Apabila fungsi dinyatakan dalam koordinat kutub $x=f(r,t)$, $y=g(r,t)$, $r=h(t)$, $x=a$ bersesuaian dengan $t=t_0$ dan $x=b$ bersesuaian dengan $t=t_1$, maka rumus di atas akan menjadi:

$$ S = \int_{t_0}^{t_1} \sqrt{x'(t)^2+y'(t)^2}\,dt. $$

**Spiral Logaritmik:** $x=e^{at}\cos t$, $y=e^{at}\sin t$.

```emt
>a=0.1; plot2d("exp(a*x)*cos(x)","exp(a*x)*sin(x)",r=2,xmin=0,xmax=2*pi):
>&kill(a) // hapus ekspresi a
>function fx(t) &= exp(a*t)*cos(t); $'fx(t)=fx(t)
>function fy(t) &= exp(a*t)*sin(t); $'fy(t)=fy(t)
>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)
>S &= integrate(df(t),t,0,2*pi); $S // panjang kurva (spiral)
>S(a=0.1) // Panjang kurva untuk a=0.1
```

**Soal:** Tunjukkan bahwa keliling lingkaran dengan jari-jari $r$ adalah $K=2\pi r$. Berikut adalah contoh menghitung panjang parabola.

```emt
>plot2d("x^2",xmin=-1,xmax=1):
>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))
>$float(%)
>x=-1:0.2:1; y=x^2; plot2d(x,y); ... plot2d(x,y,points=1,style="o#",add=1):
% Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis
% yang menghubungkan titik-titik pada parabola tersebut.
>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))
% 2.95191957027
% Hasilnya mendekati panjang yang dihitung secara eksak.
% Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat diperkecil,
% misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya.
```

**Koordinat Kartesius:** Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan persamaan implisit:

$$ x^3+y^3-3xy=0. $$

```emt
>z &= x^3+y^3-3*x*y; $z
>plot2d(z,r=2,level=0,n=100):
% Kita tertarik pada kurva di kuadran pertama.
>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):
>$z with y=l*x, sol &= solve(%,x); $sol
% Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.
>function f(l) &= rhs(sol[1]); $'f(l)=f(l)
% Fungsi tersebut juga dapat digunakan untuk menggambar kurvanya.
% Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x,
% yakni x=f(l) dan y=l*f(l).
>plot2d(&f(x),&x*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):
```

Elemen panjang kurva adalah:

$$ ds = \sqrt{f'(l)^2 + (lf'(l)+f(l))^2}. $$

```emt
>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l*f(l),l)^2)); $'ds(l)=ds(l)
>$integrate(ds(l),l,0,1)
% Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima.
% Kita hitung integral tersebut secara numerik dengan Euler.
% Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1,
% kemudian hasilnya dikalikan 2.
>2*integrate("ds(x)",0,1)
% 4.91748872168
>2*romberg(&ds(x),0,1) // perintah Euler lain untuk menghitung nilai hampiran integral yang sama
% 4.91748872168
```

Perhitungan di atas dapat dilakukan untuk sebarang fungsi $x$ dan $y$ dengan mendefinisikan fungsi EMT, misalnya kita beri nama `panjangkurva`. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.

```emt
>function panjangkurva(fx,fy,a,b) ...
ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)"); return romberg(ds,a,b);
endfunction
>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya
% 2.95788571509
% Bandingkan dengan nilai eksak di atas.
>2*panjangkurva(mxm("f(x)"),mxm("x*f(x)"),0,1) // cek contoh terakhir
% 4.91748872168
% Kita hitung panjang spiral Archimedes berikut ini dengan fungsi tersebut.
>plot2d("x*cos(x)","x*sin(x)",xmin=0,xmax=2*pi,square=1):
>panjangkurva("x*cos(x)","x*sin(x)",0,2*pi)
% 21.2562941482
```

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.

```emt
>&kill(ds,x,fx,fy)
>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)
>sol &= ds(x*cos(x),x*sin(x)); $sol
>$sol | trigreduce | expand, $integrate(%,x,0,2*pi), %()
% 21.2562941482
% Hasilnya sama dengan perhitungan menggunakan fungsi EMT.
>plot2d("3*x^2-1","3*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):
>sol &= radcan(ds(3*x^2-1,3*x^3-1)); $sol
>$showev('integrate(sol,x,0,1/sqrt(3))), $2*float(%) // panjang kurva di atas
```

**Sikloid:** Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan datar. Misalkan jari-jari lingkaran tersebut adalah $r$. Posisi titik pusat lingkaran pada saat $t$ adalah $(rt, r)$.

Misalkan posisi titik pada lingkaran tersebut mula-mula $(0,0)$ dan posisinya pada saat $t$ adalah:

$$ (r(t-\sin(t)),\ r(1-\cos(t))). $$

Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika $t=0$, $t=\pi/2$, $t=r\pi$.

```emt
>x &= r*(t-sin(t))
>y &= r*(1-cos(t))
>plot2d(&x,&y,xmin=0,xmax=2*pi*r,ymin=0,ymax=2*r):
```

**Latihan Kurvatur:** Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari buku kalkulus. Nyatakan setiap kurva tersebut dalam bentuk: a. koordinat Kartesius (persamaan $y=f(x)$) b. koordinat kutub ($r=r(\theta)$) c. persamaan parametrik $x=x(t)$, $y=y(t)$ d. persamaan implisit $F(x,y)=0$.

Tentukan kurvatur masing-masing kurva dengan menggunakan keempat representasi tersebut (hasilnya harus sama).

Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.

---

## 6. Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh penggunaan EMT dan Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau berbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)

Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:

- dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan (menggunakan titik dua ":");
- menggunakan perintah "sequence" dan rumus barisan (suku ke-n);
- menggunakan perintah "iterate" atau "niterate";
- menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan simbolik;
- menggunakan fungsi biasa yang inputnya vektor atau barisan;
- menggunakan fungsi rekursif.

EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:

- **sum:** menghitung jumlah semua elemen suatu barisan
- **cumsum:** jumlah kumulatif suatu barisan
- **differences:** selisih antar elemen-elemen berturutan

EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga, dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik maupun simbolik dan eksak.

Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.

```emt
>1:10 // barisan sederhana
% [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>1:2:30
% [1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29]
```

### Iterasi dan Barisan

EMT menyediakan fungsi `iterate("g(x)", x0, n)` untuk melakukan iterasi:

$$ x_{k+1} = g(x_k), \quad x_0 = x_0, \quad k=1,2,3,\dots,n. $$

Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10 periode.

```emt
>q=1.05; iterate("x*q",1000,n=10)'
% 1000
% 1050
% 1102.5
% 1157.63
% 1215.51
% 1276.28
% 1340.1
% 1407.1
% 1477.46
% 1551.33
% 1628.89
```

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi 10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis diambil oleh bank!

```emt
>r=0.005; plot2d(iterate("(1+0.8*r)*x-10000",1000000,n=130)):
```

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh bank dengan ketentuan bunga dan biaya administrasi seperti di atas.

Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar $r$ dan biaya administrasi $a$, pajak bunga 20%.

```emt
>$solve(0.8*r*A-a,A), $% with [r=0.005, a=10]
```

Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.

```emt
>function saldo(x,r,a) := round((1+0.8*r)*x-a,2);
>iterate({{"saldo",0.005,10}},1000,n=6)
% [1000, 994, 987.98, 981.93, 975.86, 969.76, 963.64]
>iterate({{"saldo",0.005,10}},2000,n=6)
% [2000, 1998, 1995.99, 1993.97, 1991.95, 1989.92, 1987.88]
>iterate({{"saldo",0.005,10}},2500,n=6)
% [2500, 2500, 2500, 2500, 2500, 2500, 2500]
```

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan), sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun tidak pernah dilakukan penarikan uang tabungan.

```emt
>iterate({{"saldo",0.005,10}},3000,n=6)
% [3000, 3002, 3004.01, 3006.03, 3008.05, 3010.08, 3012.12]
```

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.

Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung nilai-nilai $x[n]$ dari semua nilai sebelumnya, $x[1],\dots,x[n-1]$ yang diketahui.

Berikut adalah contoh barisan Fibonacci.

$$ x_n = x_{n-1} + x_{n-2}, \quad x_1=1,\ x_2=1 $$

```emt
>sequence("x[n-1]+x[n-2]",[1,1],15)
% [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610]
```

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku ke-n akan konvergen ke pecahan emas:

$$ \varphi = \frac{1+\sqrt{5}}{2} $$

```emt
>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)
>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):
```

Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.

```emt
>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;
```

Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya, dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah $2^{n-2}$, untuk $n=2,4,5,\dots$.

```emt
>sequence("sum(x)",1,10)
% [1, 1, 2, 4, 8, 16, 32, 64, 128, 256]
```

Selain menggunakan ekspresi dalam $x$ dan $n$, kita juga dapat menggunakan fungsi. Pada contoh berikut, digunakan iterasi:

$$ x_n = A \cdot x_{n-1}, $$

dengan $A$ suatu matriks $2 \times 2$, dan setiap $x[n]$ merupakan matriks/vektor $2 \times 1$.

```emt
>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]
>sequence("suku",[1;1],6)
% Real 2 x 6 matrix
% Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks "matrixpower()".
% Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak log_2(n).
% x_n = A . x_{n-1} = A^2 . x_{n-2} = A^3 . x_{n-3} = ... = A^{n-1} . x_1.
>sequence("matrixpower(A,n).[1;1]",1,6)
% Real 2 x 6 matrix
```

### Spiral Theodorus

Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus rekursifnya adalah:

$$ x_n = \left(1+\frac{i}{\sqrt{n-1}}\right) x_{n-1}, \quad x_1=1, $$

yang menghasilkan barisan bilangan kompleks.

```emt
>function g(n) := 1+I/sqrt(n)
% Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
% kemudian digambar bilangan-bilangan kompleksnya.
>x=sequence("g(n-1)*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):
% Selanjutnya dihubungkan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.
>for i=1:cols(x); plot2d([0,x[i]],>add); end:
```

Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memerlukan indeks dan bilangan kompleks. Dalam hal ini digunakan vektor kolom pada bidang.

```emt
>function gstep (v) ... w=[-v[2];v[1]];
return v+w/norm(w); endfunction
% Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks
% yang memuat vektor-vektor dari setiap iterasi.
>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,>points):
```

### Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].

```emt
>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.
% 0.739085133216
```

Iterasi tersebut konvergen ke penyelesaian persamaan:

$$ x = \cos(x). $$

Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat akar tersebut.

```emt
>hasil := iterate("cos(x)",~1,2~) // iterasi x(n+1)=cos(x(n)), dengan interval awal (1,2)
% ~0.739085133211,0.7390851332133~
% Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut memuat akar persamaan x=cos(x).
>h=expand(hasil,100), cos(h) << h
% ~0.73908513309,0.73908513333~ 1
```

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.

```emt
>function f(x) := (x+2/x)/2
% Iterasi f(x) = (x+2/x)/2 akan konvergen ke sqrt(2).
>iterate("f",1,10)
```