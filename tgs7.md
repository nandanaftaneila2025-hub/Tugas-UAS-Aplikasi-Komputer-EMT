# Visualisasi dan Perhitungan Geometri dengan EMT
### Tugas Aplikom 7
**Nanda — 25030630013**

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk visualisasi dan perhitungan geometri tersebut disimpan di dalam file program `"geometry.e"`, sehingga file tersebut harus dipanggil sebelum menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.

```emt
>load geometry
% Numerical and symbolic geometry.
```

---

## 1. Fungsi-fungsi Geometri

### Fungsi-fungsi untuk Menggambar Objek Geometri

- **defaultd := textheight()*1.5:** nilai asli untuk parameter $d$
- **setPlotRange(x1,x2,y1,y2):** menentukan rentang $x$ dan $y$ pada bidang koordinat
- **setPlotRange(r):** pusat bidang koordinat $(0,0)$ dan batas-batas sumbu-$x$ dan $y$ adalah $-r$ s.d. $r$
- **plotPoint(P, "P"):** menggambar titik $P$ dan diberi label "P"
- **plotSegment(A,B, "AB", d):** menggambar ruas garis $AB$, diberi label "AB" sejauh $d$
- **plotLine(g, "g", d):** menggambar garis $g$ diberi label "g" sejauh $d$
- **plotCircle(c, "c", v, d):** Menggambar lingkaran $c$ dan diberi label "c"
- **plotLabel(label, P, V, d):** menuliskan label pada posisi $P$

### Fungsi-fungsi Geometri Analitik (numerik maupun simbolik)

- **turn(v, phi):** memutar vektor $v$ sejauh $\phi$
- **turnLeft(v):** memutar vektor $v$ ke kiri
- **turnRight(v):** memutar vektor $v$ ke kanan
- **normalize(v):** normal vektor $v$
- **crossProduct(v, w):** hasil kali silang vektor $v$ dan $w$.
- **lineThrough(A, B):** garis melalui $A$ dan $B$, hasilnya $[a,b,c]$ s.d. $ax+by=c$.
- **lineWithDirection(A,v):** garis melalui $A$ searah vektor $v$
- **getLineDirection(g):** vektor arah (gradien) garis $g$
- **getNormal(g):** vektor normal (tegak lurus) garis $g$
- **getPointOnLine(g):** titik pada garis $g$
- **perpendicular(A, g):** garis melalui $A$ tegak lurus garis $g$
- **parallel(A, g):** garis melalui $A$ sejajar garis $g$
- **lineIntersection(g, h):** titik potong garis $g$ dan $h$
- **projectToLine(A, g):** proyeksi titik $A$ pada garis $g$
- **distance(A, B):** jarak titik $A$ dan $B$
- **distanceSquared(A, B):** kuadrat jarak $A$ dan $B$
- **quadrance(A, B):** kuadrat jarak $A$ dan $B$
- **areaTriangle(A, B, C):** luas segitiga $ABC$
- **computeAngle(A, B, C):** besar sudut $\angle ABC$
- **angleBisector(A, B, C):** garis bagi sudut $\angle ABC$
- **circleWithCenter(A, r):** lingkaran dengan pusat $A$ dan jari-jari $r$
- **getCircleCenter(c):** pusat lingkaran $c$
- **getCircleRadius(c):** jari-jari lingkaran $c$
- **circleThrough(A,B,C):** lingkaran melalui $A$, $B$, $C$
- **middlePerpendicular(A, B):** titik tengah $AB$
- **lineCircleIntersections(g, c):** titik potong garis $g$ dan lingkaran $c$
- **circleCircleIntersections(c1, c2):** titik potong lingkaran $c1$ dan $c2$
- **planeThrough(A, B, C):** bidang melalui titik $A$, $B$, $C$

### Fungsi-fungsi Khusus Untuk Geometri Simbolik

