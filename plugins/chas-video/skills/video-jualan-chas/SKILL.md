---
name: video-jualan-chas
description: Bikin video jualan unit alat berat PT CHAS (crane, excavator; seri jual-unit) dari data units.json dan foto unit, sampai MP4 + CAPTION.md + thumbnail, lalu copy ke folder VIDEO JUALAN. Pakai setiap kali user minta video jualan/jual unit/unit dijual/promosi unit PT CHAS.
---

# Video Jualan Unit PT CHAS

Disarikan dari seri `jual-unit` ep 1–16 (mis. 12 Tadano GR-1000XL, 16 Zoomlion ZCC550). Kerja hemat token: baca hanya data unit yang dikerjakan.

## Lokasi (PC user)
- Proyek: `D:\01. IDRIS\CLAUDE PROJECT\pt-chas\edukasi\jual-unit\`, satu folder per video `NN-merek-model-kodeunit\` (mis. `16-zoomlion-zcc550-zoom02`).
- Engine: `jual-unit\engine\` (`vo.py`, `make.sh`). Data unit: `units.json`. Foto lokal: `jual-unit\_bahan\<unit>\flat` (server sering mati, jadi pakai salinan lokal).
- Tujuan: `\\192.168.22.71\Unit Dijual\VIDEO JUALAN\<folder video>` (robocopy /E).
- Memori proyek `chas-jual-unit` (bila ada) berisi nomor admin dan aturan terbaru; memori menang atas skill ini.

## Format
- 1080x1920 (9:16), 65–75 dtk, −14 LUFS, musik latar.
- Isi: nama dan kode unit, merek/model, kapasitas (ton), tahun, foto unit, lokasi, CTA ke dua nomor admin (dibacakan VO dan tampil di layar).
- Unit di luar Cirebon/Jakarta (`city: null` di units.json): kota tidak disebut, HUD "LOKASI: TANYA ADMIN", VO "unit bisa dicek langsung di lokasi, hubungi admin".

## Pipeline per video
1. Ambil data dari `units.json`, lalu cek silang tahun/kapasitas dengan dokumen lain di server. Kalau berbeda, jangan tebak: pakai tabel dan laporkan ke user.
2. Naskah → VO: di folder video jalankan `python -I engine/vo.py tts`, lalu `build` dengan python venv `C:/Users/Idris/lemo-opuscar/.venv`.
3. **Cek nomor admin (wajib)**: potong 16–24 dtk terakhir `vo.wav` ke 16 kHz mono, transkrip dengan whisper-cli (`C:/Users/Idris/tools/whisper`, model ggml-small, `-l id`). Nomor salah → hapus `voice/take`, buat VO ulang (maks 2x). Cek juga pembukaan (32 dtk awal).
4. `sh engine/make.sh <video> prep` lalu `stills`. Tumpuk `work/sheet.jpg` semua video (vstack) dan lihat dulu sebelum render.
5. `make.sh <video> video | audio | thumb` di background (±6–8 menit/video). Ukur durasi (ffprobe) dan loudness (ebur128).
6. QA akhir: sheet frame tiap 5 dtk (`fps=1/5,scale=150:-1,tile=15x1`) per video, lalu vstack dan lihat.
7. Bersihkan: folder video hanya MP4 + `CAPTION.md` + `thumbnail.jpg`.
8. Copy ke VIDEO JUALAN. Drive tidak tersambung → JANGAN maksa; lapor dan tanya izin copy saat drive nyala.
9. SendUserFile ke user (bisa ditonton di Tab/iPad).

## Gotcha
- TTS kadang salah baca angka telepon, jadi langkah 3 tidak boleh dilewati.
- Unit dengan foto sedikit (mis. 5 foto) membuat foto muncul berulang; laporkan.
- Unit Cirebon/Jakarta yang punya foto sudah habis (per 2026-12-19); sisanya mode tanpa kota.
- Musik hanya dicek angka volumenya; sebutkan itu di laporan.

## Musik & SFX (Suno, konektor `Suno_MCP`)
- Backsound standar (pilihan user), gilir antarvideo:
  - `chas-jualan-gagah.mp3` (70 dtk; crane besar, excavator): `46eb156e-9f4f-4f4e-a462-9d7e6663dc8c`
  - `chas-jualan-profesional.mp3` (75 dtk; menonjolkan data unit): `45ea5af9-ea4f-4821-99a7-a573252705c5`
- Folder bersama di PC: `D:\01. IDRIS\CLAUDE PROJECT\_suno\`. Cek dulu; file yang sudah ada langsung dipakai ulang.
- Belum ada di folder: `audio-download` dengan ID klip, tanpa `confirm`. Kalau jawabannya `requires_credit`, tanya user dulu (1 kredit download per klip), baru ulangi dengan `confirm: true`.
- Generate baru hanya kalau tidak ada yang cocok: `audio-create` (`instrumental: true`, isi `style` dan `duration`) atau `sounds-create`. Pilih 1 dari 2 hasil, lalu tambahkan nama + ID-nya ke daftar ini.
- Musik lebih pendek dari video → ulangi (loop) dengan crossfade pendek. Volume musik turun di bawah VO; target loudness akhir tetap.
- Gambar Suno (`image-create`) hanya untuk latar tanpa alat berat; bentuk crane/truk buatannya salah. Alat dan unit selalu pakai footage/foto asli.

## Laporan akhir
Tabel No | Unit (kode, merek model, ton) | Durasi, plus hasil cek: resolusi, LUFS, nomor admin, still, folder bersih. Tambahkan catatan data yang janggal, foto kurang, dan status copy ke drive.
