Sistem Informasi Kurir adalah aplikasi manajemen data kurir sederhana. Rincian kurir meliputi nomor induk kependudukan (NIK), Nama, Alamat, Nomor Telepon, dan tingkat. Tingkatan kurir terdiri dari 5 tingkat.

## Instalasi
### Aplikasi yang dibutuhkan
* XAMPP Control Panel
* Visual Studio Code
* Command Prompt

### Cara menjalankan aplikasi
* Buat direktori bernama "couriermgmt" dalam folder "htdocs".
* Letakkan semua file Laravel seperti .htaccess dan server.php serta file dan folder lainnya di dalam "couriermgmt".
* Buka CMD dan arahkan work folder ke folder couriermgmt. Pastikan database MySQL sudah diaktifkan.
* Buka PHPMyAdmin dan buat database bernama "couriermgmt".
* Pada CMD, ketik "php artisan migrate".
* Untuk menjalankan pertama kali, buka "localhost/couriermgmt" pada browser.

## Fitur
Fitur-fitur yang ada pada aplikasi ini yaitu fitur lihat daftar kurir, membuat data kurir baru, melihat data kurir, mengedit data kurir dan menghapus data kurir.
### Lihat daftar kurir
Halaman ini digunakan untuk melihat seluruh daftar kurir yang berada di sistem. Data bisa disortir berdasarkan kolom yang tersedia. Di halaman ini juga terdapat akses menuju ke fitur lainnya.
![image](https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/4f665346-003c-4a1f-a0e7-4a23dbfe39bc)
Pengguna juga dapat melakukan filter berdasarkan nama maupun berdasarkan tingkatan.
* Untuk mencari berdasarkan nama, pengguna bisa menggunakan kolom "Cari" yang berada di atas daftar kurir, atau pada address bar browser yaitu dengan menambahkan "?search=" diikuti dengan data yang dicari, dimana apabila melakukan pencarian dengan spasi di address bar tanda spasi harus diganti tanda "+", misal "?search=budi+agung" akan menampilkan data orang yang namanya mengandung kedua kata tersebut (seperti "Budiono Hadi Agung" dan lainnya).
![image](https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/1e7ab589-dfb6-41d1-b946-646cbc8baccd)
* Untuk mencari berdasarkan tingkatan, pengguna bisa menggunakan kolom "Tingkat" yang berada di atas daftar kurir, maupun menggunakan link pada address bar dengan cara menambahkan "?level=" diikuti dengan level apa saja yang akan ditampilkan, dimana apabila lebih dari dua level yang ditampilkan, maka kedua level tersebut harus dipisahkan dengan koma. Misal jika menulis "?level=2,3" akan menampilkan kurir dengan level 2 dan 3.
![image](https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/b8e348de-93cb-4051-96b7-1627f08fb8f2)
* Untuk mencari berdasarkan tingkatan dan nama sekaligus, pengguna bisa mengggabungkan kedua metode di atas dimana kedua metode di atas nantinya dipisahkan dengan tanda "&", misalnya "?search=bu&level=5" maka akan menampilkan kurir dengan tingkatan 5 yang namanya mengandung "bu".
![image](https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/efefbad9-41e6-491a-becd-0bb890ac08b8)
 
### Membuat data kurir baru
Fitur ini digunakan untuk memasukkan data kurir baru. Cara mengaksesnya yaitu dengan menggunakan tombol "Buat baru" yang berada di atas daftar kurir. Tekan tombol Simpan untuk menyimpan data kurir baru.
![image](https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/6f1f372d-a3da-4d19-a649-ac6367cba7fb)
### Melihat data kurir yang sudah ada
Fitur ini digunakan untuk melihat data kurir yang sudah ada. Cara mengaksesnya yaitu dengan menggunakan tombol "LIHAT" yang berada di masing-masing baris pada tabel.
![image](https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/e4412a64-2eac-4db6-b6a3-ea8a0c92bed1)
### Mengedit data kurir yang sudah ada
Fitur ini digunakan untuk mengeditdata kurir yang sudah ada. Cara mengaksesnya yaitu dengan menggunakan tombol "EDIT" yang berada di masing-masing baris pada tabel. Tekan "Perbarui" untuk menyimpan perubahan.
![image](https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/d7bc0a00-d4af-42be-8fbe-49062a496a31)
### Menghapus data kurir yang sudah ada
Apabila sudah tidak dibutuhkan, data kurir yang sudah ada dapat dihapus. Cara menghapusnya yaitu dengan menggunakan tombol "HAPUS" pada halaman utama.

## Hasil pengetesan
### Lihat daftar kurir
* Fitur paginasi sudah bisa berjalan normal.
* Fitur sortir berdasarkan kolom lain sudah bisa berjalan normal.
* Fitur filter berdasarkan nama dan tingkat (level) sudah bisa berjalan normal.

### Membuat data kurir baru
* Pencegahan input dengan karakter selain yang telah ditentukan sudah bisa jalan.
* Fitur menambah data kurir baru sudah berjalan normal.

### Melihat data kurir
* Form penampil rincian kurir sudah dapat berjalan dengan normal.

### Edit data kurir
* Pencegahan input dengan karakter selain yang telah ditentukan sudah bisa jalan.
* Fitur mengedit data kurir sudah berjalan normal.

### Hapus data kurir
* Fitur hapus sudah dapat digunakan, data yang dihapus langsung hilang di database.

## Video demo
Berikut video demo aplikasi beserta percobaan

https://github.com/rezaerlangga3840/couriermgmt/assets/126259479/3621d5f6-eb7f-4c46-ad20-11f0615c036a

