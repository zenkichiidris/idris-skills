---
name: video-affiliate-shopee
description: Bikin batch video affiliate Shopee (racun Shopee, keranjang kuning) dari produk berlabel Promo XTRA+ yang punya video penjual — riset produk, naskah "3 alasan", render, sampai MP4 + caption siap upload, dan upload lewat Buffer (TikTok + YouTube terjadwal, Threads draft). Pakai setiap kali user minta video affiliate/affiliator Shopee, racun Shopee, atau review produk Shopee, atau upload video affiliate ke Threads/TikTok/YouTube/Facebook.
---

# Video Affiliate Shopee

Disarikan dari batch affiliate (mis. celana-107..116). Kerja hemat token: baca hanya produk yang dikerjakan.

## Lokasi (PC user)
- Proyek: `D:\01. IDRIS\CLAUDE PROJECT\affiliate\`, satu folder per video `<kategori>-<NNN>-<slug>` (nomor lanjut dari batch sebelumnya).
- Alat: `_tools/batch_prep.sh <folder...>`, `_tools/queue.sh` (antrean render). Di scratchpad: riset `riset-<kategori>.md`, spec batch `v<kategori>.py`, `vsheet.py` (sheet frame video penjual).
- Riset Shopee lewat Claude in Chrome (browser user yang sudah login).

## Riset produk (10 per batch)
1. Filter kategori dengan label **Promo XTRA+** (program komisi XTRA); pilih yang laris (rating, terjual) dan punya **video penjual**.
2. Catat per produk di `riset-*.md`: shopid/itemid, nama, harga promo, harga normal + diskon, rating, jumlah penilaian, terjual, URL video penjual, fitur dari deskripsi.
3. Download video penjual, buat sheet frame (`vsheet.py`), lalu lihat. Ganti produk yang videonya tidak layak (kartun, rekaman gudang, tidak memperlihatkan produk).
4. Angka komisi tidak terlihat di halaman publik, jadi jangan dikarang. Tulis catatan: cek rate di aplikasi Shopee Affiliate dan buat link dari akun user sendiri.

## Naskah (pola per video)
- **Hook** berupa pertanyaan masalah (layar: "CELANA KERJA BIKIN GERAH?").
- **Harga**: "88 ribuan, dari normalnya 140 ribu" (layar: angka besar + harga coret).
- **3 alasan**: tiap alasan punya judul layar, kalimat VO, dan seruan ("ADEM!", "RAPI!").
- **Bukti**: rating + terjual. **CTA**: keranjang kuning / link di video.
- Spec per video juga memuat: warna aksen, label kategori, judul, hashtag niche + umum (`#racunshopee` dst.), caption FB, teks thumbnail, prompt visual.
- Semua angka harus dari halaman produk pada tanggal riset; tulis tanggalnya di spec.

## Produksi
1. `bash _tools/batch_prep.sh <10 folder>` lalu jalankan antrean render (`queue.sh`) di background.
2. QA tiap video: durasi, loudness, sheet frame (produk terlihat, teks tidak bertabrakan).
3. Bersihkan folder (MP4 + caption + thumbnail), kirim salinan 720p ke tablet.

## Upload ke Buffer (Threads, TikTok, YouTube)
Hanya jika user minta upload. Ambil channel dari `get_account` → `list_channels`; jangan menebak ID. Paket gratis: 3 channel, 10 post terjadwal per channel. Facebook Page hanya jika channel-nya ada di daftar (`facebook.type: reel`, 3–90 detik, caption FB lengkap).
1. **Unggah video sekali per produk**: `upload_asset` dengan `file` (nama + ukuran byte persis, maks 100 MB), lalu `curl -X PUT --data-binary` ke URL yang diberikan, dari mesin tempat file berada. Tunggu `ready` di `list_assets`, lalu pakai ID yang sama untuk semua channel.
2. **Satu post per channel** (`create_post`, `schedulingType: automatic`). **TikTok dan YouTube langsung masuk jadwal** (`mode: addToQueue`); **Threads selalu draft** (`saveToDraft: true`) karena link diisi user. Jangan pakai `shareNow` kecuali diminta.
   - **Threads**: caption maks **400 byte UTF-8** termasuk hashtag (batas 500; sisanya untuk link; cek `wc -c`), plus baris `Link: [ISI LINK AFFILIATE]`.
   - **TikTok**: caption pendek + "link di bio", `isBrandedContent: true` (konten berkomisi). Link di caption tidak bisa diklik.
   - **YouTube**: `type: short` (vertikal, maks 3 menit), `title` maks 100 karakter, `categoryId: "26"`, `madeForKids: false`, deskripsi + "link di profil channel". Link di deskripsi Shorts tidak bisa diklik.
   - `isAiGenerated: true` di TikTok/YouTube jika visualnya AI realistis.
3. Jangan mengarang link. Di semua caption tulis bahwa ini konten affiliate.
4. Sebelum membuat post, cek `list_posts` (status draft, scheduled, sent) supaya tidak dobel dan antrean tidak lewat 10 per channel.

## Musik & SFX (Suno, konektor `Suno_MCP`)
- Klip siap pakai, gilir musiknya antarvideo dalam satu batch:
  - `shopee-ceria.mp3` (51 dtk, bisa loop): `6c64cf97-a06f-44cf-a4b2-4491b920dd1e`
  - `shopee-energik.mp3` (40 dtk, bisa loop): `a506690b-b6cc-4704-9511-e097fb36086d`
  - `shopee-santai.mp3` (60 dtk, tidak mulus kalau di-loop): `23e0fccf-dba1-444f-b9df-1412deb9b136`
  - `sfx-whoosh.mp3` (pindah scene): `387a15b6-3687-4495-bab3-f679cac63cdc`
  - `sfx-kasir.mp3` (harga muncul): `93f9d311-bf73-4919-bd4a-479f1dd2502b`
  - `sfx-pop.mp3` (teks alasan muncul): `c97fb1c1-0b1a-467e-976d-7b5d6aa389bf`
- Folder bersama di PC: `D:\01. IDRIS\CLAUDE PROJECT\_suno\`. Cek dulu; file yang sudah ada langsung dipakai ulang.
- Belum ada di folder: `audio-download` dengan ID klip, tanpa `confirm`. Kalau jawabannya `requires_credit`, tanya user dulu (1 kredit download per klip), baru ulangi dengan `confirm: true`.
- Generate baru hanya kalau tidak ada yang cocok: `audio-create` (`instrumental: true`, isi `style` dan `duration`) atau `sounds-create`. Pilih 1 dari 2 hasil, lalu tambahkan nama + ID-nya ke daftar ini.
- Musik lebih pendek dari video → ulangi (loop) dengan crossfade pendek. Volume musik turun di bawah VO; target loudness akhir tetap.
- Gambar Suno (`image-create`) hanya untuk latar; produk selalu dari foto/video penjual.

## Laporan akhir
Tabel produk | harga (normal) | rating/terjual | durasi, plus produk yang diganti beserta alasannya dan pengingat cek komisi.
