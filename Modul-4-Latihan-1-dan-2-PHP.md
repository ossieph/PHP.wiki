**Latihan 1**

1. Pertama, form digunakan untuk menerima input dari user untuk kemudian diolah sesuai dengan keperluan.  form HTML hanya 
   digunakan untuk menerima input dari user dan mengirim data tersebut ke alamat tertentu.
   Elemen form <form..> memiliki beberapa atribut penting yang akan menentukan kemana data dikirm dan dengan cara apa data 
   dikirim, atribur ini disebut dengan Action dan Method. Membuat file php1.php dan inputfrom.html terlebih dahulu
   kemundian diletakkan di folder htdocs(xampp/htdocs/test/php1.php)
   
   ![1 1benar](https://user-images.githubusercontent.com/62318886/84343091-6e951500-abd1-11ea-9edc-6e3227bbff1f.PNG)

   Selanjutnya membuat file form htmlnya berikut merupakan script yang diberi nama inputfrom.html

   ![1](https://user-images.githubusercontent.com/62318886/84343175-a7cd8500-abd1-11ea-9ca3-a29f54a76961.PNG)

   Pada script diatas terdapat atribut Action yang berisi alamat url kemana data form tersebut akan dikirim. Pada script.
   diatas action dengan php1.php, yang amana ketika tombil submit diklik akan dikirim ke http://localhost/test/php1.php
   
   ![1 benar](https://user-images.githubusercontent.com/62318886/84343396-435ef580-abd2-11ea-939d-0f06936b1650.PNG)

   Terdapat juga atribut Method, atribut method ini digunakan untuk menentukan dengen cara apa data dikirim, atribut ini 
   memiliki dua nilai yaitu POST dan GET, untuk tugas ini saya menggunakan method POST
   
   ![8 bener](https://user-images.githubusercontent.com/62318886/84343429-5bcf1000-abd2-11ea-9350-576241f2b14c.PNG)
  
   Pada gambar diatas menggunakan method POST, data pada form akan dikirim melalui request header, sehingga tidak terlihat 
   oleh user.

   ![2 2](https://user-images.githubusercontent.com/62318886/84343479-7f925600-abd2-11ea-8335-9a749d8271ec.PNG)   

   Pada gambar diatas terlihat bahwa tidak ada data yang dikirim melalui URL. Saya menggunakan method POST dikarenakan 
   lebih aman, data tidak terekspose selain itu data yang dikirim tidak tersimpan pada history browser, dan browser akan 
   memperlakukan sebagai data sensitif sehingga ketika direfresh browser akan meminta konfirmasi pengiriman ulang data.

   Output dari inputfrom.html

   ![5](https://user-images.githubusercontent.com/62318886/84343743-3d1d4900-abd3-11ea-92a4-f8866af49256.PNG)

2. Kedua mengambil data dari form HTML dengan PHP, pada inputform.html menggunakan method POST maka menggunakan variable 
   $_POST yang berbentuk array dengan index berupa nilai atribut name elemen input.
   Gambar dibawah ini merupakan script dari php1.php.

   ![2](https://user-images.githubusercontent.com/62318886/84343787-57efbd80-abd3-11ea-86e0-4612bf072d6d.PNG)

3. Menampilkan hasil output dari Form HTML dan PHP, gambar dibawah ini merupakan jasil dari file inputfrom.html dan 
   php1.php.
  
   ![7](https://user-images.githubusercontent.com/62318886/84343828-6dfd7e00-abd3-11ea-8389-3de12330c1dc.PNG)

**Latihan 2.**

1. Gambar dibawah ini merupakan script dari mhs.html.

   ![3](https://user-images.githubusercontent.com/62318886/84344040-ecf2b680-abd3-11ea-8d5c-451e3dfc30f8.PNG)

2. Hasil dari script diatas sebagai berikut.

   ![9](https://user-images.githubusercontent.com/62318886/84344068-fd0a9600-abd3-11ea-83fd-b2f182a59cbf.PNG)

3. Untuk script PHP nya, sebagai berikut :

   ![4](https://user-images.githubusercontent.com/62318886/84344087-0c89df00-abd4-11ea-9598-1773f6bc9167.PNG)

4. Jadi hasil output dari kedua file tersebut adalah sebagai berikut.

   ![10](https://user-images.githubusercontent.com/62318886/84344099-19a6ce00-abd4-11ea-96d8-f6e30074b492.PNG)