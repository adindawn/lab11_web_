# PRALTIKUM 11: PHP OOP LANJUTAN 

Nama : ADINDA AULIA NABILA PUTRI

Nim : 312410309

Kelas : TI.24.A.4  


# STRUKTUR FOLDER 

# MEMBUAT FILE .htaccess 

```
<IfModule mod_rewrite.c>
    RewriteEngine On

    # Sesuaikan dengan nama folder project kamu di htdocs
    RewriteBase /lab11_php_oop/

    # Abaikan jika file atau folder asli memang ada
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f

    # Arahkan semua request ke index.php
    RewriteRule ^(.*)$ index.php/$1 [L]
</IfModule>
```

Membuat folder dengan nama ```lab11_php_oop``` di dalamnya terdapat file ```.htaccess```. File ini digunakan untuk mengaktifkan fitur URL Rewrite pada Apache agar aplikasi dapat menggunkan alamat URL yang mudah dibaca. 

# MEMBUAT FILE config.php

```
<?php
$config = [
    'host' => 'localhost',
    'username' => 'root',
    'password' => '', // Sesuaikan dengan password database kamu
    'db_name' => 'latihan_oop'
];
?>
```

Membuat file dengan nama ```config.php```. File ini digunakan sebagai tempat untuk menyimpan konfigurasi koneksi database pada project PHP OOP.

# MEMBUAT FILE index.php 




# Praktikum 12: Autentikasi dan Session 


