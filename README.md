<p align="center">
  <img src="docs/img/banner.png" alt="Appakabar — chat ringan, cukup pakai email" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ky-Mind/Appakabar-release/releases/latest"><img src="https://img.shields.io/github/v/release/ky-Mind/Appakabar-release?style=for-the-badge&label=Unduh%20APK&color=0e1411&labelColor=aacc18&logo=android&logoColor=0e1411" alt="Unduh APK terbaru"></a>
  <a href="https://github.com/ky-Mind/Appakabar-release/releases/download/v3.6.1/appakabar-server-linux-x86_64.tar.gz"><img src="https://img.shields.io/badge/Server-Linux%20x86__64-0e1411?style=for-the-badge&logo=linux&logoColor=white&labelColor=34470e" alt="Unduh server"></a>
  <img src="https://img.shields.io/badge/lisensi-MIT-5c8a45" alt="MIT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 7.0+">
  <img src="https://img.shields.io/badge/APK-%C2%B1650%20KB-aacc18" alt="APK sekitar 650 KB">
  <img src="https://img.shields.io/badge/Server-Rust-000000?logo=rust&logoColor=white" alt="Server Rust">
  <img src="https://img.shields.io/badge/Login-Email-4285F4?logo=gmail&logoColor=white" alt="Login email">
</p>

**Appakabar** adalah aplikasi chat yang ringan, dibuat oleh **KyMind**. Bedanya dengan aplikasi chat lain: **kontak cukup ditambahkan lewat email**, tanpa nomor telepon. Aplikasinya ditulis native untuk Android, ukurannya hanya sekitar 650 KB, dan servernya bisa kamu jalankan sendiri di PC atau VPS.

Repo ini hanya berisi **berkas unduhan**. Kode sumbernya privat.

## Sekilas

<p align="center">
  <img src="docs/img/demo.gif" width="260" alt="Geser antar tab dan buka chat">
</p>

<p align="center">
  <img src="docs/img/chat.png" width="200" alt="Daftar chat">
  <img src="docs/img/percakapan.png" width="200" alt="Percakapan">
  <img src="docs/img/status.png" width="200" alt="Status">
</p>
<p align="center">
  <img src="docs/img/panggilan.png" width="200" alt="Riwayat panggilan">
  <img src="docs/img/telepon.png" width="200" alt="Panggilan suara">
  <img src="docs/img/izin.png" width="200" alt="Layar izin">
</p>

## Fitur

- **Masuk dengan email**: kode masuk dikirim ke email, tanpa nomor telepon
- **Tambah teman lewat email**, atau otomatis dari email di kontak HP yang sudah memakai Appakabar
- **Chat pribadi dan grup**: centang terkirim, diterima, dan dibaca, "sedang mengetik…", online dan terakhir dilihat (tetap online selama HP terhubung ke internet)
- **Info pesan**: lihat kapan pesan diterima dan dibaca, di grup per anggota
- **Notifikasi seperti WhatsApp**: foto pengirim, balas dan tandai dibaca langsung dari notifikasi, kartu panggilan Tolak/Jawab, dan pemberitahuan panggilan tak terjawab
- **Hemat baterai**: saat aplikasi tidak dibuka, HP hanya dibangunkan untuk pesan atau panggilan baru
- **Kirim apa saja**: foto, video, dokumen, musik, kontak, pesan suara (tahan untuk merekam), dan lokasi
- **Galeri dan layar File di dalam aplikasi**: pilih banyak foto/video sekaligus, pratinjau semua sebelum dikirim
- **Kamera di dalam aplikasi**: ketuk untuk foto, tahan untuk video (dengan timer), flash, balik kamera beranimasi, cubit untuk zoom
- **Pemutar video**: ketuk di mana saja untuk jeda/putar, bilah geser dan waktu
- **Balas, teruskan, salin, sematkan, dan hapus untuk semua**
- **Pesan sementara, sekali lihat, catatan video, dan kunci chat**
- **Grup lengkap**: sebut anggota dengan @, peran admin, izin anggota, dan tautan undangan
- **Bagikan ke Appakabar** langsung dari Galeri dan aplikasi lain
- **Status 24 jam**: teks berwarna, foto, atau video, lengkap dengan daftar yang sudah melihat
- **Chat resmi Appakabar**: kabar pembaruan dan info penting dalam satu chat bercentang
- **Panggilan suara dan video** terenkripsi ujung ke ujung (WebRTC), layar penuh saat ada panggilan masuk
- **Privasi seperti WhatsApp**: atur siapa yang melihat terakhir dilihat, foto profil, info, dan status; matikan konfirmasi dibaca; blokir kontak
- **Tema terang/gelap, wallpaper chat, ukuran huruf**, dan **bahasa Indonesia/English**
- **Pembaruan dari dalam aplikasi**: notifikasi saat ada versi baru, unduh dan pasang tanpa membuka browser
- **Tab geser** Chat, Pembaruan, Komunitas, Panggilan, plus **versi web** untuk desktop

