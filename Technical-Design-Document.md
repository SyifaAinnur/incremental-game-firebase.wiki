<a href="https://drive.google.com/file/d/1Y1B0DhIugeVKXCOeXXNtzAhiZ5aYdhgV/view?usp=sharing"> Technical Design Document </a>

# 1.	Introduction
Incremental Games adalah sebuah game casual yang dimana memiliki goals yaitu mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Cara meningkatkan progressnya agar bisa ke level selanjutnya adalah dengan melakukan tap tap untuk mendapatkan gold atau upgrade agar mendapat gold otomatis.<br>
## 1.1	Purpose & objective
Game incremental ini ditarget untuk gamer yang hanya ingin bermain saat bersantai, saat sempat, namun tidak ingin kehilangan momentum dan tetap mendapat flow bermain. Objective permainan ini adalah mengumpulkan resource yang berbentuk gold yang bisa digunakan untuk upgrade ke tingkat, dan benefit selanjutnya.<br>
## 1.2	Project Scope
Pada Game ini akan diimplementasikan beberapa fitur. Yaitu:
-	Fitur auto Collect Gold
-	Fitur Tap for Gold
-	Fitur Upgrade 
-	Fitur penyimpanan local
-	Fitur Penyimpanan berbasis Cloud

# 2.	Technical Overview<br>
## 2.1	Target System Requirements<br>
-	Platform/OS: Android 4.1 API level 16
-	RAM : 512MB
## 2.2	Tools Used

| Plugin | Tool | Use |
| ------ | ------ |------  |
| Prog | Unity |2018.3.3f1  |
| Prog | Java SDK |JDK & JRE 1.8.0_301-b09  |
| Prog | Firebase | -  |<br>

## 2.3	Engines & Middleware
Game ini dibuat menggunakan unity game engine project 2D (Unity2D), dan menggunakan Firebase sebagai database(Cloud storage).
## 2.4	File Format
| Type | Extension | Description |
| ------ | ------ |------  |
| Asset | .png |Asset sprite / gambar  |
| Code | .cs |Extensi C# |
| Audio | Mp3 | Musik untuk audio  |<br>

## 2.5. Technical Code
### 2.5.1 Technical Specification 
Type	 | Description | 
| ------ | ------ |
Platform | Android Mobile | 
Programming Language| 	C# | <br>

# 3.	Technical Feature
## 3.1. Auto Collect Gold 
Koin akan menambah sendiri dikarenakan sudah diatur dengan 10% perdetik pendapatan Gold.
### 3.1.1. Implementation 1 – Game Manager
Game manager yang telah di set akan mengerjakan fungsi auto-collect tiap detik. Dalam functionnya, sudah ada penghitung gold dan juga ada ditambahkan ke property total gold.
### 3.1.2 Selected Implementation
Karena hanya hanya ada 1 implement, maka gunakan yang pertama
## 3.2 Tap for Gold
Pemain melakukan tapping pada area coin/yang telah disediakan untuk mendapatkan gold
### 3.2.1 implementation 1 – Tap Area
Tap Area diberikan agar dapat responsive dalam melakukan clicking
### 3.2.2 Selected Implementation
Mengunakan tap area agar feels bermain semakin terasa

# 4.	Technical Design
## 4.1. Class Diagram
[[https://github.com/SyifaAinnur/incremental-game-firebase/blob/setup-and-fire-analytics/diagram1.png]]
## 4.2. Activity Diagram
[[https://github.com/SyifaAinnur/incremental-game-firebase/blob/setup-and-fire-analytics/diagram2.png]]

# 5.	Administrative Data
## 5.1. Database
Item |	Value |	Note |
| ------ | ------ |------  |
Google Firebase |	arwahitem01@gmail.com |	Akun yang digunakan untuk firebase|
username| 	zerone	| Username untuk akun firebase| 
Password	|aku123	|Password untuk akun Firebase|<br>

# 6.	Reusable Codes
AchievementController.cs : Digunakan untuk mengatur achievement, menampilkan pop up notifikasi achievement, dan mengatur tipe-tipe achievement.

ResourceController.cs : Digunakan untuk mengatur resource config, resource parent, resource prefab, tap text prefab, gold idon, gold info, dan auto collect info.

TapText.cs : Digunakan untuk menampilkan teks ketika player meng-klik coin.

GameManager.cs : Digunakan untuk mengatur resource button, image, deskripsi, upgrade cost, dan unlock cost.

AnalysisManager.cs : Digunakan untuk menganalisis game dan para player yang sedang online.
## 6.1. Module
### 6.1.1. Description
Modul ini dibuat untuk menggambarkan penugasan game incremental yang telah saya buat.