- **getLineEquation(g,x,y):** persamaan garis $g$ dinyatakan dalam $x$ dan $y$
- **getHesseForm(g,x,y,A):** bentuk Hesse garis $g$ dinyatakan dalam $x$ dan $y$ dengan titik $A$ pada sisi positif (kanan/atas) garis
- **quad(A,B):** kuadrat jarak $AB$
- **spread(a,b,c):** Spread segitiga dengan panjang sisi-sisi $a,b,c$, yakni $\sin(\alpha)^2$ dengan $\alpha$ sudut yang menghadap sisi $a$.
- **crosslaw(a,b,c,sa):** persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi $a,b,c$.
- **triplespread(sa,sb,sc):** persamaan 3 spread $sa,sb,sc$ yang membentuk suatu segitiga
- **doublespread(sa):** Spread sudut rangkap Spread $2\phi$, dengan $sa=\sin(\phi)^2$ spread $\alpha$.

---

## 2. Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan bidang koordinat yang baru.

```emt
>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru
```

Sekarang tentukan tiga titik dan plot titik-titik tersebut.

```emt
>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik
>B=[0,1]; plotPoint(B,"B");
>C=[2,2]; plotPoint(C,"C");
```

Lalu tiga segmen.

```emt
>plotSegment(A,B,"c"); // c=AB
>plotSegment(B,C,"a"); // a=BC
>plotSegment(A,C,"b"); // b=AC
```

Fungsi geometri mencakup fungsi untuk membuat garis dan lingkaran. Format untuk garis adalah $[a,b,c]$, yang merepresentasikan garis dengan persamaan $ax+by=c$.

```emt
>lineThrough(B,C) // garis yang melalui B dan C
% [-1, 2, 2]
```

Hitung garis tegak lurus yang melalui $A$ pada $BC$.

```emt
>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A
```

Dan titik potongnya dengan $BC$.

```emt
>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC
>plotPoint(D,value=1); // koordinat D ditampilkan
>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot
```

Hitung luas $ABC$:

$$ L = \frac{AD \times BC}{2} $$

```emt
>norm(A-D)*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)
% 1.5
```

Bandingkan dengan rumus determinan.

```emt
>areaTriangle(A,B,C) // hitung luas segitiga langsung dengan fungsi
% 1.5
```

Cara lain menghitung luas segitiga $ABC$:

```emt
>distance(A,D)*distance(B,C)/2
% 1.5
```

The angle at $C$.

```emt
>degprint(computeAngle(B,C,A))
% 36°52'11.63''
```

Sekarang lingkaran luar segitiga.

```emt
>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC
>R=getCircleRadius(c); // jari-jari lingkaran luar
>O=getCircleCenter(c); // titik pusat lingkaran c
>plotPoint(O,"O"); // gambar titik "O"
>plotCircle(c,"Lingkaran luar segitiga ABC"):
```

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.

```emt
>O, R
% [1.16667, 1.16667]
% 1.17851130198
```

Sekarang akan digambar lingkaran dalam segitiga $ABC$. Titik pusat lingkaran dalam adalah titik potong garis-garis bagi sudut.

```emt
>l=angleBisector(A,C,B); // garis bagi <ACB
>g=angleBisector(C,A,B); // garis bagi <CAB
>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut
% [0.86038, 0.86038]
```

Tambahkan semuanya ke plot.

```emt
>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut
>plotPoint(P,"P"); // gambar titik potongnya
>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam
% 0.509653732104
>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam
```

Gambar lengkap dengan titik-titik singgung:

```emt
>setPlotRange(-0.3,2.3,-0.3,2.3);
>A=[1,0];
>B=[0,1];
>C=[2,2];
>I=[0.86038,0.86038];
>T1=[0.5,0.5];
>T2=[1.31623,0.63246];
>T3=[0.63246,1.31623];
>plotPoint(A,"A");
>plotPoint(B,"B");
>plotPoint(C,"C");
>plotPoint(I,"I");
>plotPoint(T1,"T1");
>plotPoint(T2,"T2");
>plotPoint(T3,"T3");
>plotSegment(A,B,"AB");
>plotSegment(B,C,"BC");
>plotSegment(A,C,"AC");
>plotSegment(T1,T2,"");
>plotSegment(T2,T3,"");
>plotSegment(T3,T1,"");
>plotSegment(I,T1,"r");
>plotSegment(I,T2,"r");
>plotSegment(I,T3,"r");
>plotSegment(C,I,"CI"):
```

