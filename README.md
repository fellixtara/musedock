<div align="center">
  <img src="logo.png" alt="Logo MuseDock" width="160">

  <h1>MuseDock</h1>

  <p><strong>Container multi-akun Android untuk muse.ai, dengan sesi terpisah per akun, group chat, dan jalur VPN/proxy per akun.</strong></p>

  <p><em>Lightweight Android multi-account container for muse.ai: isolated sessions, group chat across accounts, and per-account VPN/proxy.</em></p>

  <p>
    <a href="https://github.com/fellixtara/musedock/releases/latest"><img src="https://img.shields.io/badge/DOWNLOAD_APK-RILIS_TERBARU-2D7FF9?style=for-the-badge&labelColor=4A4D55" alt="Download APK terbaru"></a>
    &nbsp;
    <a href="https://github.com/fellixtara/musedock/releases"><img src="https://img.shields.io/badge/HALAMAN_RELEASES-CHANGELOG-1F2328?style=for-the-badge&logo=github&labelColor=555860" alt="Halaman Releases"></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/OS-Android_8.0%2B_(API_26%2B)-2D7FF9?style=flat-square&labelColor=4A4D55" alt="Android 8.0+">
    <img src="https://img.shields.io/badge/Built_with-Kotlin_%2B_Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white&labelColor=4A4D55" alt="Kotlin + Compose">
    <img src="https://img.shields.io/badge/Install-Direct_APK-189E68?style=flat-square&labelColor=4A4D55" alt="Direct APK">
  </p>

  <p>
    <a href="#fitur">Fitur</a> &bull;
    <a href="#install-dan-update">Install dan update</a> &bull;
    <a href="#privasi">Privasi</a>
  </p>
</div>

---

Versi terbaru: **v1.9.4**.

## Fitur

- Banyak akun Muse dalam satu aplikasi, sesi dan cookie terpisah per akun.
- Group chat: kirim satu pesan ke 2-3 akun sekaligus dan baca semua
  balasannya di satu layar.
- Diskusi antar akun di grup (awalnya mati): satu akun menjawab, akun lain
  memeriksa, lalu akun pertama menulis hasil akhir. Memakai lebih banyak
  kuota, dan isi jawaban ikut dikirim ke akun lain di grup.
- Monitor kuota token, sesi, dan pemakaian RAM per akun. Tombol reload di
  Home memperbarui kuota semua akun yang sudah login, termasuk yang tidak
  aktif.
- Link dari chat dan grup dibuka di dalam MuseDock lewat jalur VPN akun
  yang sama. Membuka browser HP meminta konfirmasi dulu.
- Email akun dapat diisi sekali dan terisi otomatis di halaman login
  Muse. Password tetap diisi sendiri.
- Detail skill dengan gambar preview dan video contoh. Satu API key skill
  berlaku untuk satu perangkat; ganti HP atau install ulang perlu reset
  dari admin di [grup Telegram](https://t.me/musedock).
- VPN/proxy per akun: SOCKS5, HTTP, Tunnel SSH, VLESS, VMess, dan impor
  Webshare. Setiap akun dapat dikunci ke profil VPN-nya sendiri
  (sticky), atau memakai mode Global / Random per akun.
- Akun ber-VPN ditahan sampai VPN tersambung, dan tidak dibuka bila VPN
  gagal. Jika saklar utama VPN dimatikan, akun dibuka memakai IP
  perangkat.
- Status VPN realtime mengikuti sambungan sebenarnya, toggle auto-on saat
  aplikasi dibuka, dan tombol shutdown untuk mematikan VPN.
- Jalur VPN per Akun: beberapa akun dapat aktif bersamaan, masing-masing lewat VPN-nya sendiri. Nyalakan di Pengaturan.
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
- Dukungan & Komunitas di Pengaturan: donasi sukarela lewat QRIS dan
  [forum Telegram](https://t.me/musedock).
- Update aplikasi dari halaman Releases repo ini, dengan verifikasi
  SHA256 sebelum install.

## Install dan update

1. Unduh file `MuseDock-v1.9.4.apk` terbaru dari halaman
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
aplikasi. API key Skill, ID acak buatan
aplikasi, dan model HP hanya dikirim ke server skill resminya, dan fungsi
aplikasi (bridge) hanya bisa dipanggil oleh halaman muse.ai. MuseDock
tidak mengirim data akun ke server pengembang. Koneksi akun berjalan
langsung ke muse.ai, melalui VPN/proxy pilihan pengguna bila diaktifkan.

Backup Android dimatikan. Pindah HP berarti login dan mengisi profil VPN
lagi. Jika pernah memakai proxy dengan password saat backup Android
menyala, sebaiknya ganti password proxy itu.

Repo ini berisi dokumentasi dan rilis aplikasi. Kode sumber tidak
dipublikasikan di repo ini.
