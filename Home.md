Welcome to the RAS wiki!

`Unity 2021.3.12f1`

Wiki ini akan selalu di-update setiap main branch update.

Design Game RAS & TODO List -> [RAS Design](https://www.figma.com/file/PVd4YS1byFF8Pv11nNMVW4/RAS-to-do-List?node-id=0%3A1&t=SptCZ5Jo6LRMsn64-0)

# Prefabs Penting
prefab yang wajib untuk di-instantiate ketika game jalan.

* Pico untuk karakter player `Assets/Characters/Player/Prefab/Pico.prefab`
* ObjectPool untuk Pooling object yang sering di-instantiate dan di-destroy `Assets/Environment/Prefabs/ObjectPool.prefab`

# Script singleton penting

* ObjectPool.cs `Assets/Environment/Scripts` masuk ke DontDestroyOnLoad, instantiate dengan ObjectPool.prefab
* PlayerGameplayData.cs `Assets/GameplayData` Script ini harus di-instantiate sekali setiap mulai level. Data yang disimpan bergantung level yang sedang dimainkan.

# Scenes
* SampleScene -> Buat ngetes
* RecyclingDemo -> Berisikan demo player mengangkat benda dan mendaur ulang sampai ke benda yang bisa dijual

# Special Tags
Tags yang dibikin langsung dan bukan bawaan dari Unity.
![image](https://user-images.githubusercontent.com/54350341/204181206-fdb91d51-94c7-443f-94ef-476b7a8a096d.png)
* Machine -> Smelter untuk membakar sampah dan menjadi batangan
* Crafting -> Khusus untuk Crafting Table, tempat player mengubah material menjadi benda siap dijual
* Material -> Hasil dari sampah yang dilebur di Smelter, Material bisa diletakkan di Crafting Table
* Trash -> Sampah, bisa dimasukkan ke smelter menjadi material
* SellObject -> Benda yang bisa dijual, hasil dari Material di Crafting Table

# User Layers
Layers yang dibuat oleh developer, bukan bawaan dari Unity. Berfungsi untuk mengatur hubungan Physics antara tiap layer.
![image](https://user-images.githubusercontent.com/54350341/204181792-73848ccf-4262-4f78-a506-e811d7862e53.png)
* Player -> Layer player
* Pickup Item -> Layer benda - benda yang bisa diangkat dan dibawa player

**Player diputuskan hubungannya dengan Pickup Item agar ketika player mengangkat benda dengan layer Pickup Item, player tidak akan terpental**

# Folders di Assets Folder
Folder berisi asset - asset untuk membuat sebuah benda. Misalnya folder "Player" berisi 3d model player, prefab player, script player. Setiap Folder dikasih Assembly Definition biar script yang ada di folder itu tidak bisa akses script di luar itu, dependency nya cuman EventSystem dan Controls.

* Adobe -> Plugin dari Adobe, jangan disentuh
* Interfaces -> Script yang digunakan sebagai jembatan antara package dan Inversion of Control.
* Characters -> Assets untuk Player dan NPC
* Controls -> Scripts untuk input player
* Environment -> Assets untuk object benda yang di instantiate di World Space. Contohnya seperti mesin, material, modular object untuk level.
* EventSystems -> Script untuk event
* Externals -> Assets yang diimport dari luar
* Scenes -> Global Scenes.
* UI -> Assets untuk membuat UI.
* Settings -> Pengaturan - pengaturan game.
* GameplayData -> Tempat untuk menyimpan data untuk gameplay player beserta event notifikasi ketika data berubah. Contohnya data pesanan pelanggan dan total uang yang didapatkan.

# Event System

![image](https://user-images.githubusercontent.com/54350341/194767457-b8cb439d-9008-4ac3-82dc-c9287ae6736a.png)

EventSystem buat central komunikasi antar object, event disini mirip seperti sinyal radio. Misalnya ketika inventory penuh, event inventory yang menandakan inventory penuh akan aktif dan object - object yang subscribe ke event ini akan menerima notifnya dan berubah mengikuti event tersebut. Contoh lain yaitu misalnya ketika event Inventory Penuh aktif, UI yang subscribe ke event itu keluar tanda Inventory Full. Object lain yang subscribe juga misalnya Karakter player yang subscribe event, jalannya jadi pincang gara gara inventory penuh.

# UI
Semua asset yang berhubungan dengan UI disimpan di dalam Folder UI. Tampilan UI mengikuti hasil prototype di Figma di bagian page Final Design [Prototype Figma](https://www.figma.com/file/Oau3vHf2IPVaFdJjXuu8MQ/Team-7-Proto?node-id=0%3A1)

# Dependency Graph
![image](https://user-images.githubusercontent.com/54350341/201482751-8554a4f1-0379-428f-98df-805510259ac9.png)
Maksudnya, kumpulan scripts atau bisa juga disebut package 'Player' butuh sesuatu dari package 'Controls'. Jadi ketika coding di file script yang termasuk bagian dari package 'Player', script dari package 'Controls' bisa diakses referensinya atau Type classnya ketika nulis di dalem script bagian dari 'Player'. Tapi dilihat dari panahnya cuman satu arah, jadi 'Controls' tidak bisa dapet referensi dari script di dalem 'Player'. Penamaan kumpulan script ini pake Assembly Definition, file yang punya icon potongan puzzle.

Manfaatnya bikin ini yaitu: Encapsulation, Abstraction, dan mempercepat reload assembly.
