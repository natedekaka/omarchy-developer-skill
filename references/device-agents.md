# Panduan Agen Perangkat

Skill ini membantu membuat agen khusus untuk menghubungkan perangkat baru ke PC Omarchy, sehingga perangkat dapat terdeteksi dan digunakan dari shell/desktop Omarchy.

## Perangkat yang didukung

| Perangkat | Singkat | Catatan |
|---|---|---|
| printer | `printer` | Deteksi printer, antrean cetak, integrasi CUPS. |
| docker | `docker` | Manajemen Docker daemon dan container dari shell Omarchy. |
| mic | `mic` | Input mikrofon, level audio, pemilihan perangkat rekaman. |
| speaker | `speaker` | Output audio, volume, pemilihan sink audio. |
| airbuds | `airbuds` | Headset Bluetooth, pairing, dan koneksi otomatis. |
| camera | `camera` | Kamera web, streaming, dan pengaturan resolusi. |
| dll. | `dll.` | Tambahkan perangkat baru di bawah referensi ini. |

## Prinsip pembuatan agen perangkat

1. Setiap agen diimplementasikan sebagai plugin/service Omarchy yang ringan dan aman.
2. Jangan simpan kata sandi atau token dalam berkas yang di-commit; gunakan environment variable.
3. Agen harus bisa diektifkan, divalidasi, dan dinonaktifkan tanpa merusak shell Omarchy.
4. Sertakan dokumentasi singkat dan uji coba (demo evidence) untuk setiap agen baru.

## Berkembang

Tambahkan panduan perangkat baru di berkas ini atau buat berkas referensi terpisah di `references/` sesuai kebutuhan ke depan.
