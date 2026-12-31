# PUTAR — Bilik Dengar Vinyl

Rak vinyl interaktif versi hangxn, tema anime neobrutalist: kertas halftone,
border komik tebal, shadow keras, SFX Jepang (ズバッ! シュッ! キラッ! ドン!),
spring/stagger/shared-element motion.

Live: https://hangxn.github.io/putar/

## Cari di YouTube Music

Kotak **🔎 CARI DI YOUTUBE MUSIC**: ketik judul/artis apa pun, hasil katalog
YouTube Music muncul (judul, artis, durasi, thumbnail), ketuk buat putar full
di mini-player, ＋ buat antrean, ♥ favorit, lirik dicoba dari LRCLIB.
Pencarian lewat instance publik Piped/Invidious (multi-instance fallback,
tanpa API key/akun); instance publik bisa tumbang sewaktu-waktu, kalau semua
gagal ada link cadangan ke music.youtube.com.

Rak album bawah = rak buku 3D: spine buku perspektif tilt ikut pointer,
halaman kertas di sisi, papan kayu, buku terpilih naik + miring, scroll-snap.

## Dua katalog

- **▶ YOUTUBE** (default): 10 album ikonik, 119 lagu **full** dari video
  resmi YouTube (channel artis/VEVO/Topic), diputar lewat YouTube IFrame
  API. Iklan bisa muncul sesuai kebijakan YouTube.
- **FULL ★ BEBAS**: 6 album, 66 lagu **utuh** bebas lisensi Creative
  Commons dari Internet Archive, tanpa iklan, lewat API Musik hangxn di bawah.

Lirik karaoke sinkron dari LRCLIB bila tersedia (album terkenal: 115 lagu
ber-lirik sinkron, 4 instrumental; katalog bebas lisensi kebanyakan
instrumental/belum ada di LRCLIB, ditampilkan apa adanya).

## API Musik hangxn

API JSON statis, skema `hangxn-music/1`, tanpa key, CORS GitHub Pages:

| Endpoint | Isi |
|---|---|
| `GET /putar/api/index.json` | Info API, versi, daftar endpoint, hitungan |
| `GET /putar/api/albums.json` | Semua album bebas lisensi + lagunya |
| `GET /putar/api/tracks.json` | Semua lagu: judul, artis, durasi, `streamUrl`, lisensi, atribusi |
| `GET /putar/api/search.json` | Indeks cari album + lagu |
| `GET /putar/api/albums/{id}.json` | Satu album, mis. `layers-broke-for-free` |

Contoh:

```js
const res = await fetch("https://hangxn.github.io/putar/api/albums.json");
const { albums } = await res.json();
audio.src = albums[0].tracks[0].streamUrl; // lagu full, tanpa iklan
```

Tiap lagu membawa lisensi (CC BY / CC BY-NC) + teks atribusi sendiri —
hormati lisensinya kalau dipakai ulang. Streaming file dari Internet Archive.

## Fitur

Acak, ulang (mati/semua/satu), favorit ♥ tersimpan, nilai bintang,
terakhir diputar, sleep timer, bagikan link lagu, visualizer simulasi,
bantuan shortcut (?), tas, cari album, keyboard (spasi, ← →, S, R, L).
Buku album jadi rak horizontal di bawah di desktop + mobile.
Pemutar: tombol bulat ala referensi Farhan, slider seek + sisa waktu,
volume, RPM 33⅓/45 + pitch (playbackRate asli).

## v9 — Audio-first + aplikasi (PWA)

- **Gak ada video gede**: sampul album yang dominan, YouTube jadi
  mini-player kecil kelihatan di pojok (sesuai kebijakan API YouTube,
  tidak disembunyikan), tombol ⛶ VIDEO / 🎧 AUDIO buat ganti ukuran.
- **Antrean 次**: ketuk ＋ di lagu, urut naik/turun, hapus, kosongkan;
  antrean jalan duluan. Tersimpan di perangkat.
- **Media Session**: kontrol + metadata di lockscreen/notifikasi.
- **Native app feel**: bottom nav (Rak/Putar/Antrean/Lirik/Favorit),
  ripple + squash tiap tombol, swipe sampul = ganti album,
  swipe pemutar = ganti lagu, safe-area notch.
- **Install jadi aplikasi**: manifest + ikon maskable + shortcut
  (Terkenal / Full ★ / Favorit), tombol 📲 INSTALL APLIKASI,
  standalone, tema splash krem/kuning, offline shell + halaman offline,
  toast kalau ada versi baru. Service worker cuma cache shell + API JSON,
  tidak meng-cache audio/video.

## v11 — buku bener + audit bug

Spine rak buku diperbaiki: warna album asli + thumbnail sampul (fallback
inisial berwarna kalau gambar gagal), label artis/album dua kolom kebaca,
tahun di band kuning, label rak di atas rak (tidak menimpa buku).
Audit click-by-click semua tombol + pencarian + antrean + lirik: 0 pageerror.
