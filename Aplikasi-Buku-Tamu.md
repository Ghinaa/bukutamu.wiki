_Assalammu'alaikum Wr. Wb_

Tahap pertama adalah membuat aplikasi angular. Melalui terminal, jalankan perintah berikut:
ng new bukutamu
![1](https://user-images.githubusercontent.com/62321231/88673767-dded9800-d09d-11ea-9da4-5f9b5ee425bc.png)

Pastikan perangkat Anda terhubung internet saat melakukan instalasi. Gambar diatas menunjukkan bahwa saat insalasi, kita juga membuat file untuk mengatur router. Itulah fokus pembasan pada materi ini.
Setelah selesai pembuatan aplikasi jalankan perintah berikut untuk masuk ke project aplikasi kita: **cd admin-apl**
Untuk memastikan bahwa aplikasi Angular sudah berhasil dibuat, jalankan: **ng s –open**
![2](https://user-images.githubusercontent.com/62321231/88673785-e1811f00-d09d-11ea-9aaa-59a18feb5654.png)

Terdapat 3 modul yaitu:
- AppModule (sudah dibuat secara default)
- ManagerModule
- KaryawanModule
Untuk membuat module tersebut jalankan perintah: **ng g module manager**
Setelah itu kita buat module karyawan: **ng g module karyawan**
![3](https://user-images.githubusercontent.com/62321231/88673790-e219b580-d09d-11ea-8678-c62b30f352c9.png)

- Membuat Halaman Baru
  Halaman login ter-registrasi dalam modul AppModule. Jalankan perintah berikut: **ng g c login**
- Halaman Manager
  Selanjutnya kita akan membuat halaman baru untuk halaman utama manager. Jalankan perintah berikut: **ng g c manager**
  Perintah diatas akan membuat komponen baru yang secara otomatis akan masuk kedalam modul ManagerModule.
  Terdapat dua halaman untuk manager yaitu daftar karyawan dan detail karyawan. Jalankan perintah berikut: **ng g c manager/daftar-karyawan**
  Perintah diatas akan membuat folder **manager/daftar-karyawan** untuk menampilkan halaman daftar karyawan. Berikutnya adalah membuat halaman detail 
  karyawan. Jalankan perintah berikut: **ng g c manger/detail-karyawan**
- Halaman Karyawan
  Untuk membuat halaman aplikasi sisi karyawan jalankan perintah berikut: **ng g c karyawan**
  Kemudian, halaman utama untuk karyawan berhasil dibuat. Berikutnya membuat halaman-halaman lain yang diperlukan untuk sisi karyawan. Prosedur yang sama 
  dijalankan untuk membuat halaman-halaman pada sisi karyawan. Jalankan perintah berikut: **ng g c karyawan/daftar-pekeraan**
![4](https://user-images.githubusercontent.com/62321231/88673794-e2b24c00-d09d-11ea-89e3-38b49c287832.png)

Kemudan jalankan: **ng g c karyawan/detail-pekerjaan**
![5](https://user-images.githubusercontent.com/62321231/88673799-e3e37900-d09d-11ea-8e08-ac613cbbb3b2.png)

Memasang Material Design
Jalankan perintah berikut untuk memasang Material Design: **ng add @angular/material**
![6](https://user-images.githubusercontent.com/62321231/88673802-e47c0f80-d09d-11ea-9c93-4f527a164002.png)

Pada **material/material.ts** isi kode sepeti berikut ini:
![7](https://user-images.githubusercontent.com/62321231/88673803-e514a600-d09d-11ea-90ac-ef82f1f51e79.png)

![8](https://user-images.githubusercontent.com/62321231/88673807-e5ad3c80-d09d-11ea-96ce-9efb9588328a.png)

Berikutnya buka **file app.module.ts** dan import modul-modul material design.
![9](https://user-images.githubusercontent.com/62321231/88673810-e645d300-d09d-11ea-947f-2f509524b366.png)

![10](https://user-images.githubusercontent.com/62321231/88673812-e6de6980-d09d-11ea-9366-5e17b56856bc.png)

Mengatur Router
Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman app.component.ts. Oleh sebab itu, file HTML terkait yakni app.component.html akan menjadi kontainer utama aplikasi. Sehingga dalam file tersebut harus dimasukkan <router-outlet> yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain.
Buka file **app.component.html** dan sesuaikan kode seperti berikut:
![11](https://user-images.githubusercontent.com/62321231/88673815-e7770000-d09d-11ea-80bd-d365e080987a.png)

Kemudian buka file **app.routing-module.ts**
![12](https://user-images.githubusercontent.com/62321231/88673819-e80f9680-d09d-11ea-84be-92179201103d.png)

Membuat Desain UI
Bagian ini membahas tentang teknik impelentasi desain UI menggunakan material design.
Desain UI Login, buka file **login.component.ts**
![13](https://user-images.githubusercontent.com/62321231/88673822-e8a82d00-d09d-11ea-8c90-ae19f6fdcee2.png)

Berikutnya buka file **login.component.html**
![14](https://user-images.githubusercontent.com/62321231/88673828-e940c380-d09d-11ea-819e-0bf3f4cbfbcc.png)

Hasilnya bisa terlihat di alamat http://localhost:4200/login seperti dibawah ini, yang menampilkan halaman login.
![15](https://user-images.githubusercontent.com/62321231/88673832-ea71f080-d09d-11ea-85f9-2fcc3d3d48fd.png)

Kemudian masukkan email dan kata sandi nya.
![16](https://user-images.githubusercontent.com/62321231/88673834-ea71f080-d09d-11ea-9538-daed66f881cd.png)

Dan masuk pada halaman seperti dibawah ini:
![17](https://user-images.githubusercontent.com/62321231/88673835-eb0a8700-d09d-11ea-9b75-2f8d5e928c97.png)

Pada database nya seperti ini:
![18](https://user-images.githubusercontent.com/62321231/88673847-ee057780-d09d-11ea-9ac3-f0c033b42ed1.png)

Menambahkan alamat tamu
![19](https://user-images.githubusercontent.com/62321231/88673848-ee9e0e00-d09d-11ea-9ed9-64aec0347902.png)

![20](https://user-images.githubusercontent.com/62321231/88673851-ef36a480-d09d-11ea-84c3-5330f1a2a425.png)

![21](https://user-images.githubusercontent.com/62321231/88673853-efcf3b00-d09d-11ea-8aec-4732efc6cb6e.png)

                                                  _Terima Kasih_