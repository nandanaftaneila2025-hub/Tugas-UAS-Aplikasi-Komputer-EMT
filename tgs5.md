# Menggambar Plot 3D dengan EMT
### Tugas Aplikom 5
**Nanda — 25030630013**

## Pendahuluan

Ini adalah pengantar untuk plot 3D di Euler. Kita memerlukan plot 3D untuk memvisualisasikan fungsi dua variabel.

Euler menggambar fungsi-fungsi tersebut menggunakan algoritma pengurutan untuk menyembunyikan bagian yang berada di latar belakang. Secara umum, Euler menggunakan proyeksi sentral. Pengaturan standarnya adalah dari kuadran x-y positif mengarah ke titik asal x=y=z=0, tetapi `angle=0°` melihat ke arah sumbu-y. Sudut pandang dan ketinggiannya dapat diubah.

Euler dapat memplot:

- permukaan dengan bayangan (*shading*) dan garis kontur (*level lines*) atau rentang kontur (*level ranges*),
- awan titik (*clouds of points*),
- kurva parametrik,
- permukaan implisit.

Plot 3D dari sebuah fungsi menggunakan `plot3d`. Cara termudah adalah dengan memplot sebuah ekspresi dalam x dan y. Parameter `r` mengatur rentang plot di sekitar (0,0).

```emt
>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6*pi):
>plot3d("x^2+x*sin(y)",-5,5,0,6*pi):
```

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan melengkung/melingkar, baik melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang. Temukan rumusnya.

---

## 1. Fungsi Dua Variabel

Untuk membuat grafik dari sebuah fungsi, gunakan:

- ekspresi sederhana dalam x dan y,
- nama dari sebuah fungsi dua variabel,
- atau matriks data.

Pengaturan standarnya adalah jaring kawat terisi (*filled wire grid*) dengan warna yang berbeda di kedua sisinya. Perhatikan bahwa jumlah default interval kisi (grid) adalah 10, tetapi plot menggunakan jumlah default persegi panjang 40 x 40 untuk membangun permukaannya. Pengaturan ini dapat diubah.

- **n=40, n=[40,40]:** jumlah garis kisi di setiap arah
- **grid=10, grid=[10,10]:** jumlah garis kisi di setiap arah. Kita menggunakan pengaturan default n=40 dan grid=10.

```emt
>plot3d("x^2+y^2"):
```

Interaksi pengguna dimungkinkan dengan parameter `>user`. Pengguna dapat menekan tombol-tombol berikut:

- kiri, kanan, atas, bawah (left, right, up, down): memutar sudut pandang
- `+,-`: memperbesar atau memperkecil tampilan (zoom in atau out)
- a: menghasilkan gambar anaglyph
- l: mengaktifkan/menonaktifkan pemutaran sumber cahaya
- spasi (space): mengatur ulang ke pengaturan awal (default)
- enter (return): mengakhiri interaksi

```emt
>plot3d("exp(-x^2+y^2)",>user, ...
title="Turn with the vector keys (press return to finish)"):
```

Rentang plot untuk fungsi dapat ditentukan dengan:

- **a,b:** rentang sumbu-x
- **c,d:** rentang sumbu-y
- **r:** persegi simetris di sekitar (0,0).
- **n:** jumlah subinterval untuk plot.

Terdapat beberapa parameter untuk menskalakan fungsi atau mengubah tampilan grafik.

- **fscale:** menskalakan nilai fungsi (pengaturan default adalah `<fscale`).
- **scale:** angka atau vektor 1x2 untuk menskalakan ke arah sumbu-x dan sumbu-y.
- **frame:** jenis bingkai (default 1).

```emt
>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,>user):
```

Tampilan dapat diubah dengan berbagai cara:

- **distance:** jarak pandang ke plot.
- **zoom:** nilai perbesaran (zoom).
- **angle:** sudut terhadap sumbu-y negatif dalam radian.
- **height:** ketinggian tampilan dalam radian.