```emt
>help plotCircle
% plotCircle is an Euler function. function plotCircle (c, name, v, d)
% Default for name : default
% Default for v : [1, -1]
% Default for d : 36
% Function in file : geometry
% Plot a circle.
% The label will attach to the circle in direction v (default is lower right).
```

### Latihan (jawaban di atas)

- Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga $ABC$.
- Gambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut. Merupakan segitiga apakah itu?
- Hitung luas segitiga tersebut.
- Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik pusat lingkaran dalam.
- Gambar jari-jari lingkaran dalam.
- Hitung luas lingkaran luar dan luas lingkaran dalam segitiga $ABC$. Adakah hubungan antara luas kedua lingkaran tersebut dengan luas segitiga $ABC$?

Luas lingkaran luar dan dalam:

$$ L_{\text{luar}} = \pi R^2 = \pi (1.1785)^2 \approx 4.363 $$
$$ L_{\text{dalam}} = \pi r^2 = \pi (0.5097)^2 \approx 0.816 $$

dengan luas segitiga $ABC = 1.5$.

---

## 3. Contoh 2: Geometri Simbolik

Kita dapat menghitung geometri eksak dan simbolik menggunakan Maxima.

Berkas `geometry.e` menyediakan fungsi yang sama (dan lebih banyak) di Maxima. Namun, kita dapat menggunakan komputasi simbolik sekarang.

```emt
>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C
```

Fungsi untuk garis dan lingkaran bekerja seperti fungsi Euler, tetapi menyediakan komputasi simbolik.

```emt
>c &= lineThrough(B,C) // c=BC
% [-1, 2, 2]
```

Kita bisa mendapatkan persamaan garis dengan mudah.

```emt
>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c
% -x + 2y = 2  ->  y = (x+2)/2
>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui (x1,y1) dan (x2,y2)
>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1,y1)
>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC
% [2, 1, 2]
>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h
% [2/5, 6/5]
>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC
>$distance(A,Q) // jarak AQ
>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C
>r &= getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari
>$computeAngle(A,C,B) // nilai <ACB
>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB
>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut
>P() // hasilnya sama dengan perhitungan sebelumnya
% [0.86038, 0.86038]
```

---

## 4. Memotongkan Garis dan Lingkaran

Tentu saja, kita juga bisa memotongkan garis dengan lingkaran, dan lingkaran dengan lingkaran.

```emt
>A &:= [1,0]; c=circleWithCenter(A,4);
>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);
>setPlotRange(5); plotCircle(c); plotLine(l);
```

Titik potong garis dengan lingkaran mengembalikan dua titik dan jumlah titik potongnya.

```emt
>lineCircleIntersections(l,c)
% Dua titik potong, misal P1 dan P2
>plotPoint(P1,"P1"); plotPoint(P2,"P2"):
```

Titik potong dua lingkaran:

```emt
>c1=circleWithCenter([0,0],2); c2=circleWithCenter([2,0],2);
>circleCircleIntersections(c1,c2)
>setPlotRange(3); plotCircle(c1); plotCircle(c2):
```

---

## 5. Contoh Lain: Bola Dandelin (Dandelin Spheres)

Pertama, kita hitung jari-jari bola-bola tersebut.

Jika Anda memperhatikan gambar di bawah, Anda akan melihat bahwa kita memerlukan dua lingkaran yang bersinggungan dengan dua garis pembentuk kerucut, serta satu garis yang membentuk bidang pemotong kerucut tersebut.

Untuk keperluan ini, kita menggunakan file `geometry.e` dari Euler.

```emt
>load geometry;
```

Pertama, dua garis yang membentuk kerucut tersebut.

```emt
>g1 &= lineThrough([0,0],[1,a])
% [-a, 1, 0]
>g2 &= lineThrough([0,0],[-1,a])
% [-a, -1, 0]
```

Lalu garis ketiga.

