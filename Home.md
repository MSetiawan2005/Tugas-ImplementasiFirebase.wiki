Welcome to the Tugas-ImplementasiFirebase wiki! - Tugas Technical Design Document

[Link PDF Technical Design Document ](https://drive.google.com/file/d/1R-8UFbmjs8LgW50AKT2edMvPDBWTRhhJ/view?usp=sharing)

## Content version history
| Time       | Version   | Author            | Changes        |
| :--------- | :-------- | :-------          | :----------    |
| 12-9-2021  | v0.0.0    | Muhammad Setiawan | Incremental Games |
| 4-10-2021  | v0.0.1    | Muhammad Setiawan | Pembuatan : Local save |
| 4-10-2021  | v0.0.1    | Muhammad Setiawan | Pembuatan : Cload save Firebase platfrom Android |
                                               


## Introduction

Game inkremental, juga dikenal sebagai game clicker, game mengklik, atau game ketuk, adalah game video yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali, Mencapai Tujuan.

## Purpose & Objective

Incremental games ini ditargetkan untuk pemain game casual, terutama penggemar game clicker agar dapat dimainkan di sela-sela aktifitas para pemain. Tujuan Utama dari game ini sendiri adalah pemain diharus mengklik coin agar pemain, mendapatkan sejumlah gold, gold yang didapatkan pemain tergantung resource yang yang dimiliki pemain dan juga saat pemain mendapatkan gold, pemain memiliki pilihan untuk meng update resource yang dimiliki atau resource baru.

## Project Scope

Pada game ini akan diimplementasikan fitur-fitur berikut: 
1. Mengclick coin agar mendapatkan gold
2. Mengupdate Resources yang dimiliki
3. Membuka Resources baru 

## Target System Requirements 

- Platform/OS: Android & PC, Minimum Android 4.1 API level 16
- RAM: 512 MB

## Tools Used

| Users      | Tool      | Use               | 
| :--------- | :-------- | :-------          | 
| Prog  | Java SDK  | jdk_v1.8.0 and jre_v1.8.0 |
| Prog   | Unity   | Ver 2018.3.6f1 |

## Engines & Middleware

Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan 
menggunakan fitur Physics2D dari Unity untuk mempermudah pengerjaan.

## File Format

| File type      | Extension     | Description              | 
| :--------- | :-------- | :-------          | 
| Assets  | .png | Image used in game |
| Code scripts   | .cs   | Game script |
| Audio   | .mp3   | Audio used in game |

## Technical Code

| Extension     | Description              | 
| :--------- | :-------- |
| Platform: | Mobile Android & PC |
| Programming language:   | C# |