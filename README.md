# SIAKRAM Releases

Distribusi APK pratinjau dan pengujian LAN SIAKRAM untuk Ragam Idé Coffee Shop. Repository ini hanya berisi informasi rilis dan aset APK; source aplikasi tetap privat.

Unduh APK melalui [GitHub Releases](https://github.com/bzt29/siakram-releases/releases). Android 7.0 atau lebih baru. Versi **SIAKRAM Local** membuka login API; atur alamat IP LAN komputer melalui **Atur server lokal**, jalankan backend Laravel, lalu login dengan akun karyawan dari web. HP dan komputer harus berada di jaringan yang sama. Data disimpan melalui backend ke database komputer, bukan koneksi MySQL langsung dari HP.

**Masuk demo** tetap memakai simulasi lokal dan tidak mengirim data ke Laravel. Peta dan pemeriksaan pembaruan memerlukan internet. Versi Local memperbarui paket demo sebelumnya dengan application ID dan signing yang sama.

Unduhan pembaruan menggunakan pengelola unduhan Android. APK diperiksa SHA-256, application ID, versi dan sertifikat sebelum installer dibuka. Pemasangan tetap memerlukan persetujuan pengguna. Tidak ada token GitHub di APK.

HTTP hanya tersedia pada versi pengujian LAN dengan IP privat. Gunakan jaringan tepercaya; produksi tetap memerlukan HTTPS. Ini prerelease pengujian; kamera/GPS, pembaruan pada HP fisik dan alur presensi produksi masih memerlukan UAT. Tidak ada database/kredensial yang dibundel di APK.
