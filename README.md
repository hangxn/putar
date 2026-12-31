# PUTAR — Bilik Dengar Vinyl

Rak vinyl interaktif versi hangxn, tema anime neobrutalist: kertas halftone,
border komik tebal, shadow keras, SFX Jepang (ズバッ! シュッ! キラッ! ドン!),
spring/stagger/shared-element motion.

Live: https://hangxn.github.io/putar/

## Dua katalog

- **FULL ★** (default): 6 album, 66 lagu **utuh** bebas lisensi Creative
  Commons dari Internet Archive, tanpa iklan, lewat API Musik hangxn di bawah.
- **TERKENAL**: 10 album ikonik, 119 lagu, pratinjau resmi 30 detik tanpa
  iklan dari katalog Apple/iTunes — bukan lagu penuh, karena sumber legal
  lagu penuh album komersial butuh langganan layanan streaming.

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
