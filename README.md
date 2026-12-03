# GOOGLE FORM EXAM LOCK — GitHub Pages

Landing page publik dengan metadata Open Graph untuk menampilkan kartu pratinjau ketika tautan dibagikan melalui WhatsApp dan aplikasi pesan lain.

## 1. Ganti alamat GitHub Pages

Buka `index.html`, lalu ganti seluruh teks `USERNAME` dengan username GitHub Anda. Contoh, jika username GitHub adalah `septiansyahputra`, alamat situs yang digunakan:

`https://septiansyahputra.github.io/google-form-exam-lock/`

Pastikan penggantian dilakukan pada tag `canonical`, `og:url`, `og:image`, `og:image:secure_url`, dan `twitter:image`.

Jika nama repository atau alamat Pages berbeda, sesuaikan seluruh URL tersebut dengan alamat situs yang sebenarnya. URL gambar pratinjau harus dapat diakses secara publik melalui HTTPS.

## 2. Upload ke GitHub

1. Buat repository baru bernama `google-form-exam-lock`.
2. Upload semua isi folder ini ke root repository. Pastikan `index.html` berada langsung di root, bukan di dalam subfolder tambahan.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu simpan.
6. Tunggu sampai GitHub Pages menerbitkan alamat website.

## 3. Uji pratinjau WhatsApp

Setelah situs publik aktif, kirim URL halaman ke chat WhatsApp. WhatsApp mengambil judul, deskripsi, dan gambar dari metadata Open Graph di `index.html`. Pengambilan metadata dapat membutuhkan waktu dan cache pratinjau lama mungkin masih tersimpan.

Jika mengubah gambar atau metadata, gunakan nama file gambar baru atau ubah URL gambar dengan query versi, lalu perbarui nilai `og:image` dan `twitter:image`.

## Isi situs

- `index.html` — halaman landing dan metadata Open Graph/Twitter Card.
- `styles.css` — tampilan responsif navy, hitam, dan emas.
- `assets/og-preview.png` — gambar kartu pratinjau 1200 × 630 px.
- `assets/favicon.svg` — ikon tab browser.

## Informasi aplikasi yang ditampilkan

- Nama: GOOGLE FORM EXAM LOCK
- Deskripsi: aplikasi Android pendamping ujian berbasis Google Form
- Versi yang ditampilkan: 3.1.0
- Pengembang: Septian Syahputra, A.Md.Kom
- Kanal aplikasi/pembaruan: https://bit.ly/Aplikasi-Pencegah-Kecurangan-Ujian

Catatan: halaman ini merupakan situs informasi terpisah dari aplikasi Android. Ia tidak meng-host atau memasang APK secara otomatis.
