# Omarchy Developer Skill

Skill agen OpenCode untuk pengembangan **Omarchy OS** — buat tema, plugin, bar-widget, agen perangkat (printer, docker, mic, speaker, airbuds, kamera, dst.), kembangkan fitur, dan kontribusi ke GitHub dengan perintah singkat.

Skill ini universal: bisa digunakan di PC mana pun yang memakai Omarchy + OpenCode.

## Fitur

- 🎨 **Buat tema** — scaffold tema Omarchy baru dari templat `colors.toml` stok (semua kunci wajib) + folder `backgrounds/`
- 🧩 **Buat plugin** — scaffold plugin Omarchy 4 Quattro (bar-widget, panel, overlay, menu, service, bar)
- 🔌 **Buat agen perangkat** — agen khusus untuk menghubungkan perangkat (printer, docker, mic, speaker, airbuds, kamera, dll.)
- 🚀 **Kembangkan fitur** — alur kerja untuk fitur baru atau perbaikan fitur Omarchy
- 🤝 **Kontribusi GitHub** — panduan fork, branch, PR, issue, release
- 🩺 **Dokter & validasi** — diagnosis dan validasi plugin/tema

## Persyaratan

- [Omarchy OS](https://omarchy.org) (atau lingkungan yang kompatibel)
- [OpenCode](https://opencode.ai) terinstal
- `bash`, `git` (standar di Omarchy)

## Instalasi (1 perintah)

```bash
git clone https://github.com/natedekaka/omarchy-developer-skill.git ~/.config/opencode/skills/omarchy-developer
```

Setelah itu, skill akan otomatis tersedia di OpenCode sebagai `$omarchy-developer`.

## Instalasi manual

1. Clone atau unduh repo ini.
2. Salin folder ke:
   ```
   ~/.config/opencode/skills/omarchy-developer/
   ```
3. Pastikan skrip helper dapat dieksekusi:
   ```bash
   chmod +x ~/.config/opencode/skills/omarchy-developer/scripts/omarchy-dev
   ```

## Cara pakai

### Di chat agent AI (OpenCode)

Ketik langsung di chat:

```
$omarchy-developer buat-tema malam-ungu
$omarchy-developer buat-plugin widget-cuaca bar-widget
$omarchy-developer buat-agen agent-printer printer
$omarchy-developer hubungkan docker
$omarchy-developer github pr
$omarchy-developer dokter
```

### Via terminal (helper script)

```bash
~/.config/opencode/skills/omarchy-developer/scripts/omarchy-dev buat-tema malam-ungu
~/.config/opencode/skills/omarchy-developer/scripts/omarchy-dev buat-plugin widget-cuaca bar-widget
~/.config/opencode/skills/omarchy-developer/scripts/omarchy-dev buat-agen agent-printer printer
```

## Perintah singkat

| Perintah | Fungsi |
|---|---|
| `buat-tema <nama>` | Buat struktur tema Omarchy baru |
| `buat-plugin <nama> [jenis]` | Buat plugin (bar-widget, panel, overlay, menu, service, bar) |
| `buat-agen <nama> <perangkat>` | Buat agen khusus untuk perangkat (printer, docker, mic, speaker, airbuds, kamera, dll.) |
| `fitur <nama>` | Kembangkan fitur baru atau perbaiki fitur Omarchy yang ada |
| `github <aksi>` | Kontribusi GitHub (fork, branch, pr, issue, release) |
| `hubungkan <perangkat>` | Panduan menghubungkan perangkat ke PC |
| `validate <path>` | Validasi plugin/tema sebelum diaktifkan |
| `rilis <versi>` | Siapkan rilis versi plugin |
| `dokter` | Diagnosis lingkungan/plugin |

## Struktur skill

```
omarchy-developer/
├── agents/
│   └── openai.yaml          # Definisi skill untuk OpenCode
├── references/
│   ├── commands.md          # Daftar perintah singkat
│   ├── device-agents.md     # Panduan agen perangkat
│   └── workflows.md         # Alur kerja pengembangan
├── scripts/
│   └── omarchy-dev          # Helper CLI
├── SKILL.md                 # Instruksi skill
├── README.md                # Dokumentasi (file ini)
└── LICENSE                  # Lisensi
```

## Sinkronisasi dengan skill resmi Omarchy

Skill ini adalah pintasan berbahasa Indonesia di atas skill resmi Omarchy
dari paket `omarchy-dev` (`omacom/omarchy` cabang `quattro`) — yaitu
`omarchy`, `omarchy-make-theme`, `omarchy-make-plugin`, `omarchy-make-app`,
`omarchy-make-game`, `omarchy-contribute`, dan `omarchy-diagnose-crash`
yang terpasang di `/usr/share/omarchy/default/agents/skills/`.
Skill resmi itulah sumber kebenaran format dan ter-update bersama paket
Omarchy; skill ini tidak menggandakannya, hanya memetakan perintah singkat
ke skill resmi terkait dan menambahkan panduan agen perangkat.

Format scaffold `scripts/omarchy-dev` mengikuti format resmi tersebut:

- **Tema**: `colors.toml` disalin dari tema stok bermode sama sehingga
  semua kunci wajib ikut, plus folder `backgrounds/` untuk wallpaper.
- **Plugin**: folder `<username>.<nama>` dengan `manifest.json`
  `schemaVersion: 1`, `kinds`, dan `entryPoints` ke berkas QML
  (`BarWidget.qml` untuk bar-widget, `Service.qml` untuk agen perangkat,
  dst.), sehingga lolos `omarchy plugin validate`.

## Mengembangkan skill ini

Skill ini dirancang untuk berkembang. Anda bisa:
- Menambah panduan perangkat baru di `references/device-agents.md`
- Menambah template di `assets/templates/`
- Menambah helper script di `scripts/`

## Kontribusi

Pull request dan ide pengembangan sangat diterima. Silakan fork repo ini, buat branch, dan kirim PR.

## Lisensi

MIT — bebas digunakan, dimodifikasi, dan dibagikan.
