# Catatan Bahasa Indonesia & VPN — 叠号 (maam-id)

Dokumen ini merangkum dua workstream yang dikerjakan di working tree ini
(tidak di-commit, tidak di-publish/fork ke GitHub):

1. **Lokalisasi Bahasa Indonesia** — sudah selesai & terverifikasi sebelum
   workstream VPN dimulai.
2. **VPN terintegrasi (WireGuard via sing-box sidecar)** — workstream 2.

Repo: clone lokal (depth 1, git HEAD `34a2769`, v0.5.1) dari
`https://github.com/ldjx7/multi-agent-account-manager`
(Tauri 2, frontend TypeScript + backend Rust, Apache 2.0).

---

## 1. Lokalisasi Bahasa Indonesia (workstream 1)

### Perubahan per file

| File | Perubahan |
|---|---|
| `src/locales/id.ts` (baru, ±1049 baris) | Kamus lengkap Mandarin → Bahasa Indonesia, sejajar dengan `src/locales/en.ts`. |
| `src/i18n.ts` | `AppLanguage` menjadi `"zh-CN" \| "en" \| "id"`; `loadLanguage()` mendeteksi `navigator.language` `id`; `titleForLanguage()` ("叠号 · Manajer Akun AI"); `dictionaryForLanguage()`; `t()`/`tHtml()` memakai kamus Indonesia; peta `BACKEND_EXACT_ID` + `BACKEND_PATTERN_RULES_ID` untuk pesan error backend. |
| `src/main.ts` | Opsi "Bahasa Indonesia" di pemilih bahasa pengaturan; kata kunci mention `"semua"` (sejajar `"all"` / `"全体成员"`). |
| `README.id.md` (baru, 366 baris) | Terjemahan README ke Bahasa Indonesia. |
| `README.md` | Tautan ke `README.id.md` di baris atas. |
| `src-tauri/src/lib.rs` (workstream 2, lihat §2) | `set_app_language` kini menerima `"id"`: string tray/menu desktop menjadi Bahasa Indonesia ("Tampilkan / Sembunyikan Jendela", "Keluar dari 叠号", "叠号 · Manajer Akun AI"). Di mobile, `"id"` tetap diterima tapi UI native mobile hanya membedakan Inggris vs Mandarin, jadi fallback ke string Mandarin (sama seperti bahasa tak dikenal sebelumnya). |

### Verifikasi lokalisasi

- `npm run build` (tsc + vite build) **LOLOS**.
- Bahasa tray/menu desktop `"id"` terverifikasi lewat `cargo check` (compile),
  belum diuji di aplikasi desktop berjalan (lihat §4).

---

## 2. VPN terintegrasi — WireGuard via sing-box sidecar (workstream 2)

### Desain (mengikuti pola yang sudah ada)

- **Proses sidecar terpisah.** VPN berjalan di proses sing-box **kedua**,
  terpisah dari sidecar proxy-pool (`CHILD_STATE`). Start/stop VPN tidak
  pernah me-restart atau mengganggu proxy pool yang sedang berjalan.
  Config ditulis ke `<app_data>/sing-box-vpn.json` (pool memakai
  `sing-box-runtime.json`).
- **Config sing-box per profil:** inbound `mixed` 127.0.0.1 (port acak,
  dipakai sebagai readiness probe + proxy lokal) + inbound `tun`
  (opsional, `auto_route: true`, MTU 1400) + outbound `wireguard` (`vpn`)
  + `direct` + DNS lewat `vpn`. Tanpa TUN, VPN tetap berguna sebagai proxy
  lokal `127.0.0.1:<port>`.
- **Binding per akun** meniru `proxy_pool_id`: field `vpn_profile_id` di
  `AccountRecord`. Binding ini hanya dicatat per akun; routing aktual
  bersifat device-wide lewat TUN saat VPN aktif (atau via proxy lokal VPN).
- **Keypair:** private = 32 byte acak (clamp X25519), public =
  X25519(private, basepoint) via `curve25519-dalek` 4.1.3 yang **sudah ada**
  di `Cargo.lock` (transitif via `snow`) — dipromosikan menjadi direct dep,
  tanpa dependensi baru.
