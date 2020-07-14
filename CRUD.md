**Membuat CRUD dengan Codeiginiter 4**

Membuat CRUD dengan Codeiginiter 4 dan digabungkan dengan Form Login
1. Menggunakan database dan user yang telah dibuat sebelumnya pada form login
2. Menggunakan file CI yang telah dibuat pada form login
3. Membuat Controller

   Membuat file dengan nama User.php, lalu simpan pada folder xampp/htdocs/ci/app/controller

   ![1](https://user-images.githubusercontent.com/62318272/87433962-1d36d600-c614-11ea-914d-144c56ad934f.PNG)

4. Membuat Model

   Membuat file dengan nama UserModel.php, lalu simpan pada folder xampp/htdocs/ci/app/models

   ![2](https://user-images.githubusercontent.com/62318272/87433969-1f009980-c614-11ea-88d1-ce217e6ba0a0.PNG)
5. Membuat Halaman User

   Halaman ini akan tampil setelah login, membuat file dengan nama index.php, lalu simpan pada folder xampp/htdocs/ci/app/view
   ![3](https://user-images.githubusercontent.com/62318272/87433972-1f993000-c614-11ea-93ea-04bd6c8fb022.PNG)
   ![3a](https://user-images.githubusercontent.com/62318272/87433974-20ca5d00-c614-11ea-8619-1e10714d7a19.PNG)
   ![16](https://user-images.githubusercontent.com/62318272/87434137-4c4d4780-c614-11ea-99ec-450711fd7861.PNG)
6. Membuat Fitur Tambah / Create
   - Membuat file dengan nama create.php, lalu simpan pada folder xampp/htdocs/ci/app/view/user
     ![4](https://user-images.githubusercontent.com/62318272/87433985-22942080-c614-11ea-86f0-7d60b64b8d7e.PNG)
     ![4a](https://user-images.githubusercontent.com/62318272/87433987-23c54d80-c614-11ea-9c53-8e5e3916da41.PNG)
   - Menambahkan function create() dan store() pada User.php

     ![5](https://user-images.githubusercontent.com/62318272/87433991-23c54d80-c614-11ea-9126-c361efbf45e3.PNG)
   - Menambahkan method insert_user() pada UserModel.php

     ![6](https://user-images.githubusercontent.com/62318272/87433993-24f67a80-c614-11ea-989f-73d98de82dd1.PNG)
     ![12](https://user-images.githubusercontent.com/62318272/87434118-48212a00-c614-11ea-9940-82b3ede48fc3.PNG)

7. Membuat Fitur Edit
   - Membuat file dengan nama edit.php, lalu simpan pada folder xampp/htdocs/ci/app/view/user
     ![7](https://user-images.githubusercontent.com/62318272/87434004-2627a780-c614-11ea-89b4-530e0f40904e.PNG)
     ![7a](https://user-images.githubusercontent.com/62318272/87434060-38094a80-c614-11ea-90b9-bc53e18767d1.PNG)
   - Menambahkan function edit() dan update() pada User.php
     
     ![8](https://user-images.githubusercontent.com/62318272/87434077-3b043b00-c614-11ea-9fdd-86f16f1c3162.PNG)
   - Menambahkan method update_user() pada UserModel.php
  
     ![9](https://user-images.githubusercontent.com/62318272/87434082-3c356800-c614-11ea-8832-48edc0afe6d8.PNG)
     ![13](https://user-images.githubusercontent.com/62318272/87434125-49eaed80-c614-11ea-8209-4a566c06e4f6.PNG)

8. Membuat Fitur Delete
   - Menambahkan function delete() dan pada User.php

     ![10](https://user-images.githubusercontent.com/62318272/87434096-3fc8ef00-c614-11ea-985c-d57ca8fa2676.PNG)
   - Menambahkan function delete_user pada UserModel.php

     ![11](https://user-images.githubusercontent.com/62318272/87434108-448da300-c614-11ea-97cc-996f3b82d79e.PNG)
     ![14](https://user-images.githubusercontent.com/62318272/87434129-4b1c1a80-c614-11ea-918f-54c8fc164361.PNG)
9. untuk menampilkan hasilnya ketikkan http://localhost:8080/login
   - Output Login

     ![15](https://user-images.githubusercontent.com/62318272/87434134-4bb4b100-c614-11ea-98f3-bbbd07eb4206.PNG)
   - Setelah login dengan memasukkan email dan password akan menampilkan halaman user
     ![16](https://user-images.githubusercontent.com/62318272/87434137-4c4d4780-c614-11ea-99ec-450711fd7861.PNG)
   - Klik tambah user akan menampilkan halaman untuk membuat user baru
     ![17](https://user-images.githubusercontent.com/62318272/87434141-4ce5de00-c614-11ea-9ff9-c0a885724222.PNG)
   - Setelah di klik simpan akan menampilkan halaman user seperti ini
     ![18](https://user-images.githubusercontent.com/62318272/87434146-4e170b00-c614-11ea-9a87-f7ff65682cbb.PNG)
   - Klik edit user akan menampilkan halaman untuk mengedit user
     ![19](https://user-images.githubusercontent.com/62318272/87434150-4eafa180-c614-11ea-8734-6c99c73e91d3.PNG)
   - Setelah itu klik update, makan akan menampilkan halaman user seperti ini
     ![20](https://user-images.githubusercontent.com/62318272/87434153-4f483800-c614-11ea-9eeb-c4ee457cf81c.PNG)
   - Klik tombol hapus, jika salah satu user dihapus maka akan menampilkan alert hapus
     ![21](https://user-images.githubusercontent.com/62318272/87434157-50796500-c614-11ea-9da6-0b0dc2089879.PNG)
   - Jika sudah diklik Ok, maka akan menampilkan halaman user seperti ini
     ![22](https://user-images.githubusercontent.com/62318272/87434161-51aa9200-c614-11ea-8fd7-d15ab95732ef.PNG)
   - Klik Logout maka akan kembali ke halaman login

**Mengunggah File ke Github**

![23](https://user-images.githubusercontent.com/62318272/87443302-85d78000-c61f-11ea-9595-fc5f480f3793.PNG)

![24](https://user-images.githubusercontent.com/62318272/87443312-87a14380-c61f-11ea-9978-bd0e2665680e.PNG)