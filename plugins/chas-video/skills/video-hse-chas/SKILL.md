---
name: video-hse-chas
description: Bikin video edukasi HSE/safety PT CHAS (seri alat berat seperti "Moving Alat Berat", "Blindspot trailer", "Cerita Proyek", animasi Lemo-OpusCar) sampai MP4 final + CAPTION.md + thumbnail. Pakai setiap kali user minta video/episode HSE, safety, alat berat, crane, trailer, atau konten sosmed PT CHAS.
---

# Video HSE PT CHAS

Disarikan dari seri yang sudah jadi (Moving Alat Berat ep1–10, Cerita Proyek ep16–25, Blindspot trailer). Kerja hemat token: baca hanya file episode yang dikerjakan.

## Lokasi & template (PC user)
- Proyek: `D:\01. IDRIS\CLAUDE PROJECT\pt-chas\edukasi\<seri>\`, satu folder per episode `epNN-judul-slug\`.
- Template engine ada di seri `moving-alat-berat\`: `engine/` (vo.py, anims.js, film.js, fg.py), `voice/`, `preview/img`, `_vo_all.sh`, `_render_all.sh`, `make.sh`, `NARASI-SUMBER.md`. Salin dari situ untuk seri baru, jangan tulis ulang.
- Footage: `khosim\instagram` (src `ig01`..`ig12` = urutan nama file) dan `khosim\unit` (src `u:<shortcode>`; u29–u38 duplikat reel IG). Frame sheet: `khosim\fc\fc_NN.jpg` + `fc\index.txt` — lihat sheet dulu, jangan putar video utuh.
- Cek memori proyek user (`chas-*`, `pt-chas-sosmed-footage`, `video-bersihkan-folder-setelah-render`) bila tersedia; memori menang atas skill ini.

## Format
- Vertikal 9:16, 1080p untuk upload; durasi 75–90 dtk (maks 2 menit).
- Loudness −14 LUFS (toleransi ±0,5). SFX + musik latar.
- Kontennya drama pendek: hook → kejadian/kesalahan → akibat → pelajaran safety → outro menarik.

## Pipeline per episode
1. **Naskah** `naskah.md`: blok `## p` per scene, baris `speaker: teks`; `speaker*:` = suara radio.
2. **VO** `engine/vo.py`, suara per tokoh: aku = Sadaltager, rekan = Achird, pengawas/koordinator = Alnilam, operator = Orus, kru = Puck; doa memakai VO bersama.
3. **Render** `make.sh <ep> prep | fg | stills | video | audio | thumb`.
   - Animasi harus BERGERAK (`engine/anims.js`, fase diikat ke kata VO lewat `marks`), bukan kartu diam.
   - Teks besar DI BELAKANG objek: `K.behind` + klip `fg:true`, lalu `make.sh <ep> fg` (rembg u2net). Efek tembus di film.js: objek transparan ±1 dtk saat teks muncul, lalu solid.
   - Klip letterbox: `box:[w,h,x,y]` dari cropdetect. Klip IG mode `tall`. Satu scene boleh `clip: ['a','b']`; pakai banyak reel berbeda per episode.
   - Anchor `from` = kata pertama setelah awal scene sebelumnya; pakai `kata@2` kalau kata itu muncul lebih awal.
4. **QA** per episode: durasi (`ffprobe`), loudness (`ebur128`), lalu ekstrak beberapa frame ke `_survey/qcNN.jpg` dan lihat: hook terbaca, teks tidak tertutup objek, caption tidak tertabrak animasi. Gagal → render ulang episode itu saja.
5. **Bersihkan** (aturan PATEN): folder episode hanya MP4 + `CAPTION.md` + `thumbnail.jpg`. Hapus `_fgcache`, `_survey`, `_shared`, log, `.venv-seg`. Engine dan voice tetap disimpan.
6. **Kirim ke tablet**: encode 720p (`scale=720:-2`, libx264 veryfast crf 26) ke scratchpad, lalu SendUserFile. File 1080p asli jangan diubah.

## Gotcha
- fg (rembg) lambat, 2–12 dtk/frame. Pakai cache `_fgcache` per parameter klip dan model tiap 2 frame. Untuk hook, pilih klip dengan truk sedang/jauh.
- Hindari ig05, ig09/ig11 di 0–10 dtk (ada wanita), ig04 ±33 dtk, ig12 48–66 dtk (pose).
- Busur beep animasi `reverse` kadang melewati caption, jadi cek di QA.
- Render batch di background; kirim episode yang sudah lolos lebih dulu. User minta proses cepat.
- venv rembg terhapus? Buat ulang: venv + `pip install rembg[cpu]`.

## Musik & SFX (Suno, konektor `Suno_MCP`)
- Klip siap pakai:
  - `hse-backsound-tegang.mp3` (80 dtk): `4ee19b64-5211-4af9-85ff-d628d52a1da7`
  - `hse-klakson-mundur.mp3` (6 dtk, 4 beep): `a96cbeac-5777-4501-a6d3-32d49da6b7e4`
- Folder bersama di PC: `D:\01. IDRIS\CLAUDE PROJECT\_suno\`. Cek dulu; file yang sudah ada langsung dipakai ulang.
- Belum ada di folder: `audio-download` dengan ID klip, tanpa `confirm`. Kalau jawabannya `requires_credit`, tanya user dulu (1 kredit download per klip), baru ulangi dengan `confirm: true`.
- Generate baru hanya kalau tidak ada yang cocok: `audio-create` (`instrumental: true`, isi `style` dan `duration`) atau `sounds-create`. Pilih 1 dari 2 hasil, lalu tambahkan nama + ID-nya ke daftar ini.
- Musik lebih pendek dari video → ulangi (loop) dengan crossfade pendek. Volume musik turun di bawah VO; target loudness akhir tetap.
- Gambar Suno (`image-create`) hanya untuk latar tanpa alat berat; bentuk crane/truk buatannya salah. Alat dan unit selalu pakai footage/foto asli.

## Laporan akhir
Tabel Ep | Judul | Durasi | Loudness, plus apa yang belum ikut (mis. CAPTION/thumbnail tidak dikirim ke tablet).