```emt
>g &= lineThrough([-1,0],[1,1])
% [-1, 2, 1]
```

Kita memetakan semuanya sejauh ini.

```emt
>setPlotRange(-1,1,0,2);
>color(black); plotLine(g(),"")
>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):
```

Sekarang kita ambil suatu titik sembarang pada sumbu $y$.

```emt
>P &= [0,u]
% [0, u]
```

Hitung jarak ke $g1$.

```emt
>d1 &= distance(P,projectToLine(P,g1)); $d1
```

Hitung jarak ke $g$.

```emt
>d &= distance(P,projectToLine(P,g)); $d
```

Dan temukan titik-titik pusat dari kedua lingkaran tersebut, di mana jarak-jaraknya sama.

```emt
>sol &= solve(d1^2=d^2,u); $sol
% Terdapat dua solusi.
% Kami mengevaluasi solusi-solusi simbolis tersebut,
% lalu menemukan kedua titik pusat serta kedua jaraknya.
>u := sol()
% [0.333333, 1]
>dd := d()
% [0.149071, 0.447214]
```

Gambarkan lingkaran-lingkaran tersebut ke dalam gambar.

```emt
>color(red);
>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");
>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");
>insimg;
```

### Membuat Plot dengan Povray

Selanjutnya, kita membuat plot untuk semuanya menggunakan Povray. Perlu dicatat bahwa Anda dapat mengubah perintah apa pun dalam rangkaian perintah Povray berikut, lalu menjalankan ulang seluruh perintah tersebut dengan menekan Shift-Return.

Pertama, kita memuat fungsi-fungsi Povray.

```emt
>load povray;
>defaultpovray="C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe"
```

Kami menyiapkan latar tersebut dengan tepat.

```emt
>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);
```

Selanjutnya, kita menuliskan kedua bola tersebut ke dalam berkas Povray.

```emt
>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
```

Dan kerucut itu, transparan.

```emt
>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
```

Kami membuat bidang yang dibatasi pada kerucut tersebut.

```emt
>gp=g();
>pc=povcone([0,0,0],0,[0,0,a],1,"");
>vp=[gp[1],0,gp[2]]; dp=gp[3];
>writeln(povplane(vp,dp,povlook(blue,0.5),pc));
```

Sekarang kita menentukan dua titik pada lingkaran-lingkaran tersebut, yakni tempat bola-bola bersinggungan dengan kerucut.

```emt
>function turnz(v) := return [-v[2],v[1],v[3]]
>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
>writeln(povpoint(P1,povlook(yellow)));
>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
>writeln(povpoint(P2,povlook(yellow)));
```

Kemudian, kita tentukan dua titik tempat bola-bola tersebut bersentuhan dengan bidang. Titik-titik ini merupakan fokus dari elips tersebut.

```emt
>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
>writeln(povpoint(P3,povlook(yellow)));
>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
>writeln(povpoint(P4,povlook(yellow)));
```

Selanjutnya, kita hitung perpotongan antara $P1P2$ dengan bidang tersebut.

```emt
>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
>writeln(povpoint(P5,povlook(yellow)));
```

Kita menghubungkan titik-titik tersebut dengan segmen garis.

```emt
>writeln(povsegment(P1,P2,povlook(yellow)));
>writeln(povsegment(P5,P3,povlook(yellow)));
>writeln(povsegment(P5,P4,povlook(yellow)));
```

Kini kita membuat pita berwarna abu-abu, di bagian tempat bola-bola tersebut bersentuhan dengan kerucut.

```emt
>pcw=povcone([0,0,0],0,[0,0,a],1.01);
>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
>writeln(povintersection([pcw,pc1],povlook(gray)));
>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
>writeln(povintersection([pcw,pc2],povlook(gray)));
```

Jalankan program Povray.

```emt
>povend();
```

Untuk mendapatkan Anaglyph dari ini, kita perlu memasukkan semuanya ke dalam sebuah fungsi adegan. Fungsi ini nantinya akan digunakan dua kali.

