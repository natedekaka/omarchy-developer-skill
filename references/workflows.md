# Alur kerja pengembangan Omarchy

Alur umum yang dianjurkan skill ini untuk setiap karya baru (tema, plugin, agen, fitur):

1. **Inspeksi** — lihat struktur dan dokumentasi yang ada di `~/.config/omarchy/`.
2. **Rancang** — tentukan ID, jenis, dan lingkup (scope).
3. **Scaffold** — gunakan perintah singkat (`buat-tema`, `buat-plugin`, `buat-agen`, dst.).
4. **Isi** — ganti perilaku contoh dengan fitur yang diminta.
5. **Validasi** — jalankan `omarchy plugin validate <path>` atau `./scripts/omarchy-dev validate`.
6. **Aktifkan & verifikasi** — aktifkan hasil lokal dan verifikasi.
7. **Berkontribusi** — push ke GitHub, buka PR, sertakan bukti uji/demo.

Untuk kontribusi GitHub, lihat juga skill `omarchy-contribute` dan `omarchy-plugin-release` jika tersedia.
