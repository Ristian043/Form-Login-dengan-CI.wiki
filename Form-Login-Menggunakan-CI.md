# Pada kesempatan kali ini saya akan menunjukan bagaimana cara membuat Form Login menggunakan CI.
## Namun pertama-tama CI itu apa?
### CodeIgniter (CI) merupakan framework yang digunakan untuk membangun aplikasi web menggunakan PHP.
## Mengapa menggunakan framework CI?
### Yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka yang sederhana dan struktur logis untuk mengakses pustaka.
## setelah mengetahui CI dan tujuan penggunaannya, kita lanjut ke proses pembuatan Form Login

# Instalasi CodeIgniter4
## 1. pertama kita download CI 4 pada website https://codeigniter.com/download
### ![tw](https://user-images.githubusercontent.com/62328072/87059988-2b5fad80-c234-11ea-8fca-c4e7c7affd2b.JPG)
## 2. selanjutnya setelah download selesai kita extract, kemudian kita pindahkan atau copy paste ke xampp htdocs, dan kita ubah namanya menjadi login_form
### ![twcl](https://user-images.githubusercontent.com/62328072/87099246-751bb880-c273-11ea-9b53-8ffda2c23cbb.png)
### ![twci](https://user-images.githubusercontent.com/62328072/87099271-849b0180-c273-11ea-9f59-8eab84580126.png)
## 3. kemudian kita tes install dengan Command Prompt atau cmd dengan tekan "Windows+R" lalu ketik "cmd" maka layar cmd akan muncul
### ![tesinstall](https://user-images.githubusercontent.com/62328072/87100648-2d972b80-c277-11ea-84ed-50daecf3ecff.png)
### lalu pada tampilan cmd kita ketik menuju lokasi dimana kita menyimpan file kita tadi "cd c:\xampp\htdocs\login_form", kemudian ketik "c:\xampp\php\php spark serve" untuk tes apakah sudah terinstall dan menghidupkan server lokal untuk aplikasi.
### ![tesinstall](https://user-images.githubusercontent.com/62328072/87100391-7bf7fa80-c276-11ea-9d36-534f9d92db46.png)
### selanjutnya ketik"http://localhost:8080" pada browser
### dan hasilnya:
### ![tesinstall](https://user-images.githubusercontent.com/62328072/87101170-8d420680-c278-11ea-8de4-4136cb7057d3.png)

# Database
## tahap selanjutnya membuat database di sql dengan nama praktikum dan tabel nya user
### ![database2](https://user-images.githubusercontent.com/62328072/87149385-4d137000-c2da-11ea-8613-a17f4b16d6fe.JPG)
## kemudian sekalian kita isi menjadi sedemikian rupa:
### ![database](https://user-images.githubusercontent.com/62328072/87149389-4f75ca00-c2da-11ea-8c70-854e065e4af6.JPG)

## Setelah 2 bahan telah tersedia kini kita akan mulai membuat login form nya

# Konfigurasi database
### pada file Database.php yang berlokasi di "C:\xampp\htdocs\login_form\app\Config\Database.php"
### kita akan mengisi konfigurasi untuk koneksi ke database. Pada kali ini saya menggunakan database mysql yang terpaket di dalam aplikasi XAMPP.
### Hostname   : secara default menggunakan localhost karena di sini kita menggunakan database mysql dari aplikasi xampp yang terinstal di computer local.
### Username   : pada username database mysql dari aplikasi xampp adalah root.
### Password    : secara default ini bisa dikosongi.
### Database    : ini kita isi dengan nama database yang telah kita buat untuk aplikasi ini yaitu "praktikum".
### ![DBphp](https://user-images.githubusercontent.com/62328072/87149879-40dbe280-c2db-11ea-9c4c-d13fd11a7a7f.JPG)

