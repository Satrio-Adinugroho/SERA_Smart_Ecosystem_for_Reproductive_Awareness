# SERA — Prototipe HTML Lengkap

Buka [sera-prototipe.html](sera-prototipe.html) di browser. File memuat seluruh antarmuka, interaksi, wordmark, dan ilustrasi. Font Cormorant Garamond dan Inter dimuat jika tersedia. Browser memakai font pengganti saat offline.

## Alur demo

| Bagian | Interaksi |
|---|---|
| Onboarding | Splash → Sambungkan Smartband → Profil → Pairing → Smartband Terhubung → Profil Kesehatan → Beranda. Jalur **Belum punya smartband** mendemokan pencatatan tanpa perangkat. |
| Pencatatan | Catat tanggal mulai siklus, tambahkan tanggal selesai dari riwayat, dan isi gejala. Catatan tetap tersedia saat berpindah layar selama sesi demo. |
| Tren | Ubah metrik dan rentang 24 jam, 7 hari, atau 30 hari. Pilih interval tanpa pembacaan untuk melihat jeda grafik. Muat pembacaan contoh lewat kontrol peninjauan atau aksi Sinkronkan pada pengaturan. |
| Skrining | Pilih Data belum cukup, Rendah–normal, Abu-abu, atau Tinggi. Tinjau sumber dan buka persiapan konsultasi dari dua zona terakhir. |
| Laporan | Pilih periode dan format, pratinjau isi, simpan PDF melalui cetak browser, atau unduh CSV. CSV menyimpan interval kosong dengan status tidak tersedia. |
| Panduan dan pengaturan | Buka kategori, detail bahan, dan filter preferensi. Periksa sambung ulang perangkat, pengingat, penggunaan data, serta konfirmasi hapus data contoh. |

Koneksi, sinyal sensor, dan zona skrining adalah simulasi. Prototipe belum memiliki koneksi Bluetooth, pengingat terjadwal, akun, penyimpanan permanen, atau model klinis. Foto smartband dari draf Cloud sebelumnya tidak tersedia pada checkout yang pulih. Layar gabungan menggunakan ilustrasi smartband untuk demo, serta foto makanan baru yang dibuat untuk kartu panduan. Keputusan tentang input hasil laboratorium tetap terbuka.

## Prompt Codex CLI untuk Figma

```text
Baca AGENTS.md dan design/sera-prototipe.md. Buka design/sera-prototipe.html dan gunakan Daftar layar serta alur klik sebagai acuan.

Di Page 1 file Figma SERA, periksa frame yang sudah ada. Pakai kembali komponen dan frame yang sudah dibuat. Lengkapi frame yang masih kurang pada alur Splash, Sambungkan Smartband, Profil, Pairing, Smartband Terhubung, Profil Kesehatan, Beranda, Catatan Siklus dan Gejala, Tren, Skrining, Laporan, Panduan, dan Perangkat & Privasi.

Gunakan frame iOS 393 × 852 px dan layer yang bisa diedit. Hubungkan alur di mode Prototype. Tandai pengukuran dan zona skrining sebagai data contoh. Pertahankan foto smartband yang sudah ada di Figma.

Periksa jalur utama dari Splash sampai membuka laporan, serta sambung ulang dan konfirmasi hapus data di Pengaturan. Laporkan tautan frame yang dibuat atau diperbarui dan interaksi yang berhasil diperiksa.
```

[File Figma SERA](https://www.figma.com/design/N55zkfHz72IQVZC0hhsJEy/Untitled?node-id=0-1)
