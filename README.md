# Catur Kirana

![Catur Kirana](og.png)

Game catur dan permainan papan di browser dan HP. Tanpa build. Dibuat oleh **KIRANA CANTIK**. Versi 01.

**Main sekarang:** https://kirana-cantik-creator.github.io/catur-kirana/

## Permainan
- Catur biasa: bidak 2D, miring (2.5D), dan 3D (Three.js), lawan komputer, Stockfish, 2 pemain, atau online
- Xiangqi (Tiongkok), Shogi (Jepang), Makruk (Thailand), Janggi (Korea)
- Congklak, Dam (checkers), Reversi, Gomoku
- Setiap permainan punya cara main lengkap di dalam app

## Fitur
- Jam catur, petunjuk, batal langkah, replay, layar penuh, koordinat papan
- Impor/ekspor FEN dan PGN, puzzle, tantangan harian, lencana, pelajaran catur, tinjauan game
- Efek suara dan musik latar (gamelan, pentatonik) yang menyesuaikan permainan
- Tema aplikasi bunga dan warna, pilihan gaya, warna campur, dan ukuran bidak
- Catatan Kirana dengan gambar, bagikan lewat WhatsApp, kritik dan saran
- Sinkron game, catatan, dan progres ke GitHub Gist (beta)
- PWA (bisa diinstal, offline) dan APK Android lewat GitHub Actions

## Status pengembangan
Masih dalam pengembangan: Macan-macanan dan Go, bahasa Inggris, main online untuk permainan selain catur biasa (beta), tutorial interaktif untuk permainan Asia dan Congklak, aturan lanjutan (perpetual check, bikjang, hitung Makruk, Congklak beberapa ronde), serta splash screen dan ikon APK (beta).

## Menjalankan
Buka `index.html` di browser. Untuk PWA, jalankan lewat HTTPS atau GitHub Pages.

## GitHub Pages
Settings → Pages → Branch `main` / root → Save.

## Memperbarui lewat ZIP (paling mudah dari HP)
1. Satu kali saja: buat file `.github/workflows/build-apk.yml` (Add file > Create new file) dan tempel isi workflow dari repositori ini.
2. Setelah itu cukup unggah satu file `.zip` berisi seluruh isi proyek ke folder utama repositori (Add file > Upload files > Commit).
3. Workflow mengekstrak ZIP, menghapusnya, menyimpan hasilnya, memperbarui web, dan membuat APK.
Catatan: folder `.github` di dalam ZIP diabaikan, karena GitHub tidak mengizinkan workflow mengubahnya.

## APK Android
`.github/workflows/build-apk.yml` membuat APK debug otomatis setiap ada perubahan di `main`. Buka tab **Actions** → run terbaru → unduh **catur-kirana-apk**. Izinkan "instal dari sumber tidak dikenal" di HP.

## Lisensi
Hak cipta dilindungi. Seluruh hak milik KIRANA CANTIK. Lihat `LICENSE` untuk yang boleh dan tidak boleh dilakukan, serta daftar lisensi pihak ketiga (Three.js, PeerJS, Capacitor, dan Stockfish.js dengan lisensi GPL v3).
