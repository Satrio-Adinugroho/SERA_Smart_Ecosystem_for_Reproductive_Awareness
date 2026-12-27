# Riwayat progres SERA

1. **Setup proyek.** Workspace Cloud terhubung ke repository GitHub SERA. Pekerjaan dimulai dari commit awal yang berisi README.
2. **Persiapan skill.** Skill [clone-app](https://github.com/Birkenpapier/ai-app-cloner), [UX Discovery Interviewer](https://github.com/JacobLinCool/ux-discovery-interviewer-skill), dan [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) dipasang di `.agents/skills/`. Generator design system dan pencarian panduan aksesibilitas React Native diuji saat pemasangan UI UX Pro Max.
3. **Eksplorasi visual.** WHOOP dipilih sebagai referensi aplikasi Health & Fitness. Splash Netflix di Mobbin menjadi referensi untuk komposisi sederhana dengan wordmark di tengah.
4. **Iterasi splash.** Draft pertama memakai latar ungu gelap, orbit, dan wordmark putih. Revisi kedua menyederhanakan komposisi menjadi wordmark geometris mint di atas hijau gelap. Arah ketiga memakai latar hitam pekat dan wordmark serif putih gading dengan jarak antarhuruf berdasarkan referensi tipografi pengguna. Aset lokal terbaru ada di [sera-splash.svg](sera-splash.svg).
5. **Pembuatan di Figma.** Sambungan Figma Remote MCP di Codex CLI berhasil digunakan untuk membuat frame **SERA — Splash** di **Page 1** dengan layer teks yang bisa diedit. Ukuran, warna, dan pengaturan tipografi aktual tercatat di [AGENTS.md](../AGENTS.md).

6. **Layar smartband.** Frame **SERA — Sambungkan Smartband** terlihat di Figma pada Page 1, di sebelah frame splash. Layar memakai foto smartband hitam, gradasi hitam ke abu-abu arang, dan dua pilihan akses perangkat. [Spesifikasi layar smartband](sera-smartband-welcome.md)
7. **Layar profil.** Pengguna melaporkan layar profil sudah berhasil dibuat. Formulir memuat nama depan, nama belakang opsional, dan nama pengguna. [Spesifikasi layar profil](sera-profile.md)
8. **Pairing smartband.** Mockup kondisi menyambungkan dan terhubung sudah disiapkan menggunakan bentuk smartband SERA tampak atas. Kedua frame belum dibuat di Figma. [Spesifikasi layar pairing](sera-smartband-pairing.md)

Tahap proyek saat ini adalah desain UI/UX. Target pengguna, fitur inti, rincian perangkat, dan tujuan setelah pairing masih perlu ditentukan.

9. **Alur aplikasi.** Desain mencakup Profil Kesehatan, Beranda, Catatan Siklus dan Gejala, Tren Smartband, Skrining Awal PMOS, Laporan untuk Dokter, Panduan Makanan & Minuman, serta Perangkat & Privasi.
10. **Pemulihan workspace.** Checkout Cloud tersambung kembali. Draf lokal yang belum masuk Git tidak tersedia pada checkout yang pulih. Desain utama dibangun ulang sebagai satu prototipe dari brief dan keputusan desain yang sudah disepakati.
11. **Prototipe lengkap.** Alur dari Splash sampai laporan dan pengaturan sudah diuji di browser. Termasuk simpan dan edit catatan, jeda grafik, empat keadaan skrining, unduhan CSV, cetak PDF, filter bahan, serta penghapusan data contoh. [Prototipe HTML](sera-prototipe.html) · [Brief dan prompt Codex CLI](sera-prototipe.md)