Nilai default dapat diperiksa atau diubah menggunakan fungsi `view()`. Fungsi ini mengembalikan parameter dalam urutan di atas.

```emt
>view
[5, 2.6, 2, 0.4]
```

Jarak yang lebih dekat membutuhkan zoom yang lebih kecil. Efeknya lebih mirip seperti lensa sudut lebar (*wide angle lens*).

Pada contoh berikut, `angle=0` dan `height=0` melihat dari arah sumbu-y negatif. Label sumbu untuk y disembunyikan dalam kasus ini.

```emt
>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):
```

Plot selalu mengarah ke bagian tengah kubus plot. Anda dapat memindahkan titik tengah tersebut menggunakan parameter `center`.

```emt
>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...
center=[0.4,0,0],zoom=5):
```

Plot diskalakan agar muat ke dalam kubus satuan untuk ditampilkan. Jadi tidak perlu mengubah jarak atau perbesaran (zoom) tergantung pada ukuran plot. Namun, label-labelnya tetap mengacu pada ukuran sebenarnya.

Jika Anda menonaktifkan ini dengan `scale=false`, Anda perlu memastikan bahwa plot tetap muat ke dalam jendela plotting, dengan cara mengubah jarak pandang atau zoom, serta memindahkan titik tengah (center).

```emt
>plot3d("5*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...
center=[0,0,-2],frame=3):
```

Plot polar juga tersedia. Parameter `polar=true` menggambar sebuah plot polar. Fungsinya tetap harus berupa fungsi dari x dan y. Parameter "fscale" menskalakan fungsi dengan skalanya sendiri. Jika tidak, fungsi tersebut akan diskalakan agar muat ke dalam sebuah kubus.

```emt
>plot3d("1/(x^2+y^2+1)",r=5,>polar, ...
fscale=2,>hue,n=100,zoom=4,>contour,color=blue):
>function f(r) := exp(-r/2)*cos(r); ...
plot3d("f(x^2+y^2)",>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):
```

Parameter `rotate` memutar sebuah fungsi dalam x mengelilingi sumbu-x.

- **rotate=1:** Menggunakan sumbu-x
- **rotate=2:** Menggunakan sumbu-z

```emt
>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):
>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):
>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):
>plot3d("x*sin(x)",a=0,b=6*pi,rotate=2):
```

Berikut adalah plot dengan tiga fungsi.

```emt
>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):
```

---

## 2. Plot Kontur

Untuk plot, Euler menambahkan garis kisi (grid lines). Sebagai gantinya, dimungkinkan untuk menggunakan garis kontur (level lines) dan rona satu warna (one-color hue) atau rona warna spektral. Euler dapat menggambar ketinggian fungsi pada sebuah plot dengan bayangan (shading). Di semua plot 3D, Euler dapat menghasilkan gambar anaglyph merah/sian.

- **>hue:** Mengaktifkan bayangan cahaya (light shading) sebagai pengganti jaring kawat.
- **>contour:** Memplot garis kontur otomatis pada sebuah plot.
- **level=... (atau levels):** Vektor nilai untuk garis-garis kontur.

Pengaturan standarnya adalah `level="auto"`, yang menghitung beberapa garis kontur secara otomatis. Seperti yang Anda lihat pada plot, level tersebut sebenarnya adalah rentang level.

```emt
>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...
>contour,>spectral,scale=1,angle=45°,height=20°):
```

Pada plot berikut, kita menggunakan dua pita kontur yang sangat lebar dari -0.1 hingga 1, dan dari 0.9 hingga 1. Ini dimasukkan sebagai matriks dengan batas-batas kontur sebagai kolomnya.

Selain itu, kita menumpangkan kisi (grid) dengan 10 interval di setiap arah.

```emt
>plot3d("x^2+y^3", level=[-0.1,0.9;0,1], ...
>spectral,angle=30°,grid=10,contourcolor=gray):
```

---

## 3. Interaksi, Cahaya, dan Warna

