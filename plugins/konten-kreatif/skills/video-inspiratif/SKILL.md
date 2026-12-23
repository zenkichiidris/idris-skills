---
name: video-inspiratif
description: Bikin video inspiratif berbahasa Indonesia dari wawancara pengusaha/tokoh sukses (seri school-of-hard-knocks-2, mis. Ryan Serhant, Chris Bosh, Poppi) — narasi VO + potongan suara asli narasumber, sampai MP4 + CAPTION.md + thumbnail. Pakai setiap kali user minta video inspiratif, motivasi, kisah sukses, atau batch seri SHK.
---

# Video Inspiratif (seri SHK2)

Disarikan dari batch 1–3 `school-of-hard-knocks-2` (10 video per batch). Kerja hemat token: baca hanya folder video yang dikerjakan.

## Lokasi (PC user)
- Proyek: `D:\01. IDRIS\CLAUDE PROJECT\school-of-hard-knocks-2\`, satu folder per video `vNN-nama-narasumber\` (NN = nomor video sumber).
- Alat di `_work/`: `shots.py`/`guest.py` (pilih footage narasumber lewat clustering warna), `precheck.py`, `qa.sh`, `finish.sh`, antrean render (log `_work/r_<folder>.log`).
- Memori proyek `shk2-seri-inspiratif` (bila ada) berisi aturan terbaru dan menang atas skill ini.

## Format
- Vertikal 9:16, 1:20–2:00, sekitar −15 LUFS (−14 s/d −16).
- `spec.json` berisi `beats`: tiap beat berupa `vo` (narasi + footage `src`), `bite` (suara asli narasumber), atau `lemo` (animasi).
- Judul file tablet berbentuk hook bahasa Indonesia, mis. `pendiri-poppi-jual-soda-ke-pepsi-2-miliar-dolar.mp4`.
- Struktur: hook angka/kejutan → perjalanan → titik balik → pelajaran → penutup.

## Pipeline per video
1. Riset singkat narasumber. Klaim yang tidak bisa dipastikan ditulis sebagai "pengakuan dia sendiri" atau tidak disebut (mis. "penemu" yang masih diperdebatkan).
2. Tulis `spec.json` (beats). Makian di bite dipotong atau diganti narasi.
3. **Precheck (wajib)**: `python _work/precheck.py <folder>` membuat strip frame tiap beat VO. Baca gambarnya sebelum render. Clustering warna sering keliru kalau baju narasumber dan pewawancara mirip (mis. sama-sama putih). Tahan antrean dengan file `.hold` selama memperbaiki.
4. Render lewat antrean di background; tunggu `END <id>` / `FAIL <id>` di log.
5. `bash _work/qa.sh <folder>` lalu baca `_work/q_<folder>_*.png`. Syarat lolos: pewawancara hanya muncul di bite, atau sekilas ≤0,5 dtk di narasi.
6. `bash _work/finish.sh <folder>` = bersihkan folder (MP4 + CAPTION.md + thumbnail.jpg), buat salinan tablet 720p (<30 MB), lalu SendUserFile MP4 + thumbnail.
7. Selesai batch: `touch _work/STOP` untuk mematikan antrean.

## Musik & SFX (Suno, konektor `Suno_MCP`)
- Folder bersama di PC: `D:\01. IDRIS\CLAUDE PROJECT\_suno\`. Cek dulu; file yang sudah ada langsung dipakai ulang.
- Belum ada di folder: `audio-download` dengan ID klip, tanpa `confirm`. Kalau jawabannya `requires_credit`, tanya user dulu (1 kredit download per klip), baru ulangi dengan `confirm: true`.
- Generate baru hanya kalau tidak ada yang cocok: `audio-create` (`instrumental: true`, isi `style` dan `duration`) atau `sounds-create`. Pilih 1 dari 2 hasil, lalu tambahkan nama + ID-nya ke daftar ini.
- Musik lebih pendek dari video → ulangi (loop) dengan crossfade pendek. Volume musik turun di bawah VO; target loudness akhir tetap.

## Laporan akhir
Tabel # | Folder | Narasumber | Durasi | Loudness, plus catatan: klaim yang tidak terverifikasi, makian yang dipotong, pewawancara yang terlihat sekilas.