# Membuat Controller
## Controller berguna sebagai perantara antara Model, View dan berbagai resources yang dibutuhkan untuk memproses HTTP Request dan mengenerate sebuah web page.
## file login.php
### ![loginphp](https://user-images.githubusercontent.com/62328072/87150948-2f93d580-c2dd-11ea-8563-ae0ef890882c.png)
### ![loginphp2](https://user-images.githubusercontent.com/62328072/87150953-328ec600-c2dd-11ea-884f-ad4562ecec2e.JPG)
## file user.php
### ![user](https://user-images.githubusercontent.com/62328072/87151069-6538be80-c2dd-11ea-8c19-3d4bdb6b5f13.JPG)

# Membuat Model
## selanjutnya kita akan membuat file M_user.php sebagai struktur data untuk login pengguna
### ![Modeluser](https://user-images.githubusercontent.com/62328072/87151221-a92bc380-c2dd-11ea-8b9f-68aa0080c1ba.JPG)

# Membuat Views
## Folder Views berfungsi memuat berbagai macam file yang tujuan utamanya sebagai tampilan bagi pengguna.
Lalu pada folder Views yang berlokasi di C:\xampp\htdocs\login_form\app\Views kita tambahkan dua buah file php untuk user_form.php dan user_view.php

## file user_form.php
### ![uf](https://user-images.githubusercontent.com/62328072/87151770-a382ad80-c2de-11ea-9bf6-ba71816433a1.png)
### ![uf2](https://user-images.githubusercontent.com/62328072/87151774-a5e50780-c2de-11ea-8cb0-02b7d1bdfae8.png)
### ![uf3](https://user-images.githubusercontent.com/62328072/87151776-a7163480-c2de-11ea-9b97-4d4c771fda52.png)

# file user_view.php
### ![uv](https://user-images.githubusercontent.com/62328072/87152071-36234c80-c2df-11ea-86b9-f6ace60cc147.png)

# Hasil
## pada tampilan http://localhost:8080/login
### ![hasil1](https://user-images.githubusercontent.com/62328072/87152764-7e8f3a00-c2e0-11ea-89f7-e8f509ec5cb6.png)
## bila saya tidak memasukkan email dan password hasilnya sebagai berikut:
### ![hasil2](https://user-images.githubusercontent.com/62328072/87152889-b7c7aa00-c2e0-11ea-935e-b2a5c7383a33.png)
## bila saya memasukkan data asing atau data yang belum terdaftar dalam database
### ![hasil3](https://user-images.githubusercontent.com/62328072/87153169-3ae90000-c2e1-11ea-84c3-24a7c2aaadfd.png)
## hasilnya
### ![hasil4](https://user-images.githubusercontent.com/62328072/87153339-84d1e600-c2e1-11ea-9df6-29053fdcde98.png)
## bila data email tidak sesuai dengan formatnya
### ![hasil5](https://user-images.githubusercontent.com/62328072/87153547-ded2ab80-c2e1-11ea-896c-ad8a440bedec.png)
## bila saya isi dengan data yang sudah terdaftar di database
### ![hasil6](https://user-images.githubusercontent.com/62328072/87153755-2ce7af00-c2e2-11ea-96e0-32a51de74748.png)
## hasilnya
### ![hasil7](https://user-images.githubusercontent.com/62328072/87153911-71734a80-c2e2-11ea-9908-b42265428c90.png)
## dan saat kita klik logout kembali ke layar awal
### ![hasil8](https://user-images.githubusercontent.com/62328072/87153916-733d0e00-c2e2-11ea-9400-4b01646f966e.png)

# cara upload ke github
### ![up1](https://user-images.githubusercontent.com/62328072/87154789-06c30e80-c2e4-11ea-90bc-55a70c49f5d1.png)
## lalu akan muncul tampilan Command line, kita isi:
### ![up2](https://user-images.githubusercontent.com/62328072/87156496-f2ccdc00-c2e6-11ea-8d53-7d4cf71429bc.png)
### ![up3](https://user-images.githubusercontent.com/62328072/87156501-f6606300-c2e6-11ea-80b8-c4cb87e6037d.png)
### ![up4](https://user-images.githubusercontent.com/62328072/87156504-f6f8f980-c2e6-11ea-8262-d25f3fae96d6.png)
