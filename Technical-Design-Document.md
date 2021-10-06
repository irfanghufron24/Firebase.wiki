*Technical Design Document*

image:media/image1.png[Shape,width=612]**[Incremental Game]**

*Content version history*

[cols=",,,",]
|===
|*Time* |*Ver* |*Author* |*Changes/improvement*
|*05-10-2021* |0.0 |Irfan |Initial document
|*05-10-2021* |0.1 |Irfan |Penambahan save local dan cloud
|*06-10-2021* |1.1 |Irfan |Fix format document
|===

*Table of Content*

about:blank[[.underline]#Template Version history1#]

about:blank[[.underline]#Content version history2#]

about:blank[[.underline]#Table of Content3#]

about:blank[[.underline]#1Introduction4#]

about:blank[[.underline]#2Technical Overview4#]

____
about:blank[[.underline]#2.1Target System Requirements4#]

about:blank[[.underline]#2.2Tools Used4#]

about:blank[[.underline]#2.3Engines & Middleware5#]

about:blank[[.underline]#2.4File Format5#]

about:blank[[.underline]#2.5Technical Code5#]
____

about:blank[[.underline]#3Technical Feature5#]

____
about:blank[[.underline]#3.1Feature A5#]

about:blank[[.underline]#3.2Feature B6#]
____

about:blank[[.underline]#4Technical Design6#]

____
about:blank[[.underline]#4.1System Architecture6#]

about:blank[[.underline]#4.2Class Diagram7#]

about:blank[[.underline]#4.3Database Diagram8#]
____

about:blank[[.underline]#5Administrative Data8#]

____
about:blank[[.underline]#5.1Server8#]

about:blank[[.underline]#5.2Database8#]

about:blank[[.underline]#5.3Other8#]
____

about:blank[[.underline]#6Reusable Codes8#]

____
about:blank[[.underline]#6.1FB Module8#]

about:blank[[.underline]#6.2Blablabla Module9#]
____

about:blank[[.underline]#7Other Notes9#]

￼

[arabic]
. *Introduction*

Incremental Game merupakan sebuah game clicker dimana player hanya
melakukan Tindakan sederhana seperti mengklik layer berulang kali dan
mendapatkan poin untuk mengupgrade setiap resource yang ada untuk selalu
memajukan progress nya.Game ini akan mengimplementasikan UI dan
penggunaan linear algebra.

[arabic]
. {blank}
+
____
*_Purpose & Objective_*
____

_Incremental Game ditargetkan untuk pemain yang sedang santai di
sela-sela aktifitas nya contoh nya di kendaraan umum atau sedang
menunggu antrian.Target utama di dalam game ini adalah menambahkan poin
sebanyak mungkin agar dapat mengupgrade resource yang ada._

[arabic, start=2]
. {blank}
+
____
*_Project Scope_*
____

Pada game ini akan di implementasikan fitur-fitur berikut :

* Sistem Auto collect resource
* Upgrade level
* Unlock resources
* Achievement
* Local save game
* Cloud save game

[arabic, start=2]
. *Technical Overview*
[arabic]
.. {blank}
+
____
*_Target System Requirements_*
____

*Platform/OS*: Android 4.1 API level 16

*RAM*: 512MB

[arabic, start=2]
. {blank}
+
____
*_Tools Used_*
____

[cols=",,",]
|===
|*Users* |*Tool* |*Use*
|*Prog* |Unity |*Ver 2018.3.3f1*
|*Prog* |Firebase |*Ver 8.3.0*
|*Prog* |Android API |*API 16*
|===

[arabic, start=3]
. {blank}
+
____
*_Engines & Middleware_*
____

Game ini dibuat menggunakan Unity2D game engine.UI dalam game nya juga
menggunakan canvas UI dari unity.Untuk fitur save cloud menggunakan
firebase yang di akses dari library firebase unity SDK

[arabic, start=4]
. {blank}
+
____
*_File Format_*
____

[cols=",,",options="header",]
|===
|*Asset* |.png |Image Used in game
|*Code script* |.cs |Game script
|===

[arabic, start=5]
. {blank}
+
____
*_Technical Code_*
____
[arabic]
.. {blank}
+
____
*Technical specification*
____

[cols=",",]
|===
|*Type* |*Description*
|*Platform :* |Android mobile
|*Programming language :* |C#
|===

[arabic, start=3]
. *Technical Feature*
[arabic]
.. {blank}
+
____
*_Penambahan gold dan collect persecond_*
____

_Penjelasan fitur yang akan dibuat :_

Pada game,Objek seperti coin Ketika ditekan akan memunculkan point
sebanyak 2 poin dan akan terus bertambah sebesar 1 point setiap 0.2
detik.

[arabic]
. {blank}
+
____
*Solution 1*
____

Menambahkan objek game manager ditambah dengan script yang dapat
mengatur Auto collect percentage agar poin dapat bertambah 1 point /sec
ataupun dengan cara koin ditekan

[arabic, start=2]
. {blank}
+
____
*Solution 2*
____

____
*Menambahkan objek Tap area dengan diimplementasikan script tap area
yang berfungsi untuk menambah poin Ketika koin ditekan.*
____

[arabic, start=3]
. {blank}
+
____
*Selected Implementation*
____

_Dengan menambahkan Tap area yang diimplementasikan dengan script tap
area maka objek koin dapat ditekan dan menambahkan game objek game
manager dengan script manager untuk assign setiap variable sehingga poin
dapat bertambah +2 ketika koin ditekan dan setiap beberapa detik akan
auto collect._

[arabic, start=2]
. {blank}
+
____
*_Achievement_*
____

_Setelah mendapatkan poin yang cukup bisa upgrade resource yang ada dan
memunculkan achievement._

[arabic]
. {blank}
+
____
*Solution 1*
____

*Membuat script ResourceController yang akan ditambahkan pada resource
UI agar button dan listener pada UI dapat di klik sehingga dapat upgrade
dan unlock.*

[arabic, start=2]
. {blank}
+
____
*Solution 2*
____

*Membuat game object image achievement pop up dengan memasukan script
AchievementController yang berfungsi untuk memunculkan pop up
achievement Ketika berhasil dicapai script ini juga akan dibuat sebagai
singleton*

[arabic, start=3]
. {blank}
+
____
*Selected Implementation*
____

*Membuat game object image achievement pop up dengan memasukan script
AchievementController akan digunakan untuk memanggil pop up
achievement.Dengan dibuatnya singleton maka pemanggilan event
achievement yang beragam akan lebih dimudahkan.*

[arabic, start=3]
. *_Local Save_*

_Membuat fitur save local agar semua progress player dapat disimpan di
dalam device player sehingga Ketika game keluar progress tidak direset_

*_3.3.1 Solution 1_*

_Menggunakan fungsi Playerprefs pada unity untuk menyimpan save game
local_

*_3.3.2 Solution 2_*

_Buat file save game manual sehingga bisa di enkripsi dengan metode
apapun_

*_3.3.3 Selected Implementation_*

_Save game akan menggunakan PlayerPrefs,Karena lebih mudah dan lebih
cepat pengerjaan nya._

[arabic, start=4]
. *_Cloud Save_*

_Fitur untuk mengirim save game local ke cloud save yang ada di
firebase._

*_3.4.1 Solution 1_*

_Save game akan dikirim ke storage Firebase.Ini memerlukan firebase
unity sdk versi yang digunakan adalah V8.3.0_

*_3.4.2 Solution 2_*

_File save game akan disimpan di cloud storage Amazon S3 Bucket._

*_3.3.4 Selected Implementation_*

_Save game akan disimpan di Firebase karena lebih mudah dalam
menggunakan nya dan sudah di desain untuk digunakan pada aplikasi
mobile._

[arabic, start=4]
. *Technical Design*
[arabic]
.. *_Class Diagram_*

____
image:media/image2.png[image,width=624,height=483]
____

[arabic, start=2]
. *_Activity Diagram_*

image:media/image3.png[image,width=624,height=178]

[arabic, start=5]
. {blank}
+
____
*Administrative Data*
____
[arabic]
.. {blank}
+
____
*_Server_*
____

[cols=",,",]
|===
|Item |Value |Note
|Host IP |-- |
|Domain name |com.dilo.incrementalgame |
|Username |Irfanghufron240@gmail.com |
|Password |-- |
|===

[arabic, start=2]
. {blank}
+
____
*_Database_*
____

[cols=",,",]
|===
|Item |Value |Note
|Host IP |--- |
|Domain name |com.dilo.incrementalgame |
|Server username |Irfanghufron240@gmail.com |
|Sserver password |---- |
|DB username | |
|DB password | |
|===

[arabic, start=3]
. {blank}
+
____
*_Other_*
____

[cols=",,",]
|===
|Item |Value |Note
|Google store account | |
|Apple developer id | |
|Username | |
|Password | |
|===

[arabic, start=6]
. *Other Notes*

_Link repository github https://github.com/irfanghufron24/Firebase.git_

_Terdapat beberapa branch_

_1.Branch local untuk implementasi save local_

_2.Branch save cloud untuk implementasi cloud save_

_Firebase yang digunakan V.8.3.0_

