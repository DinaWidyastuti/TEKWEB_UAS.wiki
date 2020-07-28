Langkah pertama buat component login dan todo
-	Ketikkan perintah berikut
ng new login
ng new todo
-	Kemudian akan terbentuk dua folder berikut
 
 
Kemudian install material angular dan masukkan pada folder baru bernama material di dalam folder app, isi dari folder material tersebut yaitu file material.ts
Sesuaikan seperti berikut ini
  
Buat isian pada bagian login.component.html dan login.component.ts
 
 
Kemudian buat navigasi untuk mengarah ke todo, yaitu bagian login.component.css
 
Buat path navigasinya pada app-routing.module.ts
 
Setelah itu buat database pada phpmyadmin, sebelumnya jalan kan terlebih dahulu xampp anda
Database yang telah di buat kemudian akan di hubungkan dengan rest-api.
Sesuaikan dengan database nya:
 
Tambahkan kode pada todo.component.html :
 
Kemudian pada todo.component.css 
 
Lalu tambahkan fungsi tambah data, edit dan hapus pada todo.component.ts :
 
 
Kemudian tambahkan kode pada bagian tambah-data.component.hmtl
 
Tambahkan juga fungsi simpan data pada tambah-data.component.ts
 
 
Setelah semua selesai jangan lupa tambahkan data yang telah di buat pada app.module.ts
Maka akan memperoleh hasil tampilan sebagai berikut
Login
 
Todo
 
Tambah-data
 
