# Omarchy Developer Skill

**Skill OpenCode untuk membuat tema, plugin, dan agen perangkat di
[Omarchy OS](https://omarchy.org) — cukup dengan perintah singkat
berbahasa Indonesia.**

Contohnya, di chat OpenCode Anda cukup mengetik:

```
$omarchy-developer buat-tema malam-ungu
$omarchy-developer buat-plugin widget-cuaca bar-widget
$omarchy-developer buat-agen agent-printer printer
```

Skill ini lalu membuatkan **kerangka awal** (folder dan berkas dengan
format yang benar) untuk pekerjaan tersebut. Pengisiannya — misalnya
warna tema atau perilaku widget — dikerjakan bersama agen AI mengikuti
panduan resmi Omarchy. Jadi Anda tidak perlu menghafal struktur
foldernya dari nol.

Skill ini bisa dipakai di PC mana pun yang menjalankan Omarchy + OpenCode.

## Apa saja yang bisa dilakukan?

- 🎨 **Buat tema baru** — kerangka tema lengkap dengan file warna
  `colors.toml` dan folder wallpaper.
- 🧩 **Buat plugin** — kerangka plugin untuk bar (widget kecil di bar
  atas), panel, overlay, menu, service, atau bar penuh.
- 🔌 **Hubungkan perangkat** — kerangka agen untuk printer, Docker,
  mikrofon, speaker, airbuds, kamera, dan perangkat lain, plus panduan
  singkat cara menyambungkannya ke PC.
- 🚀 **Kembangkan fitur** — alur kerja langkah demi langkah untuk
  fitur baru atau perbaikan fitur Omarchy.
- 🤝 **Kontribusi ke GitHub** — fork, branch, pull request, issue,
  sampai rilis, dengan aturan upstream yang benar.
- 🩺 **Periksa masalah** — validasi tema/plugin sebelum dipakai, dan
  "dokter" untuk memeriksa kondisi lingkungan pengembangan Anda.

## Yang Anda butuhkan

1. [Omarchy OS](https://omarchy.org) (atau lingkungan yang kompatibel)
2. [OpenCode](https://opencode.ai) terinstal
3. `bash` dan `git` (keduanya sudah standar di Omarchy)

## Pasang dalam 1 menit

**Langkah 1 — unduh skill ini:**

```bash
git clone https://github.com/natedekaka/omarchy-developer-skill.git ~/.config/opencode/skills/omarchy-developer
```

**Langkah 2 — pastikan script pembantunya bisa dijalankan:**

```bash
chmod +x ~/.config/opencode/skills/omarchy-developer/scripts/omarchy-dev
```

**Langkah 3 (opsional) — agar skill ini juga terbaca agen lain**
(Claude Code, Codex, dan agen yang membaca `~/.agents/skills`):

```bash
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s ~/.config/opencode/skills/omarchy-developer ~/.agents/skills/omarchy-developer
ln -s ~/.config/opencode/skills/omarchy-developer ~/.claude/skills/omarchy-developer
```

**Langkah 4 — nyalakan ulang OpenCode**, lalu coba perintah pemeriksaan:

```
$omarchy-developer dokter
```

Bila perintah itu dijawab, instalasi Anda berhasil.

> **Alternatif manual:** unduh repo ini sebagai ZIP, lalu salin
> foldernya ke `~/.config/opencode/skills/omarchy-developer/` dan
> jalankan langkah 2.

## Cara pakai

Ada dua cara, dan keduanya menghasilkan hal yang sama:

- **Lewat chat OpenCode (cara termudah):** ketik perintahnya, agen AI
  yang mengerjakan sisanya bersama Anda. Ini cara yang dianjurkan.
- **Lewat terminal:** jalankan script pembantu `omarchy-dev` langsung;
  script membuatkan file kerangka di disk untuk Anda.

Contoh di bawah selalu ditulis dalam bentuk chat; bentuk terminalnya
tinggal mengganti `$omarchy-developer ` dengan
`~/.config/opencode/skills/omarchy-developer/scripts/omarchy-dev `.

### Contoh 1: Membuat tema baru

```
$omarchy-developer buat-tema malam-ungu
```

Script membuat folder `~/.config/omarchy/themes/malam-ungu/` berisi:

- `colors.toml` — salinan file warna milik tema stok, jadi **semua
  kunci warna wajib sudah lengkap**. Tugas Anda tinggal mengubah
  nilainya menjadi warna tema baru Anda.
- `backgrounds/` — folder kosong untuk wallpaper.

Selanjutnya:

1. Ubah nilai warna di `colors.toml` (coba jaga teks tetap terbaca:
   warna teks terhadap latar disarankan kontras minimal 7:1).
2. **Unduh** 2–4 wallpaper berukuran minimal 1920×1080 ke folder
   `backgrounds/`, dengan nama `1-<nama>.jpg`, `2-<nama>.jpg`, dan
   seterusnya. Jangan menggambar wallpaper dengan kode atau
   ImageMagick — hasilnya akan terlihat buram.
3. Periksa tampilannya sebelum dipakai (perintah ini memeriksa
   kelengkapan warna, kontras, dan wallpaper, tanpa mengubah tema Anda):
   `omarchy agent look theme ~/.config/omarchy/themes/malam-ungu`
4. Perbaiki yang ditandai perintah itu, lalu terapkan temanya:
   `omarchy theme set malam-ungu`

**Warna ikon aplikasi ikut berubah — otomatis.** Begitu tema diterapkan,
ikon aplikasi di dock dan peluncur digambar ulang mengikuti warna tema.
Syaratnya hanya satu: set ikon yang sedang dipakai adalah set bawaan
Omarchy (`papercraft` atau `arcade`). Bila set yang aktif adalah
`original`, ikon asli tiap aplikasi tetap dipakai apa adanya dan tidak
berubah warna. Periksa (dan ganti bila perlu) dengan:

```bash
omarchy icons list
omarchy icons set papercraft
```

Warna ikonnya juga bisa Anda atur sendiri lewat kunci opsional
`icon_main`, `icon_mark`, `icon_paper`, dan kawan-kawannya di
`colors.toml` — tema tidak perlu membawa berkas ikon sendiri.

> Tema terang? Tambahkan argumen kedua: `buat-tema salju light`
> (defaultnya `dark`).

### Contoh 2: Membuat plugin (widget di bar)

```
$omarchy-developer buat-plugin widget-cuaca bar-widget
```

Script membuat plugin yang siap diisi di
`~/.config/omarchy/plugins/<username>.widget-cuaca/`, lengkap dengan
`manifest.json` yang formatnya benar, file QML widget, dan terjemahan
awal. Folder plugin selalu memakai nama `<username>.<nama-plugin>` —
awalan username diambil dari nama user sistem Anda; untuk memakai
awalan lain, isi nama lengkapnya, misalnya:

```
$omarchy-developer buat-plugin natedekaka.widget-cuaca bar-widget
```

Lalu periksa dan pasang hasilnya:

```bash
omarchy plugin validate ~/.config/omarchy/plugins/<username>.widget-cuaca  # cek format
omarchy agent look plugin ~/.config/omarchy/plugins/<username>.widget-cuaca # lihat tampilannya
omarchy bar put <username>.widget-cuaca --section right                     # pasang di bar
```

Jenis plugin lain juga didukung — `panel`, `overlay`, `menu`,
`service`, `bar` — tetapi hasil awalnya berupa **kerangka berisi
petunjuk TODO**, karena jenis-jenis itu diisi mengikuti plugin bawaan
Omarchy. Cara termudah memulainya: tiru plugin bawaan lewat
`omarchy plugin clone <id-plugin-bawaan> --edit`, misalnya
`omarchy plugin clone omarchy.clock --edit` untuk panel.

### Contoh 3: Menghubungkan perangkat baru ke PC

```
$omarchy-developer buat-agen agent-printer printer
$omarchy-developer hubungkan docker
```

- `buat-agen <nama> <perangkat>` membuat kerangka agen perangkat
  (berupa plugin `service`) untuk printer, docker, mic, speaker,
  airbuds, kamera, dan perangkat lain. Isi file `Service.qml` yang
  dibuat script dengan cara mendeteksi perangkatnya, lalu validasi:
  `omarchy plugin validate <folder-agen>`.
- `hubungkan <perangkat>` hanya mencetak panduan singkat menyambungkan
  perangkat itu ke PC (misalnya memasang Docker atau memasangkan
  airbuds lewat Bluetooth) — tanpa membuat file apa pun.

### Contoh 4: Memeriksa sebelum dipakai / bermasalah?

```
$omarchy-developer validate <folder-plugin-atau-tema>
$omarchy-developer dokter
```

- `validate` otomatis memilih pemeriksaan yang tepat: folder plugin
  dicek dengan `omarchy plugin validate`, folder tema dicek tampilannya
  dengan `omarchy agent look theme`.
- `dokter` memeriksa hal-hal dasar: apakah perintah `omarchy`, `jq`,
  dan `git` tersedia, serta plugin apa saja yang sudah terpasang.
- Untuk program yang *crash* (segfault/core dump), ikuti skill resmi
  `omarchy-diagnose-crash` — skill ini akan mengarahkannya untuk Anda.

### Contoh 5: Kontribusi ke GitHub

```
$omarchy-developer github pr
```

Pilihannya: `fork`, `branch`, `pr`, `issue`, `release`. Script
mencetak langkah-langkahnya. Dua hal penting dari aturan upstream
Omarchy: **issue hanya untuk bug yang sudah terverifikasi** (ide dan
usulan fitur disampaikan lewat Discussions), dan selalu cari dulu
apakah hal yang sama sudah pernah dilaporkan.

## Tabel perintah

| Perintah | Kegunaannya |
|---|---|
| `buat-tema <nama> [dark\|light]` | Membuat kerangka tema baru di `~/.config/omarchy/themes/<nama>/` |
| `buat-plugin <nama> [jenis]` | Membuat kerangka plugin; jenis: `bar-widget` (default), `panel`, `overlay`, `menu`, `service`, `bar` |
| `buat-agen <nama> <perangkat>` | Membuat kerangka agen perangkat, mis. `buat-agen agent-printer printer` |
| `fitur <nama>` | Menyiapkan langkah pengembangan fitur baru/perbaikan |
| `github <aksi>` | Langkah kontribusi GitHub: `fork`, `branch`, `pr`, `issue`, `release` |
| `hubungkan <perangkat>` | Panduan singkat menyambungkan perangkat ke PC |
| `validate <path>` | Memeriksa folder plugin atau tema sebelum dipakai |
| `rilis <versi>` | Menyiapkan rilis versi plugin (versi, tag, checksum, aset) |
| `dokter` | Memeriksa lingkungan pengembangan Anda |

## Bedanya dengan skill resmi Omarchy?

Omarchy sudah menyediakan skill resmi dari pengembangnya (DHH,
di `omacom/omarchy`, terpasang lewat paket `omarchy-dev`):
`omarchy`, `omarchy-make-theme`, `omarchy-make-plugin`,
`omarchy-make-app`, `omarchy-make-game`, `omarchy-contribute`, dan
`omarchy-diagnose-crash`.

Skill resmi itulah **buku panduan lengkapnya** — detail format terbaru
selalu ada di sana dan ikut ter-update setiap Omarchy diperbarui.
Skill ini adalah **jalan pintasnya**:

- perintahnya singkat dan berbahasa Indonesia,
- script-nya membuatkan kerangka file yang formatnya sudah mengikuti
  panduan resmi (tema menyalin `colors.toml` stok lengkap; plugin
  memakai folder `<username>.<nama>` + manifest `schemaVersion: 1`),
- ditambah satu hal yang tidak ada di skill resmi: panduan agen
  perangkat.

Jadi keduanya saling melengkapi, bukan saling menggantikan. Bila
perintah singkat di sini menyebut skill resmi tertentu (misalnya
`omarchy-make-theme` untuk `buat-tema`), ikuti yang resmi untuk
detail pengerjaannya.

## Isi folder skill ini

```
omarchy-developer/
├── SKILL.md                 ← panduan utama yang dibaca agen AI
├── README.md                ← dokumentasi yang sedang Anda baca
├── agents/
│   └── openai.yaml          ← nama & deskripsi skill untuk OpenCode
├── references/
│   ├── commands.md          ← daftar perintah singkat
│   ├── workflows.md         ← alur kerja pengembangan langkah demi langkah
│   └── device-agents.md     ← panduan agen per perangkat
├── scripts/
│   └── omarchy-dev          ← script pembuat kerangka (yang dijalankan perintah di atas)
└── LICENSE                  ← lisensi MIT
```

Anda tidak perlu menyentuh isi folder ini untuk memakai skill-nya —
folder ini hanya untuk yang ingin mempelajari atau mengembangkannya.

## Sering ditanyakan

**Di Claude Code/Codex skill ini tidak muncul?**
Skill ini secara default hanya terpasang untuk OpenCode. Jalankan
langkah 3 di bagian instalasi untuk menautkannya ke
`~/.agents/skills` dan `~/.claude/skills`, lalu nyalakan ulang
agennya.

**Hasil `buat-plugin` untuk panel/menu/bar kok masih kosong?**
Memang — untuk jenis itu script hanya membuat kerangka + petunjuk
TODO, karena isinya harus mengikuti plugin bawaan Omarchy. Mulai dari
`omarchy plugin clone <id-bawaan> --edit`. Untuk `bar-widget` dan
`service` kerangka awalnya sudah bisa langsung diisi dan divalidasi.

**Wallpaper temanya harus bagaimana?**
Unduh 2–4 foto/gambar (jangan dibuat dengan kode), masing-masing
minimal 1920×1080, taruh di folder `backgrounds/` dengan nama
`1-<nama>.jpg`, `2-<nama>.jpg`, dan seterusnya. Perintah
`omarchy agent look theme` akan memberi tahu bila ada yang kurang.

## Mengembangkan skill ini

Skill ini sengaja dibuat untuk bertumbuh bersama kebutuhan Anda:

- Tambah panduan perangkat baru di `references/device-agents.md`.
- Tambah templat kerangka baru di `assets/templates/`.
- Tambah perintah baru di script `scripts/omarchy-dev`.

## Kontribusi

Pull request dan ide pengembangan sangat diterima. Silakan fork repo
ini, buat branch, dan kirim PR.

## Lisensi

MIT — bebas digunakan, dimodifikasi, dan dibagikan.