- **light:** arah untuk cahaya
- **amb:** cahaya sekitar (*ambient light*) antara 0 dan 1

Perhatikan bahwa program ini tidak membedakan antar sisi pada plot. Tidak ada bayangan (shadows). Untuk hal tersebut, Anda akan memerlukan Povray.

```emt
>plot3d("-x^2-y^2", ... hue=true,light=[0,1,1],amb=0,user=true, ...
title="Press l and cursor keys (return to exit)"):
```

Parameter `color` mengubah warna permukaan. Warna garis kontur juga dapat diubah.

```emt
>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...
zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):
```

Nilai warna 0 memberikan efek pelangi khusus.

```emt
>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):
```

Permukaannya juga dapat dibuat transparan.

```emt
>plot3d("x^2+y^2",>transparent,grid=10,wirecolor=red):
```

---

## 4. Plot Implisit

Terdapat juga plot implisit dalam tiga dimensi. Euler menghasilkan potongan-potongan (cuts) yang menembus objek. Fitur dari plot3d mencakup plot implisit. Plot ini menampilkan himpunan nol dari sebuah fungsi dalam tiga variabel.

Solusi dari

$$ f(x,y,z)=0 $$

dapat divisualisasikan dalam potongan yang sejajar dengan bidang x-y, bidang x-z, dan bidang y-z.

- **implicit=1:** potongan sejajar dengan bidang y-z
- **implicit=2:** potongan sejajar dengan bidang x-z
- **implicit=4:** potongan sejajar dengan bidang x-y

Jumlahkan nilai-nilai ini, jika Anda mau. Dalam contoh ini kita memplot:

```emt
>plot3d("x^2+y^3+z*y-1",r=5,implicit=3):
>c=1; d=1;
>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,>implicit):
>plot3d("x^2+y^2+4*x*z+z^3",>implicit,r=2,zoom=2.5):
```

---

## 5. Memplot Data 3D

Sama seperti plot2d, plot3d juga menerima data. Untuk objek 3D, Anda perlu menyediakan matriks nilai x, y, dan z, atau tiga fungsi maupun ekspresi fx(x,y), fy(x,y), fz(x,y).

Karena x, y, z berupa matriks, kita mengasumsikan bahwa (t,s) berjalan melalui sebuah kisi persegi. Akibatnya, Anda dapat memplot bayangan dari persegi panjang di dalam ruang.

Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan koordinat-koordinat tersebut secara efektif.

Pada contoh berikut, kita menggunakan vektor nilai t dan vektor kolom nilai s untuk memparameterisasi permukaan bola. Di dalam gambar tersebut, kita dapat menandai wilayah-wilayah tertentu, dalam kasus ini adalah wilayah kutub.

```emt
>t=linspace(0,2*pi,180); s=linspace(-pi/2,pi/2,90)'; ...
x=cos(s)*cos(t); y=cos(s)*sin(t); z=sin(s); ...
plot3d(x,y,z,>hue, ... color=blue,<frame,grid=[10,20], ...
values=s,contourcolor=red,level=[90°-24°;90°-22°], ...
scale=1.4,height=50°):
```

Berikut adalah sebuah contoh, yang merupakan grafik dari sebuah fungsi.

```emt
>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t*s,grid=10):
```

Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah permukaan yang sama sebagai sebuah fungsi.

```emt
>plot3d(t*s,t,s,angle=180°,grid=10):
```

Dengan sedikit usaha lebih, kita dapat menghasilkan banyak permukaan. Pada contoh berikut, kita membuat tampilan berbayang dari sebuah bola yang terdistorsi.

Koordinat umum untuk bola tersebut adalah:

$$ x = \cos(t)\cos(s) $$
$$ y = \sin(t)\cos(s) $$
$$ z = \sin(s) $$

dengan $t \in [0,2\pi]$, $s \in [-\pi/2,\pi/2]$.

Kita mendistorsi bentuk ini dengan sebuah faktor

