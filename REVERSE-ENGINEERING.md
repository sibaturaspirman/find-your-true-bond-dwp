# Find Your True Bond — reverse engineering

Sumber: https://find-your-true-bond.vercel.app/ (diambil 23 Nov 2026). Salinan source: `source-index.html`.

## Tech stack
- **Satu file HTML statis (±197 KB)**, di-hosting di Vercel. Tanpa framework, tanpa build, tanpa request aset lain.
- Semua aset ditanam di dalam file:
  - Font woff2 base64: **Migra** 800 normal + italic (judul), **IQOS** 300/400/700 (teks).
  - Background `--bg` = JPEG base64 (kertas kraft + sapuan kain merah), digambar `100% 100%` di stage.
  - Logo "FIND YOUR TRUE BOND" = satu `<path id="lg">` SVG (dipakai lewat `<use>`, juga digambar ke canvas lewat `Path2D`).
  - Ikon hasil (leaf, knot, star) = path SVG di objek `ICONS`.
- Library: **qrcodejs** (Davidshimjs) di-inline. Suara = **Web Audio** sintetis (tanpa file).
- Kemungkinan besar dibuat dengan bantuan Claude: konstanta `RESULT_BASE_URL` menunjuk ke `claude.ai/artifact/...`, komentar campuran ID/EN.

## Layout & sistem ukuran
- Stage rasio **3:4** di tengah layar: `width: min(100vw, max(75dvh, 400px))`, sisanya backdrop radial merah gelap. Target: tablet portrait / kiosk touchscreen, tetap jalan di HP.
- Unit `--u = min(1vw, max(0.6dvh, 3.6px))` — semua ukuran `calc(var(--u)*N)`, dengan batas minimum px untuk teks dan tap target (48 px).
- Frame putih tipis membulat (`.frame`, inset 2.33% / 3.69%, border gradasi lewat mask xor).

### Palet
| Peran | Hex |
|---|---|
| Merah utama / tombol / Player 1 | `#C30A1E` (gradasi `#CC0D22 → #C30A1E`) |
| Bayangan tombol / dark | `#630000` |
| Kraft / Player 2 | `#BD8D63`, terang `#E6CBAA`, tinta `#3A1404` |
| Halaman | `#7A1015` (dark `#5E0B10`) |
| Teks | `#FFFFFF` |

Tombol = "3D press": box-shadow solid `0 .55u 0 #630000` yang turun saat `:active`. Kartu = panel merah transparan dengan inset shadow (kesan timbul/emboss).

## Alur layar (`section.screen`, ganti lewat `go(id)`, fade .35 dtk)
1. **home** — logo besar, disclaimer hiburan, NEXT (tombol "bob" naik-turun + sapuan cahaya diagonal tiap 5,5 dtk).
2. **howto** — kutipan "Bukan Tentang Lo, Tapi Tentang Temen Lo!" diketik per huruf (42 ms/huruf + bunyi ketik), aturan, lalu 2 input nama (maks 12). NEXT nonaktif sampai kedua nama terisi.
   - Keyboard: HP/tablet pakai keyboard sistem; **PC/TV touchscreen pakai on-screen keyboard** (`KEYBOARD_MODE: "auto"`, deteksi user agent). OSK: angka, QWERTY, ⌫, Spasi, Selesai; huruf pertama tiap kata otomatis kapital; konten digeser naik supaya field tidak tertutup.