```emt
>function scene () ...
global a,u,dd,g,g1,defaultpointsize;
writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
gp=g(); pc=povcone([0,0,0],0,[0,0,a],1,"");
vp=[gp[1],0,gp[2]]; dp=gp[3];
writeln(povplane(vp,dp,povlook(blue,0.5),pc));
P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
writeln(povpoint(P1,povlook(yellow)));
P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
writeln(povpoint(P2,povlook(yellow)));
P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
writeln(povpoint(P3,povlook(yellow)));
P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
writeln(povpoint(P4,povlook(yellow)));
t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
writeln(povpoint(P5,povlook(yellow)));
writeln(povsegment(P1,P2,povlook(yellow)));
writeln(povsegment(P5,P3,povlook(yellow)));
writeln(povsegment(P5,P4,povlook(yellow)));
pcw=povcone([0,0,0],0,[0,0,a],1.01);
pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
writeln(povintersection([pcw,pc1],povlook(gray)));
pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
writeln(povintersection([pcw,pc2],povlook(gray)));
endfunction
```

Anda memerlukan kacamata merah/sian untuk menikmati efek berikut.

```emt
>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);
```

---

## 6. Contoh 8: Geometri Bumi

Dalam buku catatan (notebook) ini, kita akan melakukan beberapa perhitungan bola (sferis). Fungsi-fungsi yang diperlukan terdapat dalam berkas `"spherical.e"` di dalam folder contoh. Kita perlu memuat berkas tersebut terlebih dahulu.

```emt
>load "spherical.e";
```

Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua koordinat dalam satuan radian (utara dan timur; nilai negatif digunakan untuk selatan dan barat). Berikut adalah koordinat untuk Kampus FMIPA UNY.

```emt
>FMIPA=[rad(-7,-46.467),rad(110,23.05)]
% [-0.13569, 1.92657]
```

Anda dapat mencetak posisi ini dengan `sposprint` (pencetakan posisi bola).

```emt
>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY
% S 7°46.467' E 110°23.050'
```

Mari kita tambahkan dua kota lagi, Solo dan Semarang.

```emt
>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];
>sposprint(Solo), sposprint(Semarang),
% S 7°34.333' E 110°49.683'
% S 6°59.050' E 110°24.533'
```

Pertama, kita menghitung vektor dari satu titik ke titik lainnya pada bola ideal. Vektor ini dinyatakan sebagai [arah, jarak] dalam satuan radian. Untuk menghitung jarak di permukaan bumi, kita mengalikannya dengan jari-jari bumi pada garis lintang $7^{\circ}$.

```emt
>br=svector(FMIPA,Solo); degprint(br[1]), br[2]*rearth(7°)
% 65°20'26.60''
% 53.8945384608 km  // perkiraan jarak FMIPA-Solo
```

Ini adalah pendekatan yang cukup baik. Rutinitas-rutinitas berikut menggunakan pendekatan yang bahkan lebih baik. Untuk jarak sedekat itu, hasilnya hampir sama.

```emt
>esdist(FMIPA,Semarang) // perkiraan jarak FMIPA-Semarang dalam km
```

Terdapat fungsi untuk penentuan arah (heading) yang memperhitungkan bentuk elips bumi. Sekali lagi, kami melakukan pencetakan dengan cara yang canggih.

```emt
>sdegprint(esdir(FMIPA,Solo))
% 65.34°
```

Sudut suatu segitiga pada bola melebihi $180^{\circ}$.

```emt
>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)
% 180°0'10.77''
```

Ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk segitiga berukuran kecil, metode ini tidak akurat karena adanya galat pengurangan dalam $\text{asum}-\pi$.

```emt
>(asum-pi)*rearth(48°)^2 // perkiraan luas segitiga FMIPA-Solo-Semarang dalam km^2
```

Terdapat fungsi untuk keperluan ini, yang menggunakan garis lintang rata-rata dari segitiga tersebut untuk menghitung jari-jari bumi, serta menangani galat pembulatan untuk segitiga yang berukuran sangat kecil.