- **Scope desktop dulu.** Di mobile (Android/iOS) command `start_vpn`
  mengembalikan error yang jelas; UI VPN dinonaktifkan dengan catatan
  penjelasan, mengikuti pola `isMobilePlatform()` / `supportsAccountProxy()`.

### Perubahan per file (VPN)

| File | Perubahan |
|---|---|
| `src-tauri/src/storage.rs` | Struct baru `VpnProfile` (id, name, privateKey, publicKey, address[], dns[], peerPublicKey, peerPresharedKey?, endpoint, allowedIps[], persistentKeepaliveSecs?, createdAtMs); `AccountsStoreFile.vpn_profiles: Vec<VpnProfile>` (`#[serde(default)]`, store lama tetap terbaca); `AccountRecord.vpn_profile_id`; migrasi `load_or_migrate_store` mem-parse `vpnProfiles` + `vpnProfileId`. |
| `src-tauri/src/singbox_sidecar.rs` (+±600 baris) | `VpnStatus` (up, profileId/Name, endpoint, startedAtMs, useTun, localPort, lastHandshakeMs); `generate_wireguard_keypair()`, `derive_wireguard_public_key()`, `decode_wireguard_key()`, `validate_vpn_profile()`, `parse_wireguard_conf()` ([Interface]/[Peer], validasi + pesan error jelas), `parse_wireguard_uri()` (`wg://<base64url .conf>[#nama]`), `build_vpn_config()`; runtime desktop `start_vpn()` / `stop_vpn()` / `vpn_status()` / `shutdown_vpn()` (validasi `sing-box check -c` sebelum spawn, reuse `spawn_singbox_process`/`wait_port_ready`/`allocate_free_ports`); `shutdown_all()` ikut mematikan VPN; stub non-desktop; unit test `vpn_wireguard_conf_parse_and_config_build`. |
| `src-tauri/src/session_manager.rs` | `ManagerSnapshot` += `vpn_profiles` + `vpn_status` (diisi di `snapshot_from_locked`); method baru `save_vpn_profile`, `import_vpn_profile`, `delete_vpn_profile` (ikut menghapus binding akun + stop VPN bila profil aktif dihapus), `start_vpn`, `stop_vpn`, `get_vpn_status`, `set_account_vpn_profile`. Literal `AccountRecord`/`AccountsStoreFile` di test diperbarui. |
| `src-tauri/src/lib.rs` | 8 command Tauri baru (manager-only, kecuali `stop_vpn`/`get_vpn_status`): `generate_vpn_keypair`, `save_vpn_profile`, `import_vpn_profile`, `delete_vpn_profile`, `start_vpn`, `stop_vpn`, `get_vpn_status`, `set_account_vpn_profile`; semuanya didaftarkan di `invoke_handler`. Plus fix `set_app_language` `"id"` (lihat §1). |
| `src-tauri/src/Cargo.toml` + `Cargo.lock` | `curve25519-dalek = "4"` sebagai direct dep (sudah ada di lock; lock hanya +1 baris). |
| `src-tauri/src/sync_bundle.rs` | Literal test `AccountRecord` ditambah `vpn_profile_id: None` (agar compile). |
| `src/types.ts` | Interface baru `VpnProfile`, `VpnStatus`; `AccountRecord.vpnProfileId`; `ManagerSnapshot.vpnProfiles?` + `vpnStatus?`. |
| `src/locales/en.ts` / `src/locales/id.ts` | +33 entri string UI VPN (kunci sumber Mandarin, tidak ada key lama yang diubah). |
| `src/i18n.ts` | Pesan error backend VPN statis ditambahkan ke `BACKEND_EXACT_EN` + `BACKEND_EXACT_ID` (pesan dengan nilai interpolasi tidak bisa exact-match, akan tampil apa adanya). |
| `src/main.ts` | Modal baru `kind: "vpn"` (daftar profil, import `.conf`/`wg://`, form tambah/edit, generate keypair, toggle TUN, start/stop, hapus 2-langkah, indikator status); tombol "管理 VPN (n)" di modal Pengaturan (desktop saja; di mobile tampil catatan "VPN hanya desktop"); dropdown "账号 VPN" di modal 账号设置 (rename, desktop saja) yang disimpan via `set_account_vpn_profile` setelah rename berhasil; `AccountDraft.vpnProfileIdDraft` + inisialisasi di semua situs `setModal` add/rename. |