$$ d = 1 + 0.2 \cdot (\cos(4t) + \cos(8s)) $$

```emt
>t=linspace(0,2*pi,320); s=linspace(-pi/2,pi/2,160)'; ...
d=1+0.2*(cos(4*t)+cos(8*s)); ...
plot3d(cos(t)*cos(s)*d,sin(t)*cos(s)*d,sin(s)*d,hue=1, ...
light=[1,0,1],frame=0,zoom=5):
```

Tentu saja, awan titik (*point cloud*) juga dimungkinkan. Untuk memplot data titik di dalam ruang, kita memerlukan tiga vektor untuk koordinat titik-titik tersebut. Gayanya sama persis seperti pada plot2d dengan `points=true`;

```emt
>n=500; ...
plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):
```

Dimungkinkan juga untuk memplot sebuah kurva dalam 3D. Dalam kasus ini, lebih mudah untuk menghitung terlebih dahulu titik-titik kurva tersebut. Untuk kurva di dalam bidang, kita menggunakan urutan koordinat dan parameter `wire=true`.

```emt
>t=linspace(0,8*pi,500); ... plot3d(sin(t),cos(t),t/10,>wire,zoom=3):
>t=linspace(0,4*pi,1000); plot3d(cos(t),sin(t),t/2*pi,>wire, ...
linewidth=3,wirecolor=blue):
>X=cumsum(normal(3,100)); ... plot3d(X[1],X[2],X[3],>anaglyph,>wire):
```

EMT juga dapat memplot dalam mode anaglyph. Untuk melihat plot semacam itu, Anda memerlukan kacamata merah/sian.

```emt
>plot3d("x^2+y^3",>anaglyph,>contour,angle=30°):
```

Sering kali, skema warna spektral digunakan untuk plot. Hal ini menekankan ketinggian dari fungsi tersebut.

```emt
>plot3d("x^2*y^3-y",>spectral,>contour,zoom=3.2):
```

Euler juga dapat memplot permukaan terparameterisasi, ketika parameternya berupa nilai x, y, dan z dari bayangan sebuah kisi persegi panjang di dalam ruang.

Untuk demo berikut, kita menyiapkan parameter u dan v, lalu menghasilkan koordinat ruang dari parameter-parameter tersebut. Ini adalah Pita Möbius:

$$ X = (3+u\cos(v/2))\cos(v) $$
$$ Y = (3+u\cos(v/2))\sin(v) $$
$$ Z = u\sin(v/2) $$

```emt
>u=linspace(-1,1,10); v=linspace(0,2*pi,50)'; ...
X=(3+u*cos(v/2))*cos(v); Y=(3+u*cos(v/2))*sin(v); Z=u*sin(v/2); ...
plot3d(X,Y,Z,>anaglyph,<frame,>wire,scale=2.3):
```

Berikut adalah contoh yang lebih rumit, yang terlihat megah dengan kacamata merah/sian.

```emt
>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)'; ...
x:=(4*(1+.25*sin(3*v))+cos(u))*cos(2*v); ...
y:=(4*(1+.25*sin(3*v))+cos(u))*sin(2*v); ... z=sin(u)+2*cos(3*v); ...
plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,>anaglyph):
```

---

## 6. Plot Statistik

Diagram batang juga dimungkinkan. Untuk ini, kita harus menyediakan:

- **x:** vektor baris dengan n+1 elemen
- **y:** vektor kolom dengan n+1 elemen
- **z:** matriks nilai berukuran n x n.

z dapat berukuran lebih besar, tetapi hanya nilai berukuran n x n yang akan digunakan.

Dalam contoh berikut, pertama-tama kita menghitung nilai-nilainya. Kemudian kita menyesuaikan x dan y, sehingga:

```emt
>x=-1:0.1:1; y=x'; z=x^2+y^2; ...
xa=(x|1.1)-0.05; ya=(y_1.1)-0.05; ...
plot3d(xa,ya,z,bar=true):
```

