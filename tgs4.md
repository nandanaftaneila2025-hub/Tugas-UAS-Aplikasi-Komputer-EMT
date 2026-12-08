# Menggambar Grafik 2D dengan EMT

## Pendahuluan

EMT Math Toolbox memiliki fitur plot dalam 2D, baik untuk data maupun fungsi. EMT menggunakan fungsi `plot2d`. Fungsi ini dapat menggambar grafik fungsi dan data.

Pembuatan plot juga dimungkinkan di Maxima menggunakan Gnuplot atau di Python menggunakan Matplotlib.

Euler dapat menggambar grafik 2D dari:

- ekspresi
- fungsi, variabel, atau kurva berparameter,
- vektor nilai x-y,
- sebaran titik-titik pada bidang,
- kurva implisit dengan level atau daerah level,
- fungsi kompleks.

Gaya plot mencakup berbagai gaya untuk garis dan titik, diagram batang (*bar plots*), serta plot berarsir (*shaded plots*).

---

## 1. Plot Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam `"x"` (misalnya `"4*x^2"`) atau nama sebuah fungsi (misalnya `"f"`) akan menghasilkan grafik dari fungsi tersebut.

Berikut adalah contoh paling dasar, yang menggunakan rentang bawaan dan mengatur rentang sumbu y yang sesuai agar pas dengan grafik fungsi tersebut.

> **Catatan:** Jika Anda mengakhiri baris perintah dengan tanda titik dua `":"`, plot akan disisipkan ke dalam jendela teks. Jika tidak, tekan TAB untuk melihat plot apabila jendela plot tertutup.

```emt
>plot2d("x^2"):
>aspect(1.5); plot2d("x^3-x"):
>a:=5.6; plot2d("exp(-a*x^2)/a"); insimg(30);
```

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.

The plot range is set with the following assigned parameters:

- **a, b:** x-range (default -2,2)
- **c, d:** y-range (default: scale with values)
- **r:** alternatively a radius around the plot center
- **cx, cy:** the coordinates of the plot center (default 0,0)

```emt
>plot2d("x^3-x",-1,2):
>plot2d("sin(x)",-2*pi,2*pi): // plot sin(x) pada interval [-2pi, 2pi]
>plot2d("cos(x)","sin(3*x)",xmin=0,xmax=2*pi):
```

Alternatif selain tanda titik dua adalah perintah `insimg(lines)`, yang menyisipkan plot dengan menempati sejumlah baris teks yang ditentukan.

Pada bagian opsi (*options*), plot dapat diatur agar muncul di jendela terpisah yang ukurannya dapat diubah, atau di dalam jendela notebook.

Untuk membagi jendela menjadi beberapa plot, gunakan perintah `figure()`. Pada contoh berikut, kita memplot x^1 hingga x^4 ke dalam 4 bagian jendela. `figure(0)` mengatur ulang ke jendela bawaan (default).

```emt
>reset;
>figure(2,2); ...
for n=1 to 4; figure(n); plot2d("x^"+n); end; ...
figure(0):
```

Untuk menghapus semua yang telah dibuat, kita menggunakan `reset()`.

Untuk menampilkan gambar hasil plot di layar notebook, perintah `plot2d()` dapat diakhiri dengan titik dua (:). Cara lain adalah perintah `plot2d()` diakhiri dengan titik koma (;), kemudian menggunakan perintah `insimg()` untuk menampilkan gambar hasil plot.

Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan (inset) dalam plot lainnya.

```emt
>plot2d("x^3-x"):
>xw=200; yw=100; ww=300; hw=300;
>window(1);
>window(xw,yw,xw+ww,yw+hw);
>hold on;
>barclear(xa=-50,ya=-10,xb=60,yb=60);
>plot2d("x^4-x",grid=6);
>hold off;
>window(0);
```

---

## 2. Rasio Aspek Plot (Plot Aspect)

Plot bawaan (default) menggunakan jendela plot berbentuk persegi. Anda dapat mengubahnya dengan fungsi `aspect()`. Ukuran area plot saat ini diubah, dan jendela diatur sedemikian rupa sehingga label memiliki ruang yang cukup.

```emt
>aspect(2); // rasio panjang dan lebar 2:1
>plot2d(["sin(x)","cos(x)"],0,2*pi):
>aspect();
>reset;
```

