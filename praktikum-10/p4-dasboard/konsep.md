# Jawaban Konsep & Hasil Praktik — Modul Pertemuan 11–12

## A. Jawaban Pertanyaan Konsep

1. **Mengapa deretan card perlu `h-100`, dan apa fungsi `mt-auto` pada tombol card?**
   `h-100` menyamakan tinggi seluruh `.card` dalam satu baris agar sejajar dengan card tertinggi, sedangkan `mt-auto` di dalam wadah flex (`d-flex flex-column`) mendorong tombol ke bagian bawah card sehingga posisi tombol rata meski isi teks berbeda.

2. **Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.**
   Modal dapat ditutup melalui tombol tutup (`data-bs-dismiss="modal"` / tombol `×`), klik *backdrop* (area luar), menekan tombol `Esc`, atau lewat JavaScript (`Modal.getInstance(...).hide()`). Opsi `data-bs-backdrop="static"` mencegah tutup saat klik luar dan `data-bs-keyboard="false"` mencegah tutup dengan tombol `Esc`.

3. **Jelaskan manfaat `event.relatedTarget` pada event `show.bs.modal`.**
   `event.relatedTarget` merujuk pada elemen pemicu (misalnya tombol pada baris tertentu) yang membuka modal, sehingga satu modal dapat dipakai berulang untuk banyak data dengan membaca atribut `data-*` milik tombol yang diklik secara dinamis.

4. **Apa perbedaan perilaku `offcanvas` dan `offcanvas-lg` di layar 375 px dan 1280 px?**
   `offcanvas` selalu tampil sebagai panel geser tersembunyi di semua ukuran layar hingga dibuka, sedangkan `offcanvas-lg` hanya menjadi panel geser di bawah `992 px` (termasuk di `375 px`) dan tampil statis sebagai kolom layout di ukuran `>= 992 px` (termasuk di `1280 px`).

5. **Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?**
   Agar struktur layout terpisah jelas: sidebar khusus untuk navigasi antar-halaman/bagian (`<nav aria-label="Menu utama">`), sedangkan statistik, filter, dan tombol aksi milik halaman berada di area konten utama.

6. **Apa perbedaan event `input` dan `change` pada kotak pencarian?**
   Event `input` berjalan langsung setiap kali nilai berubah (setiap ketikan, hapus, atau *paste*), sedangkan `change` umumnya baru terpicu setelah perubahan nilai selesai dan input kehilangan fokus atau dikonfirmasi.

7. **Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.**
   - **Toast**: Dipakai untuk konfirmasi atau notifikasi singkat yang tidak menghentikan alur kerja pengguna dan hilang sendiri (misalnya: *"Data Rina Aulia tersimpan."* atau *"Data berhasil ditambahkan."*).
   - **Alert**: Dipakai untuk informasi esensial, pengumuman, atau pesan kesalahan/validasi formulir yang menetap di halaman/formulir hingga ditangani atau ditutup (misalnya: *"NIM 2310010099 sudah terdaftar."* atau pengumuman batas pembaruan status mahasiswa).
   - **Modal**: Dipakai untuk dialog fokus yang menghentikan halaman sementara sampai direspons pengguna untuk keputusan yang harus diambil saat itu juga (misalnya: *"Hapus data Rina Aulia?"* sebelum penghapusan data).

----------------------------------------------

## B. Dokumentasi Hasil Praktik (9 Screenshot)

### 1. Tampilan Dashboard Utama
![Tampilan Dashboard Utama](hasilnya/halaman_utama_SIAKAD_Mini.png)

### 2. Menambahkan Mahasiswa Baru
![Menambahkan Mahasiswa Baru](hasilnya/menambahkan_data_mahasiswa.png)

### 3. Berhasil Ditambahkan
![Berhasil Ditambahkan](hasilnya/berhasil_ditambahkan.png)

### 4. Konfirmasi Penghapusan
![Konfirmasi Penghapusan](hasilnya/konfirmasi_hapus.png)

### 5. Berhasil Dihapus
![Berhasil Dihapus](hasilnya/berhasil_dihapus.png)

### 6. Detail Mahasiswa
![Detail Mahasiswa](hasilnya/detail_mahasiswa.png)

### 7. Mencari Mahasiswa Menggunakan Nama
![Mencari Mahasiswa Menggunakan Nama](hasilnya/mencari_nama_mahasiswa.png)

### 8. Mencari Mahasiswa Menggunakan NIM
![Mencari Mahasiswa Menggunakan NIM](hasilnya/mencari_nim_mahasiswa.png)

### 9. Mencari Status Mahasiswa
![Mencari Status Mahasiswa](hasilnya/mencari_status_mahasiswa.png)