Dimungkinkan juga untuk membagi plot sebuah permukaan menjadi dua bagian atau lebih.

```emt
>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...
plot3d(x,y,z,disconnect=2:2:20):
```

Jika Anda memuat atau menghasilkan matriks data M dari sebuah file dan perlu memplotnya dalam 3D, Anda dapat menskalakan matriks tersebut ke [-1,1] dan menggunakan `plot3d` dengan data tersebut.

---

## 7. Animasi dan Rotate

Salah satu cara memanfaatkan teknik ini adalah `rotate`. Fungsi ini dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi ini memanggil `addpage()` untuk setiap plot baru. Akhirnya, ia menganimasikan plot-plot tersebut.

Silakan pelajari kode sumber dari `rotate` untuk melihat detail lebih lanjut.

```emt
>function testplot () := plot3d("x^2+y^3"); ...
rotate("testplot"); testplot():
```

---

## 8. Menggambar Povray

Dengan bantuan file Euler `povray.e`, Euler dapat menghasilkan file Povray. Hasilnya sangat bagus untuk dilihat.

Anda perlu menginstal Povray (32bit atau 64bit) dari http://www.povray.org/, dan memasukkan sub-direktori "bin" dari Povray ke dalam path lingkungan (environment path), atau mengatur variabel "defaultpovray" dengan path lengkap yang mengarah ke "pvengine.exe".

Antarmuka Povray dari Euler menghasilkan file Povray di direktori home pengguna, dan memanggil Povray untuk mengurai file-file tersebut. Nama file default-nya adalah `current.pov`, dan direktori default-nya adalah `eulerhome()`, biasanya `C:\Users\Username\Euler`. Povray menghasilkan file PNG, yang dapat dimuat oleh Euler ke dalam notebook. Untuk membersihkan file-file ini, gunakan `povclear()`.

Fungsi `pov3d` memiliki konsep yang sama dengan `plot3d`. Fungsi ini dapat menghasilkan grafik dari fungsi f(x,y), atau permukaan dengan koordinat X,Y,Z dalam matriks, termasuk garis ketinggian opsional. Fungsi ini memulai raytracer secara otomatis, dan memuat adegan ke dalam notebook Euler.

Selain `pov3d()`, terdapat banyak fungsi yang menghasilkan objek Povray. Fungsi-fungsi ini mengembalikan string, yang berisi kode Povray untuk objek-objek tersebut. Untuk menggunakan fungsi-fungsi ini, mulai file Povray dengan `povstart()`. Kemudian gunakan `writeln(...)` untuk menulis objek-objek tersebut ke file adegan. Terakhir, akhiri file dengan `povend()`. Secara default, raytracer akan dimulai, dan PNG akan disisipkan ke dalam notebook Euler.

Fungsi-fungsi objek memiliki parameter bernama "look", yang memerlukan string berisi kode Povray untuk tekstur dan penyelesaian akhir (finish) objek. Fungsi `povlook()` dapat digunakan untuk menghasilkan string ini. Fungsi ini memiliki parameter untuk warna, transparansi, Phong Shading, dll.

Perhatikan bahwa semesta Povray memiliki sistem koordinat lain. Antarmuka ini menerjemahkan semua koordinat ke dalam sistem Povray. Jadi Anda dapat tetap berpikir dalam sistem koordinat Euler dengan z mengarah vertikal ke atas, serta sumbu x,y,z dalam kaidah tangan kanan.

Anda perlu memuat file povray tersebut.

```emt
>load povray;
```

Pastikan direktori bin Povray berada di dalam path. Jika tidak, edit variabel berikut agar berisi path ke file eksekusi povray.

```emt
>defaultpovray="C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe"
```

Untuk kesan pertama, kita memplot sebuah fungsi sederhana. Perintah berikut menghasilkan file povray di direktori pengguna Anda, dan menjalankan Povray untuk melakukan ray tracing pada file ini.

