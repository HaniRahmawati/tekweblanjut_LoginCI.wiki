## Dokumentasi pembuatan Form Login dengan CodeIgniter

***
1. setelah menginstall CI jika menggunakan windows buka cmd dan masuk ke direktori project yang sedang dilakukan dan ketik perintah seperti dibawah ini.
![1](https://user-images.githubusercontent.com/62329250/87146394-771a6180-c2dd-11ea-98b1-172e2634ccf8.jpg)
2. kemudian buka http://localhost:8080 pada browser untuk melihat apakah codeigniter sudah berjalan. tampilan akan seperti ini jika berhasil.
![2](https://user-images.githubusercontent.com/62329250/87146597-c8c2ec00-c2dd-11ea-9346-b0854b760279.png)
3. buat database terlebih dahulu. dengan tabel user dan terdiri dari atribut user_id, user_nama, user_email, dan user_pass. 
![3](https://user-images.githubusercontent.com/62329250/87146853-2a835600-c2de-11ea-9172-2cfab6e91e72.png)
4. kemudian pada config/database.php kodenya adalah
![4](https://user-images.githubusercontent.com/62329250/87147393-2572d680-c2df-11ea-8c1f-a8c3db9b411c.PNG)
sesuaikan dengan database masing-masing.
5. buat file login.php dan dan user.php pada folder controller. 
* login.php
![5](https://user-images.githubusercontent.com/62329250/87147773-cf526300-c2df-11ea-987e-2b4aeda42406.PNG)
* user.php
![6](https://user-images.githubusercontent.com/62329250/87147894-ff016b00-c2df-11ea-8ddd-4ae0a77a1949.PNG)
6. buat file User_model.php pada folder model.
![7](https://user-images.githubusercontent.com/62329250/87148003-2d7f4600-c2e0-11ea-8d57-771cbe1831dc.PNG)
7. buat file user_form.php untuk tampilan login dan user_view untuk tampilan setelah berhasil login.
*user_form
![8](https://user-images.githubusercontent.com/62329250/87148238-a2eb1680-c2e0-11ea-8fad-f845d939a2e8.PNG)
hasil running
![9](https://user-images.githubusercontent.com/62329250/87148287-b9916d80-c2e0-11ea-92ea-9e7e140271a4.PNG)
*user_view
![10](https://user-images.githubusercontent.com/62329250/87148357-d75ed280-c2e0-11ea-9088-b2018053e5f1.PNG)
hasil running
![11](https://user-images.githubusercontent.com/62329250/87148425-f1001a00-c2e0-11ea-8be3-1fa906c69d7f.PNG)
