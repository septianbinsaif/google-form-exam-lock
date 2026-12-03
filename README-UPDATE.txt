PEMBARUAN WEBSITE GOOGLE FORM EXAM LOCK — VERSI LANDING PAGE 3.1.0

PERUBAHAN
1. Ilustrasi hero lama berbentuk perisai datar diganti visual 3D smartphone, QR scanner, dan perisai emas-biru.
2. Ditambahkan efek gerak halus pada visual 3D dan efek glow agar selaras dengan tema aplikasi.
3. Tombol utama "Informasi & pembaruan aplikasi" diganti menjadi "Unduh APK".
4. APK versi 3.1.0 milik Anda disertakan dan dipasang sebagai target unduhan langsung.
5. Gambar preview WhatsApp diperbarui dengan nama unik og-preview-v3.jpg untuk mengurangi kemungkinan memakai cache gambar sebelumnya.
6. Metadata Open Graph/Twitter disesuaikan dengan gambar preview baru.

FILE DI ROOT REPOSITORY
- index.html
- hero-3d.webp
- og-preview-v3.jpg
- favicon.svg
- .nojekyll
- google-form-exam-lock-v3.1.0.apk

PENTING
APK yang disertakan adalah file yang Anda unggah pada percakapan ini. Nama filenya dinormalisasi menjadi google-form-exam-lock-v3.1.0.apk.
Ukuran: 2,943,847 bytes (2.81 MB)
SHA-256: f6e22730d91ec130899b231dd0edb14bbdb8c2e431e87872f8a127a5de7ac5a5

LANGKAH PEMASANGAN
1. Buka repository: https://github.com/septianbinsaif/google-form-exam-lock
2. Pastikan branch yang aktif adalah main.
3. Jangan hapus repository atau mengubah pengaturan Pages.
4. Di root repository, unggah semua file dalam paket ini. Jika GitHub meminta konfirmasi penggantian index.html atau favicon.svg, pilih replace.
5. Pastikan file baru berada langsung di root, bukan dalam folder bertingkat.
6. Commit changes ke branch main.
7. Tunggu tab Actions sampai workflow github-pages selesai dengan tanda centang hijau.

FILE LAMA YANG BOLEH DIHAPUS SETELAH PAKET BARU BERHASIL DIUNGGAH
- styles.css (tidak digunakan lagi; CSS sudah menyatu di index.html)
- og-preview.png (metadata baru memakai og-preview-v3.jpg)
- og-preview.jpg lama (tidak digunakan lagi)
File README.md boleh dipertahankan. File .nojekyll lama boleh diganti dengan yang ada di paket baru.

PENGUJIAN SETELAH DEPLOY
1. Website:
   https://septianbinsaif.github.io/google-form-exam-lock/
2. Gambar preview WhatsApp:
   https://septianbinsaif.github.io/google-form-exam-lock/og-preview-v3.jpg
3. APK langsung:
   https://septianbinsaif.github.io/google-form-exam-lock/google-form-exam-lock-v3.1.0.apk
4. Bagikan URL baru ke WhatsApp:
   https://septianbinsaif.github.io/google-form-exam-lock/?share=apk310

Pastikan tes nomor 2 membuka gambar dan tes nomor 3 mulai mengunduh APK sebelum membagikan link ke orang lain.

PENGATURAN GITHUB PAGES
Settings > Pages
Source: Deploy from a branch
Branch: main
Folder: /(root)

CATATAN
Landing page ini merupakan halaman informasi dan unduhan. File APK akan dapat diunduh publik oleh siapa pun yang memiliki tautannya. Pastikan memang ingin membagikan APK secara publik sebelum melakukan commit.