```emt
>plot3d("x^2+y^2",zoom=2):
>pov3d("x^2+y^2",zoom=3);
```

Kita dapat membuat fungsi tersebut transparan dan menambahkan penyelesaian akhir (finish) lainnya. Kita juga dapat menambahkan garis ketinggian (level lines) pada plot fungsi tersebut.

```emt
>pov3d("x^2+y^3",axiscolor=red,angle=-45°,>anaglyph, ...
look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);
```

Terkadang kita perlu mencegah penskalaan otomatis pada fungsi, dan menskalakan fungsi tersebut secara manual. Kita memplot himpunan titik-titik pada bidang kompleks, di mana hasil kali jarak ke 1 dan -1 sama dengan 1.

```emt
>pov3d("((x-1)^2+y^2)*((x+1)^2+y^2)/40",r=2, ...
angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...
<fscale,zoom=3.8);
```

### Memplot dengan Koordinat

Alih-alih menggunakan fungsi, kita dapat memplot dengan koordinat. Seperti pada plot3d, kita memerlukan tiga matriks untuk mendefinisikan objek tersebut.

Dalam contoh berikut, kita memutar sebuah fungsi mengelilingi sumbu-z.

```emt
>function f(x) := x^3-x+1; ...
x=-1:0.01:1; t=linspace(0,2*pi,50)'; ...
Z=x; X=cos(t)*f(x); Y=sin(t)*f(x); ...
pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);
```

Dalam contoh berikut, kita memplot gelombang teredam. Kita menghasilkan gelombang tersebut dengan bahasa matriks Euler.

Kita juga menunjukkan bagaimana objek tambahan dapat ditambahkan ke dalam adegan pov3d.

```emt
>r=linspace(0,1,80); phi=linspace(0,2*pi,80)'; ...
x=r*cos(phi); y=r*sin(phi); z=exp(-5*r)*cos(8*pi*r)/3; ...
pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...
w=500,h=300);
```

Dengan metode bayangan (shading) tingkat lanjut dari Povray, titik yang sangat sedikit pun dapat menghasilkan permukaan yang sangat halus. Hanya pada bagian batas dan di dalam bayangan trik ini mungkin terlihat jelas. Untuk ini, kita perlu menambahkan vektor normal di setiap titik matriks.

```emt
>Z &= x^2*y^3
>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);
>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3];
```

Persamaan permukaannya adalah [x,y,Z]. Kita menghitung dua turunan terhadap x dan y dari persamaan ini dan mengambil perkalian silang (cross product) sebagai normalnya. Normalnya adalah:

$$ N = \left[ -2xy^3,\ -3x^2y^2,\ 1 \right] $$

Kita hanya menggunakan 25 titik.

```emt
>x=-1:0.5:1; y=x';
>pov3d(x,y,Z(x,y),angle=10°, ...
xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);
```

Berikut ini adalah simpul Trefoil yang dibuat oleh A. Busser di Povray.

```emt
>X &= ((4+sin(3*y))+cos(x))*cos(2*y); ...
Y &= ((4+sin(3*y))+cos(x))*sin(2*y); ...
Z &= sin(x)+2*cos(3*y);
>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);
>dn &= crossproduct(dx,dy);
>x:=linspace(-pi,pi,40); y:=linspace(-pi,pi,100)';
>pov3d(X(x,y),Y(x,y),Z(x,y),>anaglyph,axis=0,zoom=5,w=450,h=350, ...
<shadow,look=povlook(blue), ...
xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));
```

Kita juga dapat menghasilkan kisi (grid) dalam 3D.

```emt
>povstart(zoom=4); ...
writeln(povgrid(...)); ...
povend();
```

### Mendefinisikan Objek Sendiri

Antarmuka Povray pada Euler memuat banyak objek. Namun, Anda tidak terbatas pada objek-objek tersebut saja. Anda dapat membuat objek sendiri yang menggabungkan objek lain, atau membuat objek yang sepenuhnya baru.

