
Aplikasi web PHP sederhana (login, menu utama, data anggota kelompok) yang berjalan di **dua web server** di belakang **Azure Load Balancer** dan mengambil data dari **satu database MySQL**. Halaman menampilkan lencana **Server 1** atau **Server 2** sebagai bukti Load Balancer bekerja.

> Tugas Besar Mata Kuliah Komputasi Awan, Program Studi S1 Sistem Informasi, Fakultas Rekayasa Industri, Universitas Telkom, 2026.

## Anggota Kelompok

| No | Nama | NIM | Peran |
|----|------|-----|-------|
| 1 | Muchammad Dzaky Nashrullah Sutalaksana | 102022400167 | Network dan Load Balancer |
| 2 | Rizaldy Ramadhan |  102022430064 | Web Server |
| 3 | Nouvail Bravislampa  | 102022400303 | Database Server |
| 4 | Reyhan Omar Al Hassan | 102022400206 | Aplikasi dan Dokumentasi |

## Arsitektur

```
Pengguna (browser / HP)
        |
 Azure Load Balancer (lb-tubes, Public IP, TCP 80)
   health probe: GET /health.php
        |
   +----+-----------------------+
   |                            |
vm-web1 (10.0.1.4)       vm-web2 (10.0.1.5)     <- snet-web 10.0.1.0/24 (nsg-web)
Apache + PHP             Apache + PHP
   |                            |
   +------------+---------------+
                | MySQL 3306
          vm-db (10.0.2.4)                      <- snet-db 10.0.2.0/24 (nsg-db)
          MySQL 8, tubes_db
```

Semua resource berada di Resource Group `rg-tubes-awan`, VNet `vnet-tubes` (10.0.0.0/16), Ubuntu Server 24.04 LTS.

Poin desain:

- **Dua web server** membuktikan pembagian beban dan website tetap hidup saat satu server mati.
- **Satu database bersama** sehingga isi halaman identik di Server 1 dan Server 2.
- **Session login disimpan di database**, bukan file lokal, agar login tetap berlaku saat Load Balancer pindah server.
- **Database di subnet terpisah**: port 3306 hanya dari subnet web, user `webapp` hanya dari `10.0.1.%` dengan hak minimal, dan tanpa Public IP setelah instalasi.
- **Health probe** (`/health.php`) sengaja tidak memakai database, sehingga hanya mencerminkan kondisi web server.

## Struktur Repository

```
tubes-komputasi-awan/
├── .gitignore
├── config.sample.php      # contoh konfigurasi koneksi DB
├── health.php             # endpoint health probe (OK + hostname)
├── index.php              # redirect ke login
├── login.php              # form login (password_verify)
├── logout.php
├── menu.php               # data anggota, jumlah request per server, 10 request terakhir
├── includes/
│   ├── bootstrap.php      # memuat semua modul dan memulai session
│   ├── db.php             # koneksi PDO ke MySQL
│   ├── helpers.php        # lencana Server X, header halaman, pencatatan akses
│   └── session.php        # session handler berbasis tabel sessions
└── database/
    └── tubes.sql          # skema, data awal, dan user DB
```

## Menjalankan Secara Lokal (XAMPP)

1. Jalankan Apache dan MySQL di XAMPP, lalu letakkan proyek di `C:\xampp\htdocs\tubes`.
2. Buka `http://localhost/phpmyadmin`, tab **Import**, pilih `database/tubes.sql`.
3. Salin `config.sample.php` menjadi `config.php`, lalu isi `db_host` = `127.0.0.1`, `db_user` = `root`, `db_pass` = `''`.
4. Buka `http://localhost/tubes/login.php`.

## Deploy ke Azure

Di setiap web server (`vm-web1` dan `vm-web2`):

```bash
sudo apt update
sudo apt install -y apache2 php libapache2-mod-php php-mysql git mysql-client
sudo rm -f /var/www/html/index.html
sudo chown azureuser:azureuser /var/www/html
git clone https://github.com/USERNAME/tubes-komputasi-awan.git /var/www/html

cd /var/www/html
cp config.sample.php config.php
nano config.php            # isi db_pass dari admin database
sudo chgrp www-data config.php
chmod 640 config.php
```

Cek: `curl http://localhost/health.php` harus menampilkan `OK vm-web1` (atau `vm-web2`).

Memperbarui kode ke kedua server:

```bash
ssh azureuser@IP_PUBLIK_WEB1 "cd /var/www/html && git pull"
ssh azureuser@IP_PUBLIK_WEB2 "cd /var/www/html && git pull"
```

Nama VM harus berakhiran angka (`vm-web1`, `vm-web2`) karena lencana diambil dari hostname.

## Setup Database

Di `vm-db`, ganti data anggota dan `GANTI_PASSWORD_DB` pada `database/tubes.sql`, lalu jalankan:

```bash
sudo mysql < ~/tubes.sql
rm ~/tubes.sql
```

Tabel: `anggota`, `users`, `sessions`, `log_akses`. User aplikasi: `webapp` (hanya dari `10.0.1.%`).

## Akun Demo

| Username | Password |
|----------|----------|
| `anggota1` sampai `anggota4` | `Tubes2026` |

Hanya data demo; password disimpan sebagai hash bcrypt.

## Pengujian

Distribusi request (PowerShell, gunakan `curl.exe`):

```powershell
1..20 | ForEach-Object { curl.exe -s http://IP_LB/health.php } | Group-Object | Select-Object Name, Count
```

Skenario T1 sampai T10 meliputi akses lewat Load Balancer, login, distribusi beban, session lintas server, failover, dan keamanan database. Detail ada di laporan.


## Keterbatasan

- Database tunggal adalah single point of failure.
- Pembagian beban berbasis hash koneksi, sehingga tidak selalu tepat 50:50.
- Tanpa HTTPS.
