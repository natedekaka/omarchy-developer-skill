# Perintah singkat Omarchy Developer

Panggil dengan `$omarchy-developer <perintah> [argumen]`, atau jalankan `./scripts/omarchy-dev <perintah> [argumen]`.

## Daftar perintah

### `buat-tema <nama>`
Membuat struktur tema Omarchy baru di `~/.config/omarchy/themes/<slug>/`.
Isi awal: `colors.toml` (palette warna) dan petunjuk penambahan 2–4 wallpaper (wallpaper diunduh, tidak digambar).
Contoh: `buat-tema malam-hijau`

### `buat-plugin <nama> [jenis]`
Membuat plugin Omarchy 4 Quattro baru.
Jenis yang didukung: `bar-widget`, `panel`, `overlay`, `menu`, `service`, `bar`.
Contoh: `buat-plugin widget-cuaca bar-widget`

### `buat-agen <nama> <perangkat>`
Membuat agen khusus agar perangkat dikenali dan dapat digunakan di PC Omarchy.
Perangkat contoh: `printer`, `docker`, `mic`, `speaker`, `airbuds`, `camera`, dan lain-lain.
Contoh: `buat-agen agent-printer printer`

### `fitur <nama>`
Mengembangkan fitur baru atau memperbaiki fitur Omarchy yang sudah ada.

### `github <aksi>`
Kontribusi ke GitHub Omarchy: `fork`, `branch`, `pr`, `issue`, `release`.
Contoh: `github pr`

### `hubungkan <perangkat>`
Panduan singkat menghubungkan perangkat ke PC.

### `validate <path>`
Memvalidasi plugin/tema sebelum diaktifkan di shell Omarchy.

### `rilis <versi>`
Preflight dan persiapan rilis versi plugin (versi dan tag terpadu, CI, checksum, aset).

### `dokter`
Diagnosis kegagalan plugin atau lingkungan development.
