**Membuat Form Login dengan Framework Codeigniter 4**
1. Download terlebih dahulu Framework Codeigniter 4
2. Setelah itu extract file tersebut dan di beri nama CI, letakkan file tersebut kedalam folder htdocs (xampp/htdocs)
3. Aktifkan XAMPP Control Panel, kemudian tes intallasi ci dengan ketikkan perintah "php spark serve", untuk mengetes hasil intallasi buka browser
   dengan url http://localhost:8080

   ![1](https://user-images.githubusercontent.com/62318272/86924068-27ab2880-c159-11ea-805b-4766d18df703.PNG)
4. Membuat database

   Membuat database dengan nama praktikum dan tabel dengan nama user
   ![2](https://user-images.githubusercontent.com/62318272/86924076-2aa61900-c159-11ea-9662-8ce464a068e1.PNG)

   Insert data kedalam tabel

   ![2a](https://user-images.githubusercontent.com/62318272/86924079-2bd74600-c159-11ea-8f5c-1c502f2d8793.PNG)
5. Melakukan konfigurasi pada framework codeigniter, dengan buka folder xampp/htdocs/ci/

   - Buka file database.php , dan ubah menjadi seperti ini

     yang diubah username dan database saja, untuk username diisi root dan database diisi sesuai dengan nama database yang telah dibuat

     ![3](https://user-images.githubusercontent.com/62318272/86924083-2da10980-c159-11ea-98d4-af3aee1f7da6.PNG)

   - Buka file env dan ubah nama menjadi .env

     ![4](https://user-images.githubusercontent.com/62318272/86924087-2ed23680-c159-11ea-8fd1-422cc9a02ccb.PNG)

     ![4a](https://user-images.githubusercontent.com/62318272/86924088-30036380-c159-11ea-88ca-887056013712.PNG)
6. Membuat Model

   Membuat file baru dengan nama M_user.php, lalu simpan pada folder xampp/htdocs/ci/app/models
   
   ![5](https://user-images.githubusercontent.com/62318272/86924094-31cd2700-c159-11ea-80d3-4fb3f610a949.PNG)

   fungsi get untuk melakukan query ke tabel user berdasarkan username dan password
7. Membuat Controller

   Membuat controller untuk proses login dan logout, membuat file dengan nama Login.php, lalu simpan pada folder xampp/htdocs/ci/app/controllers
   ![6](https://user-images.githubusercontent.com/62318272/86924100-32fe5400-c159-11ea-9fd2-9c9304f1aea4.PNG)
   ![7](https://user-images.githubusercontent.com/62318272/86924104-3396ea80-c159-11ea-874f-56af425aa9fa.PNG)

   fungsi index() untuk memanggil user_form pada view, fungsi login_actio() untuk jika masuk dengan username dan password benar akan masuk
   kehalaman user, jika salah akan tetap berada di halaman login form. Fungsi logout() untuk kembali ke halaman login

8. Membuat Form Login

   Membuat file baru dengan nama user_form.php, lalu simpan pada folder xampp/htdocs/ci/app/views

   ![15](https://user-images.githubusercontent.com/62318272/86924131-3c87bc00-c159-11ea-85de-4750dc6cf74e.PNG)

   ![8](https://user-images.githubusercontent.com/62318272/86924107-34c81780-c159-11ea-9484-3227f3644980.PNG)
   ![9](https://user-images.githubusercontent.com/62318272/86924109-35f94480-c159-11ea-9a83-a39d9b53a75c.PNG)
   session()->getFlashdata('gagal') berfungsi untuk menampilkan pesan gagal jika salah memasukkan useremail dan password
9. Membuat Controller setelah Login

   Ini digunakan untuk mengakses halaman setelah login dan membuat file dengan nama User.php, 
   lalu simpan pada folder xampp/htdocs/ci/app/controllers

   ![11](https://user-images.githubusercontent.com/62318272/86924118-385b9e80-c159-11ea-9413-19dc3783c568.PNG)

   fungsi index() untuk memanggil user_view pada view

10. Membuat Form setelah Login

    Membuat tampilan Hello yang akan ditampilkan setelah login dan membuat file dengan nama user_view.php, lalu simpan pada folder xampp/htdocs/ci/app/views
    ![16](https://user-images.githubusercontent.com/62318272/86924132-3db8e900-c159-11ea-87fa-0da20b487441.PNG)

    ![10](https://user-images.githubusercontent.com/62318272/86924114-372a7180-c159-11ea-8339-a26e594b1462.PNG)

    session()->get('user_nama') berfungsi untuk menampilkan usernama sesuai dengan query table user berdasarkan usernama

11. Setelah itu buka browser dan ketikkan http://localhost:8080/login
    - Output login

      ![12](https://user-images.githubusercontent.com/62318272/86924124-398ccb80-c159-11ea-87db-6771158cd403.PNG)
    - Output setelah login, jika memasukkan username dan password yang benar. Apabila ingin keluar tekan tombol Logout dan akan kembali
      kehalaman Login
      ![13](https://user-images.githubusercontent.com/62318272/86924127-3abdf880-c159-11ea-923d-46e17fc5441b.PNG)
    - Jika memasukkan username atau password yang salah akan tetap berada dihalaman login
      ![14](https://user-images.githubusercontent.com/62318272/86924128-3b568f00-c159-11ea-9a3a-2bc21d5a78d5.PNG)

**Mengunggah file ke github**
![17](https://user-images.githubusercontent.com/62318272/86924252-6a6d0080-c159-11ea-80c8-b394684afa99.png)
![18](https://user-images.githubusercontent.com/62318272/86924258-6d67f100-c159-11ea-8c2f-e5f0f7276458.png)
![19](https://user-images.githubusercontent.com/62318272/86924262-6f31b480-c159-11ea-9fc9-152265780c46.png)