Fungsi `reset()` mengembalikan pengaturan plot bawaan termasuk rasio aspeknya.

---

## 3. Gaya Plot 2D

Secara default, EMT menghitung tanda skala (ticks) sumbu secara otomatis dan menambahkan label pada setiap tanda tersebut. Hal ini dapat diubah menggunakan parameter `grid`. Gaya default dari sumbu maupun labelnya juga dapat dimodifikasi. Selain itu, label serta judul dapat ditambahkan secara manual. Untuk mengatur ulang (reset) kembali ke gaya default, gunakan fungsi `reset()`.

```emt
>aspect();
>figure(3,4); ...
figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis
figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis
figure(3); plot2d("x^3-x",grid=2); ... // default ticks
figure(4); plot2d("x^3-x",grid=3); ... // x-y-axis with labels inside
figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels
figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin
figure(7); plot2d("x^3-x",grid=6); ... // axes only
figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis
figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis
figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside
figure(11); plot2d("x^3-x",grid=10); ... // no ticks, axes only
figure(0):
```

Parameter `<frame` berfungsi untuk menonaktifkan bingkai (frame), dan `framecolor=blue` mengatur bingkai menjadi berwarna biru.

Jika Anda ingin membuat tanda skala (ticks) sendiri, Anda dapat menggunakan `style=0`, lalu menambahkan semuanya secara manual setelahnya.

```emt
>aspect(1.5);
>plot2d("x^3-x",grid=0); // plot
>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid
```

Untuk judul plot serta label pada sumbu-sumbunya, lihat contoh berikut ini.

```emt
>plot2d("exp(x)",-1,1);
>textcolor(black); // set the text color to black
>title(latex("y=e^x")); // title above the plot
>xlabel(latex("x")); // "x" for x-axis
>ylabel(latex("y"),>vertical); // vertical "y" for y-axis
>label(latex("(0,1)"),0,1,color=blue): // label a point
```

Sumbu-sumbu tersebut dapat digambar secara terpisah menggunakan fungsi `xaxis()` dan `yaxis()`.

```emt
>plot2d("x^3-x",<grid,<frame);
>xaxis(0,xx=-2:1,style="->"); yaxis(0,yy=-5:5,style="->"):
```

Teks di dalam plot dapat diatur menggunakan fungsi `label()`. Pada contoh berikut, `"lc"` berarti *lower center* (tengah bawah).

```emt
>function f(x) &= x^3-x
>plot2d(f,-1,1,>square);
>x0=fmin(f,0,1); // compute point of minimum
>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there
```

Terdapat juga kotak teks (*text boxes*).

```emt
>plot2d(&f(x),-1,1,-2,2); // function
>plot2d(&diff(f(x),x),>add,style="--",color=red); // derivative
>labelbox(["f","f'"],["-","--"],[black,red]): // label box
>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):
```

```emt
>gridstyle("->",color=gray,textcolor=gray,framecolor=gray); ...
plot2d("x^3-x",grid=1); ...
settitle("y=x^3-x",color=black); ...
label("x",2,0,pos="bc",color=gray); ...
label("y",0,6,pos="cl",color=gray); ...
reset():
```

Untuk kendali yang lebih mendetail lagi, sumbu-x dan sumbu-y dapat diatur secara manual.

```emt
>fullwindow; ...
gridstyle(color=darkgray,textcolor=darkgray); ...
plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...
xaxis(0,-2:1,style="->"); xaxis(0,2,"x",<axis); ...
yaxis(0,4,"y",style="->"); ...
yaxis(-2,1:4,>left); ...
yaxis(2,2^(-2:2),style=".",<left); ...
labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...
reset:
```

### Gaya Garis dan Warna

Untuk gaya garis tersedia berbagai pilihan.

- **style:** `"-"` Pilihan di `"-"`, `"--"`, `"-.-"`, `"."`, `".."`
- **color:** Lihat bagian di bawah untuk pilihan warna.
- **thickness:** Nilai bawaan (default) adalah 1.

Warna dapat dipilih sebagai salah satu dari warna bawaan, atau sebagai warna RGB.

- `0..15`: indeks warna bawaan.
- konstanta warna: white, black, red, green, blue, cyan, olive, lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue, lightorange, yellow
- `rgb(red,green,blue)`: parameter berupa bilangan real dalam rentang [0,1].

```emt
>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):
```

