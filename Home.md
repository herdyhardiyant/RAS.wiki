Welcome to the RAS wiki!

# Folders di Assets Folder
Folder berisi asset - asset untuk membuat sebuah benda. Misalnya folder "Player" berisi 3d model player, prefab player, script player. Setiap Folder dikasih Assembly Definition biar script yang ada di folder itu tidak bisa akses script di luar itu, dependency nya cuman EventSystem dan Controls.

* Characters -> Berisikan assets untuk membuat Player dan NPC
* Controls -> Scripts Setting Input
* DataStorage -> Scripts buat penyimpanan data
* Environment -> untuk object - object yang bisa disentuh player.
* EventSystems -> Script untuk event
* Externals -> Assets yang diimport dari luar
* Scenes -> Global Scenes
* UI -> Assets untuk membuat UI.

# Event

![image](https://user-images.githubusercontent.com/54350341/194767457-b8cb439d-9008-4ac3-82dc-c9287ae6736a.png)

EventSystem buat central komunikasi antar object, event disini mirip seperti sinyal radio. Misalnya ketika inventory penuh, event inventory penuh akan aktif dan object - object yang subscribe ke event ini bakal nerima notifnya dan berubah, UI keluar tanda Inventory Full, Karakter player jalannya jadi pincang gara gara inventory penuh.

# Scripts
Penjelasan singkat tentang Class dan Public Function ada di scriptnya langsung pake komen ///Summary. Ini lagi dibikin.



