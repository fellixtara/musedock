# MuseDock

MuseDock adalah aplikasi Android untuk mengelola beberapa akun Muse
(muse.ai) dalam satu aplikasi, dengan profil browser terpisah per akun
dan jalur VPN/proxy per akun.

## Fitur

- Banyak akun Muse dalam satu aplikasi, sesi dan cookie terpisah per akun.
- Monitor kuota token, sesi, dan pemakaian RAM per akun.
- VPN/proxy per akun: SOCKS5, HTTP, Tunnel SSH, VLESS, VMess, dan impor
  Webshare. Setiap akun dapat dikunci ke profil VPN-nya sendiri
  (sticky), atau memakai mode Global / Random per akun.
- Fail-closed: bila VPN mati atau gagal, akun tidak dibuka dan IP asli
  perangkat tidak bocor.
- Status VPN realtime, toggle auto-on saat aplikasi dibuka, dan tombol
  shutdown untuk mematikan VPN.
- Update aplikasi dari halaman Releases repo ini, dengan verifikasi
  SHA256 sebelum install.

## Install dan update

1. Unduh file `MuseDock-vX.Y.Z.apk` terbaru dari halaman
   [Releases](https://github.com/fellixtara/musedock/releases).
2. Install APK tersebut. Versi baru dapat langsung menimpa versi lama,
   data akun dan profil VPN tetap aman.
3. Di dalam aplikasi, menu Pengaturan → Cek Update menampilkan daftar
   rilis dan dapat mengunduh serta memasang versi terbaru.

Android 8.0 (API 26) atau lebih baru, arsitektur arm64.

## Privasi

Data akun, cookie sesi, dan profil VPN tersimpan di perangkat pengguna.
Kredensial profil VPN tersimpan terenkripsi di aplikasi. MuseDock tidak
mengirim data akun ke server pengembang. Koneksi akun berjalan langsung
ke muse.ai, melalui VPN/proxy pilihan pengguna bila diaktifkan.

Repo ini berisi dokumentasi dan rilis aplikasi. Kode sumber tidak
dipublikasikan di repo ini.