```emt
>esarea(Solo,FMIPA,Semarang) // perkiraan yang sama dengan fungsi esarea()
% 2123.64310526 km^2
```

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor memuat arah dan jarak, keduanya dalam satuan radian. Untuk mendapatkan vektor, kita menggunakan `svector`. Untuk menambahkan vektor ke suatu posisi, kita menggunakan `saddvector`.

```emt
>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),
% S 7°34.333' E 110°49.683'
% S 7°34.333' E 110°49.683'
```

Fungsi-fungsi ini mengasumsikan bola yang ideal. Begitu pula di Bumi.

```emt
>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),
% S 7°34.333' E 110°49.683'
% S 7°34.333' E 110°49.683'
```

Let us turn to a larger example, Tugu Jogja dan Monas Jakarta (menggunakan Google Earth untuk mencari koordinatnya).

```emt
>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];
>sposprint(Tugu), sposprint(Monas)
% S 7°46.998' E 110°21.966'
% S 6°10.500' E 106°48.717'
```

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan perkiraan yang cukup akurat.

```emt
>esdist(Tugu,Monas) // perkiraan jarak Tugu Jogja - Monas Jakarta dalam km
```

Arah (heading) tersebut sama dengan yang dihitung di Google Earth.

```emt
>degprint(esdir(Tugu,Monas))
% 294°17'2.85''
```

Akan tetapi, kita tidak lagi memperoleh posisi target yang tepat jika kita menambahkan arah (heading) dan jarak ke posisi awal. Hal ini dikarenakan kita tidak menghitung fungsi kebalikannya secara eksak, melainkan menggunakan pendekatan untuk jari-jari bumi di sepanjang lintasan tersebut.

```emt
>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))
% S 6°10.500' E 106°48.717'
```

Namun, kesalahannya tidak besar.

```emt
>sposprint(Monas),
% S 6°10.500' E 106°48.717'
```

Tentu saja, kita tidak bisa berlayar dengan arah yang sama dari satu tujuan ke tujuan lain jika kita ingin menempuh jalur terpendek. Bayangkan Anda terbang ke arah timur laut (NE) dari titik mana pun di bumi; Anda justru akan bergerak melingkar menuju kutub utara. Jalur lingkaran besar (great circle) tidak mengikuti arah yang konstan!

Perhitungan berikut menunjukkan bahwa kita akan melenceng jauh dari tujuan yang seharusnya jika kita mempertahankan arah yang sama selama perjalanan.

```emt
>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);
```

Sekarang kita tambahkan 10 kali sepersepuluh dari jarak tersebut, dengan menggunakan arah menuju Monas yang kita peroleh di Tugu.

```emt
>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;
```

Hasilnya masih jauh.

```emt
>sposprint(p), skmprint(esdist(p,Monas))
% S 6°11.250' E 106°48.372'  1.529 km
```

Sebagai contoh lain, mari kita ambil dua titik di bumi yang berada pada garis lintang yang sama.

```emt
>P1=[30°,10°]; P2=[30°,50°];
```

Jalur terpendek dari $P1$ ke $P2$ bukanlah lingkaran garis lintang $30^{\circ}$, melainkan jalur yang lebih pendek yang dimulai $10^{\circ}$ lebih jauh ke utara di titik $P1$.

```emt
>sdegprint(esdir(P1,P2))
% 79.69°
```

Namun, jika kita mengikuti pembacaan kompas ini, kita akan bergerak melingkar menuju kutub utara! Jadi, kita harus menyesuaikan arah perjalanan kita di tengah jalan. Sebagai perkiraan kasar, kita melakukan penyesuaian tersebut pada jarak $1/10$ dari total jarak tempuh.

```emt
>p=P1; dist=esdist(P1,P2); ...
loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;
% 79.69°
% 81.67°
% 83.71°
% 85.78°
% 87.89°
% 90.00°
% 92.12°
% 94.22°
% 96.29°
% 98.33°
```

Jarak-jaraknya tidak tepat, karena akan muncul sedikit kesalahan jika kita mengikuti arah yang sama terlalu lama.

```emt
>skmprint(esdist(p,P2))
% 0.203 km
```