### LaTeX

Anda juga dapat memplot rumus LaTeX jika Anda telah menginstal sistem LaTeX. Disarankan menggunakan MiKTeX. Path menuju file biner `"latex"` dan `"dvipng"` harus terdaftar di dalam system path.

Perlu diperhatikan bahwa proses penguraian (parsing) LaTeX berjalan cukup lambat. Jika Anda ingin menggunakan LaTeX pada plot beranimasi, sebaiknya panggil fungsi `latex()` satu kali saja sebelum perulangan (loop) dan gunakan hasilnya (berupa gambar dalam matriks RGB).

```emt
>plot2d("exp(-x)*sin(x)/x",a=0,b=2*pi,c=0,d=1,grid=6,color=blue, ...
title=latex("\text{Function $\Phi$}"), ...
xl=latex("\phi"),yl=latex("\Phi(\phi)"));
```

$$ \Phi(\phi) = e^{-\phi} \frac{\sin(\phi)}{\phi} $$

```emt
>plot2d("sinc(x)",0,2*pi,grid=4,<ticks); ...
ygrid(-2:0.5:2,grid=6); ...
xgrid([0:2]*pi,<ticks,grid=6); ...
xtick([0,pi,2*pi],["0","\pi","2\pi"],>latex):
```

Contoh fungsi sepotong-sepotong (piecewise):

$$ f(x)=\begin{cases} x^3 & x>0 \\ x^2 & x \le 0 \end{cases} $$

```emt
>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6); ...
plot2d([-1,0,1],f([-1,0,1]),>points,>add); ...
label(latex("x^3"),0.72,f(0.72)); ...
label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...
textbox(latex("f(x)=\begin{cases} x^3 & x>0 \\ x^2 & x \le 0\end{cases}"),x=0.7,y=0.2):
```

---

## 4. Interaksi Pengguna

Saat memplot sebuah fungsi atau ekspresi, parameter `>user` memungkinkan pengguna untuk memperbesar (zoom) dan menggeser plot menggunakan tombol kursor atau mouse. Pengguna dapat:

- memperbesar atau memperkecil (zoom) dengan tombol `+` atau `-`
- menggeser plot dengan tombol kursor
- memilih area jendela plot menggunakan mouse
- mengatur ulang tampilan (reset) dengan tombol spasi (space)
- keluar dengan tombol enter (return)

Tombol spasi akan mengembalikan tampilan plot ke jendela plot semula.

```emt
>plot2d({{"x^3-a*x",a=1}},>user,title="Press any key!"):
>plot2d("exp(x)*sin(x)",user=true, ...
title="+/- or cursor keys (return to exit)"):
```

Fungsi bawaan `mousedrag()` menunggu terjadinya aksi (event) dari mouse atau keyboard.

```emt
>function dragtest ...
plot2d(none,r=1,title="Drag with the mouse, or press any key!"); start=0;
repeat
{flag,m,time}=mousedrag();
if flag==0 then return; endif; if flag==2 then
hold on; mark(m[1],m[2]); hold off; endif;
end endfunction
>dragtest
```

```emt
>function plotf(xp,yp,select) ...
d=interp(xp,yp); plot2d("interpval(xp,d,x)";d,xp,r=2);
plot2d(xp,yp,>points,>add);
if select>0 then plot2d(xp[select],yp[select],color=red,>points,>add); endif;
title("Drag one point, or press space or return!"); endfunction
>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):
```

```emt
>function plotf([a,b]) := plot2d("exp(a*x)*cos(2pi*b*x)",0,2pi;a,b);
>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...
heading="Drag these values:",hcolor=black):
```

---

## 5. Memplot Data 2D

Jika `x` dan `y` adalah vektor data, data tersebut akan digunakan sebagai koordinat-x dan koordinat-y dari titik-titik.

Metode kedua adalah menggunakan sepasang matriks nilai `x` dan matriks nilai `y` dengan ukuran yang sama.

Kita membangkitkan sebuah matriks nilai dengan satu Polinomial Bernstein pada setiap barisnya.

```emt
>x=linspace(0,1,500);
>n=10; k=(0:n)'; // n is row vector, k is column vector
>y=bin(n,k)*x^k*(1-x)^(n-k); // y is a matrix then
>plot2d(x,y):
```

Perhatikan bahwa parameter `color` dapat berupa sebuah vektor.

