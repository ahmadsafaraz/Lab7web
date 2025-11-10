# Lab7web

# 1. mengakses direktory pada web dengan mengakses url
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aa67fd77-8bb6-456c-b05a-419bc914ad5c" />


# php dasar
```
<!DOCTYPE html>
<html>
<head>
    <title>PHP Dasar</title>
</head>
<body>
    <h1>Belajar PHP Dasar</h1>
    <?php
        echo "Hello World";
    ?>
</body>
</html>
```

Baris <?php ... ?> digunakan untuk menulis kode PHP.

Fungsi echo menampilkan teks ke browser.

Hasilnya akan menampilkan tulisan "Hello World" di halaman web.



<img width="1920" height="1080" alt="Screenshot (125)" src="https://github.com/user-attachments/assets/80533044-5f49-492c-bb2b-cb85eab29498" />


# variable php
```<?php
$nim = "0411500400";
$nama = "Abdullah";

echo "NIM : " . $nim . "<br>";
echo "Nama : $nama";
?>
```

Variabel di PHP diawali dengan tanda $.

Tanda titik . digunakan untuk menggabungkan teks (string concatenation).

"<br>" menambahkan baris baru.

Hasilnya menampilkan NIM dan Nama.


# from input
```
<!DOCTYPE html>
<html>
<head>
    <title>Form Input</title>
</head>
<body>
<h2>Form Input</h2>
<form method="post">
    <label>Nama: </label>
    <input type="text" name="nama">
    <input type="submit" value="Kirim">
</form>

<?php
if (!empty($_POST['nama'])) {
    echo 'Selamat Datang ' . $_POST['nama'];
}
?>
</body>
</html>
```

method="post" digunakan untuk mengirim data melalui form.

Data dikirim ke server lalu ditangkap oleh $_POST['nama'].

Kondisi if (!empty(...)) memastikan form tidak kosong.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2c3d6914-4ba9-48f7-9983-8d06140bf0f0" />

# operator aritmatika
```
<?php
$gaji = 1000000;
$pajak = 0.1;
$thp = $gaji - ($gaji * $pajak);

echo "Gaji sebelum pajak = Rp. $gaji <br>";
echo "Gaji yang dibawa pulang = Rp. $thp";
?>
```


Operator - dan * digunakan untuk operasi matematika.

Hasilnya menampilkan gaji bersih setelah pajak 10%.

# kondisi if&switch
kode:if 
```
<?php
$nama_hari = date("l");
if ($nama_hari == "Sunday") {
    echo "Minggu";
} elseif ($nama_hari == "Monday") {
    echo "Senin";
} else {
    echo "Hari lainnya";
}
?>
```
kode:switch
```
<?php
$nama_hari = date("l");
switch ($nama_hari) {
    case "Sunday": echo "Minggu"; break;
    case "Monday": echo "Senin"; break;
    default: echo "Hari lainnya";
}
?>
```
date("l") menampilkan nama hari dalam bahasa Inggris.

Struktur if dan switch digunakan untuk pengambilan keputusan.

# perulangan (loop)
for loop
``` for ($i = 1; $i <= 10; $i++) {
    echo "Perulangan ke-$i <br>";
}
```
whilee loop
```
$i = 1;
while ($i <= 10) {
    echo "Perulangan ke-$i <br>";
    $i++;
}
```
do-while loop
```
$i = 1;
do {
    echo "Perulangan ke-$i <br>";
    $i++;
} while ($i <= 10);
```


for, while, dan do-while digunakan untuk mengulang perintah.

Bedanya, do-while dijalankan minimal sekali sebelum pengecekan kondisi.


# tugas 

<img width="1920" height="1080" alt="Screenshot (123)" src="https://github.com/user-attachments/assets/cc688a61-8b83-4e70-b6ea-1cde42d0186e" />

```
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Biodata</title>
    <style>
        body {font-family:'Segoe UI';background:#f2f4f7;display:flex;justify-content:center;padding:40px;}
        .container {background:#fff;padding:30px 40px;border-radius:12px;box-shadow:0 4px 15px rgba(0,0,0,0.1);width:400px;}
        h2 {text-align:center;color:#333;margin-bottom:25px;}
        label {display:block;margin-bottom:6px;font-weight:600;}
        input,select {width:100%;padding:10px;margin-bottom:18px;border:1px solid #ccc;border-radius:6px;}
        input[type="submit"]{background:#007bff;color:#fff;border:none;padding:12px;border-radius:6px;cursor:pointer;}
        .result{background:#f8f9fa;border:1px solid #ddd;border-radius:8px;padding:15px;margin-top:25px;}
    </style>
</head>
<body>
<div class="container">
    <h2>Form Biodata</h2>
    <form method="post">
        <label>Nama Lengkap</label>
        <input type="text" name="nama" required>
        <label>Tanggal Lahir</label>
        <input type="date" name="tgl_lahir" required>
        <label>Pekerjaan</label>
        <select name="pekerjaan" required>
            <option value="">-- Pilih Pekerjaan --</option>
            <option value="Programmer">Programmer</option>
            <option value="Desainer">Desainer</option>
            <option value="Manager">Manager</option>
            <option value="Data Analyst">Data Analyst</option>
            <option value="System Administrator">System Administrator</option>
        </select>
        <input type="submit" value="Kirim">
    </form>

<?php
if (!empty($_POST['nama'])) {
    $nama = $_POST['nama'];
    $tgl_lahir = $_POST['tgl_lahir'];
    $pekerjaan = $_POST['pekerjaan'];
    $umur = date('Y') - date('Y', strtotime($tgl_lahir));

    switch ($pekerjaan) {
        case "Programmer": $gaji = 10000000; break;
        case "Desainer": $gaji = 8000000; break;
        case "Manager": $gaji = 12000000; break;
        case "Data Analyst": $gaji = 11000000; break;
        case "System Administrator": $gaji = 9000000; break;
        default: $gaji = 0; break;
    }

    echo "<div class='result'>
            <h3>Hasil Biodata</h3>
            <p><strong>Nama:</strong> $nama</p>
            <p><strong>Tanggal Lahir:</strong> $tgl_lahir</p>
            <p><strong>Umur:</strong> $umur tahun</p>
            <p><strong>Pekerjaan:</strong> $pekerjaan</p>
            <p><strong>Gaji:</strong> Rp. " . number_format($gaji,0,',','.') . "</p>
          </div>";
}
?>
</div>
</body>
</html>
```

Program menampilkan form untuk nama, tanggal lahir, dan pekerjaan.

Menghitung umur berdasarkan tahun lahir.

Menentukan gaji berdasarkan pilihan pekerjaan.

Hasil ditampilkan dengan desain kartu hasil (card) yang rapi.
  

