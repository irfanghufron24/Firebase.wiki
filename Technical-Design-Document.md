# **Technical Design Document**

![](RackMultipart20211006-4-1oxr3vq_html_16f89748a8082b37.png)

# **[Incremental Game]**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **05-10-2021** | 0.0 | Irfan | Initial document |
| **05-10-2021** | 0.1 | Irfan | Penambahan save local dan cloud |
| **06-10-2021** | 1.1 | Irfan | Fix format document |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Server](about:blank)[8](about:blank)

[5.2Database](about:blank)[8](about:blank)

[5.3Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[6.1FB Module](about:blank)[8](about:blank)

[6.2Blablabla Module](about:blank)[9](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Incremental Game merupakan sebuah game clicker dimana player hanya melakukan Tindakan sederhana seperti mengklik layer berulang kali dan mendapatkan poin untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress nya.Game ini akan mengimplementasikan UI dan penggunaan linear algebra.

  1. _ **Purpose &amp; Objective** _

Incremental Game ditargetkan untuk pemain yang sedang santai di sela-sela aktifitas nya contoh nya di kendaraan umum atau sedang menunggu antrian.Target utama di dalam game ini adalah menambahkan poin sebanyak mungkin agar dapat mengupgrade resource yang ada.

  1. _ **Project Scope** _

Pada game ini akan di implementasikan fitur-fitur berikut :

- Sistem Auto collect resource
- Upgrade level
- Unlock resources
- Achievement
- Local save game
- Cloud save game

1. **Technical Overview**
  1. _ **Target System Requirements** _

**Platform/OS** : Android 4.1 API level 16

**RAM** : 512MB

  1. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Unity | **Ver 2018.3.3f1** |
| **Prog** | Firebase | **Ver 8.3.0** |
| **Prog** | Android API | **API 16** |

  2. _ **Engines &amp; Middleware** _

Game ini dibuat menggunakan Unity2D game engine.UI dalam game nya juga menggunakan canvas UI dari unity.Untuk fitur save cloud menggunakan firebase yang di akses dari library firebase unity SDK

  1. _ **File Format** _

| **Asset** | .png | Image Used in game |
| --- | --- | --- |
| **Code script** | .cs | Game script |

  1. _ **Technical Code** _
    1. **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform :** | Android mobile |
| **Programming language :** | C# |

1. **Technical Feature**
  1. _ **Penambahan gold dan collect persecond** _

_Penjelasan fitur yang akan dibuat :_

Pada game,Objek seperti coin Ketika ditekan akan memunculkan point sebanyak 2 poin dan akan terus bertambah sebesar 1 point setiap 0.2 detik.

    1. **Solution 1**

Menambahkan objek game manager ditambah dengan script yang dapat mengatur Auto collect percentage agar poin dapat bertambah 1 point /sec ataupun dengan cara koin ditekan

    1. **Solution 2**

Menambahkan objek Tap area dengan diimplementasikan script tap area yang berfungsi untuk menambah poin Ketika koin ditekan.

    1. **Selected Implementation**

Dengan menambahkan Tap area yang diimplementasikan dengan script tap area maka objek koin dapat ditekan dan menambahkan game objek game manager dengan script manager untuk assign setiap variable sehingga poin dapat bertambah +2 ketika koin ditekan dan setiap beberapa detik akan auto collect.

  1. _ **Achievement** _

Setelah mendapatkan poin yang cukup bisa upgrade resource yang ada dan memunculkan achievement.

    1. **Solution 1**

Membuat script ResourceController yang akan ditambahkan pada resource UI agar button dan listener pada UI dapat di klik sehingga dapat upgrade dan unlock.

    1. **Solution 2**

Membuat game object image achievement pop up dengan memasukan script AchievementController yang berfungsi untuk memunculkan pop up achievement Ketika berhasil dicapai script ini juga akan dibuat sebagai singleton

    1. **Selected Implementation**

Membuat game object image achievement pop up dengan memasukan script AchievementController akan digunakan untuk memanggil pop up achievement.Dengan dibuatnya singleton maka pemanggilan event achievement yang beragam akan lebih dimudahkan.

  1. _ **Local Save** _

Membuat fitur save local agar semua progress player dapat disimpan di dalam device player sehingga Ketika game keluar progress tidak direset

**3.3.1 Solution 1**

Menggunakan fungsi Playerprefs pada unity untuk menyimpan save game local

**3.3.2 Solution 2**

Buat file save game manual sehingga bisa di enkripsi dengan metode apapun

**3.3.3 Selected Implementation**

Save game akan menggunakan PlayerPrefs,Karena lebih mudah dan lebih cepat pengerjaan nya.

  1. _ **Cloud Save** _

Fitur untuk mengirim save game local ke cloud save yang ada di firebase.

**3.4.1 Solution 1**

Save game akan dikirim ke storage Firebase.Ini memerlukan firebase unity sdk versi yang digunakan adalah V8.3.0

**3.4.2 Solution 2**

File save game akan disimpan di cloud storage Amazon S3 Bucket.

**3.3.4 Selected Implementation**

Save game akan disimpan di Firebase karena lebih mudah dalam menggunakan nya dan sudah di desain untuk digunakan pada aplikasi mobile.

1. **Technical Design**
  1. _ **Class Diagram** _

![](RackMultipart20211006-4-1oxr3vq_html_e92ba167d0c7150.png)

  1. _ **Activity Diagram** _

![](RackMultipart20211006-4-1oxr3vq_html_e0fd2886106423d8.png)

1. **Administrative Data**
  1. _ **Server** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP | -- |
 |
| Domain name | com.dilo.incrementalgame |
 |
| Username | [Irfanghufron240@gmail.com](mailto:Irfanghufron240@gmail.com) |
 |
| Password | -- |
 |

  2. _ **Database** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP | --- |
 |
| Domain name | com.dilo.incrementalgame |
 |
| Server username | [Irfanghufron240@gmail.com](mailto:Irfanghufron240@gmail.com) |
 |
| Sserver password | ---- |
 |
| DB username |
 |
 |
| DB password |
 |
 |

  3. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google store account |
 |
 |
| Apple developer id |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

1. **Other Notes**

_Link repository github_ [_https://github.com/irfanghufron24/Firebase.git_](https://github.com/irfanghufron24/Firebase.git)

_Terdapat beberapa branch_

_1.Branch local untuk implementasi save local_

_2.Branch save cloud untuk implementasi cloud save_

_Firebase yang digunakan V.8.3.0_
