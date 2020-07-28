Langkah pertama buat component login dan todo
-	Ketikkan perintah berikut
ng new login
ng new todo
-	Kemudian akan terbentuk dua folder berikut
 
![login](https://user-images.githubusercontent.com/62318756/88688147-3ca92500-d123-11ea-9289-83f272757a4b.PNG)
![todo](https://user-images.githubusercontent.com/62318756/88688204-4599f680-d123-11ea-873f-dfd221d2739d.PNG)
 
Kemudian install material angular dan masukkan pada folder baru bernama material di dalam folder app, isi dari folder material tersebut yaitu file material.ts
Sesuaikan seperti berikut ini

![material](https://user-images.githubusercontent.com/62318756/88688164-3e72e880-d123-11ea-9756-ae611fe05f18.PNG)
![material1](https://user-images.githubusercontent.com/62318756/88688171-3fa41580-d123-11ea-815c-901e8639cfc3.PNG)
  
Buat isian pada bagian login.component.html dan login.component.ts
 
![logincomponenthtml](https://user-images.githubusercontent.com/62318756/88688149-3ca92500-d123-11ea-8421-56ab957fac78.PNG)
![logincomponentts](https://user-images.githubusercontent.com/62318756/88688155-3dda5200-d123-11ea-9041-e78cd09c6ec8.PNG)
 
Kemudian buat navigasi untuk mengarah ke todo, yaitu bagian login.component.css

![logincss](https://user-images.githubusercontent.com/62318756/88688161-3e72e880-d123-11ea-8f84-717b379acf5a.PNG)

Buat path navigasinya pada app-routing.module.ts

![approutingmodulets](https://user-images.githubusercontent.com/62318756/88688127-3a46cb00-d123-11ea-95b2-c5c19f0f2050.PNG)
 
Setelah itu buat database pada phpmyadmin, sebelumnya jalan kan terlebih dahulu xampp anda
Database yang telah di buat kemudian akan di hubungkan dengan rest-api.
Sesuaikan dengan database nya:

![databasephp](https://user-images.githubusercontent.com/62318756/88688134-3adf6180-d123-11ea-8b36-960a46eb6407.PNG)
 
Tambahkan kode pada todo.component.html :

![todohtml](https://user-images.githubusercontent.com/62318756/88688078-331fbd00-d123-11ea-9b62-9f3cb45987ed.PNG)
 
Kemudian pada todo.component.css 

![todocss](https://user-images.githubusercontent.com/62318756/88688066-3155f980-d123-11ea-9f03-8fbe21e87a56.PNG)
 
Lalu tambahkan fungsi tambah data, edit dan hapus pada todo.component.ts :
 
![todots](https://user-images.githubusercontent.com/62318756/88688087-35821700-d123-11ea-8fb1-33d4bbc1872c.PNG)
![todots1](https://user-images.githubusercontent.com/62318756/88688101-36b34400-d123-11ea-8559-84a68220cb6c.PNG)

Kemudian tambahkan kode pada bagian tambah-data.component.hmtl

![tambahdatahtml](https://user-images.githubusercontent.com/62318756/88688178-416dd900-d123-11ea-9aa5-aa7056cba760.PNG)
 
Tambahkan juga fungsi simpan data pada tambah-data.component.ts

![tambahdatats](https://user-images.githubusercontent.com/62318756/88688185-42066f80-d123-11ea-95d5-e21720f34a66.PNG)
![tambahdatats1](https://user-images.githubusercontent.com/62318756/88688191-43379c80-d123-11ea-8976-fa41bba3685a.PNG)

Setelah semua selesai jangan lupa tambahkan data yang telah di buat pada app.module.ts
Maka akan memperoleh hasil tampilan sebagai berikut
Login

![satu](https://user-images.githubusercontent.com/62318756/88688175-40d54280-d123-11ea-8016-f1be1d00b7bd.PNG)

Todo

![dua](https://user-images.githubusercontent.com/62318756/88688141-3b77f800-d123-11ea-8e94-8c65d61b6702.PNG)
 
Tambah-data

![tiga](https://user-images.githubusercontent.com/62318756/88688198-4468c980-d123-11ea-8dfb-1c63b52eb4b6.PNG)
