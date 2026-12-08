# Alur kerja pengembangan Omarchy

Alur umum yang dianjurkan skill ini untuk setiap karya baru (tema, plugin, agen, fitur):

1. **Inspeksi** — lihat struktur yang sudah ada: plugin bawaan di `$OMARCHY_PATH/shell/plugins/`, tema stok di `$OMARCHY_PATH/themes/`, dan pekerjaan Anda di `~/.config/omarchy/`.
2. **Rancang** — tentukan ID, jenis, dan lingkup (scope). Untuk plugin, ID berformat `<username>.<nama>` sesuai foldernya.
3. **Scaffold** — gunakan perintah singkat (`buat-tema`, `buat-plugin`, `buat-agen`, dst.).
4. **Isi** — ganti perilaku contoh dengan fitur yang diminta. Formatnya mengikuti skill resmi (`/usr/share/omarchy/default/agents/skills/`):
   - tema: `omarchy-make-theme` (salin `colors.toml` stok bermode sama, semua kunci wajib; wallpaper diunduh, tidak digambar)
   - plugin: `omarchy-make-plugin` (manifest `schemaVersion: 1`, `kinds`, `entryPoints` ke berkas QML; teks tak tepercaya sebagai `Text.PlainText`)
5. **Validasi & lihat hasilnya** — bedakan jenisnya:
   - plugin: `omarchy plugin validate <path>`, lalu khusus bar-widget `omarchy agent look plugin <path>`
   - tema: `omarchy agent look theme <path>` (memeriksa kunci palette, kontras, dan ukuran wallpaper)
   - helper `./scripts/omarchy-dev validate <path>` memilih perintah yang tepat berdasarkan isi folder (`manifest.json` vs `colors.toml`)
6. **Aktifkan & verifikasi** — terapkan tema dengan `omarchy theme set <slug>`, atau pasang widget dengan `omarchy bar put <id> --section right`; perubahan berkas plugin memuat ulang otomatis (`omarchy-shell shell reloadPlugins` bila perlu). Saat tema diterapkan, ikon aplikasi dari set ikon Omarchy (`papercraft`/`arcade`) digambar ulang mengikuti palet tema secara otomatis; set `original` mempertahankan ikon asli tiap aplikasi (periksa set yang aktif: `omarchy icons list`).
7. **Berkontribusi** — push ke GitHub, buka PR, sertakan bukti uji/demo. Untuk upstream Omarchy ikuti skill resmi `omarchy-contribute` (issue hanya untuk bug terverifikasi; gagasan fitur ke Discussions; cari duplikat dulu; minta persetujuan pengguna sebelum mengajukan).
