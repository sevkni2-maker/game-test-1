# Hero Inovasi · MRIA 3.0

Game web "Turn Pain into Innovation Idea in Just 1 Week".
Pemain memilih hero dan monster (pain), menjalani 7 hari mini game, menjawab misi harian,
lalu mendapat kesimpulan pain → ide inovasi dan total poin untuk leaderboard.

## Isi
- `index.html` — seluruh game (HTML + CSS + JavaScript, tanpa build)
- `img/` — gambar hero, monster, item, judul, awan
- `vercel.json` — pengaturan hosting statis di Vercel

## Jalankan di komputer
Buka `index.html` langsung di browser, atau:
```
npx serve .
```

## Upload ke GitHub
1. Buat repository baru di github.com (misal `hero-inovasi`).
2. Klik **Add file → Upload files**, seret semua isi folder ini (index.html, img, README.md, vercel.json), lalu **Commit**.

## Deploy ke Vercel
1. Masuk vercel.com → **Add New → Project** → pilih repository `hero-inovasi`.
2. Framework Preset: **Other**. Build Command & Output Directory dikosongkan.
3. Klik **Deploy**. Link game siap dibagikan (misal `hero-inovasi.vercel.app`).
Setiap kali file di GitHub diperbarui, Vercel otomatis memperbarui game.

## Catatan
- Data pemain & leaderboard masih tersimpan di browser masing-masing (belum ke server / Google Sheets).
- Penilaian jawaban misi memakai aturan kata kunci, belum AI.
- Tambahkan `?fast` di akhir URL untuk mode uji (tiap game 7 detik).
