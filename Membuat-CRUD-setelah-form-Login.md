setelah pertemuan kemaren kita membuat form login maka kali ini kita akan membuat crud. ketika berhasil Login user akan melihat tampilan data list user siapa saja yang boleh login. kemudian pada tampilan tersebut dapat mengedit, menambah, dan menghapus data list user. langkah-langkah pembuatannya adalah sebagai berikut.


***
1. untuk membuat tampilan list user buatlah file User.php pada folder controller dan user_view.php pada folder view.
> * User.php
![g](https://user-images.githubusercontent.com/62329250/87529016-f1bdf500-c6c0-11ea-81fe-e24562598135.PNG)
>* user_view.php
![image](https://user-images.githubusercontent.com/62329250/87529119-1b771c00-c6c1-11ea-97e1-f23a1df928e7.png)

2. tampilannya akan sebagai berikut

![d - Copy](https://user-images.githubusercontent.com/62329250/87529300-5d07c700-c6c1-11ea-8e1d-59204e98a399.PNG)

3. yang pertama kali akan kita buat adalah create data.tambahkan funtion add pada controller User.php dan tambahan _tambah _ pada tampilan user_view, kemudian pada folder view buatlah file add_user_view untuk tampilan menambahkan data user kodenya adalah.
>* add_user_view.php
![image](https://user-images.githubusercontent.com/62329250/87529745-0353cc80-c6c2-11ea-8eda-d0d99ea8006e.png)
>* User.php
![image](https://user-images.githubusercontent.com/62329250/87529928-431ab400-c6c2-11ea-9552-27f2dc2b5756.png)
>* User_view.php
![image](https://user-images.githubusercontent.com/62329250/87530163-93921180-c6c2-11ea-86a5-8049e8fe81d6.png)

4. tampilannya akan seperti berikut
>* tampilan pada user_view

![d](https://user-images.githubusercontent.com/62329250/87530744-55e1b880-c6c3-11ea-861a-0e149f40589e.PNG)
>* tampilan ketika _tambah_ diklik

![a](https://user-images.githubusercontent.com/62329250/87530804-6eea6980-c6c3-11ea-9cae-acdc71c70c2a.PNG)

5. selanjutnya kita akan menambahkan edit data. tambahkan function edit dan update pada controller user.php dan tambahkan navigasi _edit_ pada tampilan user_view.
>* User.php
![image](https://user-images.githubusercontent.com/62329250/87531321-1c5d7d00-c6c4-11ea-85cd-34cfc0378dfe.png)
>* user_view.php
![image](https://user-images.githubusercontent.com/62329250/87530628-2c289180-c6c3-11ea-9aad-9df4648dfad1.png)

6. tampilannya akan sebagai berikut
>* tampilan pada user_view

![d](https://user-images.githubusercontent.com/62329250/87531005-abb66080-c6c3-11ea-845a-631dd042b122.PNG)
>* tampilan ketika edit di klik

![e](https://user-images.githubusercontent.com/62329250/87531127-d6a0b480-c6c3-11ea-850f-4463b0caf406.PNG)

7. lalu yang terakhir adalah delete. tambahkan function delete pada controller user.php dan tambahkan navigasi delete pada tampilan user_view. pada saat delete di klik akan muncul alert
>* user.php
![image](https://user-images.githubusercontent.com/62329250/87531548-6fcfcb00-c6c4-11ea-83fc-2da26a9ac619.png)
>* user_view.php
![image](https://user-images.githubusercontent.com/62329250/87531688-a4438700-c6c4-11ea-8cc9-3113755a2fea.png)

8. tampilannya adalah

![f](https://user-images.githubusercontent.com/62329250/87531732-b7eeed80-c6c4-11ea-95b6-1d6d888620c1.PNG)



