# SERA — Pairing Smartband

Buat dua frame **393 × 852 px** di Page 1, di sebelah kanan **SERA — Profil**. Gunakan prototipe untuk menunjukkan perubahan status dari proses menyambungkan ke keberhasilan. Implementasi Bluetooth ada di luar lingkup desain ini.

[File Figma SERA](https://www.figma.com/design/N55zkfHz72IQVZC0hhsJEy/Untitled?node-id=0-1)

## Komposisi bersama

- Gunakan margin horizontal 24 px dan fill linear vertikal #0A0A0A (0%), #202020 (55%), #383838 (100%). Gunakan tombol Kembali 44 × 44 px di x=24, y=58 seperti di layar Profil.
- Letakkan judul rata kiri pada x=24, sekitar y=140, dengan Cormorant Garamond Regular 39 px dan warna #F2EFE9. Teks pendukung memakai Inter Regular 16 px, warna #C0BAB0, dan line height 24 px.
- Tempatkan ilustrasi perangkat langsung di atas gradasi layar, tanpa panel, bidang isi, atau garis bingkai di belakangnya.
- Susun perangkat berdampingan dengan pusat vertikal sekitar y=476 px. Gunakan ponsel yang ramping dan lebih tinggi di kiri, sekitar 144 × 304 px, pada x=39, y=324. Tampilkan ponsel tanpa casing. Gunakan layar hitam hingga dekat tepi, garis tipis bodi metal abu-abu #77736F sekitar 1,5 px, dan wordmark SERA kecil. Di kanan, tempatkan smartband tegak sekitar 60 × 268 px dengan pusat x=300, y=476. Putar tampak atas dari model pengguna 90° agar kapsul memanjang vertikal dan titik bulat berada di bagian atas.
- Hubungkan kedua perangkat dengan garis horizontal dan indikator status 21 px, terpusat di x=232, y=476. Tampilkan label **Smartband SERA** di bawah smartband dengan Inter 13 px dan baseline sekitar y=642 px.
- Letakkan tombol **Lanjutkan** di x=24, y=748, lebar 345 px dan tinggi 52 px, radius 14 px. Buat teks, perangkat, indikator, dan tombol sebagai layer yang bisa diedit.

## Status

| Frame | Judul dan teks | Indikator | Tombol Lanjutkan |
|---|---|---|---|
| **SERA — Pairing Smartband** | **Menyambungkan…** / Dekatkan smartband ke ponsel dan pastikan Bluetooth aktif. | Garis putus-putus dan tiga titik, warna #D7C195. | Nonaktif, latar #4A4845 dan teks #C0BAB0. |
| **SERA — Smartband Terhubung** | **Smartband terhubung** / Smartband SERA sudah siap digunakan. | Garis utuh dan tanda centang, warna #ABD8BF. | Aktif, latar #F2EFE9 dan teks #0A0A0A. |

Untuk demo, hubungkan aksi **Lanjutkan** dari layar Profil ke frame Pairing, lalu gunakan transisi prototipe After Delay sekitar 1,2 detik menuju frame Terhubung. Durasi ini hanya simulasi. Pada aplikasi, status terhubung hanya ditampilkan setelah koneksi dikonfirmasi. Tombol kembali dari Pairing membatalkan percobaan dan kembali ke Profil. Tujuan setelah **Lanjutkan** pada frame Terhubung masih perlu ditentukan.

Jika pairing gagal, tampilkan pesan dan aksi **Coba lagi** pada rancangan lanjutan. Langkah menyalakan mode pairing pada model smartband perlu dikonfirmasi sebelum ditulis sebagai instruksi spesifik.