## Unduh & pasang

| Berkas | Untuk |
|---|---|
| [appakabar.apk](https://github.com/ky-Mind/Appakabar-release/releases/latest/download/appakabar.apk) | HP Android 7.0 atau lebih baru |
| [appakabar-server-linux-x86_64.tar.gz](https://github.com/ky-Mind/Appakabar-release/releases/download/v3.6.1/appakabar-server-linux-x86_64.tar.gz) | Server untuk PC atau VPS Linux (sudah termasuk versi web) |

Aplikasi sudah terhubung ke server **appakabar.xianzing.my.id**. Kalau ingin memakai server sendiri, ikuti langkah 1; kalau tidak, langsung ke langkah 2.

**1. (Opsional) Jalankan server sendiri** di PC atau VPS Linux:

```bash
tar xzf appakabar-server-linux-x86_64.tar.gz
cd appakabar-server
./appakabar-server
```

Server mendengarkan di port `8080`. Versi web untuk desktop bisa dibuka di `http://<alamat-server>:8080`.

**2. Pasang APK** di HP: buka berkas `appakabar.apk`, lalu ketuk **Pasang**. Bila diminta, izinkan pemasangan dari browser.

**3. Masuk**: ketuk **Masuk dengan Google** atau isi email, lalu masukkan kode verifikasi yang dikirim ke email. (Memakai server sendiri? Tahan lama logo di layar masuk untuk mengganti alamat server.) Lalu tambahkan teman lewat email mereka.

> **Server sendiri tanpa SMTP** berjalan dalam **mode uji**: kode masuk langsung muncul di aplikasi, tapi hanya untuk perangkat di jaringan yang sama dengan server. Permintaan dari internet ditolak sampai `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, dan `SMTP_FROM` diatur. Untuk dibuka ke internet, pasang juga HTTPS (misalnya lewat reverse proxy atau Cloudflare Tunnel); panggilan dari versi web butuh HTTPS.

**Memperbarui:** mulai versi 3.4, Appakabar memberi notifikasi saat ada versi baru. Ketuk **Perbarui**, izinkan "pasang dari sumber ini" sekali, lalu pembaruan diunduh dan dipasang dari dalam aplikasi. Bisa juga dicek di **Setelan > Pembaruan aplikasi**. Chat dan login tetap tersimpan. Google Play Protect tetap bisa memeriksa aplikasi; itu keputusan Google, bukan aplikasi.

**Nama baru:** mulai versi 3.5 aplikasi ini bernama **Appakabar**. Chat dan login tetap tersimpan setelah pembaruan.

## Izin aplikasi

Semua izin boleh ditolak; hanya fitur terkait yang tidak bisa dipakai.

| Izin | Dipakai untuk |
|---|---|
| Notifikasi | Pesan, status, dan panggilan masuk |
| Kontak | Menemukan teman dari email di kontak HP |
| Kamera, Mikrofon | Foto, video, pesan suara, panggilan |
| Foto dan video, Musik dan audio | Mengirim berkas dari HP |
| Lokasi | Mengirim lokasi, hanya saat kamu menekan **Lokasi** |
| Perangkat sekitar | Headset Bluetooth saat panggilan |
| Telepon | Menandai kamu sibuk saat ada telepon biasa |

---

<p align="center"><sub>© KyMind · Dibuat oleh <a href="https://github.com/ky-Mind">ky-Mind</a> · <a href="https://kymind.web.id">kymind.web.id</a></sub></p>

## Lisensi

Dirilis di bawah lisensi [MIT](LICENSE) © 2026 ky-Mind. Bebas dipakai, diubah, dan disebarkan selama tetap menyertakan pemberitahuan hak cipta ini.
