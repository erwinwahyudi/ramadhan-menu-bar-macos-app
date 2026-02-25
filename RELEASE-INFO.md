## RamadhanMenuBar v1.0.1 - Perbaikan Akurasi Waktu Sholat 🕌

Pembaruan penting untuk memastikan jadwal sholat di aplikasi Anda semakin akurat dan sesuai dengan jadwal resmi Kemenag RI untuk pengguna Indonesia dengan metode perhitungan Kemenag (method 20).

### 🐛 Perbaikan Kritis:

- **Akurasi Waktu Sholat**: Memperbaiki bug di mana waktu sholat bisa meleset hingga ~25 menit untuk beberapa kota di Indonesia (terutama di luar Pulau Jawa). Penyebabnya adalah koordinat lokasi yang tidak tepat saat menerjemahkan nama kota. Sekarang aplikasi menggunakan database koordinat lokal yang lebih akurat.

### ✨ Peningkatan:

- **Ikhtiyath Kemenag RI Otomatis**: Saat metode perhitungan Kemenag (method 20) dipilih, koreksi waktu kehati-hatian (ikhtiyath) kini diterapkan secara otomatis. Anda tidak perlu lagi mengisi koreksi waktu manual agar jadwal sesuai dengan Kemenag.
- **Koreksi Maghrib Cerdas**: Aplikasi secara otomatis mendeteksi apakah lokasi Anda berada di wilayah Bandung Raya dan menerapkan koreksi Maghrib yang sesuai (+8 menit untuk Bandung, +3 menit untuk kota lain).
- **Deteksi Lokasi Lebih Baik**: Penambahan layanan lokasi khusus dengan penanganan timeout dan izin akses yang lebih baik, termasuk panduan jika izin lokasi ditolak.
- **Pemeriksa Pembaruan**: Aplikasi kini bisa mengecek apakah ada versi terbaru yang tersedia langsung dari tab Tentang.
- **Label "1/3 Malam Terakhir"**: Perbaikan label dari "1/3 Malam" menjadi "1/3 Malam Terakhir" agar lebih jelas.

### 📊 Hasil Setelah Pembaruan:

Selisih waktu sholat aplikasi dibanding data resmi Kemenag RI kini hanya **0-1 menit** (sebelumnya bisa 20-25 menit untuk beberapa kota). Telah diverifikasi menggunakan data MyQuran API (sumber resmi Kemenag) untuk berbagai kota termasuk Kab. Sintang, Kalimantan Barat.

> ⚠️ **Saran**: Setelah update, buka Pengaturan → pilih kembali kota Anda → Simpan Pengaturan, agar koordinat lokasi diperbarui.

---



### ✨ Fitur Utama di Versi 1.0.0:

- **Jadwal di Menu Bar**: Pantau waktu shalat dan hitung mundur puasa langsung dari layar Mac Anda.
- **Deteksi Lokasi**: Aplikasi akan otomatis mencari lokasi Anda saat berpindah tempat.
- **Pencarian Kota Offline**: Tersedia daftar ratusan kota di Indonesia jika Anda ingin memilih secara manual tanpa internet.
- **Perhitungan Akurat**: Menggunakan standar Kemenag RI, dilengkapi dengan fitur koreksi waktu jika adzan masjid di sekitar Anda berbeda beberapa menit.
- **Kustomisasi Bebas**: Atur informasi apa yang Anda ingin tampilkan di Menu Bar sesuai selera.
- **Cek Pembaruan**: Dapatkan pemberitahuan otomatis bila ada versi aplikasi yang lebih baru.

###  Catatan Penting Akses Lokasi:
Agar jadwal bisa menyesuaikan dengan lokasi Anda sekarang, pastikan aplikasi ini diizinkan untuk melihat lokasi Mac Anda. Jika terlewat, Anda bisa menyalakannya di `Pengaturan Sistem (System Settings) > Privasi & Keamanan (Privacy & Security) > Layanan Lokasi (Location Services)`. Jika tak diizinkan, deteksi otomatis tidak akan berjalan.

Selamat menyambut bulan puasa! Kami harap kehadiran aplikasi ini dapat membawa manfaat lebih dan membatu Anda membagi waktu beribadah selama menggunakan Mac. 🙏
