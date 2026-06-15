# Panduan-Pembelajaran
# Tahap 1: Kenali Dasarnya

## Apa itu HTML?

HTML (HyperText Markup Language) adalah struktur atau kerangka sebuah website.

Bayangkan sebuah rumah:

* HTML = kerangka dan dinding rumah
* CSS = cat, dekorasi, dan desain rumah

Contoh HTML sederhana:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Website Pertamaku</title>
</head>
<body>
    <h1>Halo Dunia</h1>
    <p>Saya sedang belajar HTML.</p>
</body>
</html>
```

Hasilnya:

```
Halo Dunia
Saya sedang belajar HTML.
```

---

# Tahap 2: Pelajari Tag HTML Dasar

## Heading (Judul)

```html
<h1>Judul Utama</h1>
<h2>Sub Judul</h2>
<h3>Judul Kecil</h3>
```

## Paragraf

```html
<p>Ini adalah paragraf.</p>
```

## Link

```html
<a href="https://google.com">Kunjungi Google</a>
```

## Gambar

```html
<img src="gambar.jpg" alt="Gambar">
```

## Tombol

```html
<button>Klik Saya</button>
```

## List

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

---

# Tahap 3: Membuat Halaman Sederhana

Buat file bernama:

```
index.html
```

Isi:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Biodata Saya</title>
</head>
<body>

    <h1>Adi Setiawan</h1>

    <p>Mahasiswa yang sedang belajar Web Development.</p>

    <h2>Hobi</h2>

    <ul>
        <li>Bermain Game</li>
        <li>Belajar Blender</li>
        <li>Mendengarkan Musik</li>
    </ul>

</body>
</html>
```

Jika dibuka di browser, kamu sudah membuat website pertamamu.

---

# Tahap 4: Belajar CSS

CSS digunakan untuk mempercantik tampilan website.

Contoh:

```html
<h1 style="color: blue;">
    Halo Dunia
</h1>
```

Tulisan menjadi biru.

---

# Tahap 5: Pisahkan CSS ke File Sendiri

Buat file:

```
style.css
```

Isi:

```css
h1 {
    color: blue;
}

p {
    color: gray;
}
```

Lalu hubungkan ke HTML:

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

---

# Tahap 6: Properti CSS yang Wajib Dipelajari

## Warna

```css
color: red;
```

## Background

```css
background-color: yellow;
```

## Ukuran Tulisan

```css
font-size: 20px;
```

## Jarak Dalam

```css
padding: 20px;
```

## Jarak Luar

```css
margin: 20px;
```

## Border

```css
border: 2px solid black;
```

## Membulatkan Sudut

```css
border-radius: 10px;
```

---

# Tahap 7: Latihan Membuat Kartu Profil

HTML:

```html
<div class="card">
    <h1>Adi Setiawan</h1>
    <p>Mahasiswa Informatika</p>
</div>
```

CSS:

```css
.card {
    width: 300px;
    padding: 20px;
    border: 1px solid gray;
    border-radius: 10px;
}
```

---

# Tahap 8: Pelajari Layout

Ini bagian paling penting.

## Flexbox

```css
.container {
    display: flex;
}
```

Contoh:

```html
<div class="container">
    <div>Kiri</div>
    <div>Kanan</div>
</div>
```

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

Flexbox sering digunakan untuk Navbar dan Layout Website.

---

# Tahap 9: Proyek Latihan

Urutan proyek yang disarankan:

### Proyek 1

Halaman Biodata

Belajar:

* Heading
* Paragraf
* Gambar
* List

### Proyek 2

Kartu Profil

Belajar:

* CSS
* Border
* Margin
* Padding

### Proyek 3

Landing Page Sederhana

Belajar:

* Flexbox
* Tombol
* Gambar

### Proyek 4

Website Toko Tas (cocok dengan tugasmu NusaKulit)

Belajar:

* Navbar
* Hero Section
* Produk
* Footer

---

# Tahap 10: Setelah HTML & CSS

Setelah merasa nyaman dengan HTML dan CSS:

1. HTML Dasar
2. CSS Dasar
3. Flexbox
4. Responsive Design
5. CSS Grid
6. JavaScript Dasar
7. Git & GitHub
8. React
9. Tailwind CSS
10. Membuat Website Lengkap

---
