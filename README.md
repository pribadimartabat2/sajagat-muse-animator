# SAJAGAT MUSE ANIMATOR v1.4.0

Studio produksi motion mandiri untuk Muse. Rilis ini menambahkan tiga gaya
editorial, cahaya dan kedalaman, tipografi serif, serta ekspor Full HD 24 fps
dengan H.264 CRF 16 dan Rec.709. Gaya dan sumber contoh versi sebelumnya tetap
tersedia. Gunakan WAV suara natural Muse untuk karya bernarasi.

1. Buka [MUSE-MULAI.md](MUSE-MULAI.md) dan [PASANG.md](PASANG.md) untuk panduan
   pemakaian dan unduhan native. Pakai runtimes yang sudah tersedia.
2. Putar ketiga demo di `contoh/editorial/`. Sumber ada di
   `projects/editorial-reel.json` dan `projects/editorial-produk.json`.
3. Salin proyek yang paling mendekati brief dan pakai
   [panduan produksi editorial](docs/EDITORIAL.md). Untuk template film satu menit,
   mulai dari `projects/editorial-60-detik.json`.

```
node scripts/render.mjs --project projects/editorial-reel.json --preset preview --ratio portrait --motion-fps 12 --voice none --out pratinjau
node scripts/render.mjs --project projects/editorial-reel.json --preset full --ratio portrait --motion-fps 24 --voice none --out final-9x16
node scripts/render.mjs --project projects/editorial-reel.json --preset full --ratio landscape --motion-fps 24 --voice none --out final-16x9
```

`full` meraster SVG langsung pada 1080×1920 atau 1920×1080. PNG asli yang
beresolusi cukup akan tampak lebih tajam. Setiap hasil menyertakan MP4, poster,
sumber dan laporan verifikasi. Render contoh tanpa dialog memakai musik
prosedural. Pilih lagu lokal dengan `--music file.wav`, atau siapkan
rekaman melalui `python3 scripts/agent-voice.py PROYEK.json TAKE SUARA` lalu
pakai `--voice natural --voice-dir SUARA`.

Bukti ekspor dan pengujian ada di `contoh/editorial/BUKTI.md`.