```emt
>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):
>plot2d(["sin(x)","cos(x)"],0,2*pi,color=4:5):
```

Kita bisa mendapatkan vektor semacam itu dari Maxima menggunakan fungsi `makelist()` dan `mxm2str()`.

```emt
>v &= makelist(binomial(10,i)*x^i*(1-x)^(10-i),i,0,10)
>mxm2str(v)
>plot2d(v):
```

**Polinomial Bernstein orde 10:**

$$(1-x)^{10},\quad 10(1-x)^9x,\quad 45(1-x)^8x^2,\quad 120(1-x)^7x^3,$$
$$210(1-x)^6x^4,\quad 252(1-x)^5x^5,\quad 210(1-x)^4x^6,\quad 120(1-x)^3x^7,$$
$$45(1-x)^2x^8,\quad 10(1-x)x^9,\quad x^{10}$$

---

## 6. Grafik Fungsi Parametrik

Nilai-nilai `x` tidak harus terurut. Pasangan `(x,y)` cukup mendeskripsikan sebuah kurva. Jika nilai `x` terurut, kurva tersebut merupakan grafik dari suatu fungsi. Pada contoh berikut, kita memplot spiral.

```emt
>t=linspace(0,1,1000); ...
plot2d(t*cos(2*pi*t),t*sin(2*pi*t),r=1):
>plot2d("x*cos(2*pi*x)","x*sin(2*pi*x)",xmin=0,xmax=1,r=1):
```

```emt
>t=linspace(0,2*pi,1000); x=cos(3*t); y=sin(4*t);
>plot2d(x,y,<grid,<frame,>filled):
```

Sebuah vektor interval diplot terhadap nilai-x sebagai daerah terisi warna di antara batas bawah dan batas atas dari interval tersebut. Hal ini dapat berguna untuk memplot galat (error) komputasi maupun galat statistik.

```emt
>t=0:0.1:1; ...
plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|"); ...
plot2d(t,t,add=true):
>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;
>plot2d(t,y):
```

Dimungkinkan untuk mengisi daerah nilai bagi suatu fungsi tertentu. Untuk melakukan hal ini, `level` harus berupa matriks berukuran $2 \times n$.

```emt
>expr := "2*x^2+x*y+3*y^4+y";
>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1
>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):
>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2*pi,>filled,style="/"):
```

---

## 7. Rujukan Lengkap Fungsi plot2d()

```emt
function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n, ..
logplot, grid, frame, framecolor, square, color, thickness, style,
auto, add, user, delta, points, addpoints, pointstyle, bar, histogram, ..
distribution, even, steps, own, adaptive, hue, level, contour, ..
nc, filled, fillcolor, outline, title, xl, yl, map, ...)
```

**Ikhtisar:** Fungsi ini dapat memplot ekspresi, koleksi pemanggilan, atau fungsi dari satu variabel, kurva parametrik, data x terhadap data y, fungsi implisit, plot batang, kisi-kisi bilangan kompleks, dan poligon.

Jika sebuah fungsi atau ekspresi untuk `xv` diberikan, `plot2d()` akan menghitung nilai-nilai dalam rentang yang ditentukan menggunakan fungsi atau ekspresi tersebut. Ekspresi harus berupa ekspresi dalam variabel $x$. Rentang harus didefinisikan dalam parameter `a` dan `b` kecuali jika rentang default $[-2,2]$ yang ingin digunakan.

| Parameter | Keterangan |
| :--- | :--- |
| `hue` | menambahkan warna rona (hue) pada plot level untuk menunjukkan nilai fungsi |
| `contour` | Menggunakan plot level dengan level otomatis |
| `nc` | jumlah garis level otomatis |
| `title` | judul plot (default `""`) |
| `xl, yl` | label untuk sumbu-x dan sumbu-y |
| `smaller` | jika >0, akan ada lebih banyak ruang di sebelah kiri untuk label |
| `vertical` | Mengaktifkan atau menonaktifkan label vertikal |
| `filled` | mengisi bagian dalam plot kurva |
| `fillcolor` | warna isian untuk plot batang dan kurva terisi |
| `outline` | garis batas untuk poligon terisi |
| `logplot` | mengatur plot logaritmik: 1 = logaritmik pada y, 2 = logaritmik pada xy, 3 = logaritmik pada x |
| `own` | Sebuah string yang menunjuk ke rutin plot buatan sendiri |
| `maps` | memetakan ekspresi (0 lebih cepat), fungsi selalu dipetakan |
| `contourcolor` | warna garis kontur |
| `contourwidth` | lebar garis kontur |
| `clipping` | mengaktifkan/menonaktifkan pemotongan/clipping (default adalah true) |
| `cgrid` | Menentukan jumlah garis kisi untuk plot kisi kompleks. Harus merupakan pembagi dari ukuran matriks dikurangi 1 |