### Command Tauri baru (ringkas)

| Command | Argumen | Hasil |
|---|---|---|
| `generate_vpn_keypair` | — | `{ privateKey, publicKey }` (base64) |
| `save_vpn_profile` | `profile: VpnProfile` | `ManagerSnapshot` (buat baru bila `id` kosong, update bila ada) |
| `import_vpn_profile` | `raw: string, name?: string` | `VpnProfile` yang dibuat |
| `delete_vpn_profile` | `profileId` | `ManagerSnapshot` |
| `start_vpn` | `profileId, useTun: boolean` | `VpnStatus` |
| `stop_vpn` | — | `VpnStatus` (down) |
| `get_vpn_status` | — | `VpnStatus` |
| `set_account_vpn_profile` | `providerId, uuid, vpnProfileId?: string` | `ManagerSnapshot` |

---

## 3. Cara menjalankan / test / dev

```bash
# Frontend (dari root repo)
npm run build            # tsc + vite build — harus LOLOS

# Backend (butuh Rust 1.85+; PATH: export PATH="$HOME/.cargo/bin:$PATH")
cd src-tauri
cargo check --lib        # typecheck library
cargo test --lib singbox_sidecar   # 7 test sidecar (termasuk test VPN baru)
cargo test --lib         # seluruh suite unit test
cargo build              # build biner penuh (butuh dev headers sistem, lihat bawah)
```

### Test manual di desktop (belum dilakukan — butuh aplikasi berjalan)

1. Ambil binary sing-box: `node scripts/fetch-sing-box.mjs`
   (atau letakkan `sing-box` di PATH; app juga mencari di `src-tauri/binaries/`).
2. Jalankan app (`npm run tauri dev` / build desktop), buka Pengaturan →
   VPN → "Impor konfigurasi", tempel contoh `.conf` WireGuard:
   ```ini
   [Interface]
   PrivateKey = <base64 44 karakter>
   Address = 10.8.0.2/32
   DNS = 1.1.1.1
   [Peer]
   PublicKey = <base64 44 karakter>
   Endpoint = vpn.example.com:51820
   AllowedIPs = 0.0.0.0/0, ::/0
   PersistentKeepalive = 25
   ```
   atau generate keypair dari UI lalu isi field lain.
3. Klik "启动 VPN" (dengan TUN butuh hak admin/root; bila gagal, matikan
   TUN dan coba lagi — mode tanpa TUN tetap menyediakan proxy lokal).
4. Cek status "VPN 已连接" + endpoint; di 账号设置 pilih VPN untuk satu
   akun, simpan, lalu buka ulang untuk memastikan binding tersimpan.
5. Ganti bahasa ke Bahasa Indonesia di Pengaturan → pastikan tray/menu
   desktop berubah (desktop saja).

### Perintah yang dipakai saat verifikasi (VM ini)

- `npm run build` — LOLOS (tsc + vite build).
- `cargo check --lib` — LOLOS (8 warning, semuanya pre-existing di
  `platform.rs`/`session_manager.rs`/`singbox_sidecar.rs`, bukan dari kode VPN).
- `cargo test --lib singbox_sidecar` — 7 passed (termasuk
  `vpn_wireguard_conf_parse_and_config_build`).
- `cargo test --lib` — **82 passed, 0 failed**.
- `cargo build` — **LOLOS** (`Finished dev profile`, biner
  `src-tauri/target/debug/multi-agent-account-manager`, ±441 MB).
  Satu warning manifest pre-existing (`tauri-plugin-account-session`
  dilaporkan unused — bukan dari kode VPN).

### Catatan VM: dependensi sistem untuk `cargo check`/`cargo build`