Kita akan mendemonstrasikan sebuah torus. Perintah Povray untuk objek ini adalah "torus". Jadi, kita mengembalikan sebuah string berisi perintah ini beserta parameter-parameternya. Perhatikan bahwa torus selalu berpusat di titik asal.

```emt
>function povdonat (r1,r2,look="") ...
return "torus {"+r1+","+r2+look+"}"; endfunction
>t1=povdonat(0.8,0.2)
% torus {0.8,0.2}
>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])
```

Sekarang kita menempatkan objek-objek ini ke dalam sebuah adegan. Untuk tampilannya, kita menggunakan Phong Shading (Bayangan Phong).

```emt
>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...
writeln(povobject(t1,povlook(green,phong=1))); ...
writeln(povobject(t2,povlook(green,phong=1))); ...
povend();
```

Berikut adalah contoh yang lebih terperinci. Kita menyelesaikan program linear dan menampilkan titik-titik layak serta nilai optimumnya dalam plot 3D.

```emt
>A=[10,8,4;5,6,8;6,3,2;9,5,6];
>b=[10,10,10,10]';
>c=[1,1,1];
>x=simplex(A,b,c,>max,>check)'
% [0, 1, 0.5]
```

Selanjutnya kita mendefinisikan dua objek. Yang pertama adalah bidang, kemudian kita mendefinisikan irisan dari semua setengah ruang tersebut dan sebuah kubus.

```emt
>function oneplane (a,b,look="") ... return povplane(a,b,look) endfunction
>function adm (A, b, r, look="") ...
ol=[]; loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
ol=ol|povbox([0,0,0],[r,r,r]);
return povintersection(ol,look); endfunction
```

Sekarang kita dapat memplot adegan tersebut.

```emt
>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...
writeln(adm(A,b,2,povlook(green,0.4))); ...
writeAxes(0,1.3,0,1.6,0,1.5);
% The following is a circle around the optimum.
>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...
povlook(red,0.9)));
% Berikut adalah lingkaran di sekeliling titik optimum.
>writeln(povarrow(x,c*0.5,povlook(red)));
% Kita menambahkan teks ke layar. Teks hanyalah sebuah objek 3D.
>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...
povend();
```

### Contoh Lainnya

Anda dapat menemukan beberapa contoh lain untuk Povray di Euler pada berkas-berkas berikut. Lihat: Examples/Dandelin Spheres, Examples/Donat Math, Examples/Trefoil Knot, Examples/Optimization by Affine Scaling.

Selisih (difference) memungkinkan pemotongan satu objek dari objek lainnya. Seperti halnya irisan (intersection), keduanya merupakan bagian dari objek CSG di Povray.

```emt
>povstart(light=[5,-5,5],fade=10);
>povdefine("mycube",povbox(-1,1));
>c1=povobject("mycube",povlook(red));
>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...
rotate=xrotate(10°)+yrotate(10°), scale=1.2);
>writeln(povdifference(c1,c2));
>writeAxis(-1.2,1.2,axis=1); ...
writeAxis(-1.2,1.2,axis=2); ...
writeAxis(-1.2,1.2,axis=4); ... povend();
```

Fungsi Implisit di Povray: Povray dapat memplot himpunan di mana f(x,y,z)=0, sama seperti parameter implisit pada plot3d. Namun, hasilnya terlihat jauh lebih baik. Sintaks untuk fungsi-fungsi tersebut sedikit berbeda. Anda tidak dapat menggunakan keluaran dari Maxima atau ekspresi Euler.

```emt
>povstart(angle=70°,height=50°,zoom=4);
>c=0.1; d=0.1; ...
writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red)));
>povend();
>povstart(angle=25°,height=10°);
>writeln(povsurface("pow(x,2)+pow(y,2)*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));
>povend();
```

Fraktal Menger Sponge (contoh rekursi):