---

## Soal Praktik

### SOAL 1. MENGGAMBAR GARIS ACAK

**Perintah:** Buatlah kumpulan garis acak dengan menggunakan dua matriks acak `X` dan `Y` berukuran $100 \times 2$ dan warna acak `C`. Gunakan `plot2d` untuk menggambar garis-garis tersebut.

```emt
>clg;
>n=100;
>X=random(n,2);
>Y=random(n,2);
>C=rgb(random(n),random(n),random(n));
>plot2d(X,Y,color=C,grid=0,frame=0,thickness=1):
```

**Interpretasi Grafik:** Grafik menghasilkan kumpulan garis dengan posisi, panjang, arah, dan warna yang berbeda-beda. Garis-garis tersebut saling berpotongan sehingga membentuk pola abstrak yang tidak beraturan. Setiap garis memiliki warna yang dihasilkan secara acak, sehingga menghasilkan tampilan yang beragam. Grafik ini menunjukkan bahwa EMT tidak hanya dapat digunakan untuk menggambar fungsi matematika, tetapi juga dapat menghasilkan visualisasi berdasarkan data acak dan dapat menghasilkan bentuk visual yang lebih kompleks dibandingkan grafik fungsi biasa.

### SOAL 2. MENGGAMBAR KURVA PARAMETRIK

**Perintah:** Buatlah sebuah grafik kurva parametrik dengan persamaan $x = \cos(t)$ dan $y = \sin(3t)$ pada interval $0 \le t \le 2\pi$. Gunakan kedua persamaan tersebut sebagai koordinat $X$ dan $Y$ untuk menghasilkan pola kurva yang unik dan berulang.

```emt
>t=linspace(0,2*pi,1000);
>x=cos(t);
>y=sin(3*t);
>plot2d(x,y):
```

**Interpretasi Grafik:** Grafik membentuk kurva parametrik dengan pola lengkungan yang saling terhubung dan simetris. Kurva tersebut terbentuk dari kombinasi fungsi cosinus dan sinus yang memiliki frekuensi berbeda. Fungsi $x = \cos(t)$ menentukan pergerakan horizontal, sedangkan fungsi $y = \sin(3t)$ menentukan pergerakan vertikal. Perbedaan frekuensi tersebut menghasilkan pola kurva yang menyerupai beberapa kelopak. Grafik ini menunjukkan bahwa kombinasi dua fungsi trigonometri dapat menghasilkan bentuk visual yang lebih kompleks dibandingkan grafik fungsi biasa.

### SOAL 3. MENGGAMBAR EMPAT GRAFIK DALAM SATU JENDELA

**Perintah:** Buatlah empat grafik fungsi matematika yang berbeda, yaitu $y = x$, $y = x^2$, $y = x^3$, dan $y = x^4$. Tampilkan keempat grafik tersebut dalam satu jendela yang dibagi menjadi empat bagian menggunakan fungsi `figure()`. Aturlah setiap grafik agar dapat ditampilkan secara terpisah dalam satu tampilan.

```emt
>clg;
>reset;
>figure(2,2);
>for n=1 to 4; figure(n); plot2d("x^"+n); end; ...
>figure(0):
```

**Interpretasi Grafik:** Keempat grafik memperlihatkan perbedaan bentuk fungsi berdasarkan pangkat variabel $x$. Fungsi linear membentuk garis lurus, fungsi kuadrat membentuk parabola, fungsi kubik membentuk kurva menyerupai huruf S, sedangkan fungsi pangkat empat membentuk kurva yang menyerupai huruf U dengan pertumbuhan yang lebih cepat. Semakin besar pangkat variabel $x$, semakin cepat nilai fungsi meningkat ketika nilai absolut $x$ semakin besar. Grafik ini memudahkan pengamatan perbedaan karakteristik beberapa fungsi matematika dalam satu tampilan.