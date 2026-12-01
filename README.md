# Find Your True Bond — handover

Salinan lokal dari https://find-your-true-bond.vercel.app/ (diambil 23 Nov 2026), untuk dipelajari atau dikembangkan ulang.

## Isi
| File | Fungsi |
|---|---|
| `index.html` | Seluruh app dalam satu file: HTML, CSS, JS, font (Migra + IQOS, base64), background JPEG (base64), logo SVG, library QR (qrcodejs, inline) |
| `server.js` | Server statis Node tanpa dependency, untuk preview lokal |
| `REVERSE-ENGINEERING.md` | Bedah teknis: alur layar, sistem ukuran, palet, logika skor, render gambar, upload, suara |

## Cara jalan
Butuh Node.js (versi apa pun yang modern). Tidak ada `npm install`.

```
node server.js 5186
```
Buka http://localhost:5186. Karena semua aset ada di dalam file, `index.html` juga bisa dibuka langsung (double-click), tapi pakai server lebih aman untuk Web Share dan audio.

Untuk deploy: cukup upload `index.html` ke hosting statis mana pun (Vercel, Netlify, S3).

## Alur singkat
Home → How to (isi 2 nama) → 3 × [halaman pengantar → Player 1 jawab → Player 2 jawab] → loading → hasil (kartu P1, P2, Bond Meter) → download (QR) → kembali ke Home otomatis 15 dtk.
Link `#r-<T1><T2>-<pct>-<nama1>.<nama2>` membuka tampilan hasil versi HP (nama dalam base64url).

## Yang bisa diatur (bagian `SETTINGS` di awal `<script>`)
| Konstanta | Default | Arti |
|---|---|---|
| `UPLOAD_ENDPOINT` / `UPLOAD_AUTH` | API pihak ketiga | Tujuan upload gambar hasil; respons `{ file: <url> }` dijadikan QR |
| `IDLE_MS` | 90000 | Tanpa sentuhan → kembali ke Home |
| `HOME_SECONDS` | 15 | Hitung mundur di halaman QR |
| `PROCESS_MS` | 3400 | Lama animasi loading hasil |
| `RESULT_FLIP_MS` | 3600 | Jeda kartu hasil bergantian |
| `KEYBOARD_MODE` | `"auto"` | Keyboard di layar untuk PC/TV, keyboard sistem untuk HP/tablet (`"always"` / `"never"`) |
| `NAME_MAX` | 12 | Panjang nama |
| `SOUND_ON` / `SOUND_VOLUME` | true / .7 | Efek suara Web Audio |

Konten (tipe hasil dan pertanyaan) ada di `TYPES` dan `QUESTIONS`.

## Perhatian
- **Kredensial upload tertulis terbuka di JavaScript** (`UPLOAD_AUTH`). Menekan tombol download akan benar-benar mengirim gambar + nama pemain ke server tersebut. Untuk versi produksi: pindahkan upload ke backend/proxy sendiri, rotate key-nya, dan jangan simpan secret di client.
- `MATCH_LABELS` didefinisikan tapi tidak dipakai di UI.
- Copy disclaimer asli ada typo: "It is no intended" (harusnya "not intended").
- Font IQOS dan Migra ikut tertanam; pastikan lisensinya sesuai sebelum dipakai di project lain.

## Update copy (23 Nov 2026)
- How To: judul ketik "FIND YOUR TRUE BOND" + aturan baru (3 pertanyaan, tema festival musik).
- Pertanyaan jadi 3 (tema festival), mapping: Spark = Q1-A/Q2-B/Q3-C, Magnet = Q1-B/Q2-C/Q3-A, Seeker = Q1-C/Q2-A/Q3-B.
- Deskripsi hasil diganti teks "BOND Moments".
- Seri (1-1-1) → tipe jawaban Q3. Bond Meter 0/33/67/100%.

## Update animasi (26 Nov 2026)
- Sapuan cahaya di Home tetap bergerak kiri ke kanan, kemiringannya dibalik (`skewX(16deg)`, sebelumnya `-16deg`).

## Update bahasa (30 Nov 2026)
- Home: 2 tombol terpisah **English** / **Bahasa Indonesia** (menggantikan NEXT). Tap = pilih bahasa + lanjut.
- Layar baru `#intro` (frame 2): judul + disclaimer, lalu NEXT ke How To. Typo "no intended" sudah diperbaiki.
- Semua copy dua bahasa: `STR` (teks UI), `QUESTIONS_BY_LANG` (bridge + pertanyaan), `TYPES[x].desc.en/.id` (hasil). Mapping jawaban sama untuk kedua bahasa.
- Teks loading mengikuti deck: Reading your answers / Bringing your stories together / Matching your answers / Preparing your results.
- Bahasa ikut ke gambar story (upload/QR). Link `#r-...` belum membawa info bahasa (default Indonesia).
- `index.original.html` = versi sebelum update ini.
