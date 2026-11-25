# Laporan Praktikum Pertemuan 5 — Pemrograman Web 1 
 
Nama  : Daffa Aufa Faa`iz
NIM   : 2510010141 
Kelas : 3A REG TI BJB
 
## Percobaan 1 — Box Model 
(tabel pengamatan 3.3) 

|No|Kondisi|Lebar Kotak A (px)|Lebar Kotak B (px)|
|---|---|---|---|
|1|padding 20px|349.6px|300px| 	 
|2|padding 40px|389.6px |300px|

|No|Kondisi|Jarak judul–paragraf (px)|
|---|---|---|
|3|Block biasa|30px|
|4|Di dalam flex column|50px|

|No|Kondisi .menu a|Latar menimpa teks lain? (ya/tidak)| 
|---|---|---|
|5|inline (bawaan)|tidak| 		 
|6|inline-block|tidak|	 

## Percobaan 2 — Flexbox Lab 
(tabel pengamatan 4.3) 

|No|Properti dan nilai|Pengamatan (tulis dengan kalimat Anda sendiri)|
|---|---|---|
|1|display: flex|tampilan kotak A, B, dan C berubah dari horizontal menjadi vertikal|		
|2|justify-content: space-between|Membuat jarak antar kotak| 	 		
|2|justify-content: space-evenly|membuat jarak kotak seimbang satu sama lain|		
|3|align-items: stretch	vs center|strecth menyesuaikan sesuai batas ukuran kotak sementara center menyesuaikan ukurannya menjadi minimalis dan meratakannya ditengah batas ukuran kotak|	 	
|4|flex-direction: column + justify-content center|column membuat kotaknya kembali menjadi horizontal dan center membuat kotaknya ketengah dengan ukuran yang menyesuaikan batas ukuran kotak|			
|5|8 item × 200 px, nowrap vs wrap|nowarp terlihat seperti membentuk 8 baris kotak sementara dengan warp membentuk 2 baris dan 4 kolom|					
|6|.b { flex-grow: 1 }|membuat kotak .b mengisi sisa kosong dari batas garis kotak dan membuatnya terlihat lebih besar|
|7|Lebar A / B / C (px)|A=200px, B=266.662px, C=533.338px|
|8|.c { order: -1 }|ya urutan nya berubah C menjadi disebelah kiri A dan urutannya menjadi C A B|
|9|.c { margin-left: auto }|memindahkan kotak c ke ujung kanan|
|10|gap: 24px|memberikan jarak sebesar 24px antar kotak|

## Percobaan 3 — Positioning 
(tabel pengamatan 5.3) 

|No|Eksperimen|Pengamatan|
|---|---|---|
|1|Header sticky saat digulir|header(SIAKAD Mini) tetap berada pada posisinya dan tidak terpengaruh/ikut bergerak saat digulir dari atas ke bawah|
|2a|Header fixed tanpa padding-top body|Header menutupi tulisan Percobaan 3-positioning|
|2b|Header fixed dengan padding-top 64px|hasilnya header menjadi sama seperti menggunakan position : sticky|
|3|.notif tanpa position: relative|notifikasi berpindah ke arah kanan pojok paling atas|
|4|.lapis-1	z-index 3, lalu .lapis-2 z-index 5|sepertinya memindahkan posisi urutan lapis|
|5|Header z-index 1|ya dikarenakan langkah 4 sebelumnya lapis 1 dan 2 menutupi header|
|6|Tombol Bantuan di layar 375 px|tombol bantuan tetap berada di bawah sesuai tempatnya saat ukuran menjadi 375px dan saat digulir|

## Percobaan 4 — Dashboard 
![Desktop 1366 px](p4-dashboard/desktop.png) 
![Mobile 375 px](p4-dashboard/mobile.png) 
 
## Jawaban Pertanyaan Analisis
1. Supaya lebarnya tidak berubah ubah
2. Karena cross axis berada pada arah atas bawah, nilai center pada cross axis menempatkan setiap item tepat di tengah-tengah tinggi kontainer .lab, menyisakan ruang kosong yang seimbang di bagian atas dan bawah.
3. lebar B jika flex: 1 adalah 266.662px dengan flex: 1 1 auto adalah 404.013 dan lebar C adalah 395.987 
4. dikarenakan ada position: absolute; di elementnya
5. sticky karena lebih efisien daripada fixed yang kelihatannya harus mengatur lagi letaknya
6. untuk mengisi ruang kosong jadi footer akan tetap dibawah, jika dihapus footer akan ada di atas
 
## Kesimpulan 
kebingungan disaat melihat ukuran kotak yang berubah saat mengubah ukuran kotak yang lain dan apa yang harus dilakukan