Kita memperoleh perkiraan yang cukup akurat jika kita menyesuaikan arah perjalanan setelah menempuh setiap $1/100$ dari total jarak antara Tugu dan Monas.

```emt
>p=Tugu; dist=esdist(Tugu,Monas); ...
loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;
>skmprint(esdist(p,Monas))
% 0.000 km
```

Untuk keperluan navigasi, kita bisa mendapatkan rangkaian posisi GPS di sepanjang lingkaran besar (great circle) menuju Monas dengan menggunakan fungsi `navigate`.

```emt
>load spherical; v=navigate(Tugu,Monas,10); ...
loop 1 to rows(v); sposprint(v[#]), end;
% S 7°46.998' E 110°21.966'
% S 7°37.422' E 110°0.573'
% S 7°27.829' E 109°39.196'
% S 7°18.219' E 109°17.834'
% S 7°8.592' E 108°56.488'
% S 6°58.948' E 108°35.157'
% S 6°49.289' E 108°13.841'
% S 6°39.614' E 107°52.539'
% S 6°29.924' E 107°31.251'
% S 6°20.219' E 107°9.977'
% S 6°10.500' E 106°48.717'
```

Kami menulis sebuah fungsi yang memplot bumi, kedua posisi tersebut, serta posisi-posisi di antaranya.

```emt
>function testplot ... useglobal;
plotearth;
plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas"); plotposline(v);
endfunction
```

Sekarang, petakan semuanya.

```emt
>plot3d("testplot",angle=25, height=6,>own,>user,zoom=4):
```

Atau gunakan plot3d untuk mendapatkan tampilan anaglif darinya. Tampilan ini akan terlihat sangat bagus jika dilihat dengan kacamata merah/sian.

```emt
>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):
```

---

## Latihan

**1. Gambarlah segi-$n$ beraturan** jika diketahui titik pusat $O$, $n$, dan jarak titik pusat ke titik-titik sudut segi-$n$ tersebut (jari-jari lingkaran luar segi-$n$), $r$.

Petunjuk:

- Besar sudut pusat yang menghadap masing-masing sisi segi-$n$ adalah $(360/n)^{\circ}$.
- Titik-titik sudut segi-$n$ merupakan perpotongan lingkaran luar segi-$n$ dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar kelipatan $(360/n)^{\circ}$.
- Untuk $n$ ganjil, pilih salah satu titik sudut adalah di atas.
- Untuk $n$ genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.
- Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.

```emt
>function segin(n,r) ...
O=[0,0]; setPlotRange(r+0.5);
for k=0 to n-1; phi=90°+k*360°/n; P=O+r*[cos(phi),sin(phi)]; plotPoint(P,""); end;
endfunction
>segin(5,2):
>segin(6,2):
>segin(7,2):
```

**2. Gambarlah suatu parabola** yang melalui 3 titik yang diketahui. Petunjuk: Misalkan persamaan parabolanya $y=ax^2+bx+c$. Substitusikan koordinat titik-titik yang diketahui ke persamaan tersebut. Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai $a$, $b$, $c$.

```emt
>A=[-1,1]; B=[0,0]; C=[1,1];
% SPL: a-b+c=1, c=0, a+b+c=1 -> a=1, b=0, c=0
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");
>plot2d("x^2",-2,2):
```

**3. Gambarlah suatu segi-4** yang diketahui keempat titik sudutnya, misalnya $A$, $B$, $C$, $D$. Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (sisinya-sisinya merupakan garis singgung lingkaran yang sama yakni lingkaran dalam segi-4 tersebut).

Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis bagi sudutnya bertemu di satu titik.

Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar lingkaran dalamnya.

```emt
>A=[0,0]; B=[2,0]; C=[2,2]; D=[0,2];
>plotSegment(A,B); plotSegment(B,C); plotSegment(C,D); plotSegment(D,A):
>l1=angleBisector(D,A,B); l2=angleBisector(A,B,C);
>l3=angleBisector(B,C,D); l4=angleBisector(C,D,A);
>P=lineIntersection(l1,l2);
>plotPoint(P,"P");
>plotCircle(circleWithCenter(P,1),"Lingkaran dalam"):
```