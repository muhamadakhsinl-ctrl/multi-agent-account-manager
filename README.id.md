# 叠号（Multi-Agent Account Manager）

[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-0064e0?style=flat-square)](https://linux.do/)

> 📖 Versi Bahasa Indonesia dari README ini. Untuk versi Mandarin, lihat [README.md](README.md).

## Gabung Grup AI 交流 「叠号」

<p>
  <img src="public/community-qr.jpg" alt="Kode QR grup QQ 叠号" width="220" />
  <img src="public/community-wechat-qr.jpg" alt="Kode QR grup WeChat 叠号" width="220" />
</p>

> Laporan masalah · Minta adaptasi platform AI baru · Diskusi trik multi-akun｜Nomor grup QQ **`1134249277`** · Pindai kode untuk gabung grup WeChat · [Grup Telegram](https://t.me/+MvesIGdQFGxiODk9)

Aplikasi lintas platform (macOS / Windows / Android / iOS) berbasis Tauri 2 untuk isolasi dan perpindahan cepat antar-akun asisten AI. Setelah terinstal, nama aplikasinya adalah **叠号**.

## Layanan yang Didukung & Fitur Utama

| Layanan | Status | Keterangan |
| --- | --- | --- |
| **Muse · Meta** | Aktif | Isolasi sesi mandiri, kanal protokol native Noise/Protobuf (termasuk balasan media), pengenalan email, sinkronisasi detail kuota & kuota ekstra, pratinjau Space |
| **Hark** | Aktif | Isolasi sesi mandiri, kirim-terima protokol native dan login PKCE lewat browser sistem tanpa tempel, pengenalan email, sinkronisasi kuota batas ganda harian/bulanan |
| **Cue (`cue.im`)** | Aktif | Protokol streaming RPC native + Socket.IO, login Google OAuth tanpa tempel, multi-peran (sinkronisasi Agent resmi + peran kustom dengan sesi & ikatan grup mandiri), sinkronisasi poin harian/ekstra |
| **小豆 (kanal native Doubao)** | Aktif | Obrolan tunggal & grup streaming lewat protokol native murni, mendukung tiga cara masuk tanpa web: kode verifikasi nomor ponsel, pindai ponsel, dan Cookie |
| **ChatGPT · Dot** | Aktif | OAuth PKCE resmi OpenAI (callback otomatis `localhost:1455`), obrolan tunggal/grup langsung lewat protokol native `aeon`, sinkronisasi real-time batas 5 jam/mingguan & saldo Credits |
| **API / CLI eksternal / situs kustom** | Tersedia untuk obrolan tunggal/grup | API yang kompatibel dengan OpenAI & CLI lokal mendukung kolaborasi grup; mendukung penambahan situs web terisolasi kustom seperti ChatGPT / Claude / Gemini |

- **Tata letak tiga kolom ala WeChat di desktop dengan tampilan kuota ringkas**:
  - Bagian atas mendukung **「Navigasi」「Daftar」** yang bisa dilipat secara mandiri, dipadukan dengan kolom kiri yang bisa diseret dan terlipat otomatis saat menyempit.
  - Daftar akun menyediakan **bilah progres kuota ringkas & hitung mundur reset singkat** di sisi kiri; arahkan kursor untuk memunculkan **kartu detail kuota lengkap / kuota ekstra / Credits** yang tidak menutupi konten.
  - Toolbar atas berisi **「Ganti akun cerdas」** (sekali klik beralih ke akun di platform yang sama dengan sisa kuota terbanyak), **「Urutkan kuota」**, **「Perbarui kuota」**, **「Ringkasan」**, dan **「+ Situs kustom」**.
- **Isolasi multi-akun tingkat native**: macOS & iOS (iOS 17+) memakai `WKWebsiteDataStore` UUID mandiri, Windows memakai `UserDataFolder` WebView2 mandiri, Android memakai `MULTI_PROFILE` WebView mandiri.
- **Obrolan ringan native & kanal koneksi langsung protokol (semua platform)**:
  - **Muse**: obrolan langsung & balasan multimedia lewat gateway GraphQL dan WebSocket terenkripsi `Noise_XX_25519_AESGCM_SHA256` + protokol Protobuf; otomatis kembali ke WebView saat dibatasi atau bermasalah.
  - **Hark**: kirim-terima native & pengambilan lampiran lewat `/api/conversations/main`, `/api/sync/poll`, `/api/messages/send`; mendukung membuka browser default sistem untuk menyelesaikan PKCE + Loopback OAuth otomatis dan menulis Cookie `.hark.com`.
  - **Cue (`cue.im`)**: obrolan tunggal, grup & sinkronisasi poin native lewat RPC `UserService` / `SessionService` dan kanal streaming Socket.IO; mendukung **bilah peran** di atas (sekali klik **「Sinkronkan Agen」** untuk menarik Agent resmi dari cloud, atau klik **「+ Peran」** untuk membuat peran lokal kustom dengan riwayat mandiri agar tidak tercampur).
  - **小豆 / ChatGPT Dot**: kanal langsung protokol native penuh (Dot mendukung callback OAuth resmi `localhost:1455` & sinkronisasi batas real-time `/backend-api/wham/usage`), kirim-terima & ikut obrolan grup tanpa perlu membuka halaman web terkait.
  - **Kartu obrolan ringan (Hark / Muse sekali klik)**: mendukung pengaktifan obrolan ringan native lewat ikon ⚡ di baris akun atau di 「Pengaturan akun」 (obrolan langsung, kartu persetujuan & otorisasi interaksi otomatis, tautan Markdown terbuka ke luar, ekspor obrolan & pencarian teks penuh), membebaskan memori WebView kanan/latar belakang; sekali klik kembali ke web untuk operasi halaman yang kompleks.
- **Zoom font & antarmuka & pergantian Bahasa Mandarin/Indonesia/Inggris**:
  - Mendukung pemilihan **「Bahasa antarmuka」** di pengaturan (Bahasa Mandarin Sederhana / Bahasa Indonesia / English, berlaku real-time).
  - Mendukung **「Font & zoom antarmuka」** (`70%–150%`, preset umum `80% / 90% / 100% / 110% / 125%`), pratinjau real-time dan otomatis kembali saat dibatalkan, antarmuka utama & halaman web bawaan di kanan terskala serentak tanpa jeda; desktop juga mendukung pintasan `Cmd/Ctrl + +/-/0` dan `Ctrl + scroll` di halaman web kanan untuk penyesuaian halus.
- **Pengingat pesan & efek suara notifikasi**:
  - Mendukung **notifikasi sistem pop-up**, **pemutaran suara**, **volume suara (10%–100%)**, dan **hanya beri tahu saat jendela di latar belakang atau di luar obrolan aktif** untuk balasan AI di obrolan langsung & grup lewat protokol.
  - Bawaan **4 set suara notifikasi orisinal bebas hak cipta** (**Kristal / Gelembung / Marimba / Piano Lembut**), serta dukungan unggah audio kustom `MP3 / WAV / M4A / OGG` (di bawah `2MB`) dan pratinjau sekali klik.
- **Tata letak ala WeChat / QQ di perangkat seluler (iOS / Android)**:
  - Bagian bawah menyediakan navigasi tiga kolom **「Pesan」「Kontak」「Saya」** dengan menu cepat `+` di kanan atas; 「Kontak」 memakai grup lipat ala QQ (Obrolan grup saya / Muse / Hark / Cue / 小豆 / Dot / anggota API·CLI / situs kustom) & pencarian instan; obrolan tunggal & grup memakai tata letak imersif layar penuh, avatar simetris kiri-kanan, dan pemisah waktu 5 menit/antar-hari di tengah; sinkronisasi global, pengaturan, tema, pengelolaan proxy pool & pemeriksaan pembaruan terkumpul di halaman **「Saya」**.
- **Kolaborasi obrolan grup multi-akun (semua platform)**:
  - Desktop mendukung campuran anggota web & protokol; perangkat seluler (iOS / Android) ikut obrolan grup lewat koneksi langsung protokol native & OpenAI API; mendukung **ikatan peran Cue** serta `@anggota(kanal)` untuk menghilangkan ambiguitas akun bernama sama antar-kanal, dan mendukung tampilan & unduhan langsung lampiran multimedia kanal protokol.
  - Mendukung tiga mode kolaborasi **diskusi paralel**, **aliran tinjauan**, **estafet A2A**; mendukung penyebutan `@anggota`, `@kanal`, dan `@semua`; pemilihan akun otomatis per kanal berdasarkan sisa kuota dengan dukungan pergantian otomatis saat gagal & pendinginan (cooldown).
  - Mendukung kemampuan orkestrasi lanjutan seperti **konteks bersama & skill (Skills)**, **pengaturan peran anggota**, **simpan kesimpulan ronde ini**, **topik baru**, **penggantian kustom adaptor selector situs**, dll.; Windows WebView2 mendukung seret file & pengambilalihan unduhan.
- **Sinkronisasi end-to-end terenkripsi multi-perangkat (empat platform saling terhubung)**:
  - **Mendukung pemilihan akun per akun untuk sinkronisasi/ekspor** dan sakelar mandiri **「Sertakan konfigurasi proxy akun」** (nonaktif secara default, disarankan mati untuk lintas perangkat).
  - **Transfer langsung LAN via pindai kode**: otomatis memfilter TUN proxy / kartu jaringan virtual dan mengenali IP LAN fisik asli, memakai enkripsi end-to-end `AES-256-GCM`, otomatis menutup setelah 3 menit atau maks. 3 kali penarikan; iOS / Android mendukung kamera native untuk memindai & menarik-gabungkan sekali klik.
  - **Kanal relay terenkripsi zero-knowledge Cloudflare opsional (nonaktif secara default)**: saat lintas jaringan atau proxy menyulitkan koneksi LAN langsung, dapat diaktifkan manual (default memakai `https://sync.ldjx7.qzz.io`, atau bangun sendiri [`relay-worker/`](relay-worker)); kunci sekali pakai 256-bit dibuat lokal dan hanya ada di kode QR/string sinkronisasi, server hanya menyimpan ciphertext sementara dan langsung menghapusnya setelah 3 menit atau setelah penarikan.
  - **Sinkronisasi cloud multi-backend tanpa terasa**: mendukung **WebDAV** (Nutstore/Nextcloud/AList/NAS), **Gist privat GitHub** (kosongkan untuk auto-buat), **slot persisten Cloudflare Worker self-hosted** (`relay-worker/` `/v1/cloud/:slot`), dan **endpoint HTTP kustom** (URL presigned S3/R2 atau `GET/PUT` self-hosted); mendukung **unggah otomatis 3 detik setelah login**, **tarik-pulih otomatis saat kembali ke foreground / akun keluar** (berdasarkan timestamp login per akun agar tidak menimpa), serta **ikatan sekali klik antar-perangkat lewat kode QR konfigurasi (`maam-cloud-cfg://`)**.
  - **File cadangan terenkripsi `.maam`**: mendukung ekspor & impor konfigurasi akun, proxy, zona waktu, obrolan grup & Cookie login wadah terisolasi; penulisan ke disk memakai gabungan inkremental yang hanya menambah (tidak menghapus), mempertahankan data lokal yang sudah ada.
- **Jaga tetap hidup (keep-alive) anti-pembatasan laju untuk proxy yang sama & kontrol frekuensi deteksi (desktop)**:
  - Mendukung 「Satu akun aktif per proxy」 dan 「Interval keep-alive / deteksi kuota diam-diam di latar belakang」 kustom (`0–120` menit, `0` berarti hanya manual).
- **Persetujuan otomatis izin tool & pemeriksaan-pemulihan status login (semua platform)**:
  - Otomatis mengenali permintaan otorisasi baca/tulis keamanan di koneksi langsung protokol & halaman keep-alive, serta memblokir operasi berisiko tinggi seperti hapus/keluar/logout/pembayaran; otomatis mendeteksi halaman keluar/terbatas yang abnormal dan menyediakan **hapus sesi & masuk ulang** sekali klik.
- **Proxy pool lanjutan & relay global dua hop**:
  - Mendukung proxy HTTP / SOCKS5 mandiri per akun, serta **proxy pool router lintas kanal** (mendukung parsing node langganan airport Clash/Base64 & `vmess / vless / ss / trojan / hysteria2 / tuic`, filter wilayah, uji kecepatan nyata lewat pintu masuk platform target, **lewati TUN sistem untuk node koneksi langsung**, pin node per akun, template Resin `{account}`, dan failover otomatis).
  - Desktop menambahkan **proxy relay global (dua hop)**: dapat mengaktifkan rantai dua lapis `relay → IP landing` di proxy pool atau per akun; perangkat tidak perlu menjalankan proxy sistem Clash / Shadowrocket untuk mengakses proxy landing lewat node relay.
- **Ganti akun cepat, tray & pembaruan**:
  - Mendukung pintasan ganti akun `⌘1~9` / `Ctrl+1~9` serta `⌘↑`/`⌘↓`/`⌘[`/`⌘]`, pintasan global tampil/sembunyi, minimize ke system tray saat menutup, tampilan masa berlaku Cookie & salin sekali klik, serta pembaruan dalam aplikasi dengan verifikasi `SHA-256` dari GitHub Releases.

---

## Panduan Penggunaan Fitur Utama

### 1. Ringkasan pengaturan aplikasi (desktop / seluler)

Di desktop, klik **「Pengaturan」** di kiri bawah (di seluler buka **「Saya → Pengaturan aplikasi」**) untuk mengatur antarmuka, protokol, notifikasi & strategi keep-alive secara terpusat:

| Item pengaturan | Nilai default / opsi | Keterangan |
| --- | --- | --- |
| **Bahasa antarmuka** | `Bahasa Mandarin Sederhana` / `Bahasa Indonesia` / `English` | Berlaku real-time setelah diganti, antarmuka lengkap dalam tiga bahasa. |
| **Font & zoom antarmuka** | `70%–150%` (umum `80/90/100/110/125%`) | Pratinjau real-time ukuran font antarmuka utama & halaman web bawaan (terskala serentak tanpa jeda); desktop mendukung `Cmd/Ctrl + +/-/0`, halaman web kanan mendukung `Ctrl + scroll` untuk penyesuaian halus, klik 「Batal」 untuk kembali otomatis. |
| **Minimize ke system tray saat menutup jendela utama** (desktop) | Aktif | Menutup jendela utama tidak keluar dari proses, ikon tray tetap ada dan pesan protokol latar belakang tetap diterima; dapat keluar sepenuhnya dari menu tray. |
| **Persetujuan otomatis permintaan izin** | Aktif | Otomatis mengizinkan otorisasi baca/tulis keamanan di obrolan tunggal/grup protokol & halaman keep-alive, memblokir operasi berisiko tinggi seperti hapus, keluar, logout, pembayaran, ganti kata sandi. |
| **Satu akun aktif per proxy** (desktop) | Aktif | Akun di platform yang sama yang belum memasang proxy mandiri atau berbagi proxy yang sama hanya mempertahankan jendela aktif saat ini; ganti akun otomatis melepas jendela lama untuk mencegah pembatasan IP; jika masing-masing sudah memakai proxy keluar mandiri, dapat dimatikan untuk mengembalikan pemanasan latar belakang penuh. |
| **Aktifkan akselerasi koneksi langsung protokol** | Aktif | Mencakup Hark / Muse / Cue / 小豆 (Dot selalu memakai protokol native); otomatis kembali ke WebView kanan saat abnormal atau dibatasi. |
| **Pengingat pesan & suara** | Notifikasi + `Kristal` (volume `85%`) | Mencakup balasan AI obrolan langsung & grup protokol; mendukung 「Hanya beri tahu saat jendela di latar belakang atau di luar obrolan aktif」, 4 set suara bawaan (Kristal / Gelembung / Marimba / Piano Lembut), pengaturan volume, unggah audio kustom (di bawah `2MB`), dan 「Uji notifikasi / Pratinjau」. |
| **Interval keep-alive / deteksi kuota diam-diam di latar belakang** (desktop) | `15 menit` (`0–120`) | Preset cepat `5 menit / 15 menit / 30 menit / Hanya manual (0)`; membatasi frekuensi kembali ke jendela & polling terjadwal. |
| **Pintasan global tampil / sembunyi** (desktop) | `CommandOrControl+Shift+M` | Memanggil/menyembunyikan jendela utama dengan cepat dari aplikasi apa pun; preset mendukung `Alt+Space`, `Cmd/Ctrl+Alt+A`, atau nonaktif. |
| **Proxy pool mandiri multi-akun** | Pintasan masuk | Langsung menuju pengelolaan proxy pool router & jalur relay global. |
| **Diagnostik tangkapan antarmuka protokol** (desktop) | Mati | Untuk debugging popup izin & antarmuka unggahan file; klik 「Ekspor tangkapan」 akan otomatis menyamarkan Cookie & kunci. |

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, font & zoom antarmuka, keep-alive & koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pengingat pesan & suara notifikasi bawaan/kustom, interval keep-alive & pintasan" width="49%" />
</p>

### 2. Akses protokol native ChatGPT Dot & 小豆

1. **ChatGPT · Dot**: klik `+ Tambah` di kanan `ChatGPT · Dot`, pilih **Login OAuth resmi** untuk membuka browser sistem dan menyelesaikan otorisasi OpenAI, lalu otomatis callback `localhost:1455` untuk masuk ke kanal native `aeon`; kolom akun otomatis menyinkronkan **batas 5 jam, batas mingguan & saldo Credits** (arahkan kursor ke baris akun untuk melihat detail lengkap), mendukung obrolan tunggal langsung atau bergabung ke obrolan grup multi-AI.
2. **小豆 (kanal native Doubao)**: klik `+ Tambah` untuk masuk lewat **kode verifikasi nomor ponsel (membuka jendela otentikasi keamanan resmi)**, **pindai lewat aplikasi Douyin / Doubao / 小豆**, atau **tempel Cookie**; koneksi langsung protokol murni tanpa memuat halaman web Doubao.

### 3. Multi-peran Cue (sinkronisasi Agent + peran kustom) & ikatan grup

1. **Agent resmi vs peran kustom**: masuk ke sesi Cue mana pun, di atas akan terlihat **bilah peran**:
   - **「Sinkronkan Agen」**: menarik daftar Agent resmi yang dikonfigurasi di bawah akun dari cloud Cue (setiap Agent resmi memakai percakapan cloud mandiri masing-masing).
   - **「+ Peran」**: membuat peran lokal kustom (tentukan nama & pengaturan sistem/persona). Setiap peran kustom memiliki **riwayat pesan lokal & Topic yang sepenuhnya terisolasi**; berganti peran tidak akan mencampur obrolan dengan sesi utama atau peran lain.
2. **Ikatan peran obrolan grup**: saat membuat atau mengedit obrolan grup multi-AI, anggota Cue yang sudah login dapat mengikat Agent resmi atau peran kustom tertentu di pengaturan peran anggota, sehingga akun Cue yang sama berpartisipasi dalam kolaborasi paralel/tinjauan/estafet A2A dengan identitas profesional tertentu.

<p align="center">
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: Agent resmi & peran lokal kustom dengan sesi mandiri (info sensitif disamarkan)" width="84%" />
</p>

### 4. Kolaborasi obrolan grup multi-akun

1. Di desktop klik **「Obrolan grup multi-AI +」** di kolom kiri (di seluler lewat **「Kontak → Obrolan grup saya +」** atau menu `+` di atas), centang anggota web atau protokol (termasuk Cue / 小豆 / Dot / Hark / Muse) atau tambahkan anggota **「API/CLI」** eksternal.
2. Di toolbar atas dapat mengatur **konteks bersama & skill**, mengedit peran anggota & mengikat peran Cue, **menyimpan kesimpulan ronde ini**, membuka **topik baru**, atau mengonfigurasi **adaptor situs**.
3. Di bawah kotak input pilih mode **paralel / aliran tinjauan / estafet A2A**, ketik pesan dan gunakan `@anggota`, `@kanal`, atau `semua anggota` untuk memulai pertanyaan kolaboratif.

### 5. Proxy pool, uji kecepatan langganan & proxy relay global dua hop (desktop / seluler)

#### Cara 1: 「Proxy pool router」 bawaan (disarankan, mendukung parsing langganan, uji kecepatan & ikatan banyak-ke-banyak)

1. Beralih ke **「Proxy」** di kolom kiri atau buka popup dari **Pengaturan → Kelola proxy pool**, klik **「+ Pool baru」**; mendukung dua sumber node:
   - **Node langganan (desktop)**: tempel langsung tautan langganan airport (Clash YAML / Base64) atau tautan node `vmess://` / `vless://` / `ss://` / `trojan://` / `hysteria2://` / `tuic://` lalu klik **「Ambil node」**; mendukung filter kata kunci/wilayah (mis. `AS|Jepang|Singapura`), centang untuk mengaktifkan node, dan memakai port lokal acak bawaan untuk penerusan terisolasi tanpa mengubah proxy sistem.
   - **Node manual**: mendukung satu node HTTP / SOCKS5 per baris, perluasan rentang port, dan template sesi sticky Resin `{account}`:

     ```text
     http://{account}:TOKEN@127.0.0.1:2260
     http://127.0.0.1:17891-17895
     socks5://user:pass@1.2.3.4:1080
     ```

2. Klik **「Uji kecepatan」** untuk mengukur latensi nyata berdasarkan pintu masuk layanan yang dipilih saat ini; mendukung pengurutan berdasarkan latensi atau 「Hanya yang berfungsi」; centang **「Lewati TUN sistem untuk node koneksi langsung」** untuk menghindari proxy ganda berlapis dengan Shadowrocket/Clash di perangkat; di kanan centang akun untuk diikat secara massal dan opsional **「Zona waktu default tertaut」**.
3. Akun juga dapat mem-pin node tertentu di pool lewat **「Pengaturan akun → Node tetap di pool」**, atau mengaktifkan failover otomatis di dalam pool; dipadukan dengan template `http://{account}:TOKEN@host:port` dari [Resin](https://github.com/Resinat/Resin), alokasi IP sticky dapat dicapai tanpa pemeliharaan port.

#### Cara 2: Proxy relay global (proxy berantai dua hop: relay → IP landing)

1. Saat IP landing residensial rumah/ statis perlu diakses lewat jalur relay berkecepatan tinggi, dan perangkat tidak ingin mengaktifkan proxy global sistem, centang **「Proxy Relay Global (Transit 2-Hop, tanpa proxy sistem)」** di atas **「Proxy pool router」**.
2. Pilih satu proxy pool relay (atau node tertentu di dalam pool) atau isi langsung alamat node relay (mis. `http://127.0.0.1:7890` / `socks5://...`); bila perlu centang **「Lewati TUN sistem untuk node koneksi langsung」**, lalu klik **「Simpan relay」**.
3. Buka **「Pengaturan akun」** akun terkait, centang **「Lewat proxy relay global (rantai 2-hop: Relay -> IP Landing)」**; 叠号 akan otomatis membangun terowongan berantai di lokal untuk menyelesaikan akses dua lapis 「relay → IP landing」.

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Proxy pool router & pengaturan relay global dua hop (langganan & node sudah disamarkan)" width="84%" />
</p>

#### Cara 3: Mengikat banyak port Clash Verge per akun (Windows / macOS)

1. **Menambahkan skrip ekstensi global**: buka **Clash Verge**, masuk ke halaman **「Langganan」** di kiri, temukan **「Skrip ekstensi global」**, klik kanan dan pilih **「Edit file」**, lalu tulis skrip berikut:

   <p align="center">
     <img src="docs/screenshots/clash-verge-script.jpg" alt="Edit skrip ekstensi global Clash Verge via klik kanan" width="76%" />
   </p>

   ```js
   function main(config) {
     const count = 5;          // jumlah proxy dapat diubah sendiri
     const startPort = 17891;  // port awal dapat diubah sendiri
     const allNames = (config.proxies || []).map(p => p.name);

     const accGroups = [];
     const accListeners = [];
     for (let i = 1; i <= count; i++) {
       const name = `账号${i}出口`;
       accGroups.push({ name, type: "select", proxies: [...allNames] });
       accListeners.push({
         name: `acc${i}`,
         type: "http",
         port: startPort + i - 1,
         listen: "127.0.0.1",
         proxy: name,
       });
     }

     config["proxy-groups"] = [...accGroups, ...(config["proxy-groups"] || [])];
     config.listeners = [...(config.listeners || []), ...accListeners];
     return config;
   }
   ```

2. **Memilih node untuk setiap grup keluar**: setelah menyimpan & mengaktifkan skrip, di halaman **「Proxy」** Clash Verge di kiri akan muncul grup kebijakan seperti `账号1出口`, `账号2出口`, dst.; pilih node proxy yang berbeda untuk masing-masing grup.

   <p align="center">
     <img src="docs/screenshots/clash-verge-groups.jpg" alt="Memilih node berbeda untuk setiap grup kebijakan akun di Clash Verge" width="76%" />
   </p>
3. **Mengikat port & menguji di 叠号**: buka **「Pengaturan akun」** akun terkait di 叠号, isi alamat proxy lokal terkait di **「Proxy khusus (HTTP / SOCKS5)」** (mis. `http://127.0.0.1:17891` s.d. `http://127.0.0.1:17895`), klik **「Uji & cek IP」** untuk memverifikasi IP keluar; dapat juga dipadukan dengan **「Zona waktu kustom」** di bawah.

> **Catatan platform**: Android karena keterbatasan mekanisme sistem, untuk sementara tidak mendukung konfigurasi proxy mandiri tingkat bawah per akun; macOS / iOS yang memakai Shadowrocket tidak dapat membagi berdasarkan port, dapat memakai proxy pool 「node langganan」 bawaan atau klien sejenis Clash yang mendukung banyak inbound `listeners`.

<p align="center">
  <img src="docs/screenshots/proxy-muse1.jpg" alt="Konfigurasi proxy mandiri Muse1" width="240" />
  <img src="docs/screenshots/proxy-muse2.jpg" alt="Konfigurasi proxy mandiri Muse2" width="240" />
  <img src="docs/screenshots/proxy-muse3.jpg" alt="Konfigurasi proxy mandiri Muse3" width="240" />
</p>

### 6. Impor Cookie untuk login (mengatasi Google OAuth yang tidak bisa login di jendela bawaan)

1. **Perbedaan dua cara impor Cookie (Muse · Meta)**:
   - **Hanya mengimpor Cookie `muse.ai`** (mis. menyalin header `Cookie:` atau hanya mengekspor satu domain `muse.ai`): dapat **login normal dan memakai obrolan, Space & sinkronisasi kuota Muse**; tetapi karena halaman `muse.ai` sendiri tidak mengembalikan email dan kekurangan kredensial `.meta.com`, **email tidak dapat dikenali otomatis** (mengklik 「Akun Meta」 di pengaturan Muse juga akan berstatus belum login). Saat itu akun akan tampil sebagai 「Akun yang masuk」, dapat mengisi nama tampilan saat menambah, atau klik **「Ganti nama」** di bawah kartu untuk menamai sendiri.
   - **Mengimpor Cookie `muse.ai` + `meta.com` sekaligus (disarankan)**: selain dapat memakai Muse secara normal, aplikasi juga akan **otomatis mengenali & memperbarui email asli dari pusat akun Meta (`accountscenter.meta.com`)**, dan membuka 「Akun Meta」 juga tetap berstatus login.
2. **Cara mengekspor Cookie multi-domain**: disarankan memakai ekstensi Chrome **Get cookies.txt LOCALLY**, klik **Export All Cookies** (atau klik **Copy** di kanan atas masing-masing di halaman `muse.ai` dan `accountscenter.meta.com` lalu gabungkan atas-bawah) untuk mendapatkan Netscape `cookies.txt` atau array JSON lalu tempel langsung; aplikasi akan memfilter otomatis dan hanya mengimpor Cookie dari domain yang diizinkan layanan saat ini (`.muse.ai`, `.meta.com`, dll.), jadi tidak perlu khawatir Cookie situs lain tercampur.
3. **Pintu masuk operasi impor**: klik **「+ Tambah」** di kanan atas layanan, tempel di **「Impor Cookie (opsional)」** lalu klik **「Buat & buka」** untuk langsung masuk dalam keadaan login; dapat juga menempel di **「Pengaturan akun (ikon edit)」** akun yang sudah ada lalu klik **「Impor Cookie」** untuk menimpa & memperbarui.

### 7. Sinkronisasi terenkripsi multi-perangkat (desktop ↔ iOS / Android)

1. **Kontrol cakupan sinkronisasi**: di atas panel sinkronisasi dapat membuka **「Pilih akun」** untuk mencentang anggota yang perlu disinkronkan, dan bila perlu mencentang **「Sertakan konfigurasi proxy akun dalam sinkronisasi / ekspor」** (nonaktif secara default lintas perangkat).
2. **Transfer langsung LAN via pindai kode (default)**:
   - Pengirim di desktop klik **「Mulai berbagi」** di **「Sinkron」** atau di seluler **「Saya → Sinkronisasi terenkripsi multi-perangkat」**; otomatis memfilter TUN/kartu jaringan virtual dan membuat kode QR (menutup setelah 3 menit atau maks. 3 kali penarikan).
   - Di iOS / Android dalam LAN yang sama, klik **「Pindai untuk sinkronisasi」** untuk menyelesaikan penarikan, dekripsi & gabungan inkremental; desktop juga dapat langsung menempel string sinkronisasi `maam-sync://...` untuk menarik.
3. **Kanal relay terenkripsi resmi / Cloudflare (nonaktif secara default, aktifkan bila perlu)**:
   - Saat lintas jaringan atau proxy membatasi koneksi LAN langsung, pengirim dapat mencentang **「Gunakan relay terenkripsi resmi / Cloudflare」** (kanal bawaan `https://sync.ldjx7.qzz.io`, juga mendukung `relay-worker/` self-hosted).
   - Setiap sinkronisasi membuat kunci sekali pakai 256-bit secara lokal untuk enkripsi end-to-end `AES-256-GCM`; kunci hanya ada di fragmen `#` kode QR/string sinkronisasi dan tidak pernah diunggah ke server; server menghapusnya sepenuhnya setelah 3 menit atau setelah batas penarikan.
4. **Sinkronisasi cloud multi-backend otomatis (WebDAV / Gist privat GitHub / Cloudflare self-hosted / HTTP kustom)**:
   - Beralih ke tab **「Sinkronisasi Cloud Otomatis」** untuk memilih backend penyimpanan privat mana pun (`WebDAV`, PAT `GitHub Gist` yang kosong akan auto-buat Gist privat, slot persisten `Cloudflare Worker` self-hosted, atau endpoint HTTP kustom yang mendukung `GET/PUT` / S3/R2), masukkan passphrase enkripsi end-to-end minimal 4 karakter untuk mengunggah atau menarik.
   - Di **「Sinkronisasi otomatis」** dapat mengaktifkan **tarik otomatis saat aplikasi dimulai**, **dorong otomatis instan setelah login / impor Cookie**, **tarik-pulih otomatis saat kembali ke foreground / beralih ke akun yang keluar**, dan **dorong terjadwal di latar belakang** (gabung berdasarkan timestamp login per akun agar tidak menimpa yang baru dengan yang lama); mendukung pembuatan kode QR konfigurasi `maam-cloud-cfg://` agar perangkat lain memindai & mengikat sekali klik.
5. **File cadangan terenkripsi `.maam`**:
   - Beralih ke tab **「Cadangan terenkripsi」**, atur passphrase untuk mengekspor/mengimpor paket terenkripsi `.maam`; penulisan ke disk mengikuti prinsip hanya-menambah-tidak-menghapus, mempertahankan data yang sudah ada di penerima.

---

## Pratinjau Antarmuka

### Pratinjau langsung desktop (v0.5, info sensitif sudah disamarkan)

<p align="center">
  <img src="docs/screenshots/desktop-v05-overview.png" alt="Antarmuka utama desktop v0.5: tata letak tiga kolom ala WeChat, daftar semua platform & baris kuota ringkas" width="90%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, font & zoom antarmuka, tray, persetujuan otomatis & koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pengingat pesan & suara notifikasi, interval keep-alive & pintasan" width="49%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Proxy pool router: parsing node langganan & relay global dua hop" width="49%" />
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: sinkronisasi Agent resmi & peran lokal kustom" width="49%" />
</p>

### Obrolan grup & login impor (desktop)

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Kolaborasi obrolan grup multi-akun (estafet A2A & Agen eksternal)" width="49%" />
  <img src="docs/screenshots/desktop-cookie-import.png" alt="Menambah akun baru dengan impor Cookie langsung" width="49%" />
</p>

### macOS

<p align="center">
  <img src="docs/screenshots/macos-muse.png" alt="macOS: pengelolaan multi-akun Muse & sinkronisasi kuota" width="49%" />
  <img src="docs/screenshots/macos-hark.png" alt="macOS: akun Hark & kuota batas ganda" width="49%" />
</p>

### Windows

<p align="center">
  <img src="docs/screenshots/windows-muse.png" alt="Windows: pengelolaan multi-akun Muse & sinkronisasi kuota" width="49%" />
  <img src="docs/screenshots/windows-hark.png" alt="Windows: akun Hark & kuota batas ganda" width="49%" />
</p>

### Android

<p align="center">
  <img src="docs/screenshots/android-muse-accounts.png" alt="Android: multi-akun Muse & kuota" width="210" />
  <img src="docs/screenshots/android-hark-accounts.png" alt="Android: akun Hark & kuota batas ganda" width="210" />
  <img src="docs/screenshots/android-muse-chat.png" alt="Android: antarmuka sesi terisolasi mandiri" width="210" />
  <img src="docs/screenshots/android-update-modal.png" alt="Android: pemeriksaan pembaruan dalam aplikasi" width="210" />
</p>

---

## Unduh & Instalasi

Kunjungi [GitHub Releases](https://github.com/ldjx7/multi-agent-account-manager/releases) untuk mengunduh paket instalasi platform terkait:

| Platform | File unduhan | Arsitektur / persyaratan sistem |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11) |
| Android | `account-manager-android-universal-release.apk` | ABI universal (Android 7.0+) |
| iOS | `account-manager-ios-unsigned.ipa` | Paket arm64 tanpa tanda tangan (iOS 17.0+, perlu self-sign) |

> `account-manager-macos-universal.app.tar.gz` hanya dipakai untuk pembaruan otomatis dalam aplikasi di macOS; instalasi pertama harap unduh `.dmg`.

### Catatan instalasi macOS

1. **Seret ke folder Aplikasi**: setelah membuka `account-manager-macos-universal.dmg`, pastikan menyeret `叠号.app` ke folder `/Applications` (Aplikasi) sebelum menjalankannya. Jangan menjalankannya langsung dari image DMG yang ter-mount, karena tidak dapat menulis penggantian dan pembaruan otomatis dalam aplikasi akan berubah menjadi membuka folder hasil ekstrak dan meminta penggantian manual.
2. **Peringatan 「“叠号” rusak, tidak dapat dibuka」 atau 「Tidak dapat memverifikasi pengembang」**:
   - Karena belum membeli sertifikat pengembang berbayar Apple untuk penandatanganan & notarisasi, Gatekeeper macOS akan menambahkan atribut karantina `com.apple.quarantine` pada aplikasi yang diunduh lewat browser, sehingga memicu peringatan pemblokiran 「rusak」.
   - **Solusi 1 (disarankan, hapus atribut karantina lewat terminal)**:

     ```bash
     xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

     Jika muncul peringatan izin tidak cukup, gunakan:

     ```bash
     sudo xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

   - **Solusi 2 (izinkan lewat pengaturan sistem)**: klik 「Batal」 sekali, lalu buka 「Pengaturan Sistem → Privasi & Keamanan」, di bagian bawah halaman temukan peringatan yang diblokir lalu klik 「Tetap Buka」.
   - Jika membuka `.dmg` langsung juga memunculkan peringatan, jalankan dulu di terminal `xattr -d com.apple.quarantine ~/Downloads/account-manager-macos-universal.dmg` pada file `.dmg`.
3. **Penyimpanan data**: konfigurasi akun disimpan di `~/Library/Application Support/com.ldjx.accountmanager/`, status login Web disimpan di `WKWebsiteDataStore` sistem. Instalasi menimpa atau pembaruan dalam aplikasi berikutnya tidak akan menghilangkan akun yang sudah login.

### Catatan instalasi Windows

1. **Pemblokiran SmartScreen (「Windows melindungi PC Anda」)**:
   - Karena paket instalasi tidak ditandatangani dengan sertifikat penandatanganan kode EV/OV berbayar, saat pertama kali menjalankan `account-manager-windows-x64-setup.exe`, Microsoft Defender SmartScreen mungkin memunculkan jendela pemblokiran.
   - Klik **「Info selengkapnya」** di jendela, lalu klik **「Tetap jalankan」** untuk menginstal secara normal.
2. **False positive antivirus & verifikasi**:
   - Jika antivirus salah mendeteksi dan memblokir, periksa hash resmi `platforms.windows.sha256` di `latest.json` pada halaman Release, cocokkan dengan paket instalasi lokal lalu izinkan:

     ```powershell
     Get-FileHash .\account-manager-windows-x64-setup.exe -Algorithm SHA256
     ```

3. **Dependensi runtime WebView2**:
   - Bergantung pada Microsoft Edge WebView2 Runtime yang terpasang di sistem. Windows 11 sudah menyertakannya secara default; sebagian Windows 10 versi ringkas atau lama yang pertama dibuka kosong atau tidak dapat berjalan, harap kunjungi [halaman unduhan resmi Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) untuk menginstal 「Evergreen Standalone Installer (x64)」.
4. **Izin instalasi & penyimpanan data**:
   - Jika menginstal ke direktori yang dilindungi sistem, perlu otorisasi UAC. Konfigurasi akun & direktori data WebView2 mandiri tiap akun disimpan di `%APPDATA%\com.ldjx.accountmanager\`; instalasi menimpa atau pembaruan dalam aplikasi tidak akan menghapus status login yang sudah ada.

### Catatan instalasi Android

1. **Izinkan instalasi aplikasi dari sumber tak dikenal**: saat pertama menginstal `.apk` maupun memakai pembaruan dalam aplikasi, sistem akan meminta pemberian izin 「Izinkan instalasi aplikasi dari sumber tak dikenal」; setelah diizinkan, kembali untuk memanggil installer sistem dan menimpa instalasi.
2. **Persyaratan kernel WebView**: isolasi multi-akun bergantung pada kemampuan `MULTI_PROFILE` Android System WebView; jika muncul peringatan tidak didukung, perbarui Android System WebView (atau Chrome) lewat toko aplikasi atau pembaruan sistem.
3. **Keterangan konsistensi tanda tangan**: semua APK Release memakai kunci rilis tetap yang sama untuk penandatanganan, dapat langsung menimpa & meningkatkan versi serta mempertahankan status login multi-akun secara utuh.

### Catatan instalasi iOS

1. **Instalasi self-sign**: `account-manager-ios-unsigned.ipa` adalah build tanpa tanda tangan; dapat memakai **Sideloadly / SideStore / AltStore** dipadukan dengan Apple ID pribadi untuk self-sign dan menginstal ke iPhone (perlu iOS 17.0+).
2. **Percayai sertifikat saat pertama dibuka**: setelah instalasi, jika pertama dibuka muncul 「Pengembang tidak tepercaya」, buka **「Pengaturan → Umum → VPN & Manajemen Perangkat」** untuk mempercayai sertifikat pengembang terkait (iOS 16+ jika muncul perintah mengaktifkan mode pengembang, buka **「Pengaturan → Privasi & Keamanan → Mode Pengembang」** lalu nyalakan dan restart).
3. **Perpanjangan 7 hari & penyimpanan data**: masa berlaku tanda tangan Apple ID pribadi gratis adalah 7 hari; sebelum kedaluwarsa, gunakan tool dan akun yang sama untuk menandatangani ulang/mem perpanjang di tempat agar data akun & login lokal tetap terjaga (dapat juga memperpanjang nirkabel lewat SideStore).
4. **Keterangan izin**: saat memakai fitur sinkronisasi transfer langsung via pindai kode, berikan izin 「Kamera」 dan 「Jaringan lokal」 sesuai popup sistem.

---

## Pembaruan Dalam Aplikasi & Rilis

- **Pemeriksaan pembaruan klien**: di desktop klik tombol 「Perbarui」 di bawah kolom kiri; di seluler lewat **「Saya → Periksa pembaruan」** untuk memeriksa versi terbaru; dapat mengunduh & menginstal dengan verifikasi sekali klik (iOS melompat ke halaman rilis untuk mengunduh IPA terbaru); setelah aplikasi dimulai juga akan memeriksa diam-diam sekali dan menampilkan pengingat titik merah.
- **Pengelola merilis versi baru**:
  1. Perbarui nomor versi aplikasi secara serentak di `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, dan `src-tauri/tauri.conf.json`.
  2. Commit & push tag `v*` (GitHub Actions akan otomatis mengompilasi paket instalasi empat platform (macOS / Windows / Android / iOS), menghasilkan `latest.json`, dan membuat Release):

     ```bash
     git tag v0.5.0
     git push origin v0.5.0
     ```

---

## Pengembangan Lokal

Persyaratan lingkungan: Node.js 22+, Rust 1.85+; build Android memerlukan konfigurasi Android SDK & NDK 26+; build iOS memerlukan Xcode di macOS.

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd relay-worker && npx wrangler deploy
```

---

## Referensi & Ucapan Terima Kasih

- [qybaihe/botark](https://github.com/qybaihe/botark): merujuk pada ide meja kerja koneksi langsung protokol native-nya, untuk menyempurnakan sesi native Muse (Noise + Protobuf), kirim-terima sesi native Hark, dan kemampuan balasan protokol media.
- [Resinat/Resin](https://github.com/Resinat/Resin): merujuk pada desain perutean sticky (Sticky Session) & pemisahan sesi `{account}` pada gateway proxy pool-nya, untuk membangun proxy pool router bawaan 叠号 beserta failover-nya.
- Proyek ini telah bergabung & berterima kasih kepada komunitas open source [LINUX DO](https://linux.do/), dirilis di bawah lisensi [Apache-2.0](LICENSE).
