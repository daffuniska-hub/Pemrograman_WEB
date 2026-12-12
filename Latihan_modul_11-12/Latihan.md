1.	Mengapa deretan card perlu h-100, dan apa fungsi mt-auto pada tombol card? 
    Jawab : 
    - h-100 berfungsi membuat semua card dalam satu baris setinggi card tertinggi supaya terlihat rapi.
    - mt-auto berfungsi mendorong tombol ke bagian bawah card sehingga posisi tombol tetap sejajar meskipun panjang teks setiap card berbeda.

2.	Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya. 
    Jawab :
    1. menekan tombol silang(x)
    2. Menekan tombol yang memiliki atribut data-bs-dismiss="modal"
    3. Mengklik area backdrop atau bagian luar modal
    4. menekan tombol esc pada keyboard

    cara mencegahnya :
       - untuk mengklik bagian luar modal gunakan : data-bs-backdrop="static"
       - untuk tombol esc keyboard gunakan : data-bs-keyboard="false"	 

3. Jelaskan manfaat event.relatedTarget pada event show.bs.modal. 
    Jawab :
    berfungsi untuk mengetahui tombol mana yang membuka modal

4. Apa perbedaan perilaku offcanvas dan offcanvas-lg di layar 375 px dan 1280 px?
    Jawab : 
    - offcanvas: panel tetap menggunakan perilaku offcanvas, baik pada layar kecil maupun layar besar. Panel dapat dibuka dan ditutup.
    - offcanvas-lg: panel menggunakan perilaku offcanvas pada layar di bawah 992 px, tetapi berubah menjadi tampilan biasa atau statis pada layar 992 px ke atas.

5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?
    Jawab : 
    Karena sidebar berfungsi sebagai tempat navigasi untuk berpindah antarhalaman. Dengan memisahkan navigasi dari konten utama, tampilan dashboard menjadi lebih terstruktur dan mudah digunakan.

6. Apa perbedaan event input dan change pada kotak pencarian?
    Jawab : 
    - input: dijalankan setiap kali pengguna mengetik, menghapus, atau menempelkan teks pada kotak pencarian.
    - change: dijalankan ketika nilai input berubah dan pengguna selesai mengubahnya, biasanya setelah kotak kehilangan fokus.

7. Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.
    Jawab : 
    - Toast : Konfirmasi singkat yang tidak menghentikan kerja. Contohnya ketika pengguna berhasil menyimpan data mahasiswa.
    - Alert : Ketika terjadi kesalahan atau kondisi tertentu yang perlu diketahui pengguna. Contohnya ketika Pengguna belum mengisi NIM.
    - Modal : Keputusan yang harus diambil sekarang. Contohnya ketika ingin menghapus data mahasiswa.