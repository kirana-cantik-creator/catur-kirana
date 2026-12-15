# Catur Kirana

Game catur di browser. Tanpa library, tanpa build.

## Fitur
- Aturan lengkap: rokade, en passant, promosi, skak, skakmat, pat
- Remis: posisi berulang tiga kali, aturan 50 langkah, bidak tidak cukup
- Lawan komputer (3 level) atau 2 pemain
- Jam catur (3+2, 5, 10 menit)
- Drag and drop atau ketuk bidak
- Animasi gerak, suara, 4 tema papan
- Bidak yang dimakan dan selisih materi
- Game tersimpan otomatis (localStorage)
- Main online dengan teman (PeerJS, tanpa server sendiri)
- Tampilan 3D miring dan tombol petunjuk langkah
- Bidak 3D sungguhan (Three.js), papan miring 2.5D, koordinat papan
- Stockfish (online), evaluasi, nama pembukaan, replay langkah
- Impor/ekspor FEN dan PGN, puzzle mat, chat online, statistik dan Elo
- Pintasan: ← → replay, U batal, H petunjuk, F putar
- PWA: bisa diinstal dan dimainkan offline

## Sinkron ke GitHub
Di game, buka kartu **Sinkron GitHub**, isi token (buat di GitHub → Settings → Developer settings → Personal access tokens, izin `gist`), lalu **Simpan ke GitHub** atau **Muat dari GitHub**. Game dan statistik disimpan di Gist pribadi.

## APK Android
File `.github/workflows/build-apk.yml` membuat APK otomatis setiap ada perubahan di `main`. Buka tab **Actions** → run terbaru → unduh **catur-kirana-apk**. Ini APK debug: izinkan "instal dari sumber tidak dikenal" di HP.

## Menjalankan
Buka `index.html` di browser. Untuk mode PWA, jalankan lewat HTTPS atau GitHub Pages.

## Deploy ke GitHub Pages
Settings → Pages → Branch `main` / root → Save.

## Rencana
- Set bidak SVG dan premove

## Lisensi
MIT
