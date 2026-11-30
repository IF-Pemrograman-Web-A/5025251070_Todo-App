# [E07] The Surface Realm

### Identitas

Nama  : Pandutama Putra Difira

NRP   : 5025251070

Kelas : Pemrograman Web A

### Deskripsi 
Tugas 7, men-deploy web agar bisa diakses secara publik

### Link
https://triplesilver.alwaysdata.net/

### Hosting Type
Alwaysdata (freeplan) - PHP & MySQL

### Deployment Steps
1. Mengaktifkan akses dengan SSH di Alwaysdata
2. Mengupload seluruh file project PHP ke direktori root di mana web berjalan (pada web saya, www/tugas7)
3. Membuat konfigurasi site baru di panel Alwaysdata dengan tipe PHP dan mengubah root directory ke www/tugas7
4. Setup database dengan membuat database baru di Alwaysdata
5. Import database lokal (data.sql) ke database yang baru dibuat melalui phpmyadmin
6. Mengubah konfigurasi di file `.env` (DB_HOST, DB_USER, DB_PASS, DB_NAME) agar terhubung dengan database server Alwaysdata.

### Preview 
<img width="1920" height="1664" alt="Screenshot 2026-11-30 at 20-30-57 To Do List - Personal   Shared" src="https://github.com/user-attachments/assets/bf0c6c51-c62e-40ed-9319-db577da331cb" />

