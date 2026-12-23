---
name: video-affiliate-shopee
description: Bikin batch video affiliate Shopee (racun Shopee, keranjang kuning) dari produk berlabel Promo XTRA+ yang punya video penjual — riset produk, naskah "3 alasan", render, sampai MP4 + caption siap upload, dan draft Buffer untuk Facebook Page + Threads. Pakai setiap kali user minta video affiliate/affiliator Shopee, racun Shopee, atau review produk Shopee, atau upload video affiliate ke Facebook/Threads.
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

## Upload ke Buffer (Facebook Page + Threads)
Hanya jika user minta upload. Butuh konektor Buffer dengan Page Facebook dan akun Threads tersambung.
1. Per video buat **dua draft terpisah** (`saveToDraft: true`), jangan dijadwalkan atau diterbitkan: link affiliate diisi user sendiri di Buffer.
   - **Facebook Page**: Reel 3–90 detik, caption FB lengkap.
   - **Threads**: video maks 5 menit / 1 GB, caption pendek maks **400 byte UTF-8** termasuk hashtag (batas 500 byte; sisanya untuk link). Cek dengan `wc -c`, karena emoji memakan beberapa byte.
2. Di kedua caption beri baris `Link: [ISI LINK AFFILIATE]`. Jangan mengarang link.
3. Batch pertama: 1 video dulu, tunggu user mengecek kedua draft, baru sisanya. Catat yang sudah diunggah supaya tidak dobel.
4. File video: coba unggah langsung lewat tool Buffer. Jika tidak bisa, butuh URL publik yang tetap aktif sampai tayang (link Google Drive tidak bisa); minta izin user sebelum menaruh video di penyimpanan publik.

## Laporan akhir
Tabel produk | harga (normal) | rating/terjual | durasi, plus produk yang diganti beserta alasannya dan pengingat cek komisi.