3. **bridge** — sebelum tiap pertanyaan: judul pill (Migra) + paragraf pengantar.
4. **question** — pill nama pemain yang sedang giliran (merah = P1, kraft = P2), pertanyaan, 3 opsi A/B/C. Tap → isi putih menyapu dari kiri + bunyi, 650 ms, lalu **kartu flip 3D (rotateY)** ke giliran Player 2 dengan pertanyaan yang sama. Setelah P2 → bridge berikutnya. 3 pertanyaan × 2 pemain = 6 tap.
5. **result** — loading 3,4 dtk: tumpukan 3 kartu wireframe 3D melayang + garis scan + bracket HUD + status ("Membaca jawaban kalian…" 0/30/60/85%) + progress bar, lalu kartu terungkap dari atas (clip-path). Tumpukan: kartu P1, kartu P2, kartu Bond Meter; tiap 3,6 dtk kartu depan keluar ke kiri lalu masuk ke belakang (loop). Tombol HOME + ikon download.
6. **download** — kartu gabungan (P1 + P2 + Bond Meter) + QR + "Scan and download the digital result" + HOME + "Back to home in 15s".
7. **digital** — dibuka dari link `#r-<T1><T2>-<pct>-<nama1b64>.<nama2b64>`: render gambar story di HP + tombol Simpan (Web Share API, fallback download).

Idle 90 dtk di howto/bridge/result → reset ke Home (pertanyaan tidak di-timeout).

## Logika skor
Konten di `TYPES` dan `QUESTIONS`. Tiap opsi punya tipe `t`:
- **S = The Spark** (ikon daun), **M = The Magnet** (ikon simpul), **K = The Seeker** (ikon bintang).
- Urutan tipe per opsi: Q1 S/M/K, Q2 K/S/M, Q3 M/K/S (A/B/C).

```js
// tipe tiap pemain = tipe terbanyak dari 3 jawabannya; seri -> tipe jawaban paling akhir yang ikut seri
results = [dominant(answers[0]), dominant(answers[1])];
// Bond Meter = jumlah pertanyaan dengan huruf jawaban yang sama / 3
matchPct = Math.round(same / 3 * 100);   // 0, 33, 67, 100
```
Catatan: copy bilang "pilih yang menggambarkan temen lo", tapi kode menghitung hasil Player 1 dari jawaban Player 1 sendiri (komentar kode menyebut sheet "Bond Match"). `MATCH_LABELS` (Unexpected Duo … Perfect Match) didefinisikan tapi **tidak dipakai**; kartu Bond Meter hanya menampilkan persen.

## Output gambar (`makeStory`)
Canvas **1080×1920** (IG story, konten di y 270–1670): background KV, frame putih, logo + glow, untuk tiap pemain pill nama → ikon → judul Migra italic 74 px → deskripsi 31 px (kata `<em>` digambar italic, word-wrap manual), divider, lalu "BOND METER" + ring (lingkaran kraft, 2 track tipis, arc putih mulai 135°) + persen.

## Backend
- Klik download → `makeStory` → JPEG q.92 → `POST` multipart ke endpoint upload pihak ketiga (`photo-ai-iims.zirolu.id/v1/iqos`) dengan field `name`, `phone` ("1"), `file`, header `Authorization`.
- Respons JSON `{ file: <url publik> }` → URL itu yang dijadikan QR (putih di atas transparan). Di-cache di `sessionStorage` per kombinasi hasil + nama. Offline / gagal → pesan + "Coba lagi".
- **Kredensial upload ditulis apa adanya di client-side JS**, jadi siapa pun yang membuka source bisa memakainya. Kalau ini milik klien/vendor kita, sebaiknya dipindah ke proxy server dan di-rotate.

## Suara (Web Audio)
`key` (klik noise highpass + square pendek), `select` (2 nada triangle/sine 740→1110 Hz), `flip` (noise bandpass sweep), `scan` (sine 520→780), `reveal` (arpeggio 784/1046/1318/1568 Hz). Volume master .7, audio di-unlock di tap pertama.

## Detail kecil yang layak ditiru
- `.screen:not(.on) *` → `animation-play-state: paused` (hemat GPU untuk layar tersembunyi).
- `prefers-reduced-motion` mematikan semua animasi dan langsung menampilkan hasil.
- Context menu dimatikan kecuali di gambar story (supaya bisa long-press save di HP).
- Typo di copy asli: "It is no intended" (harusnya "not intended").
