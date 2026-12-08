---
name: omarchy-developer
description: Pengembang Omarchy — buat tema, plugin, bar-widget, agen perangkat (printer, docker, mic, speaker, airbuds, kamera, dst.), kembangkan fitur Omarchy, dan kontribusi ke GitHub dengan perintah singkat.
---

# Omarchy Developer Agent

Skill ini adalah agen pengembangan pribadi Anda untuk Omarchy OS. Gunakan skill ini untuk merealisasikan ide menjadi karya nyata: tema, plugin, bar widget, panel, overlay, menu, service, maupun agen khusus untuk menghubungkan perangkat baru ke PC. Skill ini juga memandu partisipasi Anda dalam pengembangan Omarchy di GitHub.

## Kapan menggunakan skill ini

- Ingin membuat tema Omarchy baru.
- Ingin membuat plugin / bar-widget / panel / overlay / menu / service.
- Ingin membuat agen khusus agar perangkat (printer, docker, mikrofon, speaker, airbuds, kamera, dan lain-lain) terdeteksi dan dapat digunakan di PC.
- Ingin mengembangkan fitur baru atau memperbaiki fitur yang sudah ada di Omarchy.
- Ingin ikut berpartisipasi pengembangan Omarchy di GitHub (fork, branch, PR, issue, release).
- Ingin memvalidasi, merilis, atau memeriksa plugin yang telah dibuat.

## Hubungan dengan skill resmi Omarchy (DHH)

Skill ini adalah **pintasan berbahasa Indonesia** yang berjalan di atas skill resmi Omarchy dari paket `omarchy-dev` (`omacom/omarchy`, cabang `quattro`), yang terpasang di `/usr/share/omarchy/default/agents/skills/` dan ter-link ke `~/.agents/skills` oleh `omarchy-agent-skills-link`. Skill resmi itulah **sumber kebenaran format** dan ikut ter-update bersama paket Omarchy — jangan menggandakan isinya di sini.

Pemetaan perintah singkat ke skill resmi (ikuti yang resmi untuk detail pengerjaan):

| Perintah skill ini | Skill resmi |
|---|---|
| `buat-tema` | `omarchy-make-theme` |
| `buat-plugin`, `buat-agen` (sebagai plugin `service`) | `omarchy-make-plugin` |
| `github`, `fitur` (kontribusi upstream) | `omarchy-contribute` |
| `dokter` untuk crash proses | `omarchy-diagnose-crash` |
| — (tidak ada padanan di sini) | `omarchy`, `omarchy-make-app`, `omarchy-make-game` |

Kontribusi unik skill ini di luar skill resmi: perintah singkat Bahasa Indonesia dan panduan agen perangkat (printer, docker, mic, speaker, airbuds, kamera) di `references/device-agents.md`. Format scaffold pada `scripts/omarchy-dev` mengikuti format resmi: tema menyalin `colors.toml` stok dengan semua kunci wajib, dan plugin memakai folder `<username>.<nama>` dengan manifest `schemaVersion: 1` + `entryPoints` ke berkas QML.

## Perintah singkat (short commands)

Panggil skill ini dengan `$omarchy-developer` dan sebutkan salah satu perintah singkat di bawah, atau jalankan helper `scripts/omarchy-dev`.

| Perintah singkat | Artinya |
|---|---|
| `buat-tema <nama>` | Buat struktur tema Omarchy baru (`colors.toml` + wallpaper; ikon aplikasi set Omarchy ikut berubah warna otomatis saat tema diterapkan). |
| `buat-plugin <nama> [jenis]` | Buat plugin baru (bar-widget, panel, overlay, menu, service, bar). |
| `buat-agen <nama> <perangkat>` | Buat agen khusus untuk perangkat (printer, docker, mic, speaker, airbuds, kamera, dst.). |
| `fitur <nama>` | Kembangkan fitur baru atau perbaiki fitur Omarchy yang ada. |
| `github <aksi>` | Kontribusi GitHub: fork, branch, pr, issue, release. |
| `hubungkan <perangkat>` | Panduan menghubungkan perangkat ke PC. |
| `validate <path>` | Validasi plugin/tema sebelum diaktifkan. |
| `rilis <versi>` | Preflight dan siapkan rilis versi plugin. |
| `dokter` | Diagnosis kegagalan plugin / lingkungan. |

Contoh pemanggilan:
- `$omarchy-developer buat-tema malam-hijau`
- `$omarchy-developer buat-plugin widget-cuaca bar-widget`
- `$omarchy-developer buat-agen agent-printer printer`
- `./scripts/omarchy-dev buat-agen agent-kamera kamera`

## Alur kerja pengembangan umum

1. **Inspeksi** — baca dokumentasi dan struktur yang sudah ada di `~/.config/omarchy/`.
2. **Rancang** — tentukan ID, jenis, dan lingkup (scope) karya Anda.
3. **Scaffold** — gunakan perintah singkat untuk menghasilkan berkas dan struktur awal.
4. **Isi** — ganti perilaku contoh dengan fitur yang diminta; jangan mengubah berkas runtime yang terinstal.
5. **Validasi** — jalankan `omarchy plugin validate <path>` atau `./scripts/omarchy-dev validate`.
6. **Aktifkan & verifikasi** — aktifkan hasil lokal dan verifikasi cara kerjanya.
7. **Berkontribusi** — push ke GitHub, buka PR, sertakan bukti uji (test / demo evidence).

## Agen perangkat yang didukung

Skill ini membantu membuat agen khusus untuk: printer, docker, mikrofon (mic), speaker, airbuds, kamera (camera), dan perangkat lain sesuai kebutuhan Anda. Panduan lengkap ada di `references/device-agents.md`. Setiap agen dapat ditambahkan dan dikembangkan di masa depan.

## Keamanan

- Jangan simpan kata sandi yang dihardcode (hardcoded passwords) dalam berkas yang di-commit ke Git.
- Gunakan variabel lingkungan (environment variables) untuk rahasia dan konfigurasi sensitif.
- Pin action SHA; teks eksternal harus plain dan konfigurasi agen di luar kode runtime.

## Berkembang sesuai kebutuhan

Skill ini dirancang untuk ditumbuhkan. Tambahkan referensi baru di bawah `references/`, template di bawah `assets/templates/`, dan helper skrip di bawah `scripts/` seiring pertumbuhan kebutuhan pengembangan Anda.
