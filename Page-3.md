# 1. Introduction

Tap Tap Game adalah sebuah permainan game casual dimana Player mengumpulkan uang dengan cara menyentuh layar berkalli kali, dan bisa menambah pekerja nya untuk mempercepat pengumpulan uang. 

## 1.1 Purpose & Objective <br>
Game ini dirancang untuk para pemain game casual, dan untuk mengisi waktu luang ataupun disela-sela waktu luang.
Target utama dari game Tap Tap Game adalah untuk mendapatkan sebanyak mungkin uang yang ada. Pemain akan nemnyentuh layar berkali kali untuk mendapatkan uang, juga bisa hanya dengan melihat atau menunggu nya.


## 1.2 Project Scope <br>

Pada game ini akan diimplementsikan fitur-fitur sebagai berikut:
* Pergerakan ikon uang
* Memunculkan jumlah pendapatan uang saat menyentuh layar
* Penambahan pegawai

# 2. Technical Overview

## 2.1 Target System Requirements <br>

**Platform/OS** :  Android 5.2 API level 18 <br>
**RAM** : 512mb
<br>

## 2.2 Tools Used <br>
<table>
  <tr>
    <th>Users</th>
    <th>Tool</th>
    <th>Use</th>
  </tr>
  <tr>
    <th>Zul</th>
    <th>Unity</th>
    <th>Ver 2018.3.6f1</th>
  </tr>
</table>

## 2.3 Engines & Middleware <br>
Game ini dibuat menggunakan Unity2D Game Engine, dan dalam game ini menggunakan fitur  firebase.

## 2.4	 File Format <br>
<table>
  <tr>
    <th>&nbsp;</th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <th>Assets</th>
    <th>.png</th>
    <th>Digunakan pada in-Game</th>
  </tr>
  <tr>
    <th>Code script</th>
    <th>.cs</th>
    <th>Game script</th>
  </tr>
</table>
	
## 2.5	Technical Code <br>

### 2.5.1 Technical specification <br>
<table>
  <tr>
    <th>Platform :</th>
    <th>Android Mobile</th>
  </tr>
  <tr>
    <th>Progaming Language :</th>
    <th>C#</th>
  </tr>
</table>



# 3. Technical Feature
pada game increment ini menggunakan fitur Auto Collect System, Collect PerTap, Upgrade/Unlock Resource dan Achiefment
<br>

## 3.1 Auto Collect System <br>
Game akan secara otomatis mengambil gold dari semua resource yang ada.

### 3.1.1 Solution 1  
> Dengan cara menerapkan fungsi singleton pada scritp dan menggunakan `[System.Serializable]` agar value bisa di serialize
### 3.1.2 Solution 2
> bisa dengan membuat script baru tetapi akan mempersulit pengerjaan
### 3.1.3 Selected Implementation
> Soliution 1 lebih mempermudah pengerjaan dan mempersingkat waktu
<br>

## 3.2 Collect PerTap <br>
Saat Player menyentuh layar gold akan bertambah sesuai value gold perTap

### 3.2.1 Solution 1  
> dengan membuat prefabs text, dan memunculkannya saat di tap lalu menambah gold sesuai dari value yang sudah di serialize

### 3.2.2 Selected Implementation
> Solution 1 adalah alangkah tercepat dan paling masuk akal.
<br>

## 3.3 Upgrade/Unlock Resource <br>
Player dapat meng-Upgrade/Unlock Resource dengan jumlah gold yang lebih atau sama dengan harga gold untuk Upgrade/Unlock Resource

### 3.3.1 Solution 1  
> dengan mengambil value serialize 'UpgradeCost' dan 'UnlockCost', dan dan mencocokannya dengan gold yang ada. Dan gold yang ada ti dak boleh kurang dari 'UpgradeCost' dan 'UnlockCost'.

### 3.3.2 Selected Implementation
> Solution 1 adalah alangkah tercepat.
<br>

## 3.4 Achiefment <br>
Saat Player melakukan atau mengerjakan sesuatu akan mendapat suatu prestasi.

### 3.4.1 Solution 1  
> membuat sebuah Scritp singleton dan membuat achiefmemet/prestasi tertentu saat player berhasil melakukan nya.

### 3.4.2 Selected Implementation
> Solution 1 adalah langkah tercepat dan sesuai.
<br>

## 3.4 Cloudsave/Localsave <br>
Player bisa mennyimpan data game pada cloud

### 3.4.1 Solution 1  
> dengan membuat firebase sederhana dan meng-import sdk firebase serta membuat script baur untuk menyimpan data tersebut baik save local maupun save cloud

### 3.4.2 Selected Implementation
> Solution 1 adalah langkah tercepat dan sesuai.

