1. Mengapa deretan card perlu h-100, dan apa fungsi mt-auto pada tombol card? 
Karena h-100 berfungsi membuat semua card dalam satu baris memiliki tinggi yang sama. Sedangkan mt-auto berfungsi mendorong tombol ke bagian bawah card agar posisi tombol sejajar meskipun panjang teks berbeda.

2. Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya. 
Empat cara menutup modal:
    - Mengklik tombol silang (×).
    - Mengklik tombol dengan atribut data-bs-dismiss="modal".
    - Mengklik area luar modal (backdrop).
    - Menekan tombol Esc pada keyboard.
Opsi yang mencegahnya:
    - data-bs-backdrop="static" mencegah modal tertutup saat area luar diklik.
    - data-bs-keyboard="false" mencegah modal tertutup dengan tombol Esc.

3. Jelaskan manfaat event.relatedTarget pada event show.bs.modal. 
event.relatedTarget berfungsi mengambil tombol yang memicu modal sehingga informasi dari tombol tersebut, seperti nama mahasiswa, dapat ditampilkan secara otomatis di dalam modal.

4. Apa perbedaan perilaku offcanvas dan offcanvas-lg di layar 375 px dan 1280 px? 
    - Offcanvas: Menjadi panel geser pada layar 375 px maupun 1280 px.
    - Offcanvas-lg: Menjadi panel geser pada layar 375 px, sedangkan pada layar 1280 px tampil sebagai bagian layout biasa atau sidebar.

5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi? 
Karena sidebar berfungsi untuk memudahkan pengguna berpindah antarhalaman. Sementara itu, filter, statistik, dan tombol aksi sebaiknya ditempatkan di area konten utama agar dashboard lebih teratur.

6. Apa perbedaan event input dan change pada kotak pencarian? 
    - input: Menjalankan pencarian setiap kali pengguna mengetik atau mengubah isi kotak pencarian.
    - change: Menjalankan perubahan setelah pengguna selesai mengubah nilai input dan perubahan tersebut dikonfirmasi.

7. Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing. 
    - Toast: Digunakan untuk pemberitahuan singkat. Contoh: muncul pesan "Data mahasiswa berhasil disimpan".
    - Alert: Digunakan untuk informasi penting atau kesalahan. Contoh: peringatan "NIM sudah terdaftar".
    - Modal: Digunakan untuk formulir atau konfirmasi tindakan. Contoh: menampilkan formulir tambah mahasiswa atau konfirmasi penghapusan data.