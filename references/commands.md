# Perintah singkat Omarchy Developer

Panggil dengan `$omarchy-developer <perintah> [argumen]`, atau jalankan `./scripts/omarchy-dev <perintah> [argumen]`.

Skill ini adalah pintasan di atas skill resmi Omarchy (paket `omarchy-dev`). Detail format pengerjaannya mengikuti skill resmi terkait — lihat bagian "Hubungan dengan skill resmi Omarchy (DHH)" di `SKILL.md`.

## Daftar perintah

### `buat-tema <nama> [dark|light]`
Membuat struktur tema Omarchy baru di `~/.config/omarchy/themes/<slug>/`, mengikuti skill resmi `omarchy-make-theme`.
Isi awal: `colors.toml` hasil salinan tema stok mode yang sama (dark secara default) sehingga **semua kunci wajib** ikut (`mode`, `accent`, `selection`, `muted`, `background` … `bright_*` — bukan tabel `[palette]`), plus folder `backgrounds/` kosong.
Langkah berikutnya dari script: unduh 2–4 wallpaper ≥1920×1080 ke `backgrounds/` sebagai `1-<nama>.jpg`, `2-<nama>.jpg`, dst. (jangan digambar dengan kode/ImageMagick), lalu `omarchy agent look theme <folder>`, lalu `omarchy theme set <slug>`.

Ikon aplikasi: saat tema diterapkan, ikon-ikon dari set ikon Omarchy (`papercraft`/`arcade`, berkas `.svg.tpl`) digambar ulang mengikuti warna tema secara otomatis — tema tidak perlu membawa berkas ikon sendiri. Set `original` adalah perkecualian: ikon asli tiap aplikasi dipakai apa adanya dan tidak berubah warna. Periksa set yang aktif dengan `omarchy icons list` (ganti dengan `omarchy icons set papercraft`), dan atur warna ikon sendiri lewat kunci opsional `icon_*` di `colors.toml` (mis. `icon_main`, `icon_mark`, `icon_paper`, `icon_body`, `icon_edge`, `icon_ink`, `icon_shadow`, `icon_contrast`). Detail resmi: bagian *App Icons* pada skill `omarchy` (`theming.md`).
Contoh: `buat-tema malam-hijau` · `buat-tema salju light`

### `buat-plugin <nama> [jenis]`
Membuat plugin Omarchy 4 Quattro baru mengikuti skill resmi `omarchy-make-plugin`.
Folder bernama ID plugin `<username>.<slug>` di `~/.config/omarchy/plugins/` (awalan dari `OMARCHY_PLUGIN_AUTHOR`, default nama user sistem; nama bertitik seperti `natedekaka.cuaca` dipakai apa adanya), berisi `manifest.json` (`schemaVersion: 1`, `kinds`, `entryPoints`) dan berkas QML untuk jenisnya, ditambah `AGENTS.md` berisi langkah validasi.
Jenis yang didukung: `bar-widget` (default; QML starter `BarWidget` + `WidgetButton` + `i18n/en.json`), `panel`, `overlay`, `menu`, `service`, `bar` (kerangka TODO yang menunjuk plugin bawaan sebagai referensi/kloning).
Contoh: `buat-plugin widget-cuaca bar-widget` · `buat-plugin natedekaka.cuaca bar-widget`

### `buat-agen <nama> <perangkat>`
Membuat agen khusus agar perangkat dikenali dan dapat digunakan di PC Omarchy, sebagai plugin `service` mengikuti `omarchy-make-plugin` (folder `<username>.<slug>`, manifest `schemaVersion: 1`, `entryPoints.service` ke `Service.qml`).
Perangkat contoh: `printer`, `docker`, `mic`, `speaker`, `airbuds`, `camera`, dan lain-lain.
Contoh: `buat-agen agent-printer printer`

### `fitur <nama>`
Mengembangkan fitur baru atau memperbaiki fitur Omarchy yang sudah ada. Script mencetak peta ke skill resmi yang cocok (`omarchy` untuk kustomisasi, `omarchy-make-app`/`omarchy-make-game` untuk aplikasi/game baru).

### `github <aksi>`
Kontribusi ke GitHub Omarchy: `fork`, `branch`, `pr`, `issue`, `release`. Routing upstream mengikuti skill resmi `omarchy-contribute` (issue hanya bug terverifikasi; gagasan ke Discussions; cari duplikat; minta persetujuan sebelum mengajukan).
Contoh: `github pr`

### `hubungkan <perangkat>`
Panduan singkat menghubungkan perangkat ke PC.

### `validate <path>`
Memvalidasi sebelum diaktifkan, memilih perintah resmi berdasarkan isi folder:
- berisi `manifest.json` → `omarchy plugin validate <path>`
- berisi `colors.toml` → `omarchy agent look theme <path>`

### `rilis <versi>`
Preflight dan persiapan rilis versi plugin (sinkronkan versi di `manifest.json` dan tag, CI, checksum, aset).

### `dokter`
Diagnosis lingkungan: keberadaan `omarchy`/`jq`/`git`, `OMARCHY_PATH`, perintah `plugin validate`/`agent look` yang tersedia, dan daftar plugin terpasang. Untuk crash proses, ikuti skill resmi `omarchy-diagnose-crash` (systemd-coredump).
