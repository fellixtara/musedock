<p align="center"><img src="logo.png" alt="Logo MuseDock" width="160"></p>

# MuseDock

MuseDock adalah aplikasi Android untuk mengelola beberapa akun Muse
(muse.ai) dalam satu aplikasi, dengan profil browser terpisah per akun
dan jalur VPN/proxy per akun.

Versi terbaru: **v1.8.1**.

## Fitur

- Banyak akun Muse dalam satu aplikasi, sesi dan cookie terpisah per akun.
- Monitor kuota token, sesi, dan pemakaian RAM per akun.
- VPN/proxy per akun: SOCKS5, HTTP, Tunnel SSH, VLESS, VMess, dan impor
  Webshare. Setiap akun dapat dikunci ke profil VPN-nya sendiri
  (sticky), atau memakai mode Global / Random per akun.
- Akun ber-VPN ditahan sampai VPN tersambung, dan tidak dibuka bila VPN
  gagal. Jika saklar utama VPN dimatikan, akun dibuka memakai IP
  perangkat.
- Status VPN realtime mengikuti sambungan sebenarnya, toggle auto-on saat
  aplikasi dibuka, dan tombol shutdown untuk mematikan VPN.
- Jalur VPN per Akun (beta): beberapa akun dapat aktif bersamaan, masing-masing lewat VPN-nya sendiri. Nyalakan di Pengaturan.
- VPN menyambung ulang otomatis saat jaringan berganti atau sambungan
  putus. Selama putus, koneksi akunnya ditahan.
- Pilih teks di chat: tekan lama pesan, ketuk **Pilih teks**, lalu salin
  bagian yang diperlukan.
- Zona Waktu per akun mengikuti lokasi VPN (awalnya mati).
- Simpan asset dari chat: file benar-benar tersimpan dengan nama asli dari
  Muse, dan hanya satu notifikasi hasil yang ditampilkan.
- Auto-Approval terbatas, termasuk menerima gambar, video, audio, dan PDF
  dari kontak melalui toggle terpisah (awalnya mati).
- Ikon aplikasi baru, dan ikon globe menampilkan IP, lokasi, dan zona
  waktu.
- Log MuseDock: satu file untuk unduhan, akun, VPN, dan Auto-Approval.
- Update aplikasi dari halaman Releases repo ini, dengan verifikasi
  SHA256 sebelum install.

## Install dan update

1. Unduh file `MuseDock-v1.8.1.apk` terbaru dari halaman
   [Releases](https://github.com/fellixtara/musedock/releases).
2. Install APK tersebut. Versi baru dapat langsung menimpa versi lama,
   jangan uninstall, agar data akun dan profil VPN tetap aman.
3. Di dalam aplikasi, menu Pengaturan → Cek Update menampilkan daftar
   rilis dan dapat mengunduh serta memasang versi terbaru.

Android 8.0 (API 26) atau lebih baru, arsitektur arm64. Pada HP dengan
WebView tanpa dukungan multi-profil, MuseDock dibatasi ke satu akun.

## Privasi

Data akun, cookie sesi, dan profil VPN tersimpan di perangkat pengguna.
Kredensial profil VPN, termasuk password proxy, tersimpan terenkripsi di
aplikasi. API key Skill hanya dikirim ke server resminya, dan fungsi
aplikasi (bridge) hanya bisa dipanggil oleh halaman muse.ai. MuseDock
tidak mengirim data akun ke server pengembang. Koneksi akun berjalan
langsung ke muse.ai, melalui VPN/proxy pilihan pengguna bila diaktifkan.

Backup Android dimatikan. Pindah HP berarti login dan mengisi profil VPN
lagi. Jika pernah memakai proxy dengan password saat backup Android
menyala, sebaiknya ganti password proxy itu.

Repo ini berisi dokumentasi dan rilis aplikasi. Kode sumber tidak
dipublikasikan di repo ini.