VM ini awalnya tidak punya header GTK/WebKit sehingga `cargo check` gagal
di build script `gdk-sys` (`Package gdk-3.0 was not found`). Diperbaiki
dengan apt (sebagai root):

```bash
apt-get install -y libgtk-3-dev libwebkit2gtk-4.1-dev \
  libayatana-appindicator3-dev librsvg2-dev libssl-dev
```

Sempat gagal dulu karena `libzstd-dev` menuntut `libzstd1` versi Ubuntu
sementara VM memakai rebuild `1.5.5+dfsg2-2build1.1+hatch2`; diatasi dengan
downgrade yang aman (versi upstream sama, hanya suffix rebuild yang hilang):

```bash
apt-get install -y --allow-downgrades libzstd1=1.5.5+dfsg2-2build1.1
```

Perubahan apt ini bersifat system-level dan bisa hilang bila VM diganti.

---

## 4. Keterbatasan yang diketahui / belum terverifikasi

1. **Private key disimpan plaintext** di file JSON store lokal
   (`accounts.json`), mengikuti pola yang sudah ada untuk password proxy di
   `SubscriptionNode.outbound`. Ini keputusan sadar sesuai instruksi —
   bukan keyring/OS credential store baru. Jangan membagikan file store.
   Profil VPN juga **tidak ikut** sync bundle (sama seperti proxy pool
   yang tidak ikut bundle).
2. **`lastHandshakeMs` selalu `None`.** sing-box tidak mengekspos API
   handshake WireGuard; status hanya melaporkan up/down, endpoint,
   `startedAtMs`, dan `localPort`. Bila owner butuh handshake, perlu
   sumber lain (mis. `wg show` di sisi server / parsing log).
3. **TUN butuh hak admin/root** (macOS/Windows/Linux). Tanpa itu sing-box
   exit dan UI menampilkan error + saran retry tanpa TUN. Izin ini belum
   diuji end-to-end (belum ada prompt UAC/sudo yang diuji di VM ini).
4. **Belum ada binary sing-box di VM ini** (`src-tauri/binaries/` kosong,
   `sing-box` tidak ada di PATH). Akibatnya: bagian `sing-box check -c`
   di unit test ter-skip (test hanya assert struktur JSON config), dan
   start/stop VPN **belum pernah dijalankan sungguhan**. Verifikasi
   end-to-end butuh `node scripts/fetch-sing-box.mjs` + desktop berjalan.
5. **Routing per-akun bukan per-akun sungguhan.** `vpn_profile_id` hanya
   mencatat profil mana yang dipakai akun itu; dengan TUN aktif seluruh
   traffic perangkat lewat VPN (bukan hanya akun tersebut). Tanpa TUN,
   traffic akun tidak otomatis lewat VPN — akun harus diarahkan manual ke
   proxy lokal `127.0.0.1:<localPort>`. Ini ditulis eksplisit di UI
   ("VPN 绑定仅作记录…").
6. **VPN tidak auto-start saat aplikasi dibuka.** Status VPN bersifat
   runtime (in-memory); setelah restart aplikasi VPN dalam keadaan mati
   dan harus dinyalakan lagi dari UI. Ini default yang aman (menghindari
   prompt hak admin yang tak terduga).
7. **Mobile:** `start_vpn` mengembalikan error yang jelas; UI VPN
   dinonaktifkan dengan catatan. Tidak ada upaya pura-pura bisa.
8. ~~`cargo build` penuh — lihat hasil di §3; bila gagal karena
   dependensi sistem di VM ini, laporkan apa adanya.~~ `cargo build`
   penuh **LOLOS** di VM ini (setelah install header sistem, §3).
   Yang masih belum teruji adalah menjalankan aplikasinya
   (`npm run tauri dev` / biner hasil build) dan start/stop VPN
   sungguhan — butuh binary sing-box + desktop berjalan (butir 4).
9. Pesan error backend VPN yang mengandung nilai interpolasi (mis.
   `Endpoint 格式应为 host:port: …`) tidak masuk peta exact-translation,
   jadi di UI Inggris/Indonesia tampil dalam Bahasa Mandarin sampai ada
   aturan pola untuknya.