```emt
>function onebox (x,y,z,h) ...
return povbox([x,y,z],[x+h,y+h,z+h],povlook()); endfunction
>function fractal (x,y,z,h,n) ...
if n==1 then writeln(onebox(x,y,z,h)); else
h=h/3; fractal(x,y,z,h,n-1);
fractal(x+2*h,y,z,h,n-1);
fractal(x,y+2*h,z,h,n-1);
fractal(x,y,z+2*h,h,n-1);
fractal(x+2*h,y+2*h,z,h,n-1);
fractal(x+2*h,y,z+2*h,h,n-1);
fractal(x,y+2*h,z+2*h,h,n-1);
fractal(x+2*h,y+2*h,z+2*h,h,n-1);
fractal(x+h,y+h,z+h,h,n-1);
endif; endfunction
>povstart(fade=10,<shadow);
>fractal(-1,-1,-1,2,4);
>povend();
```

---

## Soal Praktik

### Contoh 1: Donat Math (Torus)

**Perintah soal:** Buatlah grafik permukaan tiga dimensi berbentuk donat (torus) menggunakan EMT. Gunakan persamaan parametrik dengan jari-jari utama 1 dan jari-jari tabung 0,35. Tampilkan grafik dengan warna spektrum agar bentuk permukaan terlihat jelas.

Persamaan parametrik torus:

$$ x = (1 + 0.35\cos(u))\cos(v) $$
$$ y = (1 + 0.35\cos(u))\sin(v) $$
$$ z = 0.35\sin(u) $$

dengan $u, v \in [0, 2\pi]$.

```emt
>clg;
>plot3d("(1+0.35*cos(x))*cos(y)","(1+0.35*cos(x))*sin(y)","0.35*sin(x)", ...
xmin=0,xmax=2*pi,ymin=0,ymax=2*pi,scale=1,>spectral):
```

**Interpretasi grafik:** Grafik menghasilkan objek tiga dimensi berbentuk donat atau torus. Objek memiliki lubang di bagian tengah dan permukaan melengkung yang menyambung membentuk lingkaran.

Jari-jari utama sebesar 1 menentukan ukuran lingkaran pusat donat, sedangkan jari-jari tabung sebesar 0,35 menentukan ketebalan donat. Warna spektrum membantu memperlihatkan perbedaan bagian permukaan objek.

### Contoh 2: Dandelin Spheres (Kerucut + Bola)

**Perintah soal:** Buatlah grafik permukaan tiga dimensi berbentuk bola menggunakan persamaan parametrik. Aturlah rentang parameter agar membentuk permukaan bola yang utuh dan gunakan warna spektrum.

```emt
>clg;
>u=linspace(0,1,60)'; v=linspace(0,2*pi,120);
>Rc=2*u/sqrt(3); Xc=Rc*cos(v); Yc=Rc*sin(v); Zc=2*(1-u)+0*v;
>plot3d(Xc,Yc,Zc,scale=1.5,grid=12,color=blue,>hue,title="Dandelin Spheres"):
>h=holding(1);
>t=linspace(0,2*pi,100); p=linspace(-pi/2,pi/2,60)';
>Xs=0.5*cos(t)*cos(p); Ys=0.5*sin(t)*cos(p); Zs=1+0.5*sin(p)+0*t;
>plot3d(Xs,Ys,Zs,scale=1.5,grid=10,color=red,>hue,add=true):
>holding(h);
```

**Interpretasi grafik:** Grafik menunjukkan sebuah kerucut tiga dimensi yang di dalamnya terdapat bola. Bola berada di sepanjang sumbu kerucut dan memiliki ukuran yang disesuaikan sehingga permukaannya menyinggung sisi kerucut.

Konsep Dandelin Spheres digunakan dalam geometri kerucut untuk menjelaskan hubungan antara irisan kerucut dan fokusnya. Dalam visualisasi ini, bola memperlihatkan hubungan geometris antara bola dan permukaan kerucut, sehingga membantu memahami bagaimana irisan kerucut terbentuk